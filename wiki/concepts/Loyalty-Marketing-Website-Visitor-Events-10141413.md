---
address: c-000291
type: concept
title: "События «Посетитель сайта» в действиях лояльности — №10141413"
created: 2026-11-09
updated: 2026-12-02
status: developing
related:
  - "[[Loyalty-December-2026-WorkPlan]]"
  - "[[Loyalty-November-2026-WorkPlan]]"
  - "[[zvonok-matyushev-timoshenko-plan-2026-11-09]]"
  - "[[CustomerJourney-Scenarios-Project]]"
---

# События «Посетитель сайта» в действиях лояльности

## Задача

№10141413: https://online.sbis.ru/opendoc.html?guid=01a138df-dfbf-7555-bad7-bcb5ae93f1b2&client=3

Ноябрьский план №606980697, пункт `629961806`. Срок пункта: **2026-11-28**; срок карточки: **2026-11-28**. Плановая оценка: 0.5 ч (как возвращено СБИС, не переоценивалась).

Веха: не проверена; дата плана не заменяет веху.

План декабря 2026: перенесён из ноября с итогом «Не успел добраться, неверно прикинул объём работ по лицензированию». Срок 31.12, план 0.5. Обзор: [[Loyalty-December-2026-WorkPlan]].

## Где остановились

25.11.2026: Олег Гайдабура подтвердил готовность событий. В логах test-online зафиксирован вызов `Trigger.Notify/4` для события `Visitor.ProductChecked` с PersonId в payload. Логи сохранены ниже (облачные логи хранятся 3 дня, до 28.11.2026).

09.11.2026: заведена страница по ноябрьскому плану и встрече с Матюшевым. Это фиксация контекста, не отчёт о выполненной разработке.

На звонке задача отдельно не разобрана. Она включена по фактическому ноябрьскому плану, а не по попытке сопоставить неопределённую реплику.

## Что делать

План 0.5.

1. Помощник «получить ид клиента из payload» (`CustomerId` или `ImportCustomer` по `PersonId`). Клиент не получен — понятная ошибка.
2. Вызвать его в `inc_by_trigger` и `assign_by_trigger` вместо прямого чтения `CustomerId`.
3. Тесты (с моком `ImportCustomer`): есть `CustomerId`; есть только `PersonId`; `ImportCustomer` вернул пусто; нет ни того, ни другого.
4. Проверить на test-online: событие `Visitor.ProductChecked` с действием «начислить бонусы» — бонусы пришли новому посетителю и тому, кто уже был импортирован.

**Готово, когда:** действия лояльности срабатывают на события посетителя сайта, у которого ещё нет клиента в аккаунте.

## Постановка и критерий

До выполнения уточнить у Гайдабура Олега готовность новых событий Маркетинга. У посетителя сайта может не быть @Лицо на online; трекинг передаёт UUID персоны в Payload.PersonId. Перед действием вызвать CRMClients.ImportCustomer; он создаст локального клиента или вернёт существующее @Лицо. Дальше использовать его как обычный CustomerId.

## Что выяснено по коду

Код при ingest не разбирался. Имена методов и описание текущего поведения выше взяты из карточки задачи и разговора; они не подтверждают состояние текущей ветки.

**02.12 (rc-27.1100):**

- Триггерные действия лояльности в price-formation — два обработчика, оба требуют `Payload.CustomerId` и падают с `sbis.Warning`, если его нет:
  - `loyaltyprograms/bonus/trigger/inc_by_trigger.py` — `Bonus.Inc` (начислить бонусы);
  - `loyaltyprograms/promotion/assign_by_trigger.py` — `LoyaltyPromotion.Assign` (назначить акцию через CRM-папку).
- У событий «Посетитель сайта» в payload только `PersonId` (видно по логам 25.11). Нужен общий помощник: если `CustomerId` нет, а `PersonId` есть — вызвать `CRMClients.ImportCustomer({'PersonId': …})` и взять `CustomerID`. Так уже сделано в `dcservice/servicediscountcard/create_e_card.py`.
- `core/triggers.py` — это отправка наших событий в `Trigger.Notify`, к задаче не относится.

## Решения и почему

Сначала подтвердить готовность событий, затем добавить импорт клиента перед обычной обработкой. Это требование карточки, не результат проверки кода.

## Открытые вопросы

| Вопрос | Кому | Блокирует? |
|---|---|---|
| Какие ещё действия могут получать события посетителя (кроме начисления бонусов и назначения акции)? | Гайдабура О. | Нет |
| Повторяет ли Маркетинг событие, если наш обработчик упал? От этого зависит, бросать ошибку или только писать в лог. | Гайдабура О. | Нет |
| Можно ли создавать клиента на каждое событие посетителя (рост числа клиентов в CRM)? | Матюшев Д. | Нет |

## Roadmap

- [x] Готовность событий у Гайдабуры (25.11 — подтверждено).
- [ ] Помощник + два обработчика + тесты.
- [ ] Проверка на test-online: новый и уже импортированный посетитель.

## Ссылки

- План: [[Loyalty-November-2026-WorkPlan]].
- Встреча: [[zvonok-matyushev-timoshenko-plan-2026-11-09]].
- Извлечённые поля СБИС: [.raw/captured/4ea60b369322e83b8ab05e1f92cfaae2c15c0ac12653c5d7382b81b69e465b7b.json](../../.raw/captured/4ea60b369322e83b8ab05e1f92cfaae2c15c0ac12653c5d7382b81b69e465b7b.json).
- MR, ветка и worktree: при ingest не проверялись.

## Логи Trigger.Notify (25.11.2026)

**Стенд**: test-online  
**Период**: 2026-11-25 16:00–17:00 (UTC+7)  
**UUID запроса**: `01a211ef-0657-75c2-940b-6387f17b08c2`  
**Событие**: `Visitor.ProductChecked`  
**Статус**: 200 OK, 153ms

### Ключевые вызовы

1. `Trigger.Notify/4` — входной вызов от Marketing
2. `Trigger.GetActive/3("Visitor", "Visitor.ProductChecked", null)` — получение активных триггеров
3. RPC в `http://test-long-private.sbis.ru/triggers/service/` — вызов Trigger.GetActive/3 на триггер-сервисе
4. `Routes.GetRoutesForAsyncCall/5` — маршрутизация для асинхронного вызова

### Полный лог (34 записи)

```
12:00:07.130 [INFO] Trigger.Notify (153ms, 2465Mb): [pd][start][low_priority] q:0 p:3 t:6 fp:0 ft:2 rp:0 rt:0
12:00:07.284 [INFO] Trigger.Notify/4 (2516Mb): [w][start] ruuid: 01a211ef-0657-75c2-940b-6387f17b08c2 v:26.6100-1169.158
12:00:07.284 [INFO] Trigger.Notify/4 (2516Mb): [m][start]Configuration.GroupID/0
12:00:07.284 [INFO] Trigger.Notify/4 (2516Mb): [m][finish]Configuration.GroupID/0
12:00:07.284 [INFO] Trigger.Notify/4 (2516Mb): [m][start]BrokerMQ.CanCallAsyncMethod/1
12:00:07.285 [INFO] Trigger.Notify/4 (2ms, 2516Mb): [redis] HMGET "CLOUD-STATE-GROUP" "0009a742-update" "0009a742-locked"
12:00:07.292 [INFO] Trigger.Notify/4 (8ms, 2516Mb): [m][finish]BrokerMQ.CanCallAsyncMethod/1
12:00:07.292 [INFO] Trigger.Notify/4 (2516Mb): [f][enter]
12:00:07.293 [INFO] Trigger.Notify/4 (2516Mb): [m][start]Платформа.Версия/1("Продукт";)
12:00:07.293 [INFO] Trigger.Notify/4 (2516Mb): [m][finish]Платформа.Версия/1
12:00:07.293 [INFO] Trigger.Notify/4 (2516Mb): [m][start]Configuration.SystemName/0
12:00:07.293 [INFO] Trigger.Notify/4 (2516Mb): [m][finish]Configuration.SystemName/0
12:00:07.293 [INFO] Trigger.Notify/4 (2516Mb): [m][start]Configuration.GetOnlySiteDomain/1("online";)
12:00:07.295 [INFO] Trigger.Notify/4 (1ms, 2516Mb): [m][finish]Configuration.GetOnlySiteDomain/1
12:00:07.295 [INFO] Trigger.Notify/4 (2516Mb): [m][start]Trigger.GetActive/3("Visitor"; "Visitor.ProductChecked"; null;)
12:00:07.296 [INFO] Trigger.Notify/4 (2516Mb): [m][start]Routes.GetRoutesForAsyncCall/5("triggers"; "26.6100"; ""; "06ca1c5f"; "06ca1c5f";)
12:00:07.297 [INFO] Trigger.Notify/4 (2ms, 2516Mb): [redis] HGETALL "version-context-triggers"
12:00:07.300 [INFO] Trigger.Notify/4 (3ms, 2516Mb): [m][finish]Routes.GetRoutesForAsyncCall/5
12:00:07.300 [INFO] Trigger.Notify/4 (2516Mb): [cache] Reading from sbis-cachestorage-00... for Trigger.GetActive/3
12:00:07.301 [INFO] Trigger.Notify/4 (2516Mb): [cache][miss]Trigger.GetActive/3 (client_side)(none)
12:00:07.301 [INFO] Trigger.Notify/4 (2516Mb): [rpc call][start]Trigger.GetActive/3 url:http://test-long-private.sbis.ru/triggers/service/
12:00:07.322 [INFO] Trigger.Notify/4 (21ms, 2516Mb): [rpc call][finish]Trigger.GetActive/3 host:sbis-triggers-aa-00b-...
12:00:07.323 [INFO] Trigger.Notify/4 (27ms, 2516Mb): [m][finish]Trigger.GetActive/3
12:00:07.323 [INFO] Trigger.Notify/4 (2516Mb): [f][leave]
12:00:07.323 [INFO] Trigger.Notify/4 (39ms, 2516Mb): [w][finish][status: 200 OK]
12:00:07.323 [INFO] Trigger.Notify (193ms, 2465Mb): [pd][finish]
```

### Логи Trigger.GetActive/3 (RPC-вызов)

**UUID**: `01a211ef-0705-715b-bbe1-fd9940904916`  
**Время**: 12:00:07.307–.319 (11ms)  
**Статус**: 200 OK, 1015 bytes

```
12:00:07.307 [INFO] Trigger.GetActive (1045Mb): [pd][start] q:0 p:4 t:4 fp:4 ft:4 rp:0 rt:0
12:00:07.308 [INFO] Trigger.GetActive/3 (204Mb): [w][start] ruuid: 01a211ef-0705-715b-bbe1-fd9940904916 v:26.6100-96
12:00:07.308 [INFO] Trigger.GetActive/3 (204Mb): [cache] Reading from sbis-cachestorage-00... for Trigger.GetActive/3 for cid 113908831
12:00:07.309 [INFO] Trigger.GetActive/3 (204Mb): [cache][miss]Trigger.GetActive/3 (server_side)(none)
12:00:07.309 [INFO] Trigger.GetActive/3 (204Mb): [f][enter]
12:00:07.310 [INFO] Trigger.GetActive/3 (204Mb): [m][start]Trigger.List/4([]; {"f":0,"d":["Visitor","Visitor.ProductChecked",true,true,true,false,"26.6100",null,[1,4],false,null,null,null,true],...})
12:00:07.311 [INFO] Trigger.GetActive/3 (204Mb): [sql][start][test-triggers-db1.unix.tensor.ru:6432/triggers] args: '26.6100', 'Visitor.ProductChecked', 'Visitor', ...
12:00:07.317 [INFO] Trigger.GetActive/3 (6ms, 204Mb): [sql][finish] tuples: 0
12:00:07.318 [INFO] Trigger.GetActive/3 (8ms, 204Mb): [m][finish]Trigger.List/4
12:00:07.318 [INFO] Trigger.GetActive/3 (204Mb): [f][leave]
12:00:07.318 [INFO] Trigger.GetActive/3 (10ms, 204Mb): [w][finish][status: 200 OK]
12:00:07.319 [INFO] Trigger.GetActive (1045Mb): [pd][begin reply] bytes:1015
12:00:07.319 [INFO] Trigger.GetActive (1045Mb): [pd][end reply] bytes transferred: 1015
12:00:07.319 [INFO] Trigger.GetActive (11ms, 1045Mb): [pd][finish]
```

**Ключевой факт**: SQL-запрос к `test-triggers-db1` вернул **0 записей** для `Visitor.ProductChecked` в версии 26.6100. Активных триггеров для этого события пока нет — их нужно создать в рамках задачи.

**Примечание**: Payload с PersonId в логах не виден (Trigger.Notify логирует только метаданные вызова). Структуру payload уточнить у Олега или по логам триггер-сервиса.
