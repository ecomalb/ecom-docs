---
description: >-
  Як сформувати чек за оплату або повернення через Alliance Kasa, розподілити
  знижку та обробити підписаний callback у NodeJS SDK 1.6.0.
---

# Фіскалізація

Сформуйте окремий фіскальний чек для кожної успішної оплати або повернення. Метод `client.createFiscalization()` надсилає запит до Alliance Kasa через Alliance Ecom. Якщо чек ще формується, банк надішле результат на адресу `notificationUrl`.

| Операція            | Коли формувати чек                                             | Що передати                                                                      |
| ------------------- | -------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Оплата `PURCHASE`   | Оплата отримала фінальний статус `SUCCESS`.                    | `operationId` оплати та всі оплачені позиції.                                    |
| Повернення `REFUND` | Чек покупки вже сформовано, а повернення має статус `SUCCESS`. | `operationId` повернення та лише ті позиції й кількості, за які повернули кошти. |

У застосунку магазину визначте, коли запускати фіскалізацію — автоматично після успішної операції чи вручну за дією адміністратора. Застосунок також зберігає дані чека, надає адресу для callback і показує результат у замовленні.

### Перед початком роботи

* Використовуйте **Node.js 18 або новішу версію**. Приклади написано на JavaScript у форматі ES-модулів. Для обробника callback потрібен Express.
* Установіть [AlliancePay NodeJS SDK 1.6.0](https://github.com/alliancedigital-tech/alliancepay-nodejs-sdk/releases/tag/v1.6.0) командою `npm install @alliance-bank/payment-sdk@1.6.0`.
* Підготуйте адресу API, ідентифікатор мерчанта, приватний ключ EC P-256 у форматі PKCS#8 PEM та відповідний ідентифікатор ключа `kid`. Зберігайте приватний ключ на сервері поза публічним каталогом.

Якщо ви вже створили `AllianceBankClient`, використовуйте його повторно. Інакше створіть файл `client.mjs`. Змінна `ALLIANCEPAY_JWS_KEY_FILE` містить шлях до файла ключа. У `jwsPrivateKey` передайте вміст цього файла.

```javascript
import { readFileSync } from 'node:fs';
import { AllianceBankClient } from '@alliance-bank/payment-sdk';

export const client = new AllianceBankClient({
  authentificationData: {
    baseUrl: process.env.ALLIANCEPAY_BASE_URL,
    merchantId: process.env.ALLIANCEPAY_MERCHANT_ID,
    jwsPrivateKey: readFileSync(process.env.ALLIANCEPAY_JWS_KEY_FILE, 'utf8'),
    jwsKeyId: process.env.ALLIANCEPAY_JWS_KEY_ID,
  },
  timeoutMs: 15_000,
});
```

Для ключа EC P-256 SDK вибирає `ES256`. Клієнт підписує запит `POST /ecom/jws/cashbox/v2/fiscalization/create` і надсилає його без заголовка `x-api_version`. У прикладі `timeoutMs` обмежує час очікування до 15 секунд для вбудованого HTTP-клієнта.

### Як підготувати позиції чека

Функція `resolveFiscalProductFields()` вибирає кожне податкове поле окремо. Спершу вона перевіряє атрибути товару, далі налаштування магазину. Якщо код одиниці виміру відсутній в обох джерелах, функція підставляє `'0001'` (штука). Для варіанта товару заздалегідь доповніть порожні поля даними батьківського товару.

#### Поля `products[]`

| Поле                 | Тип       | Обов’язкове | Опис                                                                                                                 |
| -------------------- | --------- | ----------- | -------------------------------------------------------------------------------------------------------------------- |
| `id`                 | string    | Так         | Ідентифікатор або артикул товару до 255 символів. Числовий ідентифікатор SDK перетворює на рядок.                    |
| `name`               | string    | Так         | Назва товару або послуги в чеку. До 255 символів.                                                                    |
| `count`              | number    | Так         | Кількість більша за нуль. До трьох знаків після коми.                                                                |
| `measurementCode`    | string    | Так         | Код одиниці виміру. Для товару в штуках використовуйте `'0001'` зі збереженням початкових нулів.                     |
| `unitPrice`          | number    | Так         | Ціна одиниці в гривнях, більша за нуль. До двох знаків після коми.                                                   |
| `taxCode`            | number    | Ні          | Додатне ціле число, що позначає податкову групу. Значення `0` не допускається.                                       |
| `classificationCode` | string    | За умовою   | Код УКТ ЗЕД. Лише цифри. Обов’язковий, якщо `taxCode` дорівнює `2`, `7` або `8`.                                     |
| `exciseLabels`       | string\[] | За потреби  | Масив непорожніх номерів акцизних марок. Застосунок визначає, для яких товарів потрібні марки. SDK перевіряє формат. |

Якщо номери акцизних марок зберігаються одним рядком, передайте його в `parseExciseLabels()`. Функція розділить значення за комами й переносами рядків та видалить порожні елементи. `resolveFiscalProductFields()` виконує цю обробку автоматично. SDK пропускає порожній масив марок і поля зі значеннями `null` або `undefined`.

#### Приклад зі знижкою та доставкою

Покупець замовив два блокноти по 120 грн і доставку за 50 грн. Після знижки 10 грн він сплатив **280 грн**. Для `buildFiscalProducts()` вкажіть ціну одиниці до знижки на кошик, доставку додайте окремою позицією, а в `expectedTotal` передайте фактично сплачену суму.

**У NodeJS SDK 1.6.0 обидві суми передавайте в гривнях.** Якщо платіж створено з `coinAmount = 28000` копійок, для чека вкажіть `expectedTotal = 280`. Збережіть приклад у файлі `products.mjs`.

```javascript
import {
  resolveFiscalProductFields,
  buildFiscalProducts,
} from '@alliance-bank/payment-sdk';

const defaults = { taxCode: 1 };
const product = { id: 'SKU-123', name: 'Блокнот', measurementCode: '0001' };
const fields = resolveFiscalProductFields(product, defaults, product.name);

export const products = buildFiscalProducts([
  { id: product.id, name: product.name, count: 2, unitPrice: 120, ...fields },
  {
    id: 'delivery', name: 'Доставка', count: 1,
    unitPrice: 50, measurementCode: '0001',
  },
], { expectedTotal: 280 });
```

Для цих даних SDK розподілить знижку між товаром і доставкою. У чеку два блокноти по 115,87 грн і доставка за 48,26 грн разом дадуть 280,00 грн. Якщо через округлення суму неможливо розподілити точно, SDK може розбити останню позицію на два рядки.

`expectedTotal` має бути додатним і не перевищувати суму позицій до знижки. Якщо знижки на кошик немає, параметр можна пропустити.

### Як створити чек за оплату

#### Параметри `client.createFiscalization(data)`

| Поле                | Тип    | Обов’язкове | Опис                                                                                                                                 |
| ------------------- | ------ | ----------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `operationId`       | string | Так         | Ідентифікатор успішної операції з відповіді банку, до 64 символів. Для кожного повернення використовуйте його власний ідентифікатор. |
| `notificationUrl`   | string | Так         | Повна адреса обробника callback, до 255 символів. У робочому середовищі вкажіть доступну банку HTTPS-адресу.                         |
| `products`          | array  | Так         | Непорожній масив позицій із `buildFiscalProducts()`.                                                                                 |
| `receiptComment`    | string | Ні          | Коментар до чека до 255 символів, наприклад `PAYMENT_FOR_ORDER_445`.                                                                 |
| `merchantRequestId` | string | Ні          | Ідентифікатор запиту від 1 до 36 символів. Якщо його пропустити, SDK згенерує значення. Збережіть його з відповіді.                  |
| `merchantId`        | string | Додає SDK   | Клієнт бере ідентифікатор мерчанта (1–36 символів) з `authentificationData`. У параметрах методу його вказувати не потрібно.         |

Обмеження довжини в таблицях відповідають валідації SDK 1.6.0. Суму чека визначають позиції `products`. Параметр `expectedTotal` використовуйте лише для розрахунку цих позицій.

#### Приклад для замовлення №445

У файлі `receipts.mjs` замініть адресу `notificationUrl` на адресу свого сайту. Після успішної оплати викличте `fiscalizePayment(operationId, store)`. Приклад генерує власний UUID до надсилання запиту, щоб зберегти його навіть у разі тайм-ауту.

**Об’єкт `store` реалізуйте у своєму застосунку.** У прикладах він має два методи.

* `store.reserve(request)` зберігає запит перед відправленням. Повертає `true` для нового запису та `false`, якщо запис для цієї операції вже існує.
* `store.apply(data, cb)` оновлює наявний запис у транзакції. Другий аргумент передавайте лише для callback. Метод повертає `true` після обробки або пропуску дубліката, `false` для невідомої операції чи невідповідності ідентифікаторів. У разі збою бази даних він має викинути виняток.

```javascript
import { randomUUID } from 'node:crypto';
import {
  FiscalizationException,
  ValidationException,
} from '@alliance-bank/payment-sdk';
import { client } from './client.mjs';
import { products } from './products.mjs';

export function makeRequest(operationId, receiptComment, lines) {
  return {
    merchantRequestId: randomUUID(),
    operationId,
    receiptComment,
    notificationUrl: 'https://shop.example.com/fiscalization/callback',
    products: lines,
  };
}

export async function sendReceipt(request, store) {
  let result;
  try {
    result = await client.createFiscalization(request);
  } catch (error) {
    if (error instanceof ValidationException) {
      return { state: 'INVALID', errors: error.errors };
    }
    if (error instanceof FiscalizationException) {
      return {
        state: 'ERROR',
        code: error.code,
        fields: error.rawPayload?.msgAttrs,
        requestId: error.rawPayload?.merchantRequestId
          ?? request.merchantRequestId,
      };
    }
    throw error;
  }

  if (!await store.apply(result)) throw new Error('Невідома операція.');
  return { state: result.status, result };
}

export async function fiscalizePayment(operationId, store) {
  const request = makeRequest(operationId, 'PAYMENT_FOR_ORDER_445', products);
  if (!await store.reserve(request)) return { state: 'EXISTS' };
  return sendReceipt(request, store);
}
```

Значення `EXISTS`, `INVALID` та `ERROR` у прикладі описують результат роботи застосунку. Збережіть причину помилки окремо від статусу платежу. Помилка під час формування чека не скасовує успішну оплату.

#### Приклад часткового повернення

Покупець повернув один блокнот. За позицію у фіскальному чеку він заплатив 115,87 грн з урахуванням знижки. Якщо банк підтвердив повернення саме цієї суми, сформуйте чек на один блокнот без доставки.

У `refundId` передайте `operationId` успішного повернення. В `original` передайте збережений запис покупки з актуальним статусом чека й позиціями з початкового запиту. Для іншого замовлення підставте фактичні товари, кількості та суму повернення.

```javascript
import { makeRequest, sendReceipt } from './receipts.mjs';
import { buildFiscalProducts } from '@alliance-bank/payment-sdk';

export async function fiscalizeRefund(refundId, original, store) {
  const line = original.products?.find(item => item.id === 'SKU-123');
  if (original.status !== 'SUCCESS' || !line) {
    throw new Error('Перевірте чек початкової покупки.');
  }

  const returned = buildFiscalProducts(
    [{ ...line, count: 1 }],
    { expectedTotal: 115.87 },
  );
  const request = makeRequest(refundId, 'REFUND_FOR_ORDER_445', returned);

  if (!await store.reserve(request)) return { state: 'EXISTS' };
  return sendReceipt(request, store);
}
```

Для повного повернення включіть усі позиції, вартість яких відшкодували. Якщо повернень кілька, формуйте окремий чек для кожної успішної операції.

### Як перевірити результат

`createFiscalization()` повертає об’єкт `FiscalizationResponseDto`. Статус оплати та статус її чека зберігайте окремо. Наприклад, покупець уже оплатив замовлення, а чек ще має статус `PENDING`.

| Статус чека | Що означає                             | Що зробити                                                                                                                        |
| ----------- | -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `PENDING`   | Банк прийняв запит. Чек ще формується. | Збережіть результат і дочекайтеся повідомлення на `notificationUrl`.                                                              |
| `SUCCESS`   | Чек сформовано.                        | Збережіть фіскальний номер і посилання. Покажіть покупцеві чек, щойно отримаєте `receiptUrl`.                                     |
| `FAIL`      | Чек сформувати не вдалося.             | Перевірте `errorCode` і `errorDescription`. SDK повертає цей статус у звичайній відповіді, тому перевіряйте його всередині `try`. |

#### Поля відповіді

У відповіді на запит обов’язкові `operationId` і `status`. Решта полів можуть бути відсутніми. У таблиці `?` після типу позначає, що значення також може дорівнювати `null`.

| Поле                                | Тип                           | Опис                                                 |
| ----------------------------------- | ----------------------------- | ---------------------------------------------------- |
| `merchantRequestId`                 | string                        | Ідентифікатор запиту на фіскалізацію.                |
| `merchantId`                        | string                        | Ідентифікатор мерчанта.                              |
| `operationId`                       | string                        | Ідентифікатор банківської операції.                  |
| `operationType`                     | string?                       | Тип операції — `PURCHASE` або `REFUND`.              |
| `bucketId`                          | string?                       | Ідентифікатор фіскального документа в Alliance Kasa. |
| `status`                            | string                        | Поточний статус чека.                                |
| `receiptComment`                    | string?                       | Коментар до чека.                                    |
| `products`                          | array?                        | Позиції чека.                                        |
| `fiscalNumber`                      | string?                       | Фіскальний номер чека.                               |
| `receiptUrl`                        | string?                       | Посилання на електронний чек.                        |
| `fiscalizationDateTime`             | string?                       | Дата й час фіскалізації.                             |
| `fiscalizationModificationDateTime` | string?                       | Час останньої зміни даних фіскалізації.              |
| `errorCode`                         | string або number, також null | Код помилки фіскалізації.                            |
| `errorDescription`                  | string?                       | Опис помилки фіскалізації.                           |
| `creationDateTime`                  | string?                       | Час створення запису в Alliance Ecom.                |
| `modificationDateTime`              | string?                       | Час оновлення запису в Alliance Ecom.                |

Для перевірок у коді використовуйте константи `FISCALIZATION_STATUS` і `FISCALIZATION_OPERATION_TYPE`. Зберігайте дати разом із часовим поясом.

### Як обробити підписаний callback

Створіть маршрут `POST` за адресою з `notificationUrl`. Викличте `registerFiscalization(app, store)` до підключення загального обробника `express.json()`. Метод `client.handleFiscalizationCallback()` має отримати оригінальне тіло запиту у форматі compact JWS.

SDK перевіряє підпис і відхиляє непідписаний JSON з `ValidationException`. Параметр `allowUnsigned: true` призначений лише для локальних тестів. У робочому середовищі залиште перевірку підпису увімкненою.

```javascript
import express from 'express';
import { ValidationException } from '@alliance-bank/payment-sdk';
import { client } from './client.mjs';

export function registerFiscalization(app, store) {
  app.post('/fiscalization/callback', express.text({ type: '*/*' }),
    async (req, res) => {
      let cb;
      try {
        cb = await client.handleFiscalizationCallback(req.body);
      } catch (error) {
        return res.sendStatus(error instanceof ValidationException ? 400 : 500);
      }

      const data = cb.data;
      const merchantId = process.env.ALLIANCEPAY_MERCHANT_ID;
      if (cb.has('merchantId') && data.merchantId !== merchantId) {
        return res.sendStatus(400);
      }

      try {
        const matched = await store.apply(data, cb);
        if (!matched) return res.sendStatus(400);
        return res.status(200).send('OK');
      } catch {
        return res.sendStatus(500);
      }
    },
  );
}
```

Метод повертає `FiscalizationCallbackDTO`. Об’єкт `cb.data` містить дані чека, а `cb.getRawPayload()` повертає початкові дані повідомлення після перевірки підпису. Банк може надіслати лише частину полів.

* Якщо `cb.has('receiptUrl')` повертає `false`, залиште попереднє посилання в базі даних.
* Якщо поле є і його значення дорівнює `null`, обробіть це як явне значення у повідомленні.

#### Як оновити запис без дублікатів

1. У `store.apply()` знайдіть запис цього мерчанта за `operationId`. Якщо в повідомленні його немає, використайте `merchantRequestId`. Коли є обидва ідентифікатори, вони мають вказувати на той самий запис.
2. У межах транзакції прочитайте актуальний запис і викличте `receiptPatch()` з прикладу нижче. Якщо функція повернула `null`, пропустіть оновлення. Інакше змініть тільки поля отриманого об’єкта.
3. Після збереження або пропуску дубліката поверніть HTTP `200`. Надсилання чека покупцеві виконайте окремо й лише один раз для кожної операції.

```javascript
import { shouldApplyFiscalizationUpdate } from '@alliance-bank/payment-sdk';

export function receiptPatch(current, incoming, cb) {
  if (!shouldApplyFiscalizationUpdate(current, incoming)) return null;

  const patch = {};
  for (const key of [
    'status', 'bucketId', 'fiscalNumber', 'receiptUrl',
    'fiscalizationDateTime', 'fiscalizationModificationDateTime',
    'creationDateTime', 'modificationDateTime', 'errorCode', 'errorDescription',
  ]) {
    const present = cb ? cb.has(key) : Object.hasOwn(incoming, key);
    if (present) patch[key] = incoming[key];
  }
  return patch;
}
```

`shouldApplyFiscalizationUpdate()` зберігає фінальний `SUCCESS` і не дозволяє `PENDING` замінити фінальний статус. Для порівняння дат функція бере `fiscalizationModificationDateTime`, а за його відсутності — `modificationDateTime`. Якщо обидва записи містять коректний час, старіше оновлення ігнорується з урахуванням часового поясу.

Однакові повідомлення можуть пройти цю перевірку. Створіть унікальні індекси для `operation_id` і `merchant_request_id` та зберігайте відмітку про надсилання чека. Для звірки збережіть номер замовлення, тип операції, статус, реквізити чека, дати, помилки й дані запиту, відповіді та callback.

### Помилки та повторні запити

Якщо під час підготовки позицій або перевірки запиту виникла `ValidationException`, перегляньте `error.errors` і виправте дані до надсилання. Для `FiscalizationException` перевірте `error.code` і `error.rawPayload`. Коди бізнес-помилок HTTP 400 доступні в `FISCALIZATION_ERROR_CODES`.

| Код або ситуація                                 | Дія                                                                                             |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| `missing_required_field`                         | Перевірте назви пропущених полів у `error.rawPayload.msgAttrs`.                                 |
| `invalid_format`                                 | Звірте значення з таблицями. Перевірте формат URL, точність сум, кількість і код УКТ ЗЕД.       |
| `payment_not_found`                              | Перевірте `operationId`, мерчанта та середовище виконання операції.                             |
| `original_receipt_not_found`                     | Знайдіть чек початкової покупки. Для повернення спершу потрібен успішно сформований чек оплати. |
| `REQUEST_TIMEOUT`, мережева помилка або HTTP 5xx | Запит міг дійти до банку. Збережіть його ідентифікатор і звірте стан чека перед наступною дією. |

#### Що робити після тайм-ауту

1. Знайдіть збережений `merchantRequestId`. Якщо ідентифікатор створив SDK, візьміть його з `error.rawPayload.merchantRequestId`.
2. Перевірте, чи надійшов callback і чи є результат для `operationId`. За `PENDING` дочекайтеся оновлення, за `SUCCESS` використовуйте наявний чек. За `FAIL` перевірте причину відмови. Повтор може повернути той самий результат.
3. Якщо результат невідомий, звірте стан із банком. Лише після підтвердження, що чека немає, повторіть `sendReceipt(savedRequest, store)` зі збереженим запитом і тим самим `merchantRequestId`.

SDK не повторює запити автоматично. Повторний виклик без збереженого ідентифікатора створює новий `merchantRequestId`. Захист від повторної відправки реалізуйте також на боці магазину.
