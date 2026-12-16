---
description: >-
  Як сформувати чек для оплати або повернення через Alliance Kasa, перевірити
  результат і обробити підписане повідомлення від банку в PHP SDK 1.6.0.
---

# Фіскалізація

Для кожної успішної оплати або повернення сформуйте окремий чек через Alliance Kasa. SDK підписує запит за допомогою JWS і надсилає його на `POST /ecom/jws/cashbox/v2/fiscalization/create`. Перший результат ви отримаєте у відповіді на запит. Якщо чек ще формується, банк надішле оновлення на `notificationUrl`.

### Перед початком роботи

* Для **оплати** дочекайтеся фінального статусу `SUCCESS` операції `PURCHASE`. Збережіть її `operationId`.
* Для **повернення** перевірте, чи вже є фіскальний чек за початковою покупкою. Дочекайтеся `SUCCESS` операції `REFUND` і використайте `operationId` саме цього повернення.
* Підготуйте `AuthorizationDTO`, приватний ключ EC P-256 для підпису `ES256` та відповідний ідентифікатор ключа `kid`.

Ваш застосунок визначає, коли формувати чек — автоматично після успішної операції чи вручну за дією адміністратора. Він також зберігає результати та підставляє дані товарів. SDK не має власної бази даних чи панелі керування.

#### Підготовка `AuthorizationDTO`

Приклади розраховані на PHP 8.0 або новішу версію та встановлений через Composer пакет AlliancePay PHP SDK 1.6.0. Якщо у вас уже є `$authDto` з налаштуваннями JWS, використовуйте його в обох прикладах. Інакше створіть файл `bootstrap.php` в корені проєкту. Шлях до приватного ключа вкажіть у змінній середовища `ALLIANCEPAY_JWS_KEY_FILE`. Зберігайте сам PEM-файл поза публічним каталогом сайту.

```php
<?php
use AlliancePay\Sdk\Services\Authorization\Dto\AuthorizationDTO;

require_once __DIR__ . '/vendor/autoload.php';

$keyFile = getenv('ALLIANCEPAY_JWS_KEY_FILE');
if (!$keyFile || !is_readable($keyFile)) {
    throw new RuntimeException('Файл приватного ключа недоступний.');
}

return AuthorizationDTO::fromArray([
    'baseUrl'       => rtrim((string) getenv('ALLIANCEPAY_BASE_URL'), '/'),
    'merchantId'    => (string) getenv('ALLIANCEPAY_MERCHANT_ID'),
    'jwsPrivateKey' => file_get_contents($keyFile),
    'jwsKeyId'      => (string) getenv('ALLIANCEPAY_JWS_KEY_ID'),
]);
```

### Параметри запиту

#### Поля `FiscalizationRequestDTO`

| Поле                | Тип    | Обов’язкове | Опис                                                                                                                     |
| ------------------- | ------ | ----------- | ------------------------------------------------------------------------------------------------------------------------ |
| `merchantRequestId` | string | Так         | Унікальний UUID запиту. Створіть його один раз за допомогою `GenerateRequestIdentification::generateRequestId()`.        |
| `merchantId`        | string | Так         | Ідентифікатор мерчанта з `$authDto->getMerchantId()`.                                                                    |
| `operationId`       | string | Так         | Ідентифікатор успішної оплати або повернення з відповіді банку. Номер замовлення в магазині для цього поля не підходить. |
| `receiptComment`    | string | Ні          | Коментар до чека, наприклад `PAYMENT_FOR_ORDER_123`.                                                                     |
| `notificationUrl`   | string | Так         | Повна адреса обробника повідомлень про фіскалізацію. Використовуйте доступну банку HTTPS-адресу.                         |
| `products`          | array  | Так         | Список позицій чека. Передайте щонайменше одну позицію.                                                                  |

#### Поля позиції `products[]`

| Поле                 | Тип       | Обов’язкове | Опис                                                                                                                   |
| -------------------- | --------- | ----------- | ---------------------------------------------------------------------------------------------------------------------- |
| `id`                 | string    | Так         | Ідентифікатор товару або артикул (SKU).                                                                                |
| `name`               | string    | Так         | Назва товару чи послуги в чеку.                                                                                        |
| `count`              | float     | Так         | Кількість більша за нуль. Допустимо до трьох знаків після коми.                                                        |
| `measurementCode`    | string    | Так         | Код одиниці виміру. Для штуки передайте `'0001'` як рядок, щоб зберегти початкові нулі.                                |
| `unitPrice`          | float     | Так         | Ціна одиниці в гривнях з урахуванням знижок. Значення від нуля, до двох знаків після коми.                             |
| `taxCode`            | int       | Ні          | Код податкової групи товару.                                                                                           |
| `classificationCode` | string    | За умовою   | Код УКТ ЗЕД. Використовуйте лише цифри. Обов’язковий для `taxCode` зі значенням `2`, `7` або `8`.                      |
| `exciseLabels`       | string\[] | За умовою   | Для підакцизного товару з кодом групи `2`, `7` або `8` передайте номери акцизних марок. Порожній масив не передавайте. |

Для кожного поля окремо використовуйте значення з картки товару. Якщо його немає, візьміть типове значення з налаштувань магазину. Якщо для вибраної групи потрібен код УКТ ЗЕД, заповніть його до надсилання запиту.

### Як сформувати чек за оплату

**У PHP SDK 1.6.0 передавайте `unitPrice` у гривнях.** Наприклад, покупець придбав два блокноти по 120,50 грн. Сума чека дорівнює 241,00 грн. У запиті на оплату це `coinAmount = 24100`, а в позиції чека — `count = 2` і `unitPrice = 120.50`.

Перед надсиланням перевірте, що сума `count × unitPrice` за всіма позиціями збігається із сумою операції. Розподіліть знижку між позиціями, а різницю від округлення врахуйте в останній позиції. Платну доставку додайте окремою послугою.

У прикладі `scripts/fiscalization.php` замініть `OPERATION_ID_FROM_PURCHASE` на ідентифікатор успішної оплати та вкажіть власну адресу обробника. Запускайте цей код на сервері з вашого застосунку.

```php
<?php
use AlliancePay\Sdk\Exceptions\FiscalizationException;
use AlliancePay\Sdk\Exceptions\ValidateDataException;
use AlliancePay\Sdk\Payment\Dto\Fiscalization\FiscalizationRequestDTO;
use AlliancePay\Sdk\Payment\Fiscalization\CreateFiscalization;
use AlliancePay\Sdk\Services\RequestIdentification\GenerateRequestIdentification;

$authDto = require dirname(__DIR__) . '/bootstrap.php';

$product = [
    'id'              => 'SKU-123',
    'name'            => 'Блокнот',
    'count'           => 2,
    'measurementCode' => '0001',
    'unitPrice'       => 120.50,
    'taxCode'         => 1,
];

$data = [
    'merchantRequestId' => GenerateRequestIdentification::generateRequestId(),
    'merchantId'        => $authDto->getMerchantId(),
    'operationId'       => 'OPERATION_ID_FROM_PURCHASE',
    'receiptComment'    => 'PAYMENT_FOR_ORDER_123',
    'notificationUrl'   => 'https://example.com/fiscalization-callback.php',
    'products'          => [$product],
];

try {
    $request = FiscalizationRequestDTO::fromArray($data);
    // Збережіть $data у своїй БД до виклику API.
    $service = new CreateFiscalization();
    $response = $service->createFiscalization($request, $authDto);

    $result = $response->toArray();
    // Оновіть запис за operationId з урахуванням modificationDateTime.
} catch (ValidateDataException $e) {
    // Запит не надіслано. Виправте значення полів.
    $validationError = $e->getMessage();
} catch (FiscalizationException $e) {
    // Запишіть помилку окремо від статусу платежу.
    $code = $e->getMsgCode();
    $details = $e->getPayload();
}
```

#### Приклад часткового повернення

Покупець повертає один із двох блокнотів. Після успішного повернення 120,50 грн передайте одну позицію з кількістю `1`. Для нового чека сформуйте окремий UUID та вкажіть ідентифікатор повернення. Тип операції банк визначить за `operationId`.

Використайте `$product` і `$data` з прикладу оплати. Змініть наведені нижче поля перед викликом `FiscalizationRequestDTO::fromArray()` і виконайте той самий блок `try` з обробкою винятків.

```php
$data['merchantRequestId'] = GenerateRequestIdentification::generateRequestId();
$data['operationId'] = 'OPERATION_ID_FROM_REFUND';
$data['receiptComment'] = 'REFUND_FOR_ORDER_123';
$data['products'] = [array_replace($product, ['count' => 1])];
```

Для повного повернення передайте всі позиції, за які повернули кошти. Сума чека має збігатися із сумою конкретної операції `REFUND`.

### Як перевірити результат

Метод `createFiscalization()` повертає `FiscalizationResponseDTO`. Статус платежу та статус чека зберігайте окремо. Наприклад, оплата вже може мати статус `SUCCESS`, поки чек ще має статус `PENDING`.

| Статус чека | Що означає                         | Що зробити                                                                                            |
| ----------- | ---------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `PENDING`   | Запит прийнято, чек формується.    | Збережіть відповідь та очікуйте повідомлення на `notificationUrl`.                                    |
| `SUCCESS`   | Чек сформовано.                    | Збережіть фіскальний номер і посилання на чек. Покажіть покупцеві посилання, якщо воно є у відповіді. |
| `FAIL`      | Фіскалізація завершилася помилкою. | Перевірте `errorCode` і `errorDescription`. Наприклад, код `541` означає помилку підписання.          |

Для перевірки статусу використовуйте `getStatus()`, `isPending()`, `isSuccess()` або `isFailed()`. Метод `isFinal()` повертає `true` для `SUCCESS` і `FAIL`.

#### Поля `FiscalizationResponseDTO`

Типи в таблиці відповідають значенням, які повертають методи SDK. Знак `?` перед типом означає, що значення може бути `null`.

| Поле                                | Тип                | Опис                                                                                          |
| ----------------------------------- | ------------------ | --------------------------------------------------------------------------------------------- |
| `merchantRequestId`                 | string             | UUID запиту на фіскалізацію.                                                                  |
| `merchantId`                        | string             | Ідентифікатор мерчанта.                                                                       |
| `operationId`                       | string             | Ідентифікатор оплати або повернення.                                                          |
| `operationType`                     | ?string            | Тип операції — `PURCHASE` або `REFUND`.                                                       |
| `bucketId`                          | ?string            | Ідентифікатор фіскального документа в Alliance Kasa.                                          |
| `status`                            | string             | Поточний статус фіскалізації.                                                                 |
| `receiptComment`                    | ?string            | Коментар до чека.                                                                             |
| `products`                          | array              | Позиції чека.                                                                                 |
| `fiscalNumber`                      | ?string            | Фіскальний номер чека. Метод `getFiscalNumber()`.                                             |
| `receiptUrl`                        | ?string            | Посилання на електронний чек. Метод `getReceiptUrl()`.                                        |
| `fiscalizationDateTime`             | ?DateTimeImmutable | Дата й час фіскалізації.                                                                      |
| `fiscalizationModificationDateTime` | ?DateTimeImmutable | Час останньої зміни даних у фіскальному сервісі.                                              |
| `errorCode`                         | ?string            | Код помилки. Метод `getErrorCode()`.                                                          |
| `errorDescription`                  | ?string            | Опис помилки. Метод `getErrorDescription()`.                                                  |
| `creationDateTime`                  | ?DateTimeImmutable | Час створення запису в Alliance Ecom.                                                         |
| `modificationDateTime`              | ?DateTimeImmutable | Час останнього оновлення запису в Alliance Ecom. За ним порівнюйте відповіді та повідомлення. |

Банк передає дати у форматі ISO 8601, наприклад `2026-09-03T10:39:09.540+03:00`. SDK враховує часовий пояс. Для порівняння зберігайте час із точністю до часток секунди, які повернув банк.

### Як обробити повідомлення від банку

Для `notificationUrl` створіть окремий маршрут `POST` без кешування. Банк має звертатися до нього без входу в обліковий запис покупця та без CSRF-токена браузера. Обмежте цей виняток лише маршрутом повідомлень.

Приймайте лише підписаний JWS. У прикладі перевірка формату відсіює звичайний JSON. Підпис перевіряє `FiscalizationCallbackHandler`, який читає тіло запиту з `php://input`. Викликайте `handle($authDto)` без другого аргументу.

У файлі `public/fiscalization-callback.php` підключіть через `bootstrap.php` власну функцію `applyFiscalization()`. Її реалізує ваш застосунок за правилами нижче. Нехай функція повертає `true` після запису або пропуску дубліката чи застарілого повідомлення, а `false` — для невідомої операції або невідповідності ідентифікаторів. У разі збою запису вона має викинути виняток.

```php
<?php
use AlliancePay\Sdk\Exceptions\CallbackException;
use AlliancePay\Sdk\Payment\Fiscalization\Callback\FiscalizationCallbackHandler;

$authDto = require dirname(__DIR__) . '/bootstrap.php';
$body = trim((string) file_get_contents('php://input'));

if (!preg_match('~^[A-Za-z0-9_-]+(?:\.[A-Za-z0-9_-]+){2}$~D', $body)) {
    http_response_code(400);
    exit;
}

try {
    $callback = (new FiscalizationCallbackHandler())->handle($authDto);
    $incoming = $callback->getFiscalization();

    if ($incoming->getMerchantId() !== $authDto->getMerchantId()
        || !in_array($incoming->getStatus(), ['PENDING', 'SUCCESS', 'FAIL'], true)
    ) {
        http_response_code(400);
        exit;
    }

    // Функція вашого застосунку. Перевірте зв’язок із записом у БД.
    if (!applyFiscalization($incoming)) {
        http_response_code(400);
        exit;
    }

    http_response_code(200);
    echo 'OK';
} catch (CallbackException $e) {
    http_response_code(400);
} catch (Throwable $e) {
    http_response_code(500);
}
```

#### Як уникнути дублікатів і застарілих оновлень

1. До виклику API збережіть запит. Створіть окремі унікальні індекси для `operation_id` і `merchant_request_id`.
2. У транзакції знайдіть запис за `operationId`. Якщо повідомлення не містить цього поля, скористайтеся `merchantRequestId`. Звірте мерчанта й усі наявні ідентифікатори. Якщо запису немає або дані суперечать одне одному, не змінюйте чек.
3. Застосуйте однакові правила до першої відповіді API та до callback. Це захистить від ситуації, коли повідомлення зі статусом `SUCCESS` надійшло раніше за відповідь `PENDING`.

У наступному фрагменті `$saved` — попередній `FiscalizationResponseDTO` або `null`, а `$incoming` — новий результат для тієї самої операції. Перевірку виконуйте під час оновлення запису в транзакції.

```php
if ($saved !== null) {
    $lastUpdate = $saved->getModificationDateTime();

    if ($saved->isFinal() || !$incoming->isNewerThan($lastUpdate)) {
        return true;
    }

    if ($incoming->getStatus() === $saved->getStatus()
        && $incoming->getModificationDateTime() == $lastUpdate
    ) {
        return true;
    }
}

$result = $incoming->toArray();
// Збережіть $result і поверніть true після успішного запису.
```

Метод `isNewerThan()` приймає дату `?DateTimeImmutable`. За однакових дат або за відсутності однієї з дат він повертає `true`. Тому окремо перевіряйте дублікати й фінальний статус. Якщо час відсутній і дані суперечливі, звірте результат з API.

Збережіть тип операції, статус, фіскальний номер, посилання на чек, помилку та час зміни. Зокрема, `getModificationDateTime()` дає змогу зберегти частки секунди окремо від `toArray()`. Повертайте HTTP `200` після обробки. Надсилання чека покупцеві винесіть в окреме завдання, яке виконується один раз.

### Помилки та повторні запити

**Повторний запит з тим самим `operationId`** повертає актуальний результат наявної фіскалізації. Використовуйте збережений запит для звірки, наприклад після тайм-ауту. Для `PENDING` очікуйте повідомлення, а за `SUCCESS` використовуйте готовий чек. Після `FAIL` повторний виклик поверне той самий `FAIL`.

Якщо SDK викинув `ValidateDataException`, виправте поля запиту. За `FiscalizationException` перевірте `getMsgCode()` і деталі `getPayload()`.

#### Помилки HTTP 400

| Код `msgCode`                | Що перевірити                                                                                                     |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `missing_required_field`     | Знайдіть назву пропущеного поля в `msgAttrs` і заповніть його.                                                    |
| `invalid_format`             | Звірте тип і формат поля з таблицями запиту. Перевірте адресу обробника та коди товарів.                          |
| `payment_not_found`          | Перевірте `operationId`, мерчанта й середовище, у якому виконано операцію.                                        |
| `original_receipt_not_found` | Переконайтеся, що для початкової покупки є чек зі статусом `SUCCESS`. Після цього надішліть запит для повернення. |

Якщо бачите `Key not found or is invalid`, перевірте відповідність приватного ключа EC P-256 алгоритму `ES256` та зареєстрованому `kid`. Підпис у форматі `R||S` формує SDK.

У разі помилки HTTP, тайм-ауту або проблеми з підписом зафіксуйте збій у застосунку, наприклад зі статусом `ERROR`. Це локальна позначка. Збережіть результат успішної оплати або повернення та продовжуйте обробку замовлення.
