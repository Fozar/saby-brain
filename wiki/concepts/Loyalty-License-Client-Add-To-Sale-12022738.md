---
type: concept
title: "Проверка loyalty_integration при добавлении клиента на продажу — №12022738"
created: 2026-12-02
updated: 2026-12-02
status: analyzing
tags:
  - license
  - external-integration
  - retail
  - december-plan
related:
  - "[[Loyalty-December-2026-WorkPlan]]"
  - "[[Loyalty-External-License-Customer-Selection-07282646]]"
  - "[[Loyalty-External-License-PremiumBonus-Registration-07282658]]"
  - "[[Loyalty-License-Client-Window-Missing-Licenses-12016980]]"
  - "[[zvonok-loyalty-external-license-rework-recording-12]]"
---

# Проверка лицензий при добавлении клиента на продажу — №12022738

## Задача

Задача в разработку №12022738 ([ссылка](https://online.sbis.ru/opendoc.html?guid=01a23570-73d4-709a-b739-003267737f79&client=3)), автор Матюшев Д.С., **создана сегодня, 02.12**. Родитель — №07282646 (проверка лицензии внешних интеграций при выборе клиента). Этап «Проверка лицензий интеграций с внешними системами лояльности», веха 27.1100. План декабря, план 1.2. Исполнители: Тимошенко, Ушаков (ТР согласуем с Ушаковым).

Дополнить проверкой `loyalty_integration` методы, где общая проверка лицензий лояльности уже есть:

- `RetailSaleDoc.GetDiscountCardByClient`;
- `GetBonusInfoForClient`;
- `GetBonusInfo`.

Если нет `discounts_ps`, но есть `loyalty_integration` — внешние карты и бонусы **не** блокировать.

Отдельно: `ExternalIntegration.Find` без `loyalty_integration` не ищет клиентов во внешних системах.

Отдельно проверить: открытие в бэк-офисе карточки розничной продажи, закрытой с внешней лояльностью.

## Где остановились

Не начинали.

## Что делать

План 1.2. ТР согласовать с Ушаковым.

1. ТР с Ушаковым: имя флага (`LoyaltyIntegrationLicense` как в ТЗ), что делать без ТП, сценарий бэк-офиса.
2. Разобрать MR !155381: что берём (сохранение статуса аккаунта, `LoyaltyIntegrationLicense`), что закрываем.
3. `GetBonusInfoForClient`, `GetBonusInfo`: для внешних систем `check_license(…, LOYALTY_INTEGRATION)`. Нет лицензии — флаг и без данных внешней системы. Saby-бонусы не трогаем.
4. `GetDiscountCardByClient`: нет `DISCOUNTS_PS` — блокируем только карты Saby, внешние карты не трогаем, и наоборот.
5. external-discount, `ExternalIntegration.Find`: без лицензии отдаём пустой список. Отдельная ветка и MR.
6. Бэк-офис: карточка закрытой продажи с внешней лояльностью открывается без предупреждений. Проверить, вызывается ли `GetBonusInfo` для закрытой продажи, и если да — не проверять.
7. Тесты на каждую комбинацию лицензий, MR в двух репозиториях.

**Готово, когда:** без `LOYALTY_INTEGRATION` внешние бонусы и карты не показываются и не ищутся, без `DISCOUNTS_PS` внешние продолжают работать, закрытая продажа открывается.

## Поверхностный анализ

- Код: `priceformationcommon/discount/core/saledoc/get_discount_card_by_client.py`, `retailsaledoc/set_discount_card_by_client.py`, `discountcard/loyaltycard/get_bonus_info_for_client.py`; внешние системы — `externalsystem/externaldiscount/core.py`. `ExternalIntegration.Find` — в другом репозитории (`external-discount`), не в price-formation.
- По №07282646 уже есть: сохранение статуса аккаунта, проверка при выборе клиента, `LoyaltyIntegrationLicense` (MR !155381–!155382). Открытый вопрос оттуда — «нужен ли фронту признак в GetLoyaltySubject, ведь в постановке GetBonusInfo/GetBonusInfoForClient» — теперь закрывается этой задачей: проверка идёт именно в эти методы.
- Главная тонкость — разделить блокировку: отсутствие `discounts_ps` блокирует карты Saby, но не внешние карты/бонусы; отсутствие `loyalty_integration` блокирует внешние, но не Saby.

**Уточнено 02.12 (ТЗ проекта, раздел 6.1.4, и rc-27.1100):**

- В 27.1100 `GetBonusInfoForClient` (`retailsaledoc/get_bonus_info_for_client.py` ~120–135) и `GetBonusInfo` (`core/saledoc/get_bonus_info.py` ~155–170) уже проверяют `LOYALTY_BONUS` по кешу через `check_license` и ставят `LoyaltyProgramLicense = False`. Блок внешних систем в этих методах лицензию **не проверяет**: нужно сделать то же самое с `LOYALTY_INTEGRATION`.
- По ТЗ: клиент найден во внешней системе, а лицензии нет — вернуть `LoyaltyIntegrationLicense = False` и **не отдавать** данные внешних систем. Если при этом есть бонусы Saby и их лицензия, предупреждение показывается внизу списка (это фронт).
- `ExternalIntegration.Find` (репозиторий external-discount): по ТЗ проверка идёт **без точки продаж**, без лицензии клиентов просто не возвращаем. Сейчас `check_license` требует ТП: если её нет в кеше, ответ «лицензии нет». Нужно правило для проверки без ТП.
- Кода из MR !155381 (`LoyaltyIntegrationLicense`) в rc-27.1100 нет: он не влит.

## Важные моменты

- Сценарий бэк-офиса: закрытая продажа должна открываться без ошибок лицензии, даже если лицензию потом сняли. Проверки должны работать только для новых действий.
- Часть кода, возможно, уже есть в ветке №07282646 / №07282658. Перед стартом решить, что из неё берём, а что откатываем (по звонку 30.11 прежние пункты не сдаём).
- `ExternalIntegration.Find` — в external-discount, нужна отдельная ветка и поставка.

## Связь с другими задачами

- Брат по родителю — [[Loyalty-License-Client-Window-Missing-Licenses-12016980]] (метод для окна клиента). Одна логика «что используется / что куплено».
- Прямое продолжение [[Loyalty-External-License-Customer-Selection-07282646]] и [[Loyalty-External-License-PremiumBonus-Registration-07282658]]; контекст смены курса — [[zvonok-loyalty-external-license-rework-recording-12]].

## Открытые вопросы

| Вопрос | Кому | Блокирует? |
|---|---|---|
| Проверка без ТП (`ExternalIntegration.Find`, регистрация в Premium Bonus): «лицензия есть», если она есть хоть на одной ТП аккаунта? | Матюшев Д. | Да |
| Какие поля ждёт фронт: `LoyaltyIntegrationLicense` (как в ТЗ) во всех трёх методах? | Ушаков Т. | Да |
| Код из MR !155381: доводим и вливаем или закрываем и пишем заново? | Матюшев Д. | Да |
| Кто ставит external-discount на ту же веху 27.1100? | Матюшев Д. | Нет |

## Roadmap

1. ТР с Ушаковым + решение по MR !155381.
2. Три метода в price-formation + тесты.
3. `ExternalIntegration.Find` в external-discount.
4. Проверка бэк-офисного сценария, MR.

## Ссылки

- Задача: https://online.sbis.ru/opendoc.html?guid=01a23570-73d4-709a-b739-003267737f79&client=3
- Родитель №07282646: https://online.sbis.ru/opendoc.html?guid=019fa785-2267-71fd-b26e-b615fb8b4304&client=3
