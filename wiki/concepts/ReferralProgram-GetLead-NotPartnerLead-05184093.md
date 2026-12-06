---
type: concept
title: "№05184093: GetLead — «Сделка не принадлежит данному партнеру» в логах боя"
status: developing
updated: 2026-12-03
tags: [referral, bug, prod-logs]
related:
  - "[[ReferralLead-CreateLeadByPartner-Deprecated-CRMEvent-11192441]]"
  - "[[ReferralProgram-ReadLeadSource-11179625]]"
  - "[[ReferralLead-CreateLead-NoSalesSources-12039290]]"
---

# №05184093: GetLead — «Сделка не принадлежит данному партнеру»

## Задача
Ошибка с боя (cloud, май 2026), ответственный Розов Е.В. https://online.sbis.ru/opendoc.html?guid=d9eea0cf-ce99-4248-9e41-d47f242eced5&client=3
Федько дважды спрашивал статус (02.11, 02.12). Мусохранов 03.11 после обсуждения попросил задачу «отказ от получения сделок через источники»; задачу так и не завели. 03.12 переспросил: где задача, зачем uuid сделки через источники, актуальна ли ошибка.

## Что выяснено по коду (03.12)
- `GetLead` пишет `sbis.ErrorMsg` и бросает Warning, если источник сделки (`PlaceId` из `GetLeadInfoV2`) пуст или не совпадает с AdObject реферального кода партнёра.
- Кто зовёт: `GetLeadByPartner` → `GetLead` под владельцем. `GetLeadByPartner` вызывают в двух местах:
  1. `CreateLeadByPartner` — только ради номера и даты сделки для истории партнёра. Их можно вернуть из `CreateLead` владельца.
  2. Карточка сделки у партнёра (`client/.../DealCard/PrefetchConfig.ts`), когда у заявки нет корешка (старые сделки). С корешком карточка читает `GetStubByPartner`/`ReadStub`.
- В логах боя 01.12.2026 ещё один случай, уже не с пустым источником, а с другим: LeadSourceId 93657450 ≠ AdObject 94557884 — источник сделки сменили. Отказ партнёру в этом случае правильный, а запись в журнал как ошибки — нет.

## Решения и почему
- Предложено: в `GetLead` писать не ошибку, а предупреждение (ситуация ожидаемая). Убрать `GetLeadByPartner` из `CreateLeadByPartner` (номер и дату отдаёт `CreateLead`). Фолбэк карточки на `GetLeadByPartner` оставить для старых сделок без корешка.

## Открытые вопросы
- Задачу на отказ от источников завели: [[ReferralLead-CreateLead-NoSalesSources-12039290]] (03.12). Саму ошибку можно закрыть раньше, если сменить ErrorMsg на предупреждение.
