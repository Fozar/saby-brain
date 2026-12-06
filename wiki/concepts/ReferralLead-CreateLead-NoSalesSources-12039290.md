---
type: concept
title: "№12039290: создание реферальной заявки без обращения к источникам продаж"
status: developing
updated: 2026-12-03
tags: [referral, task]
related:
  - "[[ReferralProgram-GetLead-NotPartnerLead-05184093]]"
  - "[[ReferralLead-CreateLeadByPartner-Deprecated-CRMEvent-11192441]]"
  - "[[ReferralStub-Status-Description-Outcome-10284280]]"
---

# №12039290: создание реферальной заявки без источников продаж

## Задача
Задача в разработку №12039290, срок 06.02.2027, автор и ответственный Тимошенко А.А.
https://online.sbis.ru/opendoc.html?guid=01a23ba4-fe01-7f05-a2db-f3976d153065&client=3
Заведена 03.12.2026 по просьбе Мусохранова (тред ошибки [[ReferralProgram-GetLead-NotPartnerLead-05184093]]): отказаться от получения сделок через источники.

## Где остановились
Задача заведена, к разработке не приступали.

## Что выяснено по коду
- `CreateLead` (владелец) зовёт `get_sales_sources_lead_info` → `SourcesSales.GetLeadInfoV2` ради LeadNum, LeadDate (история) и Events (статус корешка). У только что созданной сделки событий завершения нет, статус всегда «В работе».
- `CreateLeadByPartner` зовёт `GetLeadByPartner` → `GetLead` под владельцем только ради LeadNum/LeadDate для истории партнёра. Именно здесь срабатывает сверка источника и ошибка «Сделка не принадлежит данному партнеру».
- Готовый приём: `sbis.Лид.Прочитать(id, 'Лид.TinyWoContacts')`, уже используется в `handle_lead_state_changed.py`.
- `RequestUUID` уже передаётся из `CreateLead` партнёру с проверкой на старую версию владельца: так же делать для номера и даты.

## Решения и почему
- Карточку сделки у партнёра (фолбэк на `GetLeadByPartner` для старых заявок без корешка) в задачу не включили, отдельный вопрос.
- Чтение событий в `CreateLead` убрать: корешок сразу «В работе».

## Открытые вопросы
- Какое поле номера и даты в `Лид.Прочитать` совпадает с LeadNum/LeadDate из `GetLeadInfoV2` (проверить на стенде).

## Roadmap
1. `CreateLead`: номер и дата через `Лид.Прочитать`, вернуть в ответе.
2. `CreateLeadByPartner`: взять из ответа, убрать `GetLeadByPartner`; без полей (старый владелец) историю не писать.
3. Тесты, проверка на стенде, что при создании заявки нет вызовов `GetLeadInfoV2`.

## Ссылки
- Ошибка-источник: [[ReferralProgram-GetLead-NotPartnerLead-05184093]]
