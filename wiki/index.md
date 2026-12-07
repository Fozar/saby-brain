---
type: meta
title: "Wiki Index"
updated: 2026-12-02
tags:
  - meta
  - index
status: evergreen
related:
  - "[[overview]]"
  - "[[log]]"
  - "[[hot]]"
  - "[[dashboard]]"
  - "[[concepts/_index]]"
  - "[[entities/_index]]"
  - "[[sources/_index]]"
  - "[[LLM Wiki Pattern]]"
  - "[[Hot Cache]]"
  - "[[Compounding Knowledge]]"
  - "[[Andrej Karpathy]]"
---

# Wiki Index

- [[ReferralProgram-Read-AgentGroup-Dump-11292167]] — №11292167, 26.6104: SIGSEGV в общем AgentGroupDecorator; в дампе self.params указывает не на фильтр текущего запроса. Фильтр локальный, регрессия изолированно красная/зелёная; штатный online ждёт SDK 266100. `68789701a0` запушен, [MR СБИС](https://online.sbis.ru/opendoc.html?guid=01a22ad1-282f-74e3-be77-7d11a3242ba0&client=3). (status: testing)
- [[ReferralLead-CreateLeadByPartner-Deprecated-CRMEvent-11192441]] - №11192441, 26.6100: устаревший CRMEvent.listWithDocumentsEDO зовёт advert-service (SourcesSales.GetLeadInfoV2), не мы; передаём Сокову М.А., свои 2 избыточных вызова отложены (status: analyzing)
- [[Workstation-Network-Outage-Diagnostic]] — 20.11.2026: диагностика периодической недоступности внешнего интернета на рабочем ПК `R54-TIMOSHENKO`; DNS и шлюз работают, `10.76.140.150` отдаёт Network Unreachable; после перезагрузки с теми же IP/шлюзом/DNS TCP к внешним адресам работает; первопричина не установлена (status: analyzing)
- [[Loyalty-December-2026-WorkPlan]] — декабрь 2026: 14 задач Тимошенко (без выпуска версий и оргработ), группы лицензии / франшиза / реестры, связи и порядок; сводка вопросов по адресатам, ТЗ трёх проектов (status: developing)
- [[Loyalty-License-Client-Window-Missing-Licenses-12016980]] — №12016980, 27.1100: метод `LoyaltyLicense.GetMissingLicenses` (список ТП → коды недостающих лицензий) по кешу в LoyaltyCommon; коммит b13d80064c, MR СБИС 01a24fe7 (!156399–!156400), тесты OK на SDK 271000 (status: developing)
- [[Loyalty-License-Client-Add-To-Sale-12022738]] — №12022738, 27.1100: loyalty_integration в GetDiscountCardByClient / GetBonusInfo(ForClient) и ExternalIntegration.Find; продолжение №07282646, ТР с Ушаковым (status: analyzing)
- [[Loyalty-License-Cache-Partial-Update-07169702]] — №07169702, 27.1100: частичное обновление кеша лицензий при сохранении настроек карт/промокодов, бонусов, рефералки, внешних систем (status: analyzing)
- [[CumulativeGift-Franchise-Partners-Condition-10263582]] — №10263582, 27.1100: накопительные подарки с условием «Партнёры» под fch_cml_gift; запрет в _check_franchise_rules (status: analyzing)
- [[PromoCode-Franchise-Partners-Condition-113010667]] — №113010667, 27.1100: промокоды с «Партнёрам» под фичей + франшизация как у ПК за активность (status: analyzing)
- [[PromoCode-SaleList-Iterative-Slow-11303295]] — №11303295: реестр продаж промокодов тормозит при «Все»; [MR !156172](https://git.sbis.ru/warehouse/price-formation/-/merge_requests/156172); 04.12 правки по ревью и по ревьюботу (EMA только по первому блоку) запушены; 04.12 добавлены бюджет времени 1 с и подстройка блока только при «Все»; вынесено в `IterativeMultiBlockMixin` (только промокоды), `67b48bdf41`
- [[Promotion-GetList-SalePoint-CompositeKey-08244789]] — №08244789: Promotion.GetList принимает композитные ключи ТП, перевод в @Лицо через OurOrg.FindOurOrg (status: analyzing)
- [[PromoCode-Nomenclature-Card-Description-05266768]] — №05266768: GetListByNom отдаёт LinkedPromotionId для промокодов, чтобы на карточке номенклатуры было описание (status: analyzing)
- [[SabyHotel-Accommodation-Period-History-Description-10051643]] — №10051643, срок 25.12: «Период проживания» в истории изменений акции и автоописании (status: analyzing)
- [[ReferralPartner-Delete-New-Request-06094170]] — №06094170, 27.1100: РСС — удаление партнёром заявки в статусе «Новая»; сначала решить, нужна ли (status: analyzing)
- [[Loyalty-November-2026-WorkPlan]] — ноябрь 2026: 12 задач Тимошенко, сроки плана и карточек, договорённости с Матюшевым (status: developing)
- [[zvonok-matyushev-timoshenko-plan-2026-11-09]] — 09.11: разбор ноябрьского плана и лицензирования внешних систем.
- [[zvonok-matyushev-timoshenko-license-dispatcher-2026-11-19]] — 19.11: Матюшев предложил полиморфные вызовы параметров через LicenseDispatcher.
- [[ReferralProgram-STAN-Stubs-Format-09173580]] — №09173580, СТАН: формат Stubs в методах создания корешков.
- [[ReferralProgram-Offer-Details-BL-Calls-10224706]] — №10224706, 27.1100: FutureInvoke в начале Read, get в конце, без helper-функций; коммит 0602ef4b68, MR СБИС [01a1ed89], GitLab !154708–!154709; 11/387 тестов OK, pylint R0915 56/50 (status: developing)
- [[Loyalty-License-Dispatcher-PromoCode-Migration-09281060]] — №09281060: промокоды и карты переведены на новый механизм проверки лицензий в 26.6100 (13.11, MR !154382–!154387), сбой связи с биллингом больше не блокирует операцию; QA проверил 17–18.11, исполнитель 20.11, задача «Выполнение завершено успешно»; найденная при проверке ошибка №111712254 исправлена 18.11 (!154670–!154675); итоги пункта плана сформированы (status: testing)
- [[PromoCode-Algorithms-Processes-Documentation-11028176]] — №11028176: «Алгоритмы и процессы» промокодов. 02.12 локально переписаны карточка и реестр по требованиям «Общей структуры» и ревью; приоритет декабря — выдача. В БЗ не опубликовано.
- [[zvonok-alyabushev-timoshenko-promocode-doc-review-2026-11-13]] — 13.11: замечания к базовым объектам, модели данных и границам документации промокодов.
- [[zvonok-musokhranov-timoshenko-promocode-doc-iteration-2026-11-30]] — 30.11: Мусохранов по карточке промокода — замечания к созданию, сохранению, оформлению и удалению; приоритеты на декабрь.
- [[LoyaltyWidgets-OurCompanies-API-11011809]] — №11011809, 26.6100: коммит b24e93985b, MR [01a1c8d9] (!154166–!154171); 81 тест виджетов OK, общий online красный; 3 замечания бота проверены по API и не подтвердились; MR открыт (status: developing)
- [[BonusProgram-Profit-Type-Change-Block-10306450]] - №10306450, 26.6200 без фичи: запрет смены типа выгоды после бонусных операций; коммит 37773bac89, MR создан [01a1ed4c] (!154697-!154701), focused 3/3 OK, pylint 10/10 (status: testing) Sonar !154697: 70 предупреждений по 35 неизменённым строкам en.json; публикация отчёта получила HTTP 414, Jenkins UNSTABLE. Изменения en.json сняты, коммит a5afa94f4b запушен; повторный Sonar не проверен.
- [[Franchise-Threshold-Promotions-Sync-102912590]] — №102912590, Синхронизация франшизы для пороговых акций. Обмен уже передаёт пороги; нужен сквозной тест на сборке после №102912580.
- [[Loyalty-External-License-PremiumBonus-Registration-07282658]] — №07282658: бэкенд реализован в `price-formation` (от №07282646, MR !155381) и `external-discount` (от `rc-27.1100`). Без лицензии новые регистрации запрещены, а внешние подсказки скрыты. Если внешних данных нет, после выбора клиента проверяем его телефоны в подключённых системах без записи в Saby. Только подтверждённое совпадение возвращает `LoyaltyIntegrationLicense=false`; бонусы Saby, кеш и синхронизацию не меняли. Ревью: применён штатный таймаут вызова из кассы и убраны подробности запросов проверки из логов PB и UDS. После ревью 31 целевой тест price-formation и 6 тестов external-discount — OK; до правок online: 6719 тестов, 97 пропущено. Перед поставкой external-discount нужен MR !155381; доступ кассы к `CustomerExists` и время ответа проверить на собранном стенде. Без коммитов и пуша. По [[zvonok-loyalty-external-license-rework-recording-12]]: пункт не сдавать по прежнему решению; ждём нового техрешения и оценки для переноса.
- [[Loyalty-Marketing-Website-Visitor-Events-10141413]] — №10141413, События «Посетитель сайта» в действиях лояльности.
- [[Loyalty-External-License-Shift-Open-07282570]] — №07282570, 27.1100: 24.11 MR !154956 возвращён на доработку («Замечания, ч1»), 7 новых открытых комментариев Матюшева. Правки подбора ТП запушены (cdf6c79cfc), online: 6657 тестов, 97 пропущено, без падений. Ильнур Шарипов подтвердил текущий формат Require. Второй раунд правок запушен (dfbaf108b7): фича в RefreshLicense убрана, все неизвестные строки пропускаются, перехват Require сужен до NetworkException. Полный online-прогон: 6658 тестов, 97 пропущено, без падений.
- [[Loyalty-External-License-Customer-Selection-07282646]] — №07282646: После ревью всей ветки исправление SetLoyaltySubject и удаление NOSONAR запушены в `3af6059391`. Прошли 114 целевых тестов; полный online не завершился за 10 минут. Открытый вопрос: нужен ли фронту LoyaltyIntegrationLicense в GetLoyaltySubject (в постановке названы GetBonusInfo и GetBonusInfoForClient). После rebase ветка запушена. По ревью !155381 локально исправлен сбой SetLoyaltySubject при вызове без изменений; убран NOSONAR, оставлено только исключение pylint для длины модуля. 33 целевых теста прошли, правки не запушены. Локальный rebase на `origin/rc-27.1100` (`31ec8b20ee`) без конфликтов; три коммита сохранены без изменения патчей, новый HEAD `507286625a`. Пуша не было, MR не меняли. Ветка запушена, MR СБИС 01a211be, GitLab !155381–!155382 к вехе 27.1100. Коммиты: сохранение статуса аккаунта, проверка при выборе клиента, отвязка скрытой карты. 114 целевых тестов OK; полный online-прогон не подтверждён. Черновик от первой неудачной попытки до переустановки вехи не проверен. 27.11: доброска сверена с §6.1.4: бэкенд независим от №07282658; предупреждение на фронте отдельно. 27.11: диффы !155381 и !155382 на `3af6059391` одинаковые. Сверка с техрешением и ТЗ от 26.11 (§6.1.4): бэкенд выбора покрыт, предупреждение в UI не входит в MR; `ExternalIntegration.Find` описан в блоке регистрации Premium Bonus (§6.1.4). Проверить на стенде путь через обычный поиск после поставки обеих доработок. По [[zvonok-loyalty-external-license-rework-recording-12]]: пункт не сдавать по прежнему решению; ждём нового техрешения и оценки для переноса.

- [[LoyaltyClients-Export-Masked-Card-07285685]] — №07285685, 26.6100: на fix-online подтвержден скрытый номер в XLSX; полный номер есть в ответе бэкенда. Причина в printforms/templateeditor-data, ReportNewClientsMapping.map:33; передать печатным формам (status: developing)

- [[Promotion-CreateCardType-ShowStamps-100118485]] — №100118485, 26.6100: при создании типа карт из карточки акции не включался показ штампиков; `init_design_stamps` теперь ставит `ShowStamps=true` в ПО ДизайнКарты; фронт Лебедевой влит (MR !153523–!153526) (status: testing)

- [[IndividualPromoCodeEmission-Collapse-On-Update-100213225]] — №100213225, 26.6100: при изменении срока одного выпуска промокода сворачиваются остальные развернутые выпуски; причина во фронте (`reloadItem` с `hierarchyReload` в `_individualIssue/Registry.tsx`), задачу перевести на фронтенд (status: developing)

- [[PromoCode-Gift-Choice-Description-10127356]] — №10127356, 26.6100: оформлен MR (документ [01a19ffa](https://online.sbis.ru/opendoc.html?guid=01a19ffa-bc84-70ef-a76e-f96c038c9d70&client=3), коммит b057825256, !153497-!153499; замечание reviewbot закрыто) (status: testing)

Last updated: 2026-11-20 | Total pages: 592 | Sources ingested: 233

Navigation: [[overview]] | [[log]] | [[hot]] | [[dashboard]] | [[getting-started]]

---

- [[Promotion-History-Referral-Offers-11247139]] — №11247139, 26.6100: привязка реферальных кодов ошибочно писалась в историю акций; коммит 8892465bb7 запушен, MR СБИС 01a20d14, перенос в 27.1100: merge a32ec24bc5 запушен; платформенный прогон не выполнен (status: developing)

## Система обновлений — Concepts

- [[Хоттабыч-System]] (c-000092) — облачное приложение vm.sbis.ru: управление обновлениями, дистрибутивами, патчами/скриптами на Wasaby Framework; фазы обновления, агенты (status: current)
- [[UpdateSystem-UpdateTypes]] (c-000085) — таксономия 13 типов обновлений: лёгкое/полное/легкая конвертация/посхемное/мастер-реплика/патчи/скрипты/кластеры/внешние + сводная таблица (status: current)
- [[UpdateSystem-MetadataRegistration]] (c-000082) — регистрация метаданных: сервис metadata-registrator; критичная/отложенная/упрощённая (ExtCollector); методы Prepare/Update/Commit/Rollback; RegisterAtOnce (status: current)
- [[UpdateSystem-DistributionStorage]] (c-000078) — хранилище дистрибутивов: задачи, saby-пакеты, архитектура, права, public distribution storage (status: current)
- [[UpdateSystem-UpdateSabyRu]] (c-000084) — CDN update.saby.ru: API MASTER/SHAPER/SYNCER/UPDATE серверы; провайдеры EdgeCenter/CDNNOW; стенды TEST/FIX/PROD (status: current)
- [[UpdateSystem-DBConversion]] (c-000077) — Конвертация БД: stateless K8s service database-converter, jinnee-utility, Redis-очередь, автомасштабирование; 5 типов задач конвертации (status: current)
- [[UpdateSystem-ReleasePlans]] (c-000083) — ТД Планы выпуска: release-manager/release-external архитектура, публичное API (4 метода), 7 типов работ, ограничения запуска, рабочий процесс (status: current)
- [[ReleasePlans-System]] (c-000076) — Планы выпуска: оркестрация релизов через fix/fix-kz стенды, кирпич, авто-обновление, ответственности тестировщика (status: current)
- [[UpdateSystem-WorkRegistry]] (c-000088) — реестр работ и планы выпуска: полное описание связки приложений (status: current)
- [[UpdateSystem-WorkRegistryApp]] (c-000089) — приложение «Реестр работ»: UI и функциональность (status: current)
- [[UpdateSystem-WorkTypes]] (c-000090) — типы работ: таксономия (status: current)
- [[UpdateSystem-WorkAnalysis]] (c-000087) — анализ выполненных работ: инструкция (status: current)
- [[UpdateSystem-Glossary]] (c-000081) — глоссарий системы обновлений: термины и определения (status: current)
- [[UpdateSystem-ExportIsolatedClouds]] (c-000079) — экспорт планов выпуска в изолированные облака (status: current)
- [[UpdateSystem-VersionControl-Apps]] (c-000086) — приложения семейства Version Control, необходимые для планов выпуска (status: current)
- [[UpdateSystem-FAQ]] (c-000080) — FAQ системы обновлений: ошибки и решения (status: current)
- [[Wasaby-Scripts]] (c-000091) — скрипты Wasaby: создание, структура, применение через Хоттабыч (status: current)
- [[UpdateSystem-Patches]] (c-000101) — патчи: UI (Jenkins/MR) vs BL (ручной zip); metainfo ревизии; CP866/7-Zip; техническая реализация внутри Хоттабыча (status: current)
- [[UpdateSystem-VersionControl-TD]] (c-000102) — ТД Управление версиями: МАО, 12 типов задач, 7 фаз, скрипты (DeveloperScriptExecuteAll), агент, sbis-update-exec, схема БД, расписание (status: current)
- [[UpdateSystem-DistributionStorage-DB]] (c-000103) — схема БД хранилища дистрибутивов: сущности (Продукт/ВерсияПродукта/Сервис/Модуль/Образ/ФайлХранилища), md5-дедупликация, ref-counting удаление, индексы (status: current)

## Система обновлений — Sources

- [[sistema-obnovleniy-2026-06-12]] (c-000099) — 2026-06-12 | обзор «Система обновлений»: Хоттабыч, update.saby.ru, Конвертация БД, Планы выпуска, Регистрация метаданных, Реестр работ, Хранилище дистрибутивов
- [[db-conversion-2026-06-12]] (c-000093) — 2026-06-12 | Конвертация БД: 4 PDF, database-converter stateless K8s, Redis-only, jinnee, автомасштабирование
- [[distribution-storage-overview-2026-06-12]] (c-000095) — 2026-06-12 | Хранилище дистрибутивов: обзор, задачи, термины
- [[distribution-storage-db-2026-06-12]] (c-000094) — 2026-06-12 | Хранилище дистрибутивов: схема БД
- [[distribution-storage-technical-2026-06-12]] (c-000096) — 2026-06-12 | Хранилище дистрибутивов: архитектура saby-пакетов, алгоритмы, ТД
- [[release-plans-2026-06-12]] (c-000097) — 2026-06-12 | Планы выпуска: принципы, зависимости, статусы, фильтры, ТД (7 PDF)
- [[release-plans-registry-2026-06-12]] (c-000098) — 2026-06-12 | Реестр работ / Планы выпуска: алгоритм работы, структура плана, создание нового плана, ТД
- [[update-system-work-registry-2026-06-12]] (c-000100) — 2026-06-12 | Реестр работ: реестр, типы работ, термины, экспорт в изолированные облака
- [[skripty-2026-06-12]] (c-000274) — 2026-06-12 | полная статья «Скрипты» (DeveloperScript): отчёт выполнения, файлы клиентов по стендам, прямое соединение с БД для схемы public; дополняет [[Wasaby-Scripts]] и правит диапазон лимита 0–999 (было 0–100)

---

## Price Formation — Concepts

- [[DCQuestionary-Offline-Client-Duplicate-Bug]] — ошибка №09292882: дубль клиента после анкеты ДК и клиента из офлайн-приложения. Причина в синхронизации CRM (`SearchDuplicate.is_clients_name_matches`: «Л» != «Людмила»), анкета в порядке; передать Лукьянову (status: developing)
- [[DiscountCard-Client-Delete-Event-Handlers]] — №03179884, веха 26.6100 (срок 28.11): свои обработчики удаления/скрытия клиента для ДК; реализован BeforeBatchDelete на ЧастноеЛицо.Удалить и подписки на события; MR влит в rc-26.6100 (f8c1c1e79a, 12 тестов OK); 29.10 Лукьянов оповещен; 02.11 на тестировании; 19.11: п. 2 MR про ИП взяли из разбора общего обработчика, а не из постановки; штатная выдача ИП не подтверждена, рекомендовано исключить пункт из ручной приёмки. (status: testing)
- [[DiscountCard-Design-Player-Page-Urls]] — задачи №09236765 и №09236874: плеер Дизайна ДК на странице картинки баннера и странице получения ДК. Адреса собирает СДК. №09236765 реализовано: страница `card-design-banner-new?designId=`, единый `Template.with_stamps()`, !28052 слит; по №09236874 `@Card` убран совсем, ПО по UUID, MR !28053 на ревью, переименование `CardId` -> `CardUUID` не запушено (status: developing)
- [[DiscountCard-ImportExport-TD-Revision-5]] — поручение №88221035616934: ТД импорта и экспорта ДК, редакции 5 и 6 (желтые пометки 22.10), встреча 22.10 (экспорт принят, кроме баланса бонусов), ответы по коду (вторая карта типа, лимит 50 000, ключ лимита выгрузки, источник клиента в CRM, признак франшизы); 29.10 в docs подготовлены восемь правок по жёлтым пометкам актуальной БЗ, баланс ждёт Омельяненко (status: developing); добавлено примечание к «Статусу»: true — «Заблокирована», иначе — «Действует»; схема draw.io уточнена: отбор одним запросом, СДК пачками по 1000; PNG обновлён
- [[PromoCode-Design-Constructor]] — задача №09234630: вкладка «Дизайн» промокода на конструкторе Дизайна ДК. Шаблон уже в `CardTemplate` СДК; не хватает ViewDetails/SiteId в `PromocodeTemplate.Save` и SiteId в `PromocodeTemplate.Read`. 26.10 после совещания Лебедева обновила постановку: `SiteId` в `PromoCode.Create/Read/Update` на верхнем уровне, `TemplateId` убран; по заметкам совещания `SiteId` в `DesignData`, брендбук создаётся и под фичей, старые промокоды конвертируем; 27.10 Лебедева: сайт создаёт бэк в `PromoCode.Update` копией шаблона (`Frames.Copy`); 28.10 MR price-formation !153119-!153121 и discount-cards !28144-!28145, замечания бота учтены (rebase, `981d62cfd8`); пожелание: выбор QR/штрихкод на дизайне (status: developing; 02.11 обновлён ID шаблона сайта дизайна на b8f7fd80-ca26-4e9e-b384-5b14ddb6e3f9 (ветка 26.6100/feature/aatimoshenko/09234630_site_template, коммит be5d709dc8, MR !153436-!153438))
- [[ReferralStub-Partial-Indexes]] — задача №08052923: частичные индексы под корешки и оптимизация запросов; все три MR влиты в rc-26.6100/6200; 30.10 на стенде и на проверке (status: testing)
- [[Retail-Cleanup-Loyalty-Sales-Check]] — задача №072010033: `LoyaltyProgram.HasLoyalty` и `CheckClearedSales` для очистки розничных продаж. Заготовка `D:/dev/wt072010033`; открыто, исключать ли сертификаты и наценки (status: developing)
- [[SabyGet-Issued-Card-Design-Constructor]] — задача №09234998: выданная карта в SabyGet в новом дизайне ДК. Правка СДК (`Template.SiteId` в `Card.GetListV2`) перенесена в №09234904; по звонку 21.10 решается тем же ТР через `Card.GetListV2`, задачу передают Тимошенко; !28028 не закрыт (status: developing)
- [[SabyGet-Card-Preview-Design-Constructor]] — задача №09234904: новый дизайн ДК в SabyGet. Превью невыданной карты из online `GetDescriptionBySalePointV2`, выданная карта из `Card.GetListV2`/`ReadV2`. Чтение `LoyaltyCardDesign.Read` открыто (Кузаков, 22.10), баннер и штампики в `GetListV2` влиты (!28113); 26.10 в работе `SiteId`/`LoyaltyCardDesignId`/`CardUUID` под фичей владельца, UI-загрузчик Лебедевой №10241368.
- [[ReferralProgram-Part2-Project]] (c-000260) — зонтик проекта «Реферальная программа (2 часть)» (`project.sbis.ru/uuid/15d9be83-…`, doc_id=544981304): 10 спринтов ЛК Владельца/Партнёра в SabyNet, 30 партнёров / 5–7 владельцев, ответственные; здесь же первоисточник перехода статистики на корешки (status: developing)
- [[ReferralProgram-Folders-Priority-Sprint]] (c-000261) — спринт №2 (78 дней): папки офферов через `ВидЦены.Раздел` без изменения схемы, `Folder`/`FolderName`, новый `ReferralProgram.Move` (сигнатура `IndexNumber.Move`), фильтр `IsJoined` по наличию `AdObject`, поля статистики в `GetList` (включая `LeadSum`), отказ от Маркетинга в пользу `ВидЦеныДокумент` (7д), курсорная навигация заявок 6д (status: developing)
- [[ReferralProgram-ContractorCard-Programs-Tab]] (c-000262) — спринт №3 (35,5 дней): новые `ReferralProgram.GetListByContractor` (цепочка Карта→ВидКарты→ВидЦеныВидКарты→ВидЦены) и `ContractorHasPrograms` (GetListByContractor с лимитом 1) + встраивание в `Контрагент.CRMNavigationPreload` (status: developing)
- [[ReferralProgram-SelfJoin]] (c-000267) — самостоятельное присоединение партнёра через `saby.ru/referral` без приглашения владельца (45 дней, 26.51xx): страница `partners.saby.ru/<ИД группы>/accept`, признак автоподключения на группе через ВНР, авто-создание и акцепт приглашения + заявка «Агенты Saby»; только ЮЛ (status: developing)
- [[ReferralProgram-Offer-Visibility]] (c-000265) — доступность офферов «Всем кроме» + папки партнёров в `ВидЦеныРасширение.ТипПредоставления` по аналогии с доступностью скидки по клиентам; отвергнут вариант с отдельными бизнес-группами (status: developing)
- [[ReferralProgram-Leads-Section]] (c-000263) — сквозной раздел «Лиды» по всем программам для Владельца и Партнёра: помесячная статистика, карусель программ, фильтры, создание лида (status: developing)
- [[ReferralProgram-SabyNet-Widgets-Redesign]] (c-000264) — разводящая и виджеты реф. сети: плиточные «Мои программы»/«Станьте участником», таблица «Партнёры», удаление виджета «Новости»; разработки почти нет — настройка конфигурации на inside + перенос виджетов из компонента «Система лояльности» (status: developing)
- [[ReferralProgram-Offer-Topics]] (c-000266) — темы (теги направлений бизнеса) у офферов + поиск; три независимых механизма группировки: папки офферов / папки партнёров / темы (status: developing)
- [[ReferralProgram-SabyNet-Offer-Contract]] (c-000268) — спринт №4: новый тип договора «Оферта SabyNet» вместо агентского при приглашении партнёра (без вознаграждения и срока), выбор аккаунта при выборе юрлица (status: developing)
- [[LoyaltyReferral-Module-Extraction]] — выделение рефералки в отдельный СБИС-модуль LoyaltyReferral: план Андрея (4 этапа), зависимости (mirror KZ, rightcheck→Rights-Py, user_service_cloud→UserServiceCloud-Py), регистрация в online32.s3srv:454, симлинки tests_new→tests, echo-метод, грабли test_manager (задача 05256826) (status: developing)
- [[LoyaltyReferral-RefProgram-FO-TZ-Alignment]] — №09152329: границы ФО согласованы с Мусохрановым (план рефакторинга из 3 этапов принят), core/helpers вынесены в корень (MR влит в rc-26.6100), поручение переведено в «Выполнено» на проверку Голубю (status: done)
- [[LoyaltyReferral-Refactoring-Ideas]] — идеи рефакторинга по бизнес-границам: пять уровней от очистки API до единой заявки и расчётов; приоритет — общие правила и заявка, предложения не согласованы (status: draft)
- [[ReferralProgram-SetPrice-Record-Return]] — SetStubPrice/SetLeadPrice возвращают Record(AccruedCount, NotAccruedCount) вместо int; «скольким начислено / нет» как в DiscountCard.BatchDeleteOrLock (задача 04307161, saby bank) (status: developing)
- [[ReferralProgram-Data-Model]] — модель данных реф. программ: ВидЦены→Раздел→БизнесГруппа, AdObject-источники, access_data_guid, utm_rfcid, миграция между Реф. Сетями (задача 06096778) (status: developing)
- [[ReferralProgram-History-UI-Design]] (c-000229) — UI истории изменений по офферам/лидам/корешкам: раздельные кнопки истории для оффера и для корешка, объединение в одну историю явно отвергнуто; разбор реализации 07-29 — Лебедева кнопка корешка, Тимошенко клик-колбэк + фильтрация GetHistoryList (status: developing)
- [[referral-history-implementation-breakdown-2026-07-29]] (c-000230) — разбор реализации UI истории реф. программы: 3 пункта (кнопка корешка / клик-колбэк / фильтр GetHistoryList), распределение между Тимошенко и Лебедевой (status: current)
- [[RecruitmentReferral-Project]] (c-000197) — проект «Приведи друга»: третья реферальная вертикаль (после сделок и SabyBank), целевой документ = «Кандидат на вакансию», партнёр = сотрудник; вознаграждение рубли/вирт.валюта/бейдж; SabyNet «Карьера»/«Вакансии» + SabyHRM + карьерный сайт + SabyMy (status: developing)
- [[RecruitmentReferral-TZ]] (c-000198) — ТЗ: SabyNet-конфигурация «Карьера», доработки ReferralProgram.Create/Read/Update/GetList/GetLeadPeriodList, 5 новых API, источники данных UI (7 страниц), уникальный индекс (ID_РефПрограммы, ID_ДокументаКандидата) (status: developing)
- [[RecruitmentReferral-BL-Scope-Estimate]] (c-000279) — объём и оценка БЛ (~22 д против 6 строк «???д» в плане): новый `ProgramType.RECRUITMENT`, резолвер «вакансия → программа», корешок кандидата поверх `CreateStub`/`UpdateStub`; противоречие «реф-код = источник партнёра или участника» (status: developing)
- [[RecruitmentReferral-WorkPlan]] (c-000199) — план работ: 12 прикладных этапов (SabyNet-конфиг → панель → SabyHRM → карточка 5 вкладок → справочник источников → карьерный сайт → виджеты → генерация ссылки → отклик → вознаграждение → виджет SabyMy); оценки «? дней», незакрытые развилки (status: developing)

## Price Formation — Customer Journey / Маршруты (Путь клиента)

- [[CustomerJourney-Scenarios-Project]] (c-000156) — канонический обзор нового движка сценариев лояльности «Путь клиента» / Маршруты: цели, аудитория (~670 Presto-аккаунтов), 4 подсистемы-владельца, лицензирование (status: current)
- [[Route-Platform-Architecture]] (c-000160) — Платформа Маршрутов: `RouteService.StartTrace/OnEvent`, sequence-диаграммы, модель Route/Trace/Events, DWC-пачки по 1000 клиентов (status: current)
- [[Trigger-System-Contract]] (c-000162) — Система триггеров: JSON-контракт `triggers-data`/`base/actions`, каталог событий/действий по приоритетам (status: current)
- [[LoyaltyScenario-ReactivationInactiveClients]] (c-000164) — канонический пример сценария «Давно не покупали»: конфигурация, demo-статистика, открытые вопросы ревью Морозова (status: current)
- [[CustomerJourney-Scenario-Catalog]] (c-000154) — каталог 34 примеров готовых сценариев в 8 категориях (status: current)
- См. полный список (16 concept-страниц, 10 entity-страниц) в [[domains/price-formation/_index]] §Customer Journey и [[concepts/_index]] §Customer Journey

## Price Formation — Decisions

- [[ReferralProgram-ReadLeadSource-11179625]] — задача №11179625 (ошибка на стенде, Феклистов А.Д.): источник сделки для реферальной программы читался из `ДокументРасширение.Параметры` и устаревал при смене источника; в MR !154716 заменено на RPC в crm-service `SalesSources.ReadSourceOnObjectService`. Ревью 20.11: направление верное, но нужны try/except, проверка ответа на None, решение по смене источника на нереферальный и порядок выкатки crm-service перед price-formation (status: analyzing)

- [[Bug-Backlog-2026-10]] — поручение №0928169 (план октября): ошибки на Тимошенко на 07.10. Критерий «нет ошибок старше 15.07 и боевых старше 3 месяцев» выполнен: самая старая 20.07 (№07208958), все кроме №0918668 исправлены и ждут сборки или QA (status: developing)
- [[ReferralProgram-GetLeadPeriodList-Start-By-First-Stub]] — ошибка №0918668: мастер-фильтр периодов в детализации оффера начинается с `MIN("ДатаНач")` кодов, а ВНР истории РКО создала корешки раньше присоединения банков. Исправляем данными (ВНР №10064568 сдвигает `ДатаНач`), не методом ВНР выполнена на бою, подтверждено 21.10, итоги пункта плана написаны 27.10 (status: done)
- [[PromoCode-Registry-Search-By-Code]] — задача №03129162: поиск в реестре промокодов (`PromoCode.GetList`) по коду выданного промокода. CTE `FoundByCode` по индексу `upper("Номер")`, код индивидуального поднимается до промокода. Влито в rc-26.6100 (19.10), итоги пункта плана написаны 27.10, видео поиска запишет пользователь (status: done)
- [[PromoCode-TestDeleteType-Available-Events]] — задача №102111839: `PromoCode.TestDeleteType` не удаляет выпуск, если по продаже промокод был доступен к выдаче, но не выдан (`Available: true` в `ВидЦеныДокумент`). Веха 26.5118, MR создан 22.10 (!152785-!152792), замечания бота учтены и запушены, 3 замечания бота проверены по API и не подтвердились; MR открыт (status: developing)
- [[ReferralLead-Create-Stub-False-Duplicate-10305722]] — №10305722, веха перенесена в 26.6200 (срок 05.12): вариант 5 (корешок заведён до вызова CRM = дубль) готов в worktree и проверен, CRM подтвердила, что явного признака дубля нет; осталось перенести на rc-26.6200, прогнать тесты, коммит и MR. (status: analyzing)
- [[DWC-Card-HandleChangeData-Downtime-1129147]] — №1129147, бой: простаивает DWC-сценарий Card.HandleChangeData; причина — медленный SDK-метод в discount-cards (с 6100), чинит Омельяненко в №1129469. Не наша зона. (status: analyzing)
- [[GetListWithStatsTotals-Client-Interrupt-Error-11273744]] — №11273744, 26.6104: ERROR «Ошибка при добавлении счетчиков» в логах fix-online — автотест обрывает запрос (client disconnect), а `except sbis.Error` в set_counters глушит ExecutionInterrupt как ordinary ошибку. Метод сам быстрый (74 мс). Решение: пробрасывать прерывание (паттерн create_stubs), правка не сделана, ждём одобрения. (status: analyzing)
- [[ReferralStub-Status-Update-Filter-102210097]] — задача №102210097: после смены статуса корешка в реестре владельца строка не обновляется при фильтре по статусу, причина на фронте: `reloadItem` не убирает строку при пустом ответе `GetStubList`. Веха 26.5118, ждёт решения о передаче (status: developing)
- [[ReferralStats-Widget-Reward-By-EffectiveDate-10232055]] — задача №10232055: в виджете «Офферы» вознаграждение считается по дате создания заявки, а не завершения (`sql_get_price_stats`, `GetStats`), правка под фичей `ref_deals_convert`. Правка и тесты готовы, ждёт коммита (status: developing) Закоммичено, MR !152859-!152867 (23.10). 28.10 возврат от Земцовой: у партнёра РС Лидар фича выключена (IsStubMode=false в логе), код не виноват, ждёт решения, как проверять.
- [[ReferralOffers-Tile-Reward-Month-11247950]] — №11247950, 26.6100: плитка берёт сумму за июнь по дате создания; SQL-лог подтвердил причину, коммит `96f26e404e` запушен, [MR СБИС](https://online.sbis.ru/opendoc.html?guid=01a20d49-98ff-7be7-b954-58147b3fac4b&client=3), GitLab !155267–!155276; online: 6560 OK, 100 пропущено.
- [[ReferralProgram-MasterFilter-Reward-Status-10269696]] — №10269696, 26.5134: по ревью вознаграждение обнуляется через Price, без reset_price и правок GetLeadPeriodList; amend 079ee77457 и merge 4432b5b79e в 26.6100 запушены; изолированные проверки OK, полный прогон/новый CI не выполнены (status: developing)
- [[ReferralStub-Status-On-Lead-Deleted-10232436]] — задача №10232436: после удаления сделки корешок остаётся «В работе», `HandleLeadStateChanged` не обрабатывает удаление (подписан только на `Lead.StateChanged`); решено ловить `Обработка = Удален` и менять только корешок «В работе»; правка и тесты закоммичены, MR !152868-!152876, ждёт ревью
- [[ReferralStub-CreatedAt-Transition-VNR-10232921]] — задача №10232921: корешки, созданные при смене статуса старой сделки, получили дату создания позже сделки; ВНР 10233093 ставит дату сделки. Веха 26.5118 (status: developing)
- [[ReferralStub-ClientName-Phone-Transition-10266626]] — ошибка №10266626: под `ref_deals_convert` у заявок конца августа телефон вместо клиента и время 00:00, корешки живого режима до правок 27.08 и 10.09; ВНР 10268371 собран, проверен чтением на fix. Веха 26.5118 (status: developing)
- [[RKO-Existing-Requests-Stub-Backfill]] (c-000281) — задача №05256682: корешки по старым заявкам РКО. Метод `CreateStubsForExistingRequests` исполняется в аккаунте Тензора (ClientID 3) и читает заявки в аккаунте банка межаккаунтным `GetBankRequests`; ВНР — тонкая обёртка по банкам-партнёрам программ SabyBank, партнёры берутся SQL, а не `GetPartners` (тот отсекает расторгнутые договоры). Контракт `GetBankRequests` исправлен только с 4227, в `rc-26.6100` метода нет вовсе (status: active)
- [[ReferralStub-LeadSum-Implementation]] (c-000259) — задача №08052776: сумма сделки пишется в колонку `Сумма` `ВидЦеныДокумент` через поле API `LeadSum` (`CreateStub`/`UpdateStub`/`CreateStubsForExistingLeads`/`HandleLeadStateChanged`), отдаётся в `ReadStub`/`GetStubList`; в отличие от `Price` обновляется при любом статусе и без OWNER_ADMIN. `ДокументРасширение.Сумма` входит в стандартный формат `GetRawDocs` — доказано через `Set` vs `Put` в `get_lead_list.py`. Доброска существующим корешкам не сделана (status: active)
- [[ReferralProgram-GetLeadPeriodList-Stub-Mode]] (c-000254) — задача №07294792: мастер-фильтр реестра «Заявки» (`GetLeadPeriodList`) переведён на корешки под `ref_deals_convert`. `LeadCount` по корешкам был и так; чинился `Price` — корешок сделки после миграции не имеет `"Документ"` и не попадал ни в одну ветку `IsStubMode = "0"`. Добавлен отдельный признак `IsSabyBank`, чтобы у обычных программ не пропали вознаграждения за посетителей. Маркетинг здесь неприменим: `ReadStat` не даёт разбивки по месяцам, а фильтр тянет до 40 периодов за страницу (status: active)
- [[ReferralProgram-SourceChanged-Local-Event]] — задача №07222426: `SourcesSales.InstalledOnLead` (смена источника у сделки) публикует локальные события `salessources.source_changed`/`sourcessales.name_changed` в пуле `online` — том же, где живёт LoyaltyReferral; подписка через `event.SetLocalCallback` (прецедент — `Lead.StateChanged`), без доработок CRM (status: active)
- [[ReferralStub-History-Scope-Cut]] (c-000232) — задача №07012946: объём урезан до отдельной истории корешка (`ReferralStubHistory`, объект `ReferralStub`, id = `OperationId`); `GetHistoryList`, проваливание из истории оффера и `event_attributes` в `HistoryObject` удалены из ветки (reset + force-push); в историю оффера корешки не пишут вообще (status: active)
- [[ReferralStub-Backfill-Service-Method]] (c-000206) — миграция корешков по существующим реф. сделкам вынесена из ВНР в служебный метод `ReferralProgram.CreateStubsForExistingLeads(ProgramId, DryRun)`. Код готов (4227+), ВНР №09241802 выполнена на бою в ночь на 23.10, пункт плана октября «Готово», итоги написаны 27.10 (status: done)
- [[Loyalty-IterativeLoading-TD-CommonSolutions]] — ТД итеративной загрузки (пункт 594287653): мастер в Бонусах + ссылки из ДК/Промокодов/Реферальной; иерархия классов на 4100 (не-итеративные базы удалены, `GetClientListWithStats` де-итеративизирован); предложение раздела БЗ «Общие решения» (status: active)
- [[Feature-Flag-Removal-LOYALTY-IT-NAV]] — удалены фичи `loyalty_it_nav` и `bonus_it_navigation`: итеративная навигация стала постоянной, OLD path оставлен только для `GetClientListWithStats` (status: active)
- [[ReferralProgram-GetLeadPeriodList-LeadCount-Source]] — источник LeadCount: для стандартных программ — `get_sales_sources_stats` (маркетинг), для SabyBank — ВЦД по `ДатаВремя`; `ВЦД` ≠ таблица лидов (задача №04307081) (status: active)
- [[ReferralProgram-GetStubList-Filter-Redesign]] — редизайн фильтров GetStubList: два периода → единый `Date` (по дате создания или статуса в зависимости от `Status`), добавлен `PartnerId` (status: active)
- [[BonusOperationAdm-GetList-Chunk-Limit-Increase]] (c-000224) — безопасность увеличения chunk-лимита отчёта «Движение бонусов» 100→1000/10000: курсорная пагинация + индекс `CardUUID_PriceEntityUUID-Bonuses`, риск только в размере ответа (status: active)
- [[ReferralProgram-GetStubList-Bug-Partner-No-Records]] (c-000250) — баг на стенде (заведён 14.07.26): `GetStubList` не возвращает записи корешков у партнёра; причина не диагностирована, возможная связь с `PartnerId`-фильтром из [[ReferralProgram-GetStubList-Filter-Redesign]] не подтверждена (status: open)
- [[ReferralProgram-RefDealsConvert-Feature]] (c-000251) — фича `ref_deals_convert`: переход реестра «Заявки» на данные из корешков; техническая реализация не задокументирована, включение на `pre` дважды не удалось (status: developing)
- [[ReferralStub-Reward-Writing-Gap-2026-10]] — вознаграждение в корешках обычных программ: что не писалось (обработчик сделки, SetLeadPrice, ВНР), три ветки хотфикса, что отложено (чтение)

## Price Formation — Analysis

- [[SabyGet-Franchisee-Join-Greeting-Bonus]] — задача №02185039: на странице присоединения SabyGet к партнёру франшизы выводятся приветственные бонусы владельца; метод СДК и доработка SabyGet влиты в rc-26.6100; 02.11 на тестировании (status: testing) 05.11: замечание Алябушева — ненулевая сумма участника может расходиться с начислением владельца; приоритет с проектированием явно не согласован в найденной переписке, требуется уточнение.
- [[PartnerPromoCode-SaleNode-HasMore-Iterative-Bug]] — ошибка на стенде №07248704: под единственной продажей партнёрского промокода в карточке клиента висела «Ещё...». Два прошлых круга чинили дубль после нажатия, а причина — `PromoCode.GetSaleList` в порционном режиме отдавал hasMore, пока блок не пустой. Фикс в `PromoCodeSaleListIterative`: неполный блок (`ScannedCount < block`) и неполная страница = конец. Правило общее для 5 порционных реестров, перенос в базу отложен; версия 26.6100 (status: developing)
- [[DiscountCard-GetListWithStats-SDK-Call-Loop]] — ошибка на стенде №090810941: список карт типа в админке ДК (inside СДК) -> online `DiscountCard.GetListWithStats` -> обратно в СДК за франшизным балансом, платформа ловила петлю. Фильтр `SkipFranchiseBalance`: online отмечает франшизные карты `IsFranchise` / отдаёт `CardUUIDList`, СДК досчитывает баланс сам; попутно online перестал затирать баланс нефраншизных карт на франшизном аккаунте. Ревью: Sonar D (21) -> C (14), поля в returns orx сознательно не объявлены, описание метода не знает вызывающего (status: developing)
- [[LoyaltyWidgets-Counter-Period-Arg-Localization]] — ошибка на стенде №88221034354131: в настройках виджета «Счётчик» аргумент «Период» методов «Применение карт» / «Количество новых клиентов» русский на английской локали. Два круга правок aorx (`6bf0e1e151`: `name="Period"`, `local_name="Период"`; `6949a0929d`: `title="Период"`) на стенде, оба вернули «повторяется». **Не наш баг**: `DataContext.Find` отдаёт параметр как есть, `title` в Genie один, окно настроек (Буранов, «Система типов») рисует `title` без учёта языка; перевод `"Период": "Period"` в `PriceFormation.Online/lang/en.json` есть. Рекомендовано переназначить Буранову, схему для других локалей — с Агафонцевым (status: developing)
- [[DiscountCard-Issue-Trigger-Event]] — задача №06105221: триггерное событие `DiscountCard.Issue` о выдаче дисконтной карты, последнее недостающее событие лояльности в реестре триггеров. Главная находка: у объекта `RetailDiscountCard` **два разных метода с похожими именами** — латинский `Create` (`DiscountCard.orx:6269`) это Python-прокси `return sbis.DiscountCard.Создать(...)` и обработчик `ПослеСоздать` через него отрабатывает, а кириллический `Создать` (`:6504`, `alias_name="БазовыйОбъект.Create"`) — голый CRUD без обработчиков. От этого зависели электронные карты (анкета, SabyGet): они идут через `CreateECard` → `RetailDiscountCard.Create`, то есть событие поднимают — подтверждено прогоном теста, а не чтением `.orx`. Реализация по образцу промокодов: `discountcard/core/triggers.py` + отправка в `after_create`, корневой тип карты берётся из уже сделанного `sql_get_card_type_main_data`, под транзакцией откладывается на коммит. Импорт из Excel отсекается сам — там карта создаётся без `Лицо`. Открыто: ловим только `ValueError`, падение `Trigger.AsyncInvoke` может уронить выдачу карты (тот же незакрытый TODO у промокодов); у Матюшева с 07.07 отключён объект ДК в реестре. Коммиты `0424f6fcab` (price-formation) и `b1f6e0d` (triggers-data), не запушены, на стенде не проверено (status: developing)
- [[DiscountCardType-Create-Design-Constructor]] (c-000278) — задача №06242691: диалог создания типа карты на новом конструкторе Дизайна ДК. Рабочий предмет — **общий код на три пересекающиеся задачи**. ТР переписано трижды: сайт на бэке не создаём, блоки обратной стороны заполняет UI, реф. ссылка удалена. `DiscountCardType.Init` расширить нельзя (сидит в CRUD-биндинге фронта как `update`) — Ютман согласовала отдельный метод `DiscountCardTemplate.GetBackSideData`. **Сделано и влито** в `rc-26.5100` и `rc-26.6100`; августовские блокеры сняты — ПО `LoyaltyCardDesign` реализовано Кузаковым, формат записи известен, `ThemeData` под фичей не шлём (Ютман 31.08). Продолжение — [[DiscountCardTemplate-Create-Design-Dialog]] (status: developing)
- [[DiscountCardTemplate-Create-Design-Dialog]] (c-000280) — задача №06242714: диалог создания Дизайна ДК на конструкторе. Отдельного ТР нет — одно ТР на три задачи, источники: постановка, переписка и уже влитый 14.08 фронт Лебедевой. `DiscountCardTemplate.Create` под фичей `dc_design_new` инициализирует шаблон общим `init_design_template` и отдаёт пустой `SiteId` в формат записи; `Save` сохраняет `SiteId` и **выбрасывает `ThemeData`** — иначе СДК пересобирает `ViewDetails` из брендбука (`cardtypetemplate/update.py:89-92`) и затирает дизайн, сохранённый конструктором. Та же дыра закрыта симметрично в `DiscountCardType.Init`. Пустое представление отдельного бэка не требует. Тесты 17+18+48+10 OK, pylint 10/10, не закоммичено (status: developing)
- [[Promotion-CardView-Constructor-Stamps]] — задача №06242899: вкладка «Отображение на карте» карточки акции на конструкторе Дизайна ДК. «Инициализировать штампики» = заполнить `Stamps`: `ShowStamps`, которым пользуется фронт, нет ни в ПО, ни в `LoyaltyCardDesign.Write` СДК, и Лебедева 24.09 решила «без ShowStamps, только Stamps». `GetList` берёт `SiteId` и скриншот из готового `CardType.GetSiteList` СДК. `init_design_stamps` читает и пишет ПО целиком, штампики — только у добавленных к акции карт, чтобы не включать скрытые. Открыто: разная нумерация `Layout` в aorx и на фронте, картинку баннера для кошелька никто не делает. Тесты 12+7+13 OK, тесты `Promotion.Update` не запускались, не закоммичено (status: developing)
- [[GetClientListWithStats-Franchise-PersonalAccount-Zero-Balance-SDK]] — задача №08041679 (стенд): после расторжения франшизного договора в реестре Бонусы\Клиенты не показывается баланс части физлиц. Две гипотезы опровергнуты логами: `has_franchise` остаётся `True` (папка владельца не удаляется при расторжении с одним франчайзи), СДК-метод `Card.GetBonusBalanceByCards` находит все переданные UUID (персональные счета там тоже хранятся, не только карты). Прямой запрос к правильному хосту СДК (`discount-cards-db.test.nix.tensor.ru`, локальный чекаут датасорсов вёл на другой шард) показал: 4 из 6 франшизных персональных счетов имеют `BonusBalance=0` в самой БД СДК — код price-formation запросил и корректно отобразил именно то, что там лежит. **Не наш баг** — рекомендация переведена на discount-cards (status: developing)
- [[ExportDiscountCard-Excel-Memory-Optimization]] (c-000253) — задача №07076892 / инцидент 07.07.2026: `ExportDiscountCard.PrepareFile` ест память контейнера (утилизация 50.53) и работает 2166 с. Пять слоёв без потолка: выборка карт без лимита → баланс ~5 запросов **на карту** → промежуточная python-матрица → `ms_excel` строит книгу целиком в памяти → `bio.getvalue()` дублирует zip. Фикс: баланс пачками по 1000 с группировкой по типу карты (расширен `sql_get_bonus_operations` параметром `card_id_list`, расчёт не продублирован), построчная запись через `excel.light_printer.LightPrinter` в `ConstantMemory`. **Переделано 2026-09-03 на rc-26.5100, три отличия от августовской редакции**: франшиза тоже пачками через `Card.GetBonusBalanceByCards` (франшизность — свойство *типа карты*, поэтому группировка по типу уже разделяет ветки; но это денормализованное `Card."BonusBalance"`, не пересчёт), потолок `_MAX_EXPORT_ROWS` снят по решению Тимошенко, тип ячеек намеренно оставлен текстовым. Ключевая находка августа: БЛ-метод `Excel.SaveToFile` непригоден — `RecordSetToExcel` зовёт `options.get("RoundFields", None)` на `sbis.Record`, у которого `get()` без аргументов. pylint 10/10, 523+264+2 теста OK (в пакете `tests_priceformationonline/discountcard` 14 падений — базовый уровень, сверено под `git stash`); не закоммичено, на стенде не проверено (status: developing)
- [[Bonus-GetSaleList-SuspectSaleIds-Hash-Regression]] (c-000211) — задача №06244326: `Bonus.GetSaleList` 16–17 с на автотестовом аккаунте, реестр «Бонусы/Покупки» рвёт скролл. `EXPLAIN`: 13.29 из 13.33 с — в CTE `SuspectSaleIds` при пустом результате; планировщик разворачивает коррелированный `EXISTS` в hash semi-join и материализует всю историю бонусов клиента (3 млн строк, 2.4 млн buffers, хеш на диск). Не про EMA/размер блока (выборка блока 32.8 мс) и не про отсутствие индексов; на бою (rc-26.3248) тот же код — латентно. **Фикс реализован и замерен: 14 530 → 225 мс (~53×)** через `BlockBound`/`BlockSales` + `OFFSET 0` (не `AS MATERIALIZED` — стенд на PG 10.21); тесты 41 OK, планы в `logs/explain-06244326/`. Не закоммичено, ветка не выбрана (status: developing)
- [[DCQuestionary-BirthDay-Existing-Client-Bug]] (c-000196) — баг №0625711: анкета выдачи ДК не проставляет дату рождения существующему клиенту без неё; собственная регрессия от апрельского MR !141867 (убрал `BirthDay` из `UpdateFields` целиком, фикся другой баг — перезапись). Фикс: `NeedSearchResult=True` + fail-closed чтение `SearchResult.BirthDay` + точечный `CRMClients.SaveCustomer`. Смежные находки (не фикшены): та же безусловная перезапись в `helpers.py`/`process_file.py` (status: fixed)
- [[Bonus-GetTotalBalance-Local-Card-Scan-Memory]] (c-000207) — задача 07208958: `GetBonusesNew` ест ~1 ГБ/итерация на `test-inside`; отложенный хвост 05292113 — после починки СДК-ветки (`1be452e6e2`) доминирующим стал локальный скан `Карта`. **«1 ГБ» = 136 348 буферов**, замерено напрямую на стенде. Джойн к `ЧастноеЛицо` (71%) нужен только ради `IsFranchise` → условный шаблон даёт 136 348 → 38 938 (3.5x), тесты 10/10. **Открытый вопрос закрыт: аккаунт франшизный**, значит шаг 1 этот тикет не закрывает. Ключевая методическая находка: `!has_franchise` уходит **связанным параметром**, при литерале PostgreSQL сам удаляет джойн и замер «до» становится фиктивным. Шаг 2 — частичный индекс `BonusCardEmission` по `Карта` (**таблица наша**, `PriceFormation.Online.dicx:1773` — прежний тезис про `dccommon`/СДК опровергнут), валидирован локально 13 998 → 1 098. Альтернатива без индекса — фильтр по флагу типа карты, 29 781 → 1 802, но −0.34% баланса (status: developing)
- [[Bonus-GetTotalBalance-Franchise-Performance]] — задача 05292113: виджет «Бонусы» не строится на франшизном аккаунте (~80k персональных счетов), GetTotalBalance ~4.5 с; узкое место — поимённый `Card.GetBonusBalanceByCards` (передача 80k UUID + возврат 79943 строк), сам SQL по индексу 461 мс; решение — агрегат SUM на стороне СДК (status: developing)
- [[DiscountRegistry-Revive-Performance]] — оживление реестра «Скидки» offline (2567→<2300 мс): GetSaleList проксируется в облако, BL ~15% времени; UNION ALL + тюнинг EMA; убраны «пустые» запросы (hasMore) через CTE SaleDateBound = MIN(EffectiveDate) LATERAL per-id (8.5мс/0.11мс); индексы EffectiveDate ЕСТЬ в PricingRetailOnline.dicx — прежний тезис об их отсутствии опровергнут замером (status: developing)
- [[ReferralProgram-ZeroReward-Lead-Filter-Bug]] — баг №05265686: лиды с нулевым/NULL вознаграждением не видны в фильтре «Завершено положительно»; fix: убрать `Бонусы > 0` из query + разрешить ВЦД-запись при price=0 (status: fixed)
- [[CardEmission-FullResync-PK-Conflict-Fix]] — полная пересинхронизация выпусков карт падала на duplicate key: upsert вставлял уже существующие неизменённые записи (`Updated IS NULL` ловит их, т.к. UPDATE отбирает только DISTINCT); фикс — `AND NOT EXISTS (... ВидКарты ...)` в CTE Inserted (status: fixed)
- [[PromoCode-Generation-Memory-Optimization]] — генерация промокодов без выгрузки всех существующих номеров в память: батчевая проверка кандидатов через индекс CaseInsensitiveUniqueNumber (`upper("Номер") = ANY(...)`); `filter_taken` callback; `_skip_license` паттерн для устранения дублей лицензии (status: fixed)
- [[Bonus-GetSaleList-Duplicate-W-Records-Iterative-Block-Bug]] — дубли W-записей при итеративной загрузке: СУ-документ с двумя ВЦД разных EffectiveDate разрезался границей блока → появлялся в двух API-ответах; фикс: SuspectWarehouseDocs/SuspectSaleIds CTE (status: fixed)
- [[GetClientListWithStatsTotals-Franchise-WelcomeBonus-Double-Bug]] — двойной учёт приветственных бонусов франшизной ДК в итогах реестра: is_totals-SQL не имел `AND "CardTypeUUID" IS NULL`, карта попадала в оба UUID-списка (status: fixed)
- [[GetClientListWithStats-PA-NavCondition-Duplicate-Bug]] — дубли CardId при скроллинге: pa_nav_condition фильтровал только personal_accounts, не cards_only → клиент с двумя картами дублировался (status: fixed)
- [[GetIndividualBatch-AttachPersonId-Timeout-Fix]] — таймаут рассылки SabyGet: CRMClients.AttachPersonId ~5с×100 получателей; фикс — вынос привязки персон в фоновый DWC `one_task="0"` (повтор Варианта A с исправлением рассинхрона one_task); rc-26.3211 (status: fixed)
- [[PromoCode-NotifyGenerated-DWC-Ordering]] — регресс таймаут-фикса: синхронный notify SabyGet после фоновой привязки слал пустой PersonID; фикс — `NotifyGenerated` финальной задачей того же DWC-сценария (барьер «notify после attach»; `AddTask` без parallel-block = последовательно); распространяется на все типы генерации (status: developing)
- [[SabyBank-Application-Card-Conversation-2026-05-25]] — обсуждение карточки заявки SabyBank: хранить vs тянуть данные, принадлежность телефона, API-подход; уточнить у Свешникова (status: current)
- [[SabyBank-RKO-Partner-Display-Bugs]] (c-000223) — кластер 2 багов на стенде (24.07.26, Земцова): расторгнутый договор виден клиенту → инверсия после правки; новые заявки не видны Владельцу в SabyNet (status: active)
- [[soveshanie-sdacha-td-itload-2026-06-23]] (c-000146) — 2026-06-23 | ревью ТД итеративной загрузки Федько: диаграмма иерархии бракована, EMA упростить под спойлер, согласовать с [[Ютман-Элина]]
- [[zvonok-musohranov-timoshenko-2026-06-24]] (c-000144) — 2026-06-24 | ревью MR-ов CreateLead→CreateStub и GetLeadPeriodList; запрет цикла по источникам; регрессионные риски корешка при статусе 10
- [[zvonok-musohranov-timoshenko-2026-06-30]] (c-000148) — 2026-06-30 | сдача задачи корешков: миграция существующих сделок реализована, проверка невозможна до версии 400; GUI не готов; сдавать как есть с декларацией планов
- [[zvonok-musohranov-timoshenko-2026-07-22]] (c-000203) — 2026-07-22 | как тестировать ВНР миграции корешков: отладить метод из консоли на фикстуре до оборачивания в ВНР; не спихивать сплошную проверку на QA ([[Настя-QA]]) без явного сценария
- [[zvonok-musohranov-timoshenko-2026-07-23]] (c-000210) — 2026-07-23 | ревью подсчёта статистики по корешкам: `GetPartnerList` строго по реф. программе; решение хранить сумму по сделкам в поле «Сумма» ВЦД (`SUM` рядом с `COUNT`, пока пусто); открытые вопросы по `ТипСвязи`/индексам
- [[zvonok-zemtsova-timoshenko-2026-10-21]] — 2026-10-21 | приёмка корешков после ВНР: реестр и виджет сходятся под фичей, расхождения без фичи от удалённых и вручную переведённых заявок, пропускаем на бой
- [[zvonok-lebedeva-timoshenko-2026-10-21]] — 2026-10-21 | ТР внедрения нового дизайна ДК в SabyGet: отдельный метод не нужен, дорабатываем `Card.GetListV2` под `SiteId` + `dc_design_new`, поручения Тимошенко до конца октября
- [[zvonok-musohranov-sveshnikov-timoshenko-2026-10-14]] — 2026-10-14 | вознаграждение в корешках обычных программ, 17 файлов в хотфикс не берём, три отдельные доброски и ВНР
- [[zvonok-fedko-omelyanenko-timoshenko-importdc-doc-2026-09-30]] — 2026-09-30 | ревью ТД импорта ДК из файла у Федько: смысл верный, текст не принят — переписать формальным языком, с акцентами, ссылками на вики и без разговорных оборотов

## Concepts

- [[Saby-Calls-Hex-Integration-Research]] — 07.12.2026, без номера задачи: звонки Saby (Jitsi, окно meet.saby.ru, поток на участника) и Hex (обнаружение по микрофону, говорящие через UI Automation, без плагинов); рекомендовано расширение → native messaging → Hex (status: developing)

- [[ReferralStub-ClientAccountId-INN-KPP-11095710]] — идентификатор аккаунта клиента и реквизиты в корешке заявки (№11095710, веха 26.5134, status: testing)
- [[ReferralStub-ContactName-Assignee-CRMPreload-11026436]] — №11026436: ФИО контактного лица не попадало в корешок из ЛК партнёра (ContactType=assignee без FullName), фикс написан
- [[PromoCode-Generation-Timeout-20000-10304201]] — №10304201: таймаут генерации 20 000 кодов, оптимизация проверки БД и таймера
- [[LLM Wiki Pattern]] — the pattern for building persistent, compounding knowledge bases using LLMs (status: mature)
- [[Hot Cache]] — ~500-word session context file, updated after every ingest and session (status: mature)
- [[Compounding Knowledge]] — why wiki knowledge grows more valuable over time, unlike RAG (status: mature)
- [[DragonScale Memory]] — DragonScale Architecture: 3 mechanisms (hot/fold/tiling), deterministic page addresses (status: developing)
- [[Persistent Wiki Artifact]] — wiki page as session-independent artifact; lifecycle, staleness model (status: developing)
- [[Query-Time Retrieval]] — structured retrieval over LLM wikis; why it outperforms embeddings at human scale (status: developing)
- [[Source-First Synthesis]] — synthesis pattern: source→concept with full provenance; anti-hallucination discipline (status: developing)
- [[cherry-picks]] — prioritized feature backlog from ecosystem research; 13 features to add to claude-obsidian (status: current)
- [[Wasaby-Framework]] — Wasaby platform architecture: s3cld/s3srv/s3mod, JSON-RPC, resource types, cloud services (status: current)
- [[Wasaby-Service-Architecture]] — процессная модель: монитор/координатор/эталонный/рабочий; 14 шагов запуска; файловая структура сервиса (status: current)
- [[Wasaby-Module-System]] — плагинная архитектура: 5 фаз загрузки, события модулей, API-доступность (Internal/SC/PSC), бинарные библиотеки, s3cld/s3srv/s3mod, стандарт именования, схема мульти-страна (status: current)
- [[Wasaby-Platform-Modules]] — платформенные модули: sbis (Python API), sbis_root (скрипты/debug), Image (sbis-img/Magick++), IPC Storage (shared memory KV), XML-Py (sbis-xml/xerces) (status: current)
- [[Wasaby-DB-Access-Patterns]] — IStatement/SqlQuery sync, async IAsyncQueryResult, LISTEN/NOTIFY, ITableCopier bulk ops, SQL Templates (status: current)
- [[Wasaby-SharedFuture]] — параллельные удалённые запросы: FutureInvoke (Python/C++), ParallelTasks, лимит 16 потоков, синхронный fallback, отдельная транзакция (status: current)
- [[Wasaby-Data-Types]] — FieldType enum (35+ types), temporal types with TZ handling, Decimal/Money vs double, JSON/HashTable (C++/PG/Python/JS) (status: current)
- [[Wasaby-RecordSet-Join]] — in-memory RecordSet joining: InnerJoin/LeftJoin/RightJoin, field selection, JKey aliasing, cascade joins (status: current)
- [[Multitenancy-Architecture]] — 1 client = 1 PostgreSQL schema; isolation, routing, update ops (status: current)
- [[Wasaby-Cross-Client-BL-Call]] — вызов БЛ-метода под другим клиентом+пользователем без петли: AuthByClientAndUserId, Session.Set(icsSESSION_ID), запланированный CreateMultitenantEndpointByClientAndUserId (status: current)
- [[DWC-Distributed-Workflow-Coordinator]] — DWC v2 full API: WorkflowBuilder, Sender, Task, .dwc metadata, merge policies, errbacks (status: current)
- [[Loyalty-Events-External-Consumers]] (c-000273) — у удаляемых событий лояльности есть подписчики вне СДК (SabyGet, SabyForms); паттерн re-publish своего события из discount-cards, поле `application` (status: developing)
- [[SabyGet-BonusFlag-CardType-Events]] — флаг «Акции и бонусы» у заведения: цепочка СДК → SabyGet, требования к payload, частичные наборы и переисполнение DWC-задачи (баг №08276018) (status: developing)
- [[DWC-Card-Events-Migration]] — миграция Card-событий на DWC; забытые точки `async_notify_changed_cards` и `BonusOperationEventQueue.publish` добраны в №08106197 (status: developing)
- [[DWC-Client-Library-v1]] — DWC v1 deprecated API (workflow module, WorkflowService.Instance) (status: deprecated)
- [[Sync-Broker]] — offline-cloud sync broker; cursor-based, singleton caution (status: current)
- [[Sync-Broker-Architecture]] — full distributed architecture: 4 components, primary/regular sync, PG→CH data flow (status: current)
- [[Sync-Broker-Sharding]] — sharding subsystem: shards, router, personal queues, routing cache algorithm, migration timing (status: current)
- [[Sync-Broker-Reactive]] — reactive sync: 3 STOMP types (no-body/inline/loadable), PUSH notifications, integration API with examples (status: current)
- [[Sync-Broker-Management]] — admin interface: shard registry, metrics, object migration, rate limiting, naming conventions (status: current)
- [[Linter-Standarization-Project]] — проект подключения SonarQube+СТАН+pre-commit хуков к 10 репозиториям Лояльности и Транспорта ВИС; завершён 04.05.2026, перерасход +19.1% (status: completed)
- [[SonarQube-Stan-Linter-Setup]] — пошаговая инструкция: TSLint→ESLint, report, исправление, pre-commit хуки, SonarQube sonar2 (status: current)
- [[Price-Formation-Test-Runner]] — запуск тестов по классу/файлу/директории; пути run/, py_tests_runner, sbis_root, таймауты, /run-tests skill (status: current)
- [[PriceFormation-Test-Framework]] — фреймворк юнит-тестирования price-formation (status: current)
- [[Test-Stand-Per-Release-Line]] — стенд test_manager по линейкам версий: worktree `D:/dev/pf-26.xx`, vendor `D:/dev/vendor/<линейка>`, обёртка `tm.ps1`, конфигурации PyCharm «Стенд»; какой SDK у какой ветки, когда Сборка/Досборка/Перезапуск (status: developing)
- [[ReferralProgram-GetPartnerList-Unjoined-Partners]] — GetPartnerList: CTE+LEFT JOIN вместо INNER JOIN, курсор PartnerId, SearchString в Python, партнёры без реферального кода через AgentContract (status: completed)
- [[BonusChart-IterativeBlock-Bug-Fix]] — итеративный блок (10K ВЦД DESC) обрезал данные графика до конца месяца; фикс: 2B limit + skip EMA при WithoutResults=True (status: developing)
- [[PostgreSQL-CTE-Cursor-Pushdown]] — проталкивание курсора пагинации внутрь CTE до GROUP BY; 3-4x ускорение без индекса; паттерн корректности для 1-к-1 CTE (status: current)
- [[JSONB-Array-Containment-Optimization]] — PostgreSQL: замена EXISTS+jsonb_array_elements_text на @> оператор; устраняет SubPlan, снижает время с ~435ms до ~1ms (status: current)
- [[Python-Code-Standards-SBIS]] — PEP-8 + Wasaby exceptions: 120 chars, CamelCase for platform methods (status: current)
- [[Tensor-TechDoc-Standards]] — when/what/how to write ТД: structure, audience matrix, formatting rules, anti-patterns; с 01.10 — ссылки на автодок БЛ, draw.io и сиквенс-диаграммы, шаблон «Алгоритмы и процессы», регламент проверки ТД (status: current)
- [[Fedko-Documentation-Philosophy]] — философия документации Юры Федько: 21 принцип приёмки ТД (читатель без контекста, акценты, расшифровка последствий, ссылки на вики, без чужой логики) + чек-лист перед сдачей (status: developing)
- [[Python-Localization-rk]] — rk() function rules: no static vars, no concatenation, plurals (status: current)
- [[Bonus-GetSaleTotals-Timeout-Fix]] — bugfix: таймаут заголовка реестра Бонусы/Покупки; MIN(EffectiveDate) без фильтра → 17s/3M строк; fix: новый индекс BonusSaleEffectiveDate (ВидЦены, EffectiveDate) (status: active)
- [[ReferralBonus-GetSaleList-Iterative-Ordering-Bug]] — bugfix реестра рефералки: (1) дубли SaleId → GROUP BY Sale + MAX(EffectiveDate) + ORDER BY SaleId; (2) хаотичный порядок при скролле вверх → backward даёт ASC, фронт разворачивает; инверсия вставки графиков/итогов в общем `add_graphic_data` по `navigation.Direction()` (status: fixed)
- [[FranchiseCard-Import-POS-SaleValidation-Bug]] — баг: импортированные карты участника франшизы блокируются на POS; root cause: SkipServiceNotification пропускает DCS-нотификацию; fix: async_notify_changed_cards в _process_card_item (status: fixed)
- [[ImportDiscountCard-Franchise-Client-Import]] — архитектура импорта клиентов из Excel для франшизных карт: Client/Card классы, два пути CRM (CreateCustomerWithConfirmedPerson vs GetCustomerOrCreate), различие get_or_create_personal_card_ext vs attach_person_to_client (status: developing)
- [[ImportDiscountCard-DCS-Counter-Bug]] — баг: счётчик карт в реестре не обновлялся после импорта; root cause: return value `_extract_cards_from_data` не присваивался; fix: однострочное исправление + убран дублирующий вызов в franchise-ветке (status: resolved)
- [[Loyalty-Database-Schema]] — ВидЦены/Карта/ВидЦеныДокумент schema; all loyalty events in one table (status: current)
- [[Loyalty-Product-Overview]] — Акция + ДК + Промокод core entities; subsystems; integrations (status: current)
- [[Loyalty-Cloud-Config]] — DCService cloud params, anti-bot config, 4 scheduler tasks (status: current)
- [[Loyalty-Public-API]] — Card, Promocode, SalePoint, Pass, LoyaltyProgram API; barcode types (status: current)
- [[Loyalty-UI-Components]] — component library: widgets, sale UI, condition editor, charts, import (status: current)
- [[Loyalty-In-Products]] — feature matrix per product; Retail/Presto/СУ/SabyDocs offline limitations (status: current)
- [[RetailPresto-Offline-Debug-Setup]] — подмена BL-модулей для отладки офлайн-приложений: отключение автообновления, MainService.s3srv, sbis-config.ini, user_data; только Debug-версия (c-000074) (status: current)
- [[Bonus-Programs-Architecture]] — bonus accrual flows, balance calculation, supplementary accrual, offline limits (status: current)
- [[Bonus-GetTotalBalance]] — Bonus.GetTotalBalance BL method: local SQL + SDK franchise balance; IsFranchise SQL patterns; review fixes (status: current)
- [[Card-IsBonus-Flag]] (c-000255) — два денормализованных флага с именем `IsBonus`: у карты (`_calc_is_bonus` = были операции ИЛИ действует программа ИЛИ франшизные операции) и у типа карты (только действующие программы). Не эквивалентны: на стенде 199 карт бонусные по карте, но не по типу — 0.34% баланса. `GetTotalBalance` и `GetBonusesNew` питают один виджет, но фильтруют эмиссионные карты по **разным** флагам. В коде TODO о миграции к флагу карты; флаг лежит в JSONB, отсюда нужда в частичном индексе (status: current)
- [[BonusDecRule-Info-Model]] — BonusDecRule (Type=40) full data model: Benefit, ThresholdConditions, TriggerConditions (status: current)
- [[Bonus-Deduction-Algorithm]] — 3-priority deduction plan, 0%-as-blocker rule, bonus calculator formulas (status: current)
- [[DiscountCard-Subsystem-Overview]] — ДК types, СДК 5-part architecture, service decomposition, integrations (status: current)
- [[DiscountCard-Service-API]] — Card.* and CardTemplate.* user/admin API; error codes 1000–1150 (status: current)
- [[DiscountCard-Algorithms-Processes]] — external access rights, confidential data encryption, inter-service diagrams (status: current)
- [[DiscountCard-UI-Specifics]] — card type registry UI, data loading sequences, master-detail structure (status: current)
- [[PassUpdater-Service]] — Task/Request/MessageBox model; AW vs GPay; EntryPoint queue; scheduler tasks (status: current)
- [[DiscountCard-Diagnostic-Service]] — admin panel for tasks/requests, promo concierge, DB indexes (status: current)
- [[DiscountCard-Admin-Ops]] — inside.sbis.ru ClickHouse monitoring; auto-update triggers; AW/GPay infra setup
- [[DiscountCardType-GetListSimple-FranchiseGroupId-Bug]] — баг 4283565: пустой список типов карт в офлайне из-за FranchiseGroupId="retail" в SQL-фильтре (status: current)
- [[DiscountCardType-Settings-Async-Load-Flaky-Autotest]] (c-000225) — открытый вопрос: флаки автотестов на вкладке «Настройки» типа ДК сразу после создания; ожидание, что DWC-переход починит асинхронность — не подтверждено (status: open)
- [[DiscountCard-Design-Constructor-Project]] — проект перевода дизайна ДК с Брендбука на конструктор сайтов; бизнес-процессы редактирования лицевой/оборотной стороны (status: developing)
- [[DiscountCard-Design-Constructor-Architecture]] — ПО ДизайнКарты/КартаЛояльности, site-builder, каталог виджетов (Layout/Logo/Banner/InfoBlock/Barcode), миграция из Брендбука (status: developing)
- [[DiscountCard-Design-Constructor-WorkPlan]] — 252,5 чд по 5 этапам + 89,5 чд управления; срок 20.02.2027; команда из 31 участника и концептуальный план тестирования (обновлено 2026-08-06) (status: developing)
- [[discount-card-design-constructor-attachments-2026-08-06]] (c-000256) — догоняющий ингест вложений карточки проекта: команда/роли из плановой сметы, план тестирования (Куимова Н. В., выпуск под фичей 26.6100), сверка «план vs смета»; «Сравнение с конкурентами» и «Эксплуатация системы» — пустые шаблоны. Метод: `sbis_resolve_url` → `doc_id` → `sbis_list_attachments` (status: current)
- [[EntitySP-UniqueId-Migration]] — entity_sp: конвертация @Лицо→UniqueId на READ-стороне; паттерн ConvertFaceIdsToUniqueIds; тест-паттерн с @with_feature (status: current)
- [[Promocode-Subsystem-Overview]] — 4 promo code types (Общий/Индивидуальный/Партнёрский/ЗаАктивность); technically = discount card (status: current)
- [[Promocode-Info-Model]] — PromoCode object hierarchy; PromoCodeEmission/Item; ConditionData fields; NumberFormat (status: current)
- [[ReferralDeals-System]] — Owner/Partner deal referral system; sabyReferralProgram.CreateLead; reward via bonuses; 10 DB queries; 3 widgets (status: current) (status: current)
- [[Акции-Subsystem-Overview]] — базовая сущность лояльности; терминология скидок, наценок; ограничения применения (status: current)
- [[Акции-Info-Model]] — Promotion/Discount объектная модель; Conditions 15+ полей; Profit/Threshold структуры (status: current)
- [[Акции-Architecture]] — конкурс скидок 3-приоритетный; суммируемые скидки; комплектные; алгоритм округления; OOP Discount hierarchy (status: current)
- [[Акции-UI]] — LoyaltyOnline/Promotion/registry:Browser; promoRegistry:Base мастер-деталь; компоненты карусели/баннера/продаж (status: current)
- [[SabyBank-RKO-Referral]] — проект рефералки в заявках на РКО; корешки ВЦД, 3 API, 4 этапа, выпуск 18.08.26 (status: current)
- [[SabyBank-RKO-TZ]] — полное ТЗ: API-методы, схема хранения, выборки БД с индексами, UI-декомпозиция (status: current)
- [[SabyBank-RKO-WorkPlan]] — план работ 166,5 дня: этапы, сроки, исполнители по каждой задаче (status: current)
- [[SetLeadPrice-SABYBANK-Stub-Branch]] — ветвление SetLeadPrice по ProgramType.SABYBANK: корешки фильтруются по ТипСвязи IS NOT NULL (status: current)
- [[ReferralStub-DealSum-Field]] — сумма по сделкам в корешках: хранить в поле «Сумма» ВЦД, `SUM` рядом с `COUNT` в подзапросе; реализовано 2026-08-06 как поле `LeadSum` — [[ReferralStub-LeadSum-Implementation]] (status: resolved)
- [[SabyBank-Stub-Rewards-Calculation]] — GetLeadPeriodList и sql_get_price_stats (GetStats/GetStatsByPartner) переведены на корешки для SabyBank; SQL-паттерн `<> 1 OR ТипСвязи IS NOT NULL`; IsSabyBank Python-флаг (status: current) — ветвление SetLeadPrice по ProgramType.SABYBANK: корешки фильтруются по @ВидЦеныДокумент+ТипСвязи IS NOT NULL вместо Документ; история не пишется (status: current) — проект: рефералка для банковских заявок на РКО по API; корешки ВЦД, 3 API метода, 4 этапа, срок 18.08.26 (status: current)
- [[Loyalty-React-Migration-Project]] — проект: перевод 5 разделов лояльности на React; 147,5 чд, дедлайн 27.02.26; новый Bonus.GetBaseSettings, курсорная навигация, порционная загрузка (status: active)
- [[AT-Coverage-ReferralDeals-Project]] — проект АТ-покрытия реферальной системы сделок: 0%→95% МК, 9 этапов, дедлайн 31.05.26 (status: current)
- [[DWC-Migration-SDK]] — проект: перевод СДК с событий на DWC; 76 дней, 14 событий→задач, приоритеты по нагрузке, дедлайн 30.07.26 (status: current)
- [[Loyalty-Desktop-Broker-Migration]] — проект: перевод sync лояльности Desktop Розница/Presto (~29 000 копий) на брокер; 5 сущностей, feature flag lty_broker_card_type, ~60д (status: developing)
- [[DWC-Promocode-Events-Migration]] — реализация этапа «Промокоды→DWC»: 4 события, 9 файлов, feature flag `dwc_promocode`, паттерн publish_*/DWC (status: developing)
- [[DWC-Card-Events-Migration]] — реализация этапа «Карты→DWC»: feature flag `dwc_card`; №08106197 добирает забытые точки, QA-сценарии на странице (status: developing)
- [[Loyalty-Events-External-Consumers]] (c-000273) — №03266097: удаление 14 событий; SabyGet и SabyForms надо переводить на события СДК, тексты задач и ответственные (status: developing)
- [[DWC-BonusSettings-Events-Migration]] — реализация этапа «Настройки бонусов→DWC»: 2 события, feature flag `dwc_bonus_settings`, 4 файла (status: developing)
- [[BrokerLoyalty-BonusSettings-Race-Fix]] — bugfix: гонка SyncBrokerClient при lty_broker_bonus_set → сломанный курсор промокодов; fix: BonusSettings перенесён в BrokerSyncLoyalty/SyncManager (status: active)
- [[BonusSettings-Sync-Restart-Bug]] — bugfix: при lty_broker_bonus_set настройки бонусов не обновлялись при рестарте; fix: PullAll→re_sync (reset cursor→FirstSync), в shelf (status: shelved)
- [[Loyalty-Stomp-Sync-Feature-Gap]] — стомп-путь синхронизации лояльности не проверяет фичу `lty_broker_sync_new3`: подписка и регистрация обработчиков безусловны, при выключенной фиче поверх стомпов работает ещё и старый пул — два писателя в одни таблицы. По звонку 09.09.2026 чинят в хф34. Внутри — карта цепочки публикация→канал→приём и слабые места `_send_to_broker` (status: developing)
- [[ReferralProgram-DetachPartner-Implementation]] — `ReferralProgram.DetachPartner` для AT: удаление реферального кода партнёра (Карта+CRM+ВидЦеныДокумент), защита от боя, OWNER_MODERATOR (status: active)
- [[DiscountCard-TemplateCount-List-Mismatch-101911769]] — №101911769, 26.6100: ромашка в дизайне типа 6328 на fix; счётчик СДК учитывает шаблоны, исключённые списком (черновик/нет оформления); предзагрузка подтверждает ThemeData без ThemeScreen; передать владельцу СДК (status: developing)
- [[SiteSave-WidgetStore-TypePage-Missing-1029981]] — №1029981, веха 26.5120: `Site.Save` в магазине виджетов РС падает (нет `Type_page.Get/3` в metadata-repository), не наша зона (status: developing)
- [[ReferralStub-Status-Description-Outcome-10284280]] — №10284280, веха 26.5134: чтение обработчика переведено на Лид.TinyWoContacts; приоритет: название перехода -> название фазы -> типовая подпись. Ветка 26.5134/bugfix/aatimoshenko/10284280_1, коммит d151435f3c, MR [01a1bf78] (!153799-!153807), 456 тестов OK (status: testing) 10.11: смена этапа внутри «В работе» не публикует StateChanged (10 → 10); первичное событие создания и порядок установки источника ещё проверяются, прежний вывод о двух причинах не доказан.
- [[ReferralProgram-Stub-Implementation]] — `ReferralProgram.CreateStub` + `UpdateStub`: 2 метода, 4 бизнес-сценария, StatusDate/EffectiveDate правило, LinkType константы, SQL+тесты; ревью Мусохранова 2026-06-24 (status: active)
- [[ReferralProgram-GetLeadPeriodList-LeadCount-Source]] (c-000145) — решение: LeadCount/RewardSum из одного запроса к ВидЦеныДокумент, без цикла по источникам через marketing-API (status: active)
- [[ReferralStub-TargetAction-Pattern]] — паттерн целевого действия корешков: TargetAction, StatusDate, FilterByStatus (status: current)
- [[Migration-Console-First-Testing-Pattern]] (c-000204) — методология проверки сложной миграции: отладить ядро как метод из консоли на фикстуре, только потом ВНР + QA с явным сценарием (status: active)
- [[LRS-Long-Request-Service]] — LRS надстройка над DWC: фоновые операции, прогресс, результаты, история 90д, шардированная БД, бесшовное обновление (status: current)
- [[Loyalty-Sale-Application]] — подсистема применения лояльности на продаже: задачи, C++ ядро CalcDiscount, цикл расчёта, скидки/подарки/бонусы/штампики, режим оферты, организация кода (status: current)
- [[Profiles-Service]] — Сервис Профилей: Персона-UUID, 3 контура (RW/RO-any/RO-spec), bi-directional sync, local-first стратегия (status: current)
- [[Saby-Feature-Toggles-API]] — Feature class API: IsOn/GetValue/FlagsIsTrue для C++/Python/JS/mobile/offline; mock, stub, bitmap, accordion (status: current)
- [[Saby-Service-Config]] — параметры сервисов vs переключатели функционала: сравнение, именование, выбор инструмента (status: current)
- [[Referral-Bonus-Program]] — реферальная бонусная программа (ВидЦены.Тип=9): начисление за рекомендации, 3 уровня иерархии, SabyGet UI (status: current)
- [[Prompts-Cashier-Hints]] — подсказки кассиру (ВидЦены.Тип=18): popup hints at POS, conditions, benefit types, controller session cache, API, DB schema (status: current)
- [[Markup-Subsystem]] — Наценка (ВидЦены.Тип=32): гибкая надбавка к цене, авто/ручная, Сервисный сбор, RetailSaleDoc.CalculateDiscount(WithMarkup), права «Каталог и Цены» (status: current)
- [[ExternalLoyalty-Integrations]] — UDS + PremiumBonus + iikoCard: алгоритмы, архитектура, ограничения, возвраты, обработка ошибок (status: current)
- [[ExternalLoyalty-iiko-Integration]] — iikoCard детали: алгоритм продажи, 6 API методов, отладка (24ч файл), DB schema, тех. скидки (status: current)
- [[ExternalLoyalty-Info-Model]] — объектная модель: ВнешняяБонуснаяСистема 4 метода; ПрименениеКарты/Скидки/Бонусов; КартаЛояльности (status: current)
- [[PriceFormation-Backend-Architecture]] — карта Python-модулей репо: Common/Online/Offline/DCCommon; субпакеты, .orx/.dicx/.hox/.dwc артефакты, паттерн «1 файл = 1 метод» (status: current)
- [[PriceFormationOnline-Core]] — PriceFormationOnline core module: statistics, history, online price computation (status: evergreen)
- [[PriceFormationOnline-Helpers]] — PriceFormationOnline helpers: request dispatch, apply-loyalty, list adapters (status: evergreen)
- [[PriceFormation-Common-Helpers]] — cross-package price formation utilities and shared helpers (status: evergreen)
- [[DCCommon-Helpers]] — DCCommon shared helpers for the discount card subsystem (status: evergreen)
- [[Loyalty-Franchise-Mechanics]] — алгоритмы событий лояльности для франшизных сценариев (status: current)
- [[Franchise-Contract-API]] — API договоров франшизы: методы FranchiseContract.* (status: current)
- [[Franchise-Loyalty-Architecture]] — архитектура лояльности франшизы (status: current)
- [[Franchise-Loyalty-System]] — система лояльности франшизы (status: current)
- [[Franchise-SabyNet-Subsystem]] — подсистема Saby Net для франшизы (status: current)
- [[Wasaby-BL-Call-Loop-Pattern]] — петля вызовов БЛ: причины (EndPoint+auth_data в одном ClientID), решение: CreateMultitenantEndpointByClientId; антипаттерны TenantContext (status: current)
- [[Wasaby-BL-Methods]] — таксономия методов БЛ; 7 типов; доступность Service Contract/Internal; наследование; перекрытие по имени (status: current)
- [[Wasaby-BL-CRUD]] — Create/Read/Update/Delete/Copy/Merge/DeleteSelected/Sync: сигнатуры, алгоритмы, обработчики (status: current)
- [[Wasaby-BL-List-Methods]] — декларативный + ручной список; ДопПоля/Фильтр/Сортировка/Навигация; типы фильтра Free/Linked/Hierarchical; DoS-защита ≤100 записей (status: current)
- [[Wasaby-BL-List-Advanced]] — расширенные паттерны: курсорная/мульти навигация, порционная загрузка, ListIterator, ShowMarked, MoveToFolder, Sum.ByMethod, TranslitListCall, ListWithParents (status: current)
- [[CursorNavigation-Mechanism]] — механизм курсорной навигации (status: evergreen)
- [[Wasaby-Dev-Standards]] (c-000105) — стандарты разработки бэкенда Wasaby: Python/C++/SQL; Radon/Pylint инструменты; формула code review score (status: current)
- [[Wasaby-SQL-Standard]] (c-000106) — стандарт SQL: PascalCase, 3-пробела, запятые после поля, именование @PK/rTable-Field/iTable-Index (status: current)
- [[Wasaby-Python-Standard]] (c-000107) — стандарт Python: PEP-8 + 120 символов, CamelCase для методов БЛ, антипаттерны (Божественный объект, хелперы) (status: current)
- [[Wasaby-Cpp-String-Standard]] (c-000108) — C++ строки: StringView/String/StackString выбор, StringBuilder, Format/ToString/FromString (status: current)
- [[Wasaby-Service-Framework]] (c-000109) — сервисный фреймворк: архитектура слоёв, сервис-контракт, сервер приложений, EndPoint (status: current)
- [[Wasaby-BL-Calls]] (c-000110) — паттерны вызова БЛ: синхронный/асинхронный/удалённый, протоколы (AMQP/RBC/HTTP), политики auth, Huge Payload (status: current)
- [[Wasaby-BL-Objects]] (c-000111) — объекты бизнес-логики: иерархия, типы методов (CRUD/List/File/Remote), наследование, Is always permitted (status: current)
- [[Wasaby-Unit-Testing]] (c-000112) — юнит-тестирование: test_framework, pytest/unittest, структура проекта, mock_service (Python/C++), monkeypatch EndPoint (status: current)
- [[Wasaby-SQL-DBA]] (c-000113) — дайджест Habr-статей Тензора: explain.tensor.ru, антипаттерны PostgreSQL, SQL HowTo, DBA (status: current)
- [[Wasaby-Long-Running-Operations]] (c-000114) — LRS: WorkflowBuilder, SetCustomData, ResultLink/ResultTmpl, LongRequestNotify, прогресс (status: current)
- [[Wasaby-Task-Queue]] (c-000115) — plugin-task-queue: Task.Create/GetByDestinationList/Processing/ErrorProcessed; лимит 256/вызов (status: current)
- [[Wasaby-Service-Node-Architecture]] (c-000116) — архитектура узла: монитор/координатор/эталонный/рабочий процесс, конфиг (процессы/потоки/очередь/память), QoS (status: current)
- [[Wasaby-i18n]] (c-000117) — i18n/l10n: rk() Python/C++, словари переводов (@@/plural#), локаль lang-COUNTRY, правила (no concat, no static) (status: current)
- [[Wasaby-Third-Party-Libraries]] (c-000118) — сторонние библиотеки: pip-repo + s3mod resource (Python), Conan + CMakeLists sbis_conan_run/sbis_use_library (C++) (status: current)
- [[Wasaby-Parameters-Service]] (c-000119) — сервис параметров: scopes (GLOBAL/USER/ACCOUNT/DEVICE), Parameter.Read/Set/Erase, ConfigLoader JS API (status: current)
- [[Wasaby-Distributed-Locks]] (c-000120) — distributed-locks: ReadLock/WriteLock, ResourceId (class+key+shard), Acquire/TryAcquire/AcquireImmediatelyOrThrow, DetachedRef (status: current)
- [[Wasaby-ClickHouse]] (c-000121) — ClickHouse OLAP: Dbi Clickhouse Py, GetConnectedDatabase, TableCopier.AddRecord/Flush, EscapeIdentifier, ALTER ON CLUSTER (status: current)
- [[Wasaby-FTS]] (c-000122) — полнотекстовый поиск Elasticsearch: sbis_fts.Object, Upsert/List/Aggregation, ListParams (searchString/filter/exactMatch), highlight (status: current)
- [[Wasaby-File-Transfer]] (c-000123) — file-transfer: FileTransferUpload/Download/Delete (RpcFile), хранилища excel/huge_payload_storage, REST /file-transfer/service/<storage>/<id> (status: current)
- [[Wasaby-Memray]] (c-000124) — профилировщик памяти Python (Bloomberg): memray_script.sh record/flamegraph, --no-symbols/--symbols/--non-aggregated, режимы: flamegraph/table/tree/summary/stats (status: current)
- [[Wasaby-Perforator]] (c-000125) — профилировщик CPU (Яндекс), требует RHEL9+, perforator_script.py, заказ через ЦОД, UI perforator.sbis.ru, flamegraph/pprof (status: current)
- [[Wasaby-Python-Debug]] (c-000126) — отладка Python: VSCode через sbis_root/sbis.AuthByUserID/Session.Set; PyCharm Remote Debug pydevd-pycharm (≤2022.3.3), settrace() (status: current)
- [[Wasaby-History-Service]] (c-000127) — сервис истории изменений (ClickHouse): HistoryMsg/HistoryMsgSet, @override_*, История.History_Common_Object, хранение 3 года (status: current)
- [[Wasaby-MQ]] (c-000128) — RabbitMQ шины: серверные события + AsyncInvoke (MessageBroker/sbis-msg-broker), 2 слоя Proxy+Main, Huge Payload Protocol >100KB → file-transfer (status: current)
- [[Wasaby-Request-Broker]] (c-000129) — брокер async-вызовов с гарантией: отслеживание статуса по ID, backup-сервис с компенсацией, для DWC/Scheduler (status: current)
- [[Wasaby-Scheduler]] (c-000130) — планировщик задач: расписание (интервал/ежедневно/еженедельно/ежемесячно), Genie, итеративные задачи, приоритеты параметров (status: current)
- [[Wasaby-Report-Prefetch]] (c-000131) — кэширование больших отчётов: Prefetch.List, PrefetchMethod/Pages/SessionId, иерархия, сортировка на стороне Prefetch, fallback при ошибке (status: current)
- [[Report-Prefetch-Service]] — сервис предварительного расчёта отчётов: архитектура, интеграция (status: current)
- [[ReportPrefetch-DB-Schema]] — схема БД Report Prefetch: таблицы и индексы (status: current)
- [[Wasaby-HTML-Converter]] (c-000132) — HTML→PDF: converter_html/PdfConverter.ConvertHtml/ConvertUrl/ConvertHtmlToFileTransfer, webshot/ImageConverter, delayed print (status: current)
- [[Wasaby-Informers]] (c-000133) — информеры/счётчики: Redis-кэш, Counters.Set, Informers.GetJoinData, восстановление через планировщик 100мс (status: current)
- [[Wasaby-Multimedia-Loader]] (c-000134) — загрузка файлов из интернета по URL: Get/1/2, GetWithPipeline/2; pipeline: Antivirus/MimeTypes/ToFileTransfer/ToSbisDisk (status: current)
- [[Wasaby-PDF-Transformer]] (c-000135) — конвертация PDF→PDF/A: ConvertPDFToPDFA/2 и /3; Conformance Level1A–Level4F (status: current)
- [[Wasaby-Profiles-Service]] (c-000136) — централизованный сервис профилей пользователей: Персона/UUID, три контура RW/RO-any/RO-spec, двусторонняя синхронизация (status: current)
- [[Wasaby-DWC]] (c-000137) — Distributed Workflow Coordinator: граф задач, rate limiting, merge/dedup вызовов, отложенное исполнение (status: current)
- [[Wasaby-Image-Service]] (c-000138) — img-remote: stateful сервис обработки изображений (ImageMagick); сессия = один BL-вызов; использовать только через Image-BL модуль (status: current)
- [[Wasaby-Conan]] (c-000139) — Conan C++ package manager: 1 lib=1 recipe=1 repo, Jenkins builds, conan-server, local_build.py, версия = версия платформы (status: current)
- [[Wasaby-STOMP]] (c-000140) — STOMP bus: BL→AMQP→Route→Web→WebSocket клиент; exchange !web-entrypoint; области доставки user/client/global (status: current)
- [[Wasaby-Mass-Mailings]] (c-000141) — сервис массовых рассылок: md_client.MassDistribution, SetReceiver/DelReceiver/Commit; задачи выполняются через DWC per subscriber (status: current)
- [[Wasaby-Sync-Broker]] (c-000142) — облачный брокер синхронизации: хранит факты изменений, реактивная синхронизация через STOMP-уведомления (status: current)
- [[LoyaltyPrograms-IterativeListLoading]] — ListWithCursor, ListWithCompositeCursor, IterativeBlockSizeEmaMixin, SaleListWithCursor: итеративная порционная загрузка реестров покупок (status: current)
- [[Wasaby-BL-Advanced]] — кэширование, таймауты (Call/Execution/SetTimeout), Antibot (Frequent call protection), Access area, Handlers, Custom method, ConfidentialOutput/Scope, Proxy/HTTP, File methods (status: current)
- [[Wasaby-Python-Patterns]] — sbis.Error/Warning; `with CreateTransaction`; работа с файлами через with (status: current)
- [[Wasaby-CPP-Python-Integration]] — три анти-паттерна крэша при работе с C++-объектами Record/RecordSet из Python (status: current)
- [[Wasaby-RecordSet-Performance]] — оптимизация Record/RecordSet из Python: Fill/AddRow/ToListOf/SqlQueryOf/ToList/ToDict/GroupBy; избегать IField churn и лишних bridge-переходов (status: current)
- [[Wasaby-Performance-Budget]] — бюджет производительности Wasaby: метрики VR/TTI/REQ/Size/BL/Leak, пороги по типажам, правила, Perfalyze (status: current)
- [[Wasaby-App-Optimization]] — обзор уровней оптимизации: UI / middleware / БЛ / СУБД; карта инструментов (status: current)
- [[Хоттабыч-System]] — Система обновлений Хоттабыч: дистрибутивы, патчи, скрипты, агенты, фазы обновления (status: current)
- [[BL-Module-Dependency-Graphviz]] (c-000276) — визуализация зависимостей БЛ-модулей через Graphviz: sandbox-инструмент S3modToGraphviz, кейс Cadres→ЗиК→SalaryCore (status: current)
- [[Wasaby-Patches]] — Патчи: экстренная правка файлов дистрибутива без пересборки; 4-шаговый процесс для интерфейса и БЛ (status: current)
- [[Wasaby-Scripts]] — DeveloperScript: произвольный код на сервисе через DWC, .orx, ВНР, анализ логов (status: current)
- [[Wasaby-Access-Control]] — Права: участки системы (.uax), роли (.rlx), ограничения/Access Area, наследование, разрешающая политика (status: current)
- [[SBIS-Access-Request-API]] — `rightcheck` модуль: 5 Python-хэлперов для HTTP 403 с данными запроса доступа; CheckRights API; JS `createAccessDeniedError` (status: current)
- [[Saby-External-API-Auth]] — внешний JSON-RPC API: аутентификация по логину/паролю и ЭП; сессии X-SBISSessionID; лимиты 300/мин; SMS 2FA; СБИС.Выход; СБИС.ИнформацияОТекущемПользователе (status: current)
- [[Saby-External-API-Tasks]] — СБИС.СписокЗадач: список документов «На мне»/«От меня»; структура документа; курсорная пагинация по ДатаВремя (status: current)
- [[Saby-API-Error-Codes]] — справочник classid ошибок: 1FA... (фатальные), 1AA... (нефатальные); rate limit, auth errors, retry strategy (status: current)
- [[SBIS-Record-Format]] — колоночный формат f/d/s: типы структур (recordset/record/empty), типы данных, Python-хелпер, Фильтр/Навигация как record-объекты (status: current)
- [[SBIS-Internal-API-Methods]] — внутренние методы: ПунктПлана.СписокПунктов, СлужЗап.*, Документ.*, паттерн ПрочитатьДляУчастника, поля фильтра и ответа (status: current)
- [[SBIS-DocumentMessage-ListForEDO]] — `DocumentMessage.ListForEDO`: получение диалогов задачи; формат запроса/ответа; pairMessages; rich text парсинг; пагинация через m.d.nextPosition; реализация MCP-инструмента sbis_list_task_messages (status: current)
- [[SBIS-Browser-to-API-Conversion]] — рецепт преобразования браузерного SBIS запроса (Protocol 7, массивы) в API-вызов (Protocol 1/2, объекты): d+s→dict, убрать _type/f, вложенные Запись-поля не трогать, шпаргалка (status: current)
- [[Saby-API-Protocol]] — транспортный уровень: HTTP-структура, JSON-RPC 2.0, эндпоинты, типы данных (строка/объект/массив), форматы строк (status: current)
- [[Saby-API-Document-Object]] — объект «Документ»: 30+ полей верхнего уровня, вложения+ЭП+МЧД, этапы, ссылки, ограничения на хранение в ИС (status: current)
- [[Saby-API-Navigation-Object]] — объект «Навигация»: стандартная пагинация (0–200 записей), упрощённая (СБИС.СписокИзменений), типовой паттерн обхода (status: current)
- [[Wasaby-Cloud-Management]] — cloud-ctrl: Приложения (структура облака), Очередь (мониторинг сервисов), Клиенты, Пользователи (status: current)
- [[Wasaby-Request-Routing]] — Маршрутизация HTTP/AMQP: nginx upstream, ?srv=1 (служебный пул), Varnish кэш, x_version при обновлениях (status: current)
- [[Wasaby-Distribution-Schema]] — Схема дистрибутивов online: online32/online → regional (ru/kz) → Тензор; правила добавления модулей (status: current)
- [[Wasaby-Local-Stand-Setup]] — Локальный стенд: файловая структура, тестовые домены и логины, Genie, SDK совместимость (status: current)
- [[Wasaby-RabbitMQ]] — RabbitMQ базовые концепции: exchange типы (fanout/direct/topic/headers), durability, QoS, Publish Confirms (status: current)
- [[STOMP-Events-Bus]] — Шина клиентских событий: 2 слоя (Route/Web), WebSocket+STOMP, сегментирование по CID, 3 диапазона публикации (status: current)
- [[Wasaby-MQ]] — RabbitMQ шины: асинхронные вызовы (AsyncInvoke) + серверные события + STOMP; 2 слоя (Proxy/Main), именование очередей, Huge Payload >100 КБ (c-000128) (status: current)
- [[Wasaby-BL-AsyncInvoke]] — Invoke/AsyncInvoke API: локальный/удалённый вызов, EndPoint, аутентификация, гарантии доставки (AMQP/RBC), callbacks/errbacks, SetAsyncPriority (c-000073) (status: current)
- [[Server-Events-Bus]] — Шина серверных событий: pub-sub между БЛ, гарантия через durable флаг, Proxy+Main (status: current)
- [[Request-Broker-Service]] — request-broker: трекинг статуса async-запросов для DWC/Scheduler; 3 компонента, berkeley-db, backup-компенсация (status: current)
- [[Parameters-Service]] — Сервис параметров: 6 типов scope, шардирована, TTL 30/180 дней, Permanent/Synchronizable, parameters-constants (status: current)
- [[Parameters-API]] — Parameters API: клиентское (ParametersWebAPI/Scope), серверное (Parameter.*), 12+ методов (status: current)
- [[SabyDisk-Platform]] — Платформа SabyDisk / Saby Space: 12+ сервисов, SWIFT/CEPH, горячий кэш, циклическая запись (status: current)
- [[FileStorage-Service]] — FileStorage: внутреннее хранилище файлов сервисов; REST API; шардированная БД, утилизация метаданных (status: current)
- [[File-Transfer-Service]] — file-transfer: временные файлы (TTL); LRS-результаты + Huge Payload Protocol; API Upload/Download/Delete (status: current)
- [[Binary-Storage-Options]] — Выбор хранилища: SabyDisk vs FileStorage vs file-transfer — сравнительная таблица (status: current)
- [[AVIF-to-PNG-Windows-Conversion]] — конвертация AVIF→PNG на Windows: `py` + Pillow; почему WIC и `python3` не работают (status: current)
- [[Claude-Code-VseGPT-Provider]] — переключение Claude Code на VseGPT как альтернативный API-провайдер: ANTHROPIC_BASE_URL, токен, маппинг моделей (status: current)
- [[Antigravity-Auto-Approve-Hub]] — локальный pre-tool hook для agy: 4 уровня (allow/deny/force_ask/ask), Workspace Trust, Ollama (Qwen 3B) и Gemini Flash Lite (status: current)
- [[SabyGet-Product-Overview]] — Saby Get агрегатор заведений: функции, аудитория, платформы, разделы сайта по ролям (status: current)
- [[SabyGet-Landing-Page]] — разводящая страница: flow региона, алгоритм весов каруселей, data architecture Карты/Бонусы/Промокоды (status: current)
- [[SabyGet-Loyalty-Subsystems]] — Карты / Бонусы / Промокоды на SabyGet: BL-методы, UI, реферальная программа (status: current)
- [[Pro Hub Challenge]] — open-source community challenge for AI marketing hubs with Claude SEO (status: evergreen)
- [[SEO Drift Monitoring]] — SERP change detection and content drift monitoring (status: evergreen)
- [[Search Experience Optimization]] — SXO: search UX, SERP analysis, user intent signals (status: evergreen)
- [[Semantic Topic Clustering]] — content strategy: semantic topic clusters for SEO (status: evergreen)
- [[SVG Diagram Style Guide]] — SVG brand and diagram standards for claude-obsidian (status: evergreen)

---

## Concepts

- [[Workstation-Network-Outage-Diagnostic]] — 20.11.2026: периодическая недоступность внешнего интернета на рабочем ПК; локализация проявления около `10.76.140.150`, первопричина не установлена (status: analyzing)
- [[Saby-Dialog-Wiki-Ingest-Button]] — userscript: кнопка «⤓ вики» на диалоге dev.saby.ru → markdown через `Сообщение.GetMarkdownText` → сессия opencode serve (build, GPT Terra Medium) с wiki-ingest (status: active)
- [[PromoCode-Generation-Timeout-20000-10304201]] — №10304201: таймаут генерации 20 000 кодов, оптимизация проверки БД и таймера
- [[Tensor-Culture]] — 8 принципов + правила поведения компании Тензор; культура вокруг человека, простоты, действия (status: current)
- [[Tensor-Glossary]] — корпоративный словарь: 12 ключевых терминов Tензор/Saby (status: current)
- [[Saby-Product-Lineup]] — полный каталог продуктов Saby по вертикалям с ответственными лицами (status: current)
- [[Saby-Naming-Guide]] — официальные правила написания названий: СБИС → Saby; 25+ продуктов, 18 мобильных приложений (status: current)
- [[Loyalty-System-Teams]] — оргструктура направления «Система лояльности»: 4 команды, org-chart, руководители (c-000043) (status: current)
- [[Transport-VIS-Platform]] — платформа взаимодействия с ВИС: 10M+ RPS, маркировка, маркетплейсы, балансировка, ЦОД-метрики (c-000044) (status: current)

## Entities

- [[Тихонов-Илья]] (c-000269) — разработчик БЛ спринта самоприсоединения к реф. программе: метод инфо о программе (2д) + метод автоподключения (3д) (status: current)
- [[Кулешов-Дмитрий]] (c-000270) — frontend спринта самоприсоединения: страница `partners.saby.ru/<ИД>/accept`, компонент автоподключения, редирект из диалога регистрации (status: current)
- [[Тимошенко А.А.]] — инженер-программист 2+, Тензор; BL loyalty/price-formation, SabyBank RKO Referral, DWC-промокоды (status: current)
- [[Свешников-Андрей]] (c-000048) — менеджер проекта 2+, Тензор; проект-менеджер рефералки/SabyBank RKO, со-ответственный за реф. сеть на бою (status: current)
- [[Михель-Витольд]] (c-000226) — со-ответственный (с Свешниковым) за реф. сеть на бою и тестовых; участвует в проектировании UI истории изменений (status: current)
- [[Лебедева-Наталья]] (c-000231) — разработчик; реализует UI истории корешка (кнопка в карточке/ховере), потребитель `ReferralProgram.GetHistoryList` (status: current)
- [[Земцова-Анастасия]] (c-000205) — тестировщик (QA), Тензор; реферальная программа/SabyBank RKO — миграция на корешки, перенос программ, включение фич (merged from «Настя-QA») (status: current)
- [[Самарина-Ирина]] (c-000233) — проект-менеджер, Тензор; SabyBank RKO Referral совместно со Свешниковым А. (status: current)
- [[Садомов-А.А.]] (c-000277) — автор S3modToGraphviz, визуализация зависимостей БЛ-модулей (status: stub)
- [[Tensor-Company]] — Тензор: федеральный IT-холдинг, Saby/СБИС, 4.5M+ клиентов, №1 ЭДО в России (status: current)
- [[Мусохранов-Андрей-Владиславович]] — руководитель направления 2+, Система лояльности + Транспорт ВИС (c-000036) (status: current)
- [[Ютман-Элина]] — разработчик, ответственная за систему бонусов PriceFormation.Online; итеративная загрузка (c-000147) (status: current)
- [[Федько-Юрий-Сергеевич]] — руководитель направления 2, Система лояльности; интеграции UDS/PremimBonus/iikoCard (c-000037) (status: current)
- [[Алябушев-Александр-Александрович]] — ведущий разработчик 3+, Акции и бонусы / механика скидок (backend) (c-000038) (status: current)
- [[Омельяненко-Егор-Анатольевич]] — ведущий разработчик 3+, Дисконтные карты / лояльность на продаже (backend); руководитель Тимошенко А.А. (c-000039) (status: current)
- [[Курников-Михаил-Сергеевич]] — ведущий разработчик 3+, Система лояльности (frontend); цены, бонусные программы, очереди задач (c-000040) (status: current)
- [[Дюднева-Светлана-Андреевна]] — ведущий тестировщик 3+, QA Система лояльности; куратор Маренин И. (c-000041) (status: current)
- [[Чумакин-Андрей-Андреевич]] — ведущий разработчик 2, Транспорт ВИС; 10M+ RPS, маркировка, маркетплейсы (c-000042) (status: current)
- [[Черных-Константин-Евгеньевич]] (c-000257) — менеджер проекта «Перевод дизайна дисконтных карт на конструктор»; владелец карточки проекта, автор сверки «план vs смета» (status: current)
- [[Куимова-Наталья-Владимировна]] (c-000258) — инженер-тестировщик 1, ответственный функциональный тестировщик проекта «Дизайн ДК на конструкторе»; держит концептуальный план тестирования (status: current)
- [[Andrej Karpathy]] — AI researcher, creator of the LLM Wiki pattern, former Tesla AI director (status: developing)
- [[ReferralProgram-Module]] — partner referral system in PriceFormation.Online; leads, rewards, stats, SabyBank extension (status: current)
- [[Ar9av-obsidian-wiki]] — multi-agent compatible LLM Wiki plugin; delta tracking manifest (status: current)
- [[Nexus-claudesidian-mcp]] — native Obsidian plugin + MCP bridge; workspace memory, task management (status: current)
- [[ballred-obsidian-claude-pkm]] — goal cascade PKM; auto-commit hooks, /adopt command (status: current)
- [[rvk7895-llm-knowledge-bases]] — 3-depth query system, Marp slides, parallel deep research (status: current)
- [[kepano-obsidian-skills]] — official skills from Obsidian creator; defuddle, obsidian-bases (status: current)
- [[Claudian-YishenTu]] — native Obsidian plugin embedding Claude Code; plan mode, @mention (status: current)
- [[Claude SEO]] — open-source SEO intelligence tool built on Claude Code; semantic clustering, SERP analysis (status: evergreen)

---

## Sources

- [[zvonok-loyalty-external-license-rework-recording-12]] — выбор клиента и регистрация Premium Bonus: почему пересматривают сценарии и что решили по двум пунктам плана.

- [[graphviz-bl-dependency-viz-2026-08-10]] (c-000275) — 2026-08-10 | внутренний пост: визуализация зависимостей БЛ-модулей через Graphviz (S3modToGraphviz), кейс Cadres→ЗиК→SalaryCore | 2 pages created, 1 updated
- [[referral-program-part2-attachments-2026-08-06]] (c-000271) — 2026-08-06 | 14 вложений карточки проекта «Реферальная программа (2 часть)» | 9 concepts + 2 entities created; 3 документа — пустые шаблоны (status: current)
- [[retail-presto-offline-dev-2025]] — 2026-06-11 | 2 docs: инструкция по разработке в офлайне + диалог о подмене модулей | 1 concept created (c-000074) (status: current)
- [[loyalty-vis-org-2026-05-26]] — 2026-05-26 | пasted text: оргструктура «Система лояльности + Транспорт ВИС» | 9 pages created (c-000036..c-000045)
- [[tensor-company-docs-2026-04-12]] — 2026-04-12 | 4 docs: company culture, principles, rules, glossary | 3 pages created
- [[messaging-middleware-2026-04-12]] — 2026-04-12 | 5 docs: RabbitMQ + STOMP + async/server buses + request-broker | 5 pages created
- [[parameters-service-2026-04-12]] — 2026-04-12 | 4 docs: parameters service + declarative + API + constants | 2 pages created
- [[storage-services-2026-04-12]] — 2026-04-12 | 5 docs: SabyDisk + FileStorage + file-transfer + хранение | 4 pages created
- [[wasaby-list-advanced-2026-04-14]] — 2026-04-14 | 10 docs: Wasaby BL list advanced patterns | 1 page created, 1 updated
- [[loyalty-react-migration-2026-04-14]] — 2026-04-14 | 3 docs: цель, ТЗ, план работ проекта перевода лояльности на React | 2 pages created
- [[recruitment-referral-2026-07-21]] (c-000200) — 2026-07-21 | 2 docs: ТЗ + план работ проекта «Приведи друга» (реферальная система в подборе персонала) | 3 concept pages created
- [[at-coverage-referral-deals-2026-04-12]] — 2026-04-12 | 2 docs: план работ + ТЗ проекта АТ-покрытия | 1 page created
- [[wasaby-bl-docs-2026-04-10]] — 2026-04-10 | 37 Wasaby BL Framework docs | 6 pages created
- [[external-loyalty-2026-04-10]] — 2026-04-10 | 6 External Loyalty docs (UDS/PB/iiko) | 3 pages created, 1 updated
- [[markup-subsystem-2026-04-10]] — 2026-04-10 | 4 Наценка docs from raw/ | 1 page created, 1 updated
- [[prompts-subsystem-2026-04-10]] — 2026-04-10 | 4 Подсказки docs from raw/ | 1 page created, 1 updated
- [[sabybank-rko-referral-2026-04-10]] — 2026-04-10 | 4 SabyBank RKO docs from raw/ | 1 page created
- [[wasaby-db-access-2026-04-10]] — 2026-04-10 | 5 Wasaby DB docs from raw/ | 1 page created
- [[claude-obsidian-ecosystem-research]] — 2026-04-08 | web research across 16+ repos | 8 wiki pages created
- [[price-formation-docs-2026-04-10]] — 2026-04-10 | 12 docs from price-formation/docs/ | 8 wiki pages created
- [[loyalty-knowledge-base-2026-04-10]] — 2026-04-10 | 6 docs from raw/ | 6 wiki pages created
- [[bonus-subsystem-2026-04-10]] — 2026-04-10 | 6 Бонусы docs from raw/ | 3 pages created, 1 updated
- [[discount-cards-batch-2026-04-10]] — 2026-04-10 | 10 docs from raw/ | 7 pages created, 3 updated
- [[promocodes-referral-deals-2026-04-10]] — 2026-04-10 | 12 docs from raw/ | 3 pages created, 2 updated
- [[акции-subsystem-2026-04-10]] — 2026-04-10 | 5 Акции docs from raw/ | 4 pages created
- [[lrs-docs-2026-04-10]] — 2026-04-10 | 4 LRS docs from raw/ | 1 page created
- [[loyalty-sale-profiles-2026-04-10]] — 2026-04-10 | 4 docs: loyalty-on-sale + profiles service | 2 pages created
- [[loyalty-desktop-broker-migration-2026-04-10]] — 2026-04-10 | 3 docs: project + TZ + WIP notes | 1 page created
- [[franchise-api-2026-04-10]] — 2026-04-10 | franchise contract API docs
- [[franchise-loyalty-2026-04-10]] — 2026-04-10 | franchise loyalty system docs
- [[franchise-sabynet-2026-04-10]] — 2026-04-10 | franchise SabyNet subsystem docs
- [[loyalty-franchise-algorithms-2026-04-10]] — 2026-04-10 | franchise loyalty algorithms
- [[loyalty-db-franchise-2026-04-10]] — 2026-04-10 | loyalty DB franchise schema docs
- [[sync-broker-deep-dive-2026-04-10]] — 2026-04-10 | sync broker deep-dive docs
- [[report-prefetch-conceptual-2026-04-13]] — 2026-04-13 | report-prefetch conceptual overview
- [[report-prefetch-db-schema-2026-04-13]] — 2026-04-13 | report-prefetch DB schema
- [[report-prefetch-service-2026-04-13]] — 2026-04-13 | report-prefetch service internals
- [[report-prefetch-subsystems-2026-04-13]] — 2026-04-13 | report-prefetch subsystems
- [[saby-naming-guide-2026-04-12]] — 2026-04-12 | official Saby product naming rules
- [[saby-products-lineup-2026-04-12]] — 2026-04-12 | full Saby product catalog
- [[tensor-techdoc-standards-2026-04-12]] — 2026-04-12 | Tensor tech doc standards
- [[kb-oformlenie-dokumentacii-2026-10-01]] — 2026-10-01 | БЗ «Оформление документации»: регламент проверки ТД, шаблон «Алгоритмы и процессы», Best Practice
- [[sovechanie-fedko-omelyanenko-timoshenko-importdc-doc-2026-10-01]] — 2026-10-01 | вторая сдача ТД импорта и экспорта ДК Федько: схема без UML, таблица полей, вопросы о второй карте и ограничениях
- [[sovechanie-fedko-omelyanenko-timoshenko-exportdc-doc-2026-10-22]] — 2026-10-22 | третья сдача Федько: экспорт ДК принят, кроме баланса бонусов; ключ лимита без аккаунта признан ошибкой; удаление типа карты и синхронизация в офлайн (Омельяненко)
- [[zvonok-musohranov-omelyanenko-timoshenko-2026-10-29]] — 2026-10-29 | Мусохранов (сомнения о чтении лида через маркетинг) и Омельяненко (10 замечаний к ТД экспорта ДК перед сдачей)
- [[wasaby-infra-2026-04-12]] — 2026-04-12 | Wasaby infrastructure docs
- [[tests-new-readme-2026-04-11]] — 2026-04-11 | test framework README
- [[zvonok-offer-bug-zlateks-2026-04-13]] — 2026-04-13 | Zlateks offer bug investigation
- [[zvonok-zlateks-followup-2026-04-14]] — 2026-04-14 | Zlateks follow-up analysis
- [[linter-project-2026-05-18]] — 2026-05-18 | SonarQube+СТАН linter project docs
- [[sabyget-docs-2026-05-18]] — 2026-05-18 | 10 docs: SabyGet product + subsystems + data architecture | 3 pages created
- [[sbis-access-request-2026-05-19]] — 2026-05-19 | 2 docs: API запросов доступа + Поддержка | 1 page created
- [[saby-api-docs-2026-05-21]] — 2026-05-21 | Saby API Docs: аутентификация и задачи (СБИС.СписокЗадач, error codes)
- [[sbis-api-sbis-mcp-2026-05-21]] — 2026-05-21 | SBIS API reference для sbis-mcp: методы, форматы, протокол
- [[sbis-jsonrpc-protocol-format]] — формат протокола JSON-RPC (wasaby.Backend)
- [[saby-api-docs-objects-2026-05-21]] — 2026-05-21 | 6 docs: Документ + Навигация + протокол + типы данных + строки | 3 pages created
- [[wasaby-sharedfuture-2026-05-22]] — 2026-05-22 | параллельные удалённые запросы: Shared Future, FutureInvoke, ParallelTasks
- [[sveshnikov-stub-creation-thoughts-2026-05-28]] — 2026-05-28 | мысли Свешникова: создание корешков и реферальные сценарии
- [[wasaby-cross-client-call-2026-06-04]] — 2026-06-04 | Форум wasaby.Backend: вызов БЛ-метода под другим клиентом+юзером без петли; AuthByClientAndUserId vs CreateMultitenantEndpointByClientId | 1 page created, 1 updated
- [[wasaby-bl-call-loop-user-switch-2026-06-04]] — 2026-06-04 | SBIS Forum: петля вызовов при смене пользователя, одном ClientID; CreateMultitenantEndpointByClientId как решение | 1 page created
- [[wasaby-bl-call-loop-setpool-2026-07-22]] — 2025-06-23 (ingest 2026-07-22) | SBIS Forum (Лемешко): корневой тред кластера «петля вызовов»; служебный пул (SetPool) не решает, канон — CreateMultitenantEndpointByClientId (c-000201)
- [[wasaby-bl-call-loop-setpool-ext-registration-2026-07-22]] — 2025-07-08 (ingest 2026-07-22) | SBIS Forum (Тимошенко): ext-registration→ext-registration под другим ClientID; TenantContext не спасает от петли, TenantContext не нужен с CreateMultitenantEndpointByClientId (c-000202)
- [[sbis-plan-june-2026]] — 2026-06-09 | SBIS план работ «Система лояльности» июнь 2026: 19 пунктов, 37.3ч; SabyBank RKO Referral, корешки, DWC внедрение, удаление фич | 1 page created
- [[wasaby-bl-async-invoke-2026-06-11]] — 2026-06-11 | Sync/async BL call API: EndPoint, Invoke/AsyncInvoke, delivery guarantees, callbacks, Huge Payload | 1 page created
- Batch 2026-07-31 | 15 диалогов SBIS: `for_program` в истории корешков, GetCRMThemeId проверен, MoveToAgentGroup/INN-КПП/GetPartnerList-статистика сданы, entity-merge Земцова | 14 source + 5 concept + 1 entity created, 8 pages updated — см. [[sources/_index]] §«batch 2026-07-31» и [[log]]

---

## Questions

- [[ReferralProgram-History-Migration-Feasibility]] — задача №07012946: раздельная история офферов по реф. сетям задним числом не мигрируется — у сервиса История нет API правки существующих событий, а переигрывание событий искажает дату/автора; рабочий путь — фильтрация на чтении по списку ID офферов сети, без изменения хранения (status: developing)
- [[entity-sp-deletion-order-2026-06-15]] — price-formation: удаление фичи entity_sp до 100% раскатки ломало ДК-диалог; откат в июне, повторное удаление 2026-07-30 (только backend-часть, 35 файлов) после стабилизации на стороне другой команды (status: resolved)
- [[ReferralProgram-CRMThemeId-By-Referral-Code]] (c-000212) — задача №07164990 (проект «Авторегистрация для Alfa ID и СберБизнес»): метод «реф. код партнёра → CRMThemeId»; реализован в 26.4200, проверен Красавиным М. «на схеме тензора» 2026-07-31 (status: resolved)
- [[How does the LLM Wiki pattern work]] — how the pattern works and why it outperforms RAG at human scale (status: developing)
- [[ReferralStub-Stats-Index-Questions]] — корешки: нужен ли фильтр по `ТипСвязи` при подсчёте всех статусов; покрытие индексами (карта+EffectiveDate), «жирный» индекс по `ТипСвязи` (status: open)

---

## Comparisons

- [[Wiki vs RAG]] — when to use a wiki knowledge base versus RAG; verdict: wiki wins at <1000 pages
- [[claude-obsidian-ecosystem]] — feature matrix of 16+ Claude+Obsidian projects; where claude-obsidian wins and gaps

---

## Indexes

- [[concepts/_index]] — all concept pages by domain
- [[entities/_index]] — all entity pages
- [[sources/_index]] — all ingested sources

## Domains

- [[domains/price-formation/_index]] — loyalty and price formation system for SBIS/Saby platform; Wasaby backend, referral programs, sync

---

## Folds

- [[fold-k4-from-2026-05-21-to-2026-06-05-n16]] — k4 fold of 16 entries (2026-05-21 to 2026-06-05): ReferralProgram stub BL, Wasaby multitenancy, DWC Card migration, org structure
- [[fold-k4-from-2026-04-13-to-2026-05-18-n16]] — k4 fold of 16 entries (2026-04-13 to 2026-05-18): DWC migration, bug fixes, Wasaby/linter ingests
- [[fold-k3-from-2026-04-23-to-2026-04-24-n8]] — k3 fold of 8 entries (2026-04-23 to 2026-04-24)

---

## Canvases

- [[main]] — main vault canvas overview
- [[welcome]] — getting started visual guide
- [[youtube-explainer]] — visual explainer for presentations
- [[claude-obsidian-presentation]] — presentation canvas (standalone)
- [[Bonus-Clients-Stale-Balance-10283259]] — №10283259, 26.6100: сбой подтверждён и на бою логами 17.11: из 3480 аккаунтов создано 205 задач, затем пропуск 13201221 и завершение всего запуска с 200 OK; UUID 01a1e696-c17b-7525-87d7-da122ccaf0e0. Передать факты владельцу СДК; связь с 5366 ещё не доказана, клиентская БД сейчас недоступна (status: developing)

- [[ReferralStub-Status-Comment-History-10283786]] — №10283786, 26.5134: устранено повторение названия статуса в истории; коммит e9e23c1db0, новый MR https://online.sbis.ru/opendoc.html?guid=01a1c9a7-57e1-70c3-9c23-39aeb04eea66&client=3; 51 тест OK; 4804 теста, errors=1, skipped=107; TestRefreshLicense.test_1 падает с bseSYNTAX_ERROR: подзапрос во FROM должен иметь псевдоним; связь с правкой не проверена, baseline без фикса не запускался (status: testing) 11.11: замечание бота о локали не подтверждено, ответ в MR; код без изменений.

- [[Bonus-SaleTotals-Zero-Price-Return-11054160]] — №11054160, 26.6100: исправлен учет нулевых возвратов; коммит 1af366607d, MR !153831–!153836, документ 01a1bfc5; 18 тестов OK, общий online с одной ERROR RefreshLicense (status: testing)
- [[Bonus-SaleTotals-Credit-Return-07173677]] — №07173677, 27.1100: возврат неоплаченного кредита не попадает в «списано» шапки реестра Бонусы/Покупки; июльская первопричина (отбор возвратов по знаку TotalPrice) устранена в сентябре, но правило возвратов другое — ждём решения по модели итогов (status: analyzing)

- [[LoyaltyLicense-CheckForSalePointList-Options-08189837]] — №08189837, 26.6100: Options.LicenseType и LicenseDispatcher; коммит 8f5add1c85, MR СБИС [01a1e8a1], GitLab !154601–!154606; 21 целевой тест OK, полный online красный, нужна пересборка и синхронная поставка фронта (status: developing)

- [[ReferralPartner-SameName-INN-KPP-11162540]] — №11162540, 26.6100: 18.11 по ревью SQL поиска удалён, реквизиты из member_list; amend e1c625590c запушен в прежний MR; 77 тестов OK, общий online — таймаут 600 с без итогов (status: developing)


## 2026-11-17 — №11164628

[[LoyaltyWidgets-Missing-Period-11164628]] — №11164628
- [[Bonus-Revenue-Widget-Registry-Mismatch-09291283]] — №09291283, 27.1100: виджет «Доля выручки» ≠ итог выручки реестра Бонусы/Клиенты; три известные причины (безымянные ДК №04228789, период заказа, возвраты), своего дефекта нет — ждёт решения: связать с №04228789 или закрыть (status: analyzing)

- [[PromoCode-License-Purchase-Count-111712254]] — №111712254, 26.6100: количество новых лицензий при долге исправлено; коммит 0799b99099 запушен, MR СБИС [01a1eae7], GitLab !154670–!154675; локальные тесты пропущены по решению пользователя, внешний CI pending (status: testing)

- [[SabyGet-Franchisee-Bonus-Widget-Description-110512550]] — №110512550, 26.6100: доброска в online и СДК; логи 26.11: 210 Б доходят до обеих точек, но online отдаёт общий текст. SELECT на test-online подтвердил: «10%» активна и без ограничения срока, но не привязана к типу карты №2 ни у владельца, ни у партнёра. Когда изменилась настройка, не установлено; откат не вернёт связь (status: developing)
- [[SabyGet-Franchisee-Bonus-Widget-Compatibility-1128680]] — №1128680, 26.6102: партнёр на 51XX, владелец на 61XX. Откат СДК запушен: b9c1ba6f3. Онлайн не меняли. test-core-and-service: 1234 теста, 1 пропуск, без падений. Доброска не создана, стенд не проверен. (status: developing) Соседний вызов Bonus.ReadSettings локально убран по ревью !28345; второй откат запушен отдельным коммитом 1a9b03dce. Возврат правок: GetDescription — №110512550; ReadSettings — №1128632.

- [[PromoCode-Design-Title-Logo-Missing-11122177]] — №11122177, 26.6213: фикс Title при создании шаблона промокода, MR СБИС создан (ветка 26.6213/bugfix/aatimoshenko/11122177), ждёт проверки; логотипа у ТП нет в источнике (status: developing)
- [[PromoCode-Design-Tab-Old-Design-11121561]] — №11121561, перенесена в 6211: вкладка Дизайн нового промокода рисуется брендбуком (в Create нет SiteId). 02.12 по ленте MR (Матюшев, Ютман) — вариант Б: под фичей Create не отдаёт ThemeData. Ветка 26.6211/bugfix/aatimoshenko/11121561, коммит e951f76f0f (после ревьюбота) запушен, ветка подставляется в MR 01a23152, тесты зелёные (8/8, красный без фикса, регресс OK); фронт (Config.ts createRecord) должен доработать Ютман. Ждём фронт Ютман, проверять вместе. (status: developing)
- [[Promotion-Sale-List-Stamps-In-Common-Registry-12167452]] — №12167452, веха 27.1100: продажи только со штампиками видны в общем реестре акций и итогах; условие по Stamps в get_sale_list/get_sale_totals/fill_sale_totals не учитывает выбранную акцию. Оценка без ИИ ~1,5 дня. (status: analyzing)
- [[Claude-Code-WSL-French-Proxy]] — Claude Code в Ubuntu WSL 2 через французский прокси 78.24.248.211:3128: установлен 2.1.333, SHA-256 сверен, клиент не запускался; изоляция проверена (status: developing)
- [[ReferralProgram-GetLead-NotPartnerLead-05184093]] — №05184093: GetLead пишет ошибку при смене/пустом источнике сделки; предложено warning + убрать GetLeadByPartner из создания заявки
- [[ReferralLead-CreateLead-NoSalesSources-12039290]] — №12039290: номер и дата сделки при создании реферальной заявки без SourcesSales.GetLeadInfoV2, убрать GetLeadByPartner
