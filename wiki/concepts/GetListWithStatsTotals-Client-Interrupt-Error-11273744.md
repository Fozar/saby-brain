---
type: concept
title: "DiscountCard.GetListWithStatsTotals — ERROR-лог при внешнем прерывании запроса"
created: 2026-12-01
updated: 2026-12-01
tags:
  - bug
  - stand
  - discount-card
  - logging
status: analyzing
related:
  - "[[Bonus-GetSaleTotals-Timeout-Fix]]"
---

# №11273744: ошибка в логах по DiscountCard.GetListWithStatsTotals/1

Ошибка на стенде, веха 26.6104, автор/ответственный Чудинов И.А.
https://online.sbis.ru/opendoc.html?guid=01a21bf9-3585-759c-95db-48b8e2502a26&client=3

## Задача (кратко)

[loyalty]: Ошибка при добавлении счетчиков выдано/свободно/новые клиенты — ExecutionInterruptedException. 4 падения в сутки со стенда fix-online, сервис `autotests`.

## Где остановились

27.11 автор вернул задачу с комментарием «прервана извне, воспроизвести сложно» — не подходит.
01.12 перепроверка по логам завершена: первопричина ясна, правка не сделана, ждём одобрения.

## Что выяснено по логам (fix-online, 29.11 и 01.12)

Стек запроса uuid 0cbed147-da57-17dd-0ec2-cd069fb3ba46 (01.12 08:43:38):

1. `get_list_with_stats_totals` отработал 74 мс, весь SQL по миллисекундам — метод не тормозит.
2. 08:43:38.934 WARNING платформы: «Requesting interruption of request ... due to client disconnect from server» — клиент (автотест) отключился посреди запроса.
3. В этот момент шел SQL `get_emission_ids_from_type_id` → «Отмена незаконченного SQL запроса (по сигналу)» → `sbis.ExecutionInterruptedException`.
4. `set_counters` ловит его `except sbis.Error` (get_list_with_stats.py:351) и пишет `error('Ошибка при добавлении счетчиков...')` — ERROR в логи. Метод завершается 200 OK с нулями.

Падения парами (08:43:38 ×2, 08:44:08 ×2, один session) — периодический автотест закрывает запрос до ответа.

## Первопричина

Прерывание внешнее (client disconnect автотеста) — это не баг сервера. Но ERROR в логи превращаем мы: `except sbis.Error` в `set_counters` глушит `ExecutionInterruptedException` как ordinary ошибку. В прерванном запросе ответ всё равно не нужен — надо не подавлять, а пробрасывать.

## Решение и почему

Паттерн уже есть в репозитории (create_stubs_for_existing_leads.py:286, reset_inactive_bonus_balance.py:72):

```python
except (sbis.ExecutionInterruptedException, sbis.KeyboardInterrupt, sbis.TryAgain):
    # Прерывание задачи и запрос на повтор тоже приходят как sbis.Error — их не глушим
    raise
except sbis.Error:
    error('Ошибка при добавлении счетчиков выдано/свободно/новые клиенты')
```

Правка только в `set_counters` — единственный багующий обработчик с таким текстом.

## Открытые вопросы

- Чудинов предлагает «либо автотест править» — со стороны разработки правка логообработки закрывает ERROR; поведение автотеста (зачем обрывает запрос) — их зона.

## Roadmap

1. Одобрение решения → ветка `26.6104/bugfix/aatimoshenko/11273744` от `origin/rc-26.6104`.
2. Правка + тест (мок бросает ExecutionInterrupt из get_stats → проверять, что не ERROR-лог и exception летит выше).
3. Ответ в задаче, перевод на проверку.

## Ссылки

- Задача: №11273744 (guid 01a21bf9-3585-759c-95db-48b8e2502a26)
- Код: `www/service/Модули/PriceFormation.Online/priceformationonline/discountcard/discountcard/get_list_with_stats.py` (set_counters, строки 321–353)
- Прецедент той же природы (таймаут фронта → Interrupt): [[Bonus-GetSaleTotals-Timeout-Fix]]
