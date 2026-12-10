# Розділ 2. Проєктування архітектури системи

Розділ містить модель архітектури ParkOver за C4 Model (рівні 1–3) у вигляді коду Mermaid.js, рішення, зафіксовані в Architecture Decision Records, схему даних, API-контракт, алгоритми критичних вузлів і звіт інтеграційного аудиту. Посилання на вимоги ведуть до специфікації [srs.md](srs.md) (SRS v1.1, ISO/IEC/IEEE 29148); рішення — у каталозі [adr/](adr/); контракт OpenAPI — у файлі [api/openapi.yaml](api/openapi.yaml).

Зміст:
- [2.1. Контекстне та контейнерне моделювання системи](#21-контекстне-та-контейнерне-моделювання-системи-c4-model): [рівень 1 (System Context)](#diagram-level1), [рівень 2 (Container)](#diagram-level2)
- [2.2. Компонентне моделювання критичного сервісу системи](#22-компонентне-моделювання-критичного-сервісу-системи): [рівень 3 (Component), Occupancy Service](#diagram-level3)
- [2.3. Документування архітектурних рішень](#23-документування-архітектурних-рішень-architecture-decision-records)
- [2.4. Проєктування та документування моделей даних](#24-проєктування-та-документування-моделей-даних): схема даних v0.2.7 (PostgreSQL 18 + PostGIS 3.6, Redis 8.x), діаграми ER у Mermaid.js, [перевірка DDL](#перевірка-ddl-на-postgresql-18)
- [2.5. Специфікація міжсервісних контрактів (API Contracts)](#25-специфікація-міжсервісних-контрактів-api-contracts): ParkOver Public API v0.5.4, файл [api/openapi.yaml](api/openapi.yaml)
- [2.6. Моделювання логіки критичних вузлів системи](#26-моделювання-логіки-критичних-вузлів-системи): [алгоритм 1](#алгоритм-1-сага-бронювання-й-оплати-booking-service-payment-service), [алгоритм 2](#алгоритм-2-обробка-callback-liqpay-і-звірка-платежу-payment-service-наслідки-повернення-booking-service), [алгоритм 3](#алгоритм-3-скасування-бронювання-з-поверненням-booking-service--payment-service), [алгоритм 4](#алгоритм-4-сага-погашення-боргу-окремим-платежем-booking-service)
- [2.7. Інтеграційний аудит та верифікація цілісності доменів](#27-інтеграційний-аудит-та-верифікація-цілісності-доменів): [Production Readiness Report](#production-readiness-report), [беклог розділу 3](#беклог-розділу-3)

## 2.1. Контекстне та контейнерне моделювання системи (C4 Model)

<a id="diagram-level1"></a>

```mermaid
---
title: "C4 Level 1 (System Context)"
config:
  layout: elk
  elk:
    nodePlacementStrategy: NETWORK_SIMPLEX
  flowchart:
    curve: linear
    nodeSpacing: 60
    rankSpacing: 110
    wrappingWidth: 160
---
flowchart TB
  sensors["<b>Мережа датчиків</b><br>[External System]<br><br>Програмний симулятор IoT-датчиків зайнятості місць"]
  admin["<b>Адміністратор</b><br>[Person]<br><br>Керує майданчиками, користувачами, ролями, довідниками, промокодами; переглядає журнал аудиту"]
  operator["<b>Оператор майданчика</b><br>[Person]<br><br>Адмініструє власні майданчики, тарифи й датчики, переглядає зайнятість"]
  driver["<b>Водій</b><br>[Person]<br><br>Шукає й бронює місця, оплачує, керує сесією, надсилає спостереження, використовує бонуси, керує згодами"]
  parkover["<b>ParkOver</b><br>[Software System]<br><br>Хмароорієнтована подієво-керована платформа управління міським паркуванням"]
  ors["<b>OpenRouteService</b><br>[External System]<br><br>Розрахунок маршрутів, профіль driving-car"]
  tiles["<b>Постачальник векторних плиток</b><br>[External System]<br><br>Картографічна підкладка на даних OpenStreetMap"]
  email["<b>Поштовий сервер</b><br>[External System]<br><br>Приймає листи за SMTP submission"]
  liqpay["<b>LiqPay</b><br>[External System]<br><br>Платіжний шлюз, режим sandbox"]
  push["<b>Push-сервіси браузерів</b><br>[External System]<br><br>FCM, Mozilla Autopush, Apple Push"]

  driver -->|"Шукає й бронює місця, керує сесією,<br>надсилає спостереження<br>[HTTPS, WSS]"| parkover
  parkover -->|"Запитує маршрут<br>[HTTPS, REST, JSON]"| ors
  parkover -->|"Завантажує плитки мапи<br>[HTTPS; MVT]"| tiles
  parkover -->|"Надсилає листи підтвердження<br>й відновлення доступу<br>[SMTP / STARTTLS :587]"| email
  parkover -->|"Створює платіж, запитує статус,<br>ініціює повернення<br>[HTTPS POST: data + signature]"| liqpay
  liqpay -->|"Надсилає результат платежу<br>[HTTPS POST callback:<br>data + signature]"| parkover
  parkover -->|"Надсилає push-повідомлення<br>для пристрою водія<br>[Web Push: HTTPS, VAPID]"| push
  driver -->|"Вводить дані картки<br>на сторінці оплати<br>[HTTPS]"| liqpay
  operator -->|"Керує майданчиками, тарифами,<br>датчиками; переглядає зайнятість<br>[HTTPS, WSS]"| parkover
  admin -->|"Керує ролями, довідниками,<br>промокодами; переглядає аудит<br>[HTTPS]"| parkover
  parkover ~~~ liqpay
  sensors -->|"Публікує стан місця, heartbeat<br>[MQTT 5.0, QoS 1 / TLS :8883]"| parkover

  classDef person fill:#08427B,stroke:#073B6F,color:#ffffff
  classDef system fill:#1168BD,stroke:#0B4884,color:#ffffff
  classDef external fill:#999999,stroke:#6B6B6B,color:#ffffff
  class driver,operator,admin person
  class parkover system
  class sensors,ors,tiles,email,liqpay,push external
  linkStyle default stroke:#707070,stroke-width:1.5px
```

Нормативний рисунок (mermaid-cli 11.16.0, той самий код): [c4-level1-context.png](img/c4-level1-context.png).

### Опис діаграми рівня 1 (System Context)

Діаграма показує систему ParkOver як єдиний блок, трьох користувачів системи і шість зовнішніх систем, з якими вона взаємодіє. Позначення: темно-синій — особа [Person], синій — система, що проєктується [Software System], сірий — зовнішня система [External System]. На кожній стрілці вказано дію і протокол у квадратних дужках; напрям стрілки — від ініціатора взаємодії.

#### Актори та зовнішні системи

| Елемент | Тип | Роль у системі | Вимоги SRS |
| --- | --- | --- | --- |
| Водій | Person | Шукає й бронює місця, оплачує, керує паркувальною сесією, надсилає спостереження, використовує бонуси, керує згодами на обробку персональних даних | 1.2; MAP, BKG, SES, PAY, LOY, ACC |
| Оператор майданчика | Person | Адмініструє власні майданчики, тарифи й датчики, переглядає зайнятість | 1.2; ADM, [OCC.14](srs.md#srs-fun-occ-14) |
| Адміністратор | Person | Керує майданчиками, користувачами, ролями, довідниками, промокодами; переглядає журнал аудиту | 1.2; [ACC.05](srs.md#srs-fun-acc-05), [ACC.11](srs.md#srs-fun-acc-11), [ADM.06](srs.md#srs-fun-adm-06), [LOY.03](srs.md#srs-fun-loy-03) |
| Мережа датчиків | External System | Програмний симулятор IoT-датчиків: публікує стан місця і heartbeat | 1.3; [OCC.01](srs.md#srs-fun-occ-01)–[OCC.04](srs.md#srs-fun-occ-04) |
| LiqPay | External System | Платіжний шлюз у режимі sandbox; реквізити карток вводяться лише на його сторінці | 1.3; PAY, [PDP-05](srs.md#srs-nfr-pdp-05) |
| OpenRouteService | External System | Розрахунок маршруту, профіль `driving-car` | 1.3; [MAP.08](srs.md#srs-fun-map-08) |
| Постачальник векторних плиток | External System | Картографічна підкладка на даних OpenStreetMap | 1.3; [MAP.11](srs.md#srs-fun-map-11) |
| Push-сервіси браузерів | External System | Доставка Web Push на пристрій водія (FCM, Mozilla Autopush, Apple Push) | 1.3; [SES.04](srs.md#srs-fun-ses-04), NTF |
| Поштовий сервер | External System | Приймає листи підтвердження адреси й відновлення доступу за SMTP submission | [ACC.01](srs.md#srs-fun-acc-01), [ACC.04](srs.md#srs-fun-acc-04) |

#### Зв'язки

| Від → До | Взаємодія | Протокол |
| --- | --- | --- |
| Водій → ParkOver | Пошук і бронювання місць, керування сесією, спостереження; отримання змін стану в реальному часі | HTTPS; WSS (SignalR) |
| Оператор → ParkOver | Керування майданчиками, тарифами, датчиками; перегляд зайнятості | HTTPS; WSS |
| Адміністратор → ParkOver | Керування ролями, довідниками, промокодами; перегляд журналу аудиту | HTTPS |
| Мережа датчиків → ParkOver | Публікація стану місця і heartbeat | MQTT 5.0, QoS 1, TLS, порт 8883 |
| ParkOver → LiqPay | Створення платежу, запит статусу, повернення коштів | HTTPS POST (`data`  • `signature`) |
| LiqPay → ParkOver | Результат платежу (callback) | HTTPS POST (`data`  • `signature`) |
| Водій → LiqPay | Введення даних картки на сторінці оплати | HTTPS |
| ParkOver → OpenRouteService | Запит маршруту | HTTPS, REST, JSON |
| ParkOver → Постачальник плиток | Завантаження плиток мапи | HTTPS; MVT |
| ParkOver → Push-сервіси | Push-повідомлення для пристрою водія | Web Push: HTTPS, VAPID |
| ParkOver → Поштовий сервер | Листи підтвердження й відновлення доступу | SMTP, STARTTLS, порт 587 |

<a id="diagram-level2"></a>

```mermaid
---
title: "C4 Level 2 (Container Diagram)"
config:
  layout: elk
  elk:
    nodePlacementStrategy: NETWORK_SIMPLEX
  flowchart:
    curve: linear
    nodeSpacing: 45
    rankSpacing: 110
    wrappingWidth: 140
---
flowchart LR
  sensors["<b>Мережа датчиків</b><br>[External System]"]
  subgraph actors[" "]
    direction TB
    admin["<b>Адміністратор</b><br>[Person]"]
    operator["<b>Оператор майданчика</b><br>[Person]"]
    driver["<b>Водій</b><br>[Person]"]
  end

  subgraph parkover["ParkOver [Software System]"]
    pwa["<b>PWA</b><br>[Container: React, TypeScript, MapLibre GL JS]<br>Мапа, бронювання, кабінети"]
    gw["<b>API Gateway</b><br>[Container: ASP.NET Core 10, YARP]<br>Єдиний HTTP-вхід"]
    subgraph g_identity[" "]
      direction LR
      identity["<b>Identity Service</b><br>[Container: ASP.NET Core 10, OpenIddict, Wolverine]<br>OIDC, ролі, згоди, аудит"]
      dbi[("<b>identity, audit</b><br>[Container: PostgreSQL schema]")]
    end
    subgraph g_catalog[" "]
      direction LR
      catalog["<b>Parking Catalog Service</b><br>[Container: ASP.NET Core 10, Wolverine]<br>Майданчики, тарифи, маршрути"]
      dbc[("<b>catalog</b><br>[Container: PostgreSQL schema, PostGIS]")]
    end
    subgraph g_occupancy[" "]
      direction LR
      occupancy["<b>Occupancy Service</b><br>[Container: ASP.NET Core 10, SignalR, Wolverine]<br>Стан місць, спостереження"]
      dbo[("<b>occupancy</b><br>[Container: PostgreSQL schema, PostGIS]")]
    end
    subgraph g_booking[" "]
      direction LR
      booking["<b>Booking Service</b><br>[Container: ASP.NET Core 10, Wolverine]<br>Бронювання, сесії, заборгованість, сага, push"]
      dbb[("<b>booking</b><br>[Container: PostgreSQL schema, btree_gist]")]
    end
    subgraph g_payment[" "]
      direction LR
      payment["<b>Payment Service</b><br>[Container: ASP.NET Core 10, Wolverine]<br>Платежі, повернення"]
      dbp[("<b>payment</b><br>[Container: PostgreSQL schema]")]
    end
    subgraph g_loyalty[" "]
      direction LR
      loyalty["<b>Loyalty Service</b><br>[Container: ASP.NET Core 10, Wolverine]<br>Пільги, бонусні бали"]
      dbl[("<b>loyalty</b><br>[Container: PostgreSQL schema]")]
    end
    obs["<b>Спостережуваність</b><br>[Container: OpenTelemetry Collector, Jaeger v2, Prometheus, Grafana]"]
    rabbit["<b>Брокер повідомлень</b><br>[Container: RabbitMQ 4.4.x, MQTT Plugin]"]
    redis[("<b>Redis</b><br>[Container: Redis 8.x]")]
  end

  tiles["<b>Постачальник плиток</b><br>[External System]"]
  ors["<b>OpenRouteService</b><br>[External System]"]
  email["<b>Поштовий сервер</b><br>[External System]"]
  kv["<b>Azure Key Vault</b><br>[External System]"]
  push["<b>Push-сервіси</b><br>[External System]"]
  liqpay["<b>LiqPay</b><br>[External System]"]

  driver -->|"Шукає, бронює, керує сесією [HTTPS]"| pwa
  operator -->|"Керує майданчиками й датчиками [HTTPS]"| pwa
  admin -->|"Керує ролями, переглядає аудит [HTTPS]"| pwa
  driver -->|"Оплачує на сторінці LiqPay [HTTPS]"| liqpay
  sensors -->|"Стан місць → Occupancy<br>[MQTT 5.0 / TLS :8883]"| rabbit

  pwa -->|"Статичні файли, виклики API<br>[HTTPS, REST]"| gw
  pwa -->|"Зміни стану<br>[SignalR, WSS]"| gw
  pwa -->|"Плитки [HTTPS]"| tiles
  liqpay -->|"Callback [HTTPS POST]"| gw

  gw -->|"OIDC, профіль [HTTPS]"| identity
  gw -->|"Пошук, тарифи [HTTPS, REST]"| catalog
  gw -->|"Спостереження [HTTPS, REST]"| occupancy
  gw -->|"Проксіює з'єднання SignalR [WSS]"| occupancy
  gw -->|"Бронювання, сесії,<br>підписки Web Push [HTTPS, REST]"| booking
  gw -->|"Платежі, callback [HTTPS]"| payment
  gw -->|"Бали [HTTPS, REST]"| loyalty
  gw -->|"Ліміти [RESP3 / TLS]"| redis
  gw -->|"Траси, метрики, журнали<br>Gateway [OTLP / gRPC]"| obs

  booking -->|"Пільги [HTTPS, REST]"| loyalty
  identity -->|"Надсилає листи<br>[SMTP / STARTTLS :587]"| email
  identity -->|"Підписує JWT, шифрує номерні знаки<br>[HTTPS, Managed Identity]"| kv
  catalog -->|"Маршрут [HTTPS, REST]"| ors
  booking -->|"Push для PWA водія [Web Push, VAPID]"| push
  payment -->|"Створює платіж, запитує статус,<br>ініціює повернення [HTTPS POST]"| liqpay
  occupancy -->|"Облікові дані датчиків [HTTPS]"| rabbit

  identity -->|"Реєстрація, згоди, видалення даних →<br>Loyalty, Occupancy, Booking, Payment<br>[AMQP 0-9-1 / TLS]"| rabbit
  catalog -->|"Зміни майданчиків, тарифів →<br>Occupancy, Booking; аудит → Identity<br>[AMQP 0-9-1 / TLS]"| rabbit
  occupancy -->|"Стан місць → Booking; спостереження → Loyalty;<br>конфлікти, аудит → Identity [AMQP 0-9-1 / TLS]"| rabbit
  booking -->|"Команди саги → Payment, Loyalty;<br>бронювання, сесії → Occupancy;<br>аудит → Identity [AMQP 0-9-1 / TLS]"| rabbit
  payment -->|"Результати платежів → Booking;<br>аудит → Identity [AMQP 0-9-1 / TLS]"| rabbit
  loyalty -->|"Результати пільг і балів → Booking<br>[AMQP 0-9-1 / TLS]"| rabbit

  identity -->|"Читає й записує [PostgreSQL / TLS]"| dbi
  catalog -->|"Читає й записує [PostgreSQL / TLS]"| dbc
  occupancy -->|"Читає й записує [PostgreSQL / TLS]"| dbo
  booking -->|"Читає й записує [PostgreSQL / TLS]"| dbb
  payment -->|"Читає й записує [PostgreSQL / TLS]"| dbp
  loyalty -->|"Читає й записує [PostgreSQL / TLS]"| dbl
  catalog -->|"Кеш [RESP3 / TLS]"| redis
  occupancy -->|"Модель читання [RESP3 / TLS]"| redis

  payment ~~~ liqpay

  classDef person fill:#08427B,stroke:#073B6F,color:#ffffff
  classDef container fill:#438DD5,stroke:#3C7FC0,color:#ffffff
  classDef external fill:#999999,stroke:#6B6B6B,color:#ffffff
  class driver,operator,admin person
  class pwa,gw,identity,catalog,occupancy,booking,payment,loyalty,rabbit,redis,obs container
  class dbi,dbc,dbo,dbb,dbp,dbl container
  class sensors,tiles,ors,email,kv,push,liqpay external
  style parkover fill:none,stroke:#444444,stroke-width:1px,stroke-dasharray:6 4,color:#444444
  style g_identity fill:none,stroke:none
  style g_catalog fill:none,stroke:none
  style g_occupancy fill:none,stroke:none
  style g_booking fill:none,stroke:none
  style g_payment fill:none,stroke:none
  style g_loyalty fill:none,stroke:none
  style actors fill:none,stroke:none
  linkStyle default stroke:#707070,stroke-width:1.2px
```

Нормативний рисунок (mermaid-cli 11.16.0, той самий код): [c4-level2-container.png](img/c4-level2-container.png).

### Опис діаграми рівня 2 (Container)

Діаграма розкриває систему ParkOver (пунктирна межа) на окремо розгорнуті контейнери: клієнтський застосунок, API Gateway, шість сервісів ASP.NET Core, схеми PostgreSQL, брокер повідомлень, Redis і стек спостережуваності. Позначення ті самі, що на рівні 1; блакитний — контейнер [Container]. Кожна схема БД розміщена поруч зі своїм сервісом (Database per Service, [SRS-CON-02](srs.md#srs-con-02)).

#### Контейнери

| Контейнер | Технологія | Відповідальність | Вимоги SRS |
| --- | --- | --- | --- |
| PWA | React, TypeScript, MapLibre GL JS | Мапа, бронювання, сесії, кабінети оператора й адміністратора | MAP, [SES.02](srs.md#srs-fun-ses-02), [NTF.01](srs.md#srs-fun-ntf-01)–[NTF.02](srs.md#srs-fun-ntf-02) |
| API Gateway | `ASP.NET` Core 10, YARP | Єдиний HTTP-вхід: маршрутизація, перевірка JWT, обмеження частоти запитів (лічильники в Redis), роздача статичних файлів PWA, приймання callback LiqPay | [SEC-05](srs.md#srs-nfr-sec-05), [SEC-06](srs.md#srs-nfr-sec-06), [SEC-10](srs.md#srs-nfr-sec-10) |
| Identity Service | `ASP.NET` Core 10, OpenIddict, Wolverine | OpenID Connect, passkey, ролі, згоди, експорт і видалення персональних даних, журнал аудиту | ACC, [ADM.06](srs.md#srs-fun-adm-06), [SEC-14](srs.md#srs-nfr-sec-14) |
| Parking Catalog Service | `ASP.NET` Core 10, Wolverine | Майданчики, місця, тарифи, геопошук, маршрути | [ADM.01](srs.md#srs-fun-adm-01)–[ADM.03](srs.md#srs-fun-adm-03), [MAP.01](srs.md#srs-fun-map-01)–[MAP.02](srs.md#srs-fun-map-02), [MAP.08](srs.md#srs-fun-map-08) |
| Occupancy Service | `ASP.NET` Core 10, SignalR, Wolverine | Приймання телеметрії, стан місць, спостереження, облікові дані датчиків, розсилка змін через SignalR | OCC, [ADM.04](srs.md#srs-fun-adm-04)–[ADM.05](srs.md#srs-fun-adm-05), [MAP.05](srs.md#srs-fun-map-05) |
| Booking Service | `ASP.NET` Core 10, Wolverine | Бронювання, паркувальні сесії, заборгованість, оркестрація саги, push-сповіщення | BKG, SES, SAG, [NTF.03](srs.md#srs-fun-ntf-03) |
| Payment Service | `ASP.NET` Core 10, Wolverine | Платежі LiqPay, звірка статусів, повернення коштів | PAY |
| Loyalty Service | `ASP.NET` Core 10, Wolverine | Пільги, промокоди, бонусні бали, сторнування | LOY |
| Схеми PostgreSQL: identity + audit, catalog, occupancy, booking, payment, loyalty | PostgreSQL; PostGIS (catalog, occupancy); `btree_gist` (booking) | Власна схема й обліковий запис БД для кожного сервісу; схема `audit` — лише права INSERT і SELECT | [CON-02](srs.md#srs-con-02), [CON-03](srs.md#srs-con-03), [SEC-14](srs.md#srs-nfr-sec-14) |
| Брокер повідомлень | RabbitMQ 4.4.x, MQTT Plugin | Приймання телеметрії датчиків (MQTT); доменні події й команди саги між сервісами (AMQP 0-9-1); обґрунтування вибору — [ADR-001](adr/0001-choice-of-technology.md) | [CON-04](srs.md#srs-con-04), [REL-07](srs.md#srs-nfr-rel-07), [REL-11](srs.md#srs-nfr-rel-11) |
| Redis | Redis 8.x | Лічильники обмеження частоти, кеш довідникових даних каталогу, модель читання зайнятості, SignalR backplane | [CON-05](srs.md#srs-con-05), [SEC-10](srs.md#srs-nfr-sec-10), [PERF-04](srs.md#srs-nfr-perf-04) |
| Спостережуваність | OpenTelemetry Collector, Jaeger v2, Prometheus, Grafana | Приймання трас, метрик і журналів від усіх контейнерів, панелі моніторингу, правила сповіщень | [OBS-01](srs.md#srs-nfr-obs-01)–[OBS-04](srs.md#srs-nfr-obs-04) |

Зовнішні системи — ті самі, що на рівні 1, а також Azure Key Vault (секрети, ключі підпису JWT і шифрування номерних знаків, сертифікат брокера MQTT; [SEC-05](srs.md#srs-nfr-sec-05), [SEC-08](srs.md#srs-nfr-sec-08), [SEC-09](srs.md#srs-nfr-sec-09), [CON-06](srs.md#srs-con-06)).

#### Синхронні зв'язки

| Від → До | Взаємодія | Протокол |
| --- | --- | --- |
| Актори → PWA | Робота з інтерфейсом (мета взаємодії вказана на стрілці) | HTTPS |
| PWA → API Gateway | Завантаження статичних файлів; виклики API `/v1` з Bearer JWT | HTTPS, REST, JSON |
| PWA → API Gateway | Отримання змін стану місць | SignalR, WSS |
| PWA → Постачальник плиток | Плитки мапи | HTTPS |
| Водій → LiqPay | Оплата на сторінці LiqPay | HTTPS |
| LiqPay → API Gateway | Callback з результатом платежу | HTTPS POST |
| API Gateway → Identity | OIDC (authorize, token), профіль, згоди, ролі | HTTPS |
| API Gateway → Catalog | Геопошук, картки майданчиків, тарифи, маршрути | HTTPS, REST |
| API Gateway → Occupancy | Спостереження, датчики; проксіювання з'єднань SignalR | HTTPS, REST; WSS |
| API Gateway → Booking | Бронювання, сесії, підписки Web Push | HTTPS, REST |
| API Gateway → Payment | Платежі, callback LiqPay | HTTPS |
| API Gateway → Loyalty | Баланс балів, промокоди | HTTPS, REST |
| API Gateway → Redis | Лічильники обмеження частоти | RESP3, TLS |
| API Gateway → Спостережуваність | Траси, метрики, журнали | OTLP / gRPC |
| Booking → Loyalty | Розрахунок пільг і ліміту балів до ініціювання платежу (client credentials) | HTTPS, REST |
| Identity → Поштовий сервер | Листи підтвердження й відновлення доступу, сповіщення оператора | SMTP, STARTTLS, порт 587 |
| Identity → Azure Key Vault | Підпис JWT (ES256), шифрування номерних знаків | HTTPS, Managed Identity |
| Catalog → OpenRouteService | Запит маршруту | HTTPS, REST |
| Booking → Push-сервіси | Push-повідомлення для PWA водія | Web Push, VAPID |
| Payment → LiqPay | Створення платежу, запит статусу, повернення | HTTPS POST |
| Occupancy → Брокер | Створення й видалення облікових записів датчиків і прав на топік | HTTPS, Management API |
| Сервіс → своя схема БД | Читання й запис | PostgreSQL, TLS |
| Catalog → Redis; Occupancy → Redis | Кеш каталогу; модель читання, backplane | RESP3, TLS |

#### Асинхронні взаємодії через брокер (AMQP 0-9-1)

Брокер показано одним вузлом: методичка обмежує результат двома діаграмами, тому окремий вигляд для потоків подій не використано. Підпис кожної стрілки «сервіс → брокер» перелічує, що сервіс публікує і кому; стрілка спрямована до брокера, бо з'єднання з ним відкриває сервіс. Публікація — через transactional outbox, споживання — через inbox ([SRS-NFR-REL-07](srs.md#srs-nfr-rel-07)). Назви повідомлень критичного сценарію (Booking, Payment, Loyalty) узгоджено з каталогом внутрішніх повідомлень у контракті (підрозділ 2.5); решта назв орієнтовні. Канонічні схеми визначає специфікація AsyncAPI 3.0.

| Виробник → споживач | Повідомлення | Вимоги SRS |
| --- | --- | --- |
| Мережа датчиків → Occupancy | Стан місця, heartbeat (MQTT; Occupancy споживає з `amq.topic`, ключ `sensors.*.state`) | [OCC.01](srs.md#srs-fun-occ-01)–[OCC.04](srs.md#srs-fun-occ-04) |
| Catalog → Occupancy, Booking | LotChanged, TariffVersionCreated | [OCC.05](srs.md#srs-fun-occ-05), [BKG.01](srs.md#srs-fun-bkg-01), [BKG.04](srs.md#srs-fun-bkg-04) |
| Booking → Payment | Команди CreatePayment, CancelPayment, RefundRequested | [SAG.01](srs.md#srs-fun-sag-01), [SAG.04](srs.md#srs-fun-sag-04), [SAG.05](srs.md#srs-fun-sag-05) |
| Payment → Booking | PaymentCreated, PaymentSucceeded, PaymentFailed, PaymentReversed | [SAG.01](srs.md#srs-fun-sag-01)–[SAG.05](srs.md#srs-fun-sag-05) |
| Booking → Loyalty | Команди ReserveBenefits, ReleaseBenefits, CommitPoints, ReturnLoyalty | [SAG.01](srs.md#srs-fun-sag-01), [SAG.02](srs.md#srs-fun-sag-02), [LOY.07](srs.md#srs-fun-loy-07) |
| Loyalty → Booking | BenefitsReserved, BenefitsRejected, PointsCommitted, PointsCommitFailed | [SAG.01](srs.md#srs-fun-sag-01) |
| Booking → Occupancy | BookingConfirmed, BookingCancelled, SessionStarted, SessionEnded | [OCC.05](srs.md#srs-fun-occ-05), [OCC.12](srs.md#srs-fun-occ-12), [OCC.14](srs.md#srs-fun-occ-14) |
| Occupancy → Booking | SpotStateChanged | [SES.05](srs.md#srs-fun-ses-05), [SES.06](srs.md#srs-fun-ses-06), [SES.08](srs.md#srs-fun-ses-08) |
| Occupancy → Loyalty | ObservationConfirmed | [LOY.04](srs.md#srs-fun-loy-04) |
| Occupancy → Identity | SensorSessionConflict (Identity надсилає оператору лист) | [OCC.14](srs.md#srs-fun-occ-14) |
| Identity → Loyalty, Occupancy, Booking, Payment | UserRegistered, ConsentChanged, SubjectErasureRequested | [LOY.01](srs.md#srs-fun-loy-01), [ACC.07](srs.md#srs-fun-acc-07), [ACC.10](srs.md#srs-fun-acc-10), [PDP-04](srs.md#srs-nfr-pdp-04) |
| Identity → Booking | VehicleRegistered, VehicleRemoved (репліка автомобілів для перевірки під час бронювання) | [BKG.01](srs.md#srs-fun-bkg-01) |
| Catalog, Occupancy, Booking, Payment → Identity | AuditEvent; від Booking і Payment також NotifyOperator (Identity надсилає оператору лист) | [SEC-14](srs.md#srs-nfr-sec-14), [ADM.06](srs.md#srs-fun-adm-06) |

#### Наскрізні залежності

Щоб не дублювати однакові стрілки, на діаграмі показано по одному представницькому зв'язку; решта контейнерів взаємодіє так само:

- усі сервіси й API Gateway отримують ключі JWKS від Identity і перевіряють `aud` токена; сервіси автентифікуються один перед одним токеном client credentials ([SEC-05](srs.md#srs-nfr-sec-05), [SEC-06](srs.md#srs-nfr-sec-06));
- усі контейнери експортують траси, метрики й журнали в колектор OpenTelemetry за OTLP / gRPC; журнали Serilog містять `trace_id`; параметр `access_token` маскується в журналах і атрибутах трас ([OBS-01](srs.md#srs-nfr-obs-01)–[OBS-03](srs.md#srs-nfr-obs-03));
- усі сервіси читають свої секрети з Azure Key Vault через Managed Identity ([SEC-09](srs.md#srs-nfr-sec-09)).

#### Інфраструктура і середовища

- **PostgreSQL.** Шість схем розміщено в одному екземплярі Azure Database for PostgreSQL Flexible Server (B1MS) у демонстраційному середовищі й в одному контейнері PostgreSQL у локальному. Це спільна точка відмови і спільний ліміт 35 користувацьких з'єднань: 6 сервісів × 1 репліка × 5 з'єднань ([SRS-PAR-46](srs.md#srs-par-46)) + 5 для міграцій = 35, тобто запасу немає ([SRS-NFR-REL-06](srs.md#srs-nfr-rel-06); прийнятий ризик).
- **Брокер.** Окремі віртуальні хости: `sensors` — лише MQTT від датчиків (`amq.topic`, публікація в `sensors.{id}.#`); `app` — доменні події й команди саги. Компрометація облікових даних датчика не дає доступу до черг сервісів.
- **Пошта.** У локальному й демонстраційному середовищах роль поштового сервера виконує Mailpit (ліцензія MIT): листи перехоплюються й не доставляються назовні.

#### Безпека адміністративних інтерфейсів і платежів

- **Адміністративні вебінтерфейси** (Grafana, Jaeger UI, Mailpit, RabbitMQ Management) не мають власного зовнішнього ingress: доступ — лише всередині середовища або через маршрут API Gateway з роллю «адміністратор»; у Mailpit увімкнено автентифікацію вебінтерфейсу, бо він показує листи з одноразовими посиланнями відновлення доступу.
- **Права Occupancy на брокері.** Для керування обліковими записами датчиків Occupancy використовує окремий обліковий запис RabbitMQ з адміністративним тегом; його секрет зберігається в Key Vault і доступний лише Occupancy; кожна видача й відкликання облікових даних датчика генерує подію аудиту. Ризик широких прав на брокері прийнято для демонстраційного середовища.
- **Форма оплати LiqPay.** Параметри `data` і `signature` формує Payment Service; PWA лише відправляє підписану форму на сторінку LiqPay; політика CSP (`form-action`) дозволяє домен LiqPay. Реквізити карток платформа не отримує ([SRS-NFR-PDP-05](srs.md#srs-nfr-pdp-05)).

#### Обмеження відображення

Діаграми задано кодом Mermaid з розкладкою ELK (`layout: elk`). Вбудовані рендерери (GitHub, Notion) можуть розкладати блоки інакше, ніж mermaid-cli, а рендерер без підтримки ELK застосовує стандартну розкладку dagre, і схема стає менш читабельною. Нормативним рисунком для пояснювальної записки є PNG, отриманий mermaid-cli 11.16.0 з того самого коду (посилання під кожною діаграмою).

## 2.2. Компонентне моделювання критичного сервісу системи

<a id="diagram-level3"></a>

```mermaid
---
title: "C4 Level 3 (Component Diagram)"
config:
  layout: elk
  elk:
    nodePlacementStrategy: NETWORK_SIMPLEX
  flowchart:
    curve: linear
    nodeSpacing: 40
    rankSpacing: 80
    wrappingWidth: 160
---
flowchart TB
  gw["<b>API Gateway</b><br>[Container: ASP.NET Core 10, YARP]"]

  subgraph occ["Occupancy Service [Container: ASP.NET Core 10, SignalR, Wolverine]"]
    subgraph inbound["Вхідний шар"]
      direction LR
      exh["<b>Global Exception Handler</b><br>[Component: ExceptionHandlerMiddleware, IExceptionHandler]<br>Problem Details, RFC 9457; конфлікт версій → 409"]
      auth["<b>Authentication & RBAC</b><br>[Component: JwtBearer, політики ролей]<br>JWT, ролі водія, оператора, адміністратора"]
      val["<b>Request Validation Filter</b><br>[Component: WolverineFx.Http.FluentValidation middleware]"]
      qryEp["<b>OccupancyQueryEndpoint</b><br>[Component: WolverineFx.Http]"]
      obsEp["<b>ObservationsEndpoint</b><br>[Component: WolverineFx.Http]<br>[Transactional]: commit і outbox — Wolverine"]
      senEp["<b>SensorsEndpoint</b><br>[Component: WolverineFx.Http]<br>[Transactional]: commit і outbox — Wolverine"]
      hub["<b>OccupancyHub</b><br>[Component: SignalR Hub, IHubFilter]<br>Групи геокомірок; фільтр: винятки, аргументи, ліміт груп"]
      handlers["<b>Wolverine Handlers</b><br>[Component: Wolverine handlers, scheduled messages]<br>Датчики, Catalog, Booking, Identity, SpotStateChanged, команди брокера; heartbeat, звірка, строки зберігання; durable inbox"]
    end

    subgraph app["Шар застосунку"]
      direction LR
      query["<b>OccupancyQueryService</b><br>[Component: C#]<br>Знімок майданчика з версією"]
      obsSvc["<b>ObservationService</b><br>[Component: C#]<br>Геозона, вага, довіра, оцінка зони"]
      prov["<b>SensorProvisioningService</b><br>[Component: C#]<br>Реєстрація й відкликання датчика, перевірка власника"]
      ingest["<b>TelemetryIngestionService</b><br>[Component: C#]<br>Схема, ліміт датчика, карантин"]
      catSync["<b>CatalogSyncService</b><br>[Component: C#]<br>Репліка: майданчики, місця, геометрія, власник"]
      spot["<b>SpotStateService</b><br>[Component: C#]<br>Стан місця, звірка конфліктів"]
      priv["<b>PrivacyService</b><br>[Component: C#]<br>Згоди, видалення, агрегація"]
      proj["<b>ReadModelProjector</b><br>[Component: C#]<br>Проєкція за версією місця, відновлення"]
      bcast["<b>ChangeBroadcaster</b><br>[Component: C#]<br>Агрегація змін: вікно 500 мс, ≤ 2 повідомлення/с на групу"]
    end

    domain["<b>Domain</b><br>[Component: C#, без залежностей]<br>Spot (Aggregate Root, автомат станів), Sensor, Observation; Strategy: вага, довіра"]

    subgraph infra["Шар інфраструктури"]
      direction LR
      rtpub["<b>SignalR Publisher</b><br>[Component: IHubContext&lt;OccupancyHub, IOccupancyClient&gt;]<br>реалізує IRealtimePublisher"]
      rstore["<b>Redis Store</b><br>[Component: StackExchange.Redis]<br>реалізує IReadModelReader, IReadModelWriter (Lua, запис за версією), IRateLimiter"]
      persist["<b>Persistence & Outbox</b><br>[Component: EF Core, NetTopologySuite, Wolverine outbox]<br>реалізує репозиторії; commit і outbox — транзакційний middleware Wolverine"]
      badmin["<b>BrokerUserAdminClient</b><br>[Component: HttpClient, Microsoft.Extensions.Http.Resilience]<br>реалізує IBrokerUserAdmin"]
      secrets["<b>Secrets Provider</b><br>[Component: Key Vault configuration provider]<br>Постачає секрети в IConfiguration під час запуску"]
      otelc["<b>Telemetry & Logging</b><br>[Component: OpenTelemetry SDK, Serilog]<br>Використовується всіма компонентами: ILogger, ActivitySource, Meter"]
    end
  end

  identity["<b>Identity Service</b><br>[Container: ASP.NET Core 10, OpenIddict]"]
  redis[("<b>Redis</b><br>[Container: Redis 8.x]")]
  db[("<b>occupancy</b><br>[Container: PostgreSQL schema, PostGIS]")]
  rabbit["<b>Брокер повідомлень</b><br>[Container: RabbitMQ 4.4.x, MQTT Plugin]"]
  kv["<b>Azure Key Vault</b><br>[External System]"]
  otel["<b>Спостережуваність</b><br>[Container: OpenTelemetry Collector, Jaeger v2, Prometheus, Grafana]"]

  gw -->|"Проксіює REST-запити<br>й з'єднання SignalR [HTTPS; WSS]"| exh
  exh -->|"Передає запит; при винятку —<br>Problem Details [порядок конвеєра ASP.NET Core]"| auth
  auth -->|"Відкриває з'єднання SignalR<br>[порядок конвеєра ASP.NET Core]"| hub
  auth -->|"Запит з перевіреним токеном<br>і роллю [middleware Wolverine HTTP]"| val
  val -->|"Передає перевірений запит<br>[middleware Wolverine HTTP]"| qryEp
  val -->|"Передає перевірений DTO<br>[middleware Wolverine HTTP]"| obsEp
  val -->|"Передає перевірений DTO<br>[middleware Wolverine HTTP]"| senEp

  qryEp -->|"Запитує знімок майданчика<br>[IOccupancyQuery]"| query
  obsEp -->|"Подає спостереження<br>[IObservationService]"| obsSvc
  senEp -->|"Реєструє, відкликає датчик<br>[ISensorProvisioning]"| prov
  handlers -->|"Передає повідомлення датчика<br>[ITelemetryIngestion]"| ingest
  handlers -->|"Зміни майданчиків і місць<br>[ICatalogSync]"| catSync
  handlers -->|"Бронювання, сесії, тайм-аут<br>heartbeat, звірка [ISpotStateService]"| spot
  handlers -->|"Відкликання згоди, видалення,<br>строки зберігання [IPrivacyService]"| priv
  handlers -->|"SpotStateChanged після commit<br>[локальна durable-черга Wolverine]"| proj

  ingest -->|"Передає прийняте значення<br>датчика [ISpotStateService]"| spot
  obsSvc -->|"Передає нову оцінку<br>зони [ISpotStateService]"| spot
  proj -->|"Повідомляє про застосовану<br>зміну [IChangeNotifier, Observer]"| bcast
  bcast -->|"Надсилає агреговані зміни<br>[IRealtimePublisher]"| rtpub
  rtpub -->|"Розсилає клієнтам групи<br>геокомірки [IHubContext]"| hub

  spot -->|"Змінює стан за таблицею<br>[доменний метод]"| domain
  obsSvc -->|"Обчислює вагу й довіру<br>[доменний метод]"| domain
  prov -->|"Реєструє, відкликає<br>[Sensor.Register / Revoke]"| domain
  ingest -->|"Перевіряє (boot_id, seq)<br>і годинник [Sensor.Accept]"| domain

  query -->|"Читає модель<br>[IReadModelReader]"| rstore
  proj -->|"Атомарно записує модель<br>за версією [IReadModelWriter]"| rstore
  obsSvc -->|"Перевіряє ліміт водія<br>[IRateLimiter]"| rstore
  ingest -->|"Перевіряє частоту датчика<br>[IRateLimiter]"| rstore
  priv -->|"Видаляє ключі водія<br>[IRateLimiter]"| rstore
  proj -->|"Відновлює модель з БД<br>[ISpotRepository]"| persist
  obsSvc -->|"Спостереження; геометрія майданчика<br>[IObservationRepository, ILotGeometryReader]"| persist
  prov -->|"Датчик (очікує), власник; команда<br>брокеру в outbox [ISensorRepository, ILotOwnershipReader]"| persist
  ingest -->|"Зберігає Sensor<br>[ISensorRepository]"| persist
  catSync -->|"Зберігає репліку<br>[ILotReplicaRepository]"| persist
  spot -->|"Стан і доменні події<br>[ISpotRepository]"| persist
  priv -->|"Видаляє й агрегує спостереження<br>[IObservationRepository]"| persist
  handlers -->|"Створює, видаляє користувача брокера<br>(команди з outbox) [IBrokerUserAdmin]"| badmin

  auth -->|"Отримує ключі перевірки<br>JWT [HTTPS, JWKS]"| identity
  handlers -->|"Споживає стан датчиків<br>і події сервісів [AMQP 0-9-1 / TLS]"| rabbit
  rstore -->|"Читає й записує<br>[RESP3 / TLS]"| redis
  rtpub -->|"Backplane SignalR, Pub/Sub<br>[RESP3 / TLS]"| redis
  persist -->|"Читає й записує; outbox, inbox<br>[PostgreSQL / TLS]"| db
  persist -->|"Публікує події з outbox<br>[AMQP 0-9-1 / TLS]"| rabbit
  badmin -->|"Керує користувачами датчиків<br>[HTTPS, Management API]"| rabbit
  secrets -->|"Читає секрети<br>[HTTPS, Managed Identity]"| kv
  otelc -->|"Експортує траси, метрики,<br>журнали [OTLP / gRPC]"| otel

  classDef component fill:#85BBF0,stroke:#5D82A8,color:#000000
  classDef container fill:#438DD5,stroke:#3C7FC0,color:#ffffff
  classDef external fill:#999999,stroke:#6B6B6B,color:#ffffff
  class exh,auth,val,qryEp,obsEp,senEp,hub,handlers component
  class query,obsSvc,prov,ingest,catSync,spot,priv,proj,bcast,domain component
  class rtpub,rstore,persist,badmin,secrets,otelc component
  class gw,identity,db,redis,rabbit,otel container
  class kv external
  style occ fill:none,stroke:#444444,stroke-width:1px,stroke-dasharray:6 4,color:#444444
  style inbound fill:none,stroke:#9AA5B1,stroke-width:1px,stroke-dasharray:2 3,color:#444444
  style app fill:none,stroke:#9AA5B1,stroke-width:1px,stroke-dasharray:2 3,color:#444444
  style infra fill:none,stroke:#9AA5B1,stroke-width:1px,stroke-dasharray:2 3,color:#444444
  linkStyle default stroke:#9A9A9A,stroke-width:1.2px
  linkStyle 10,12,15,20,23,27,32,34,38 stroke:#E69F00,stroke-width:2.4px
  linkStyle 5,8,16,21,26,30 stroke:#0072B2,stroke-width:2.4px
  linkStyle 6,9,22,31,36,43 stroke:#8E44AD,stroke-width:2.4px
  linkStyle 2,14,17,18,19,25,40 stroke:#009E73,stroke-width:2.4px
  linkStyle 4,7,24 stroke:#D62728,stroke-width:2.4px
  linkStyle 37,44,45 stroke:#9A9A9A,stroke-width:1px,stroke-dasharray:4 3
```

Нормативний рисунок (mermaid-cli 11.16.0, той самий код): [c4-level3-component-occupancy.png](img/c4-level3-component-occupancy.png).

### Опис діаграми рівня 3 (Component)

Для декомпозиції обрано Occupancy Service — найнавантаженіший сервіс системи. Він приймає телеметрію 5 000 датчиків, визначає стан місць за кількома джерелами, оцінює зайнятість за спостереженнями водіїв, розсилає зміни 2 000 клієнтам у реальному часі і керує обліковими даними датчиків. Йому належать вимоги з високим технічним ризиком [SRS-NFR-PERF-03](srs.md#srs-nfr-perf-03) і [SRS-FUN-OCC.06](srs.md#srs-fun-occ-06)–[OCC.07](srs.md#srs-fun-occ-07).

Компоненти розкладено за шарами Clean Architecture: вхідний шар (адаптери HTTP, SignalR і повідомлень), шар застосунку (сценарії), домен (агрегати й правила без залежностей від інфраструктури), шар інфраструктури (реалізації портів). Контролери й обробники не звертаються до сховищ напряму: кожен виклик проходить через сервіс застосунку.

#### Позначення

- Світло-блакитний (`#85BBF0`) — компонент Occupancy Service; синій (`#438DD5`) — інший контейнер ParkOver; сірий (`#999999`) — зовнішня система.
- Пунктирна рамка — межа контейнера Occupancy Service; дрібний пунктир — межа шару.
- Стрілка показує напрям виклику під час виконання. Напрям залежності під час компіляції для портів протилежний: інтерфейси `I*` оголошено в проєкті Application, проєкт Infrastructure посилається на Application і реалізує ці інтерфейси.
- У квадратних дужках на стрілці — інтерфейс (порт), механізм або мережевий протокол; у мітці блоку — тип елемента й технологія.
- Колір лінії позначає основний потік (див. «Основні потоки»): помаранчевий (`#E69F00`) — телеметрія датчика; синій (`#0072B2`) — спостереження водія; фіолетовий (`#8E44AD`) — реєстрація й відкликання датчика; зелений (`#009E73`) — оновлення моделі читання й розсилка змін клієнтам; червоний (`#D62728`) — запит знімка майданчика. Тонка сіра лінія — інші зв'язки (конвеєр запиту, репліка Catalog, приватність, сховища); сірий пунктир — наскрізні залежності (ключі JWKS, секрети, експорт телеметрії).

#### Компоненти

| Шар | Компонент | Технологія | Відповідальність | Вимоги SRS |
| --- | --- | --- | --- | --- |
| Вхідний | Global Exception Handler | ExceptionHandlerMiddleware, IExceptionHandler | Перетворює винятки на Problem Details (RFC 9457); `DbUpdateConcurrencyException` → HTTP 409; записує помилку в журнал і трасу | Конвенції SRS, [REL-03](srs.md#srs-nfr-rel-03) |
| Вхідний | Authentication & RBAC | JwtBearer, політики ролей | Перевіряє JWT (ES256, `iss`, `aud`, `exp`, ключі JWKS від Identity) і роль; відповідність «ендпоінт → політика» — у розділі «Безпека» | [SEC-05](srs.md#srs-nfr-sec-05), [SEC-06](srs.md#srs-nfr-sec-06) |
| Вхідний | Request Validation Filter | WolverineFx.Http.FluentValidation middleware | Перевіряє DTO до виклику ендпоінта; помилка → HTTP 400, Problem Details; зайві поля JSON відхиляються (`JsonUnmappedMemberHandling.Disallow`) | [OCC.09](srs.md#srs-fun-occ-09) |
| Вхідний | OccupancyQueryEndpoint | WolverineFx.Http | Знімок стану майданчика для мапи й після перепідключення клієнта | [MAP.07](srs.md#srs-fun-map-07), [REL-04](srs.md#srs-nfr-rel-04) |
| Вхідний | ObservationsEndpoint | WolverineFx.Http, `[Transactional]` | Приймає спостереження водія | [OCC.08](srs.md#srs-fun-occ-08)–[OCC.10](srs.md#srs-fun-occ-10) |
| Вхідний | SensorsEndpoint | WolverineFx.Http, `[Transactional]` | Реєстрація й відкликання датчика оператором | [ADM.04](srs.md#srs-fun-adm-04)–[ADM.05](srs.md#srs-fun-adm-05) |
| Вхідний | OccupancyHub | SignalR Hub, IHubFilter | Підписка клієнта на групи геокомірок; фільтр хаба перехоплює винятки, перевіряє формат геокомірки, обмежує кількість груп на з'єднання | [OCC.07](srs.md#srs-fun-occ-07), [MAP.05](srs.md#srs-fun-map-05) |
| Вхідний | Wolverine Handlers | Wolverine handlers, scheduled messages | Обробляє повідомлення датчиків, події Catalog, Booking, Identity, локальну подію SpotStateChanged і команди брокеру; запускає контроль heartbeat, звірку конфліктів і строки зберігання; durable inbox і заплановані повідомлення зберігаються в схемі `occupancy` | [OCC.01](srs.md#srs-fun-occ-01), [OCC.04](srs.md#srs-fun-occ-04), [OCC.14](srs.md#srs-fun-occ-14), [REL-07](srs.md#srs-nfr-rel-07) |
| Застосунок | OccupancyQueryService | C# | Читає знімок майданчика з версією (лише читання) | [MAP.07](srs.md#srs-fun-map-07) |
| Застосунок | ObservationService | C# | Перевіряє геозону й похибку позиції, ліміт водія, обчислює вагу, підтверджує спостереження, оновлює рейтинг довіри й оцінку зони | [OCC.09](srs.md#srs-fun-occ-09)–[OCC.13](srs.md#srs-fun-occ-13), [LOY.04](srs.md#srs-fun-loy-04) |
| Застосунок | SensorProvisioningService | C# | Реєстрація й відкликання датчика з перевіркою власника майданчика; команди брокеру — через outbox | [ADM.04](srs.md#srs-fun-adm-04)–[ADM.05](srs.md#srs-fun-adm-05), [SEC-13](srs.md#srs-nfr-sec-13) |
| Застосунок | TelemetryIngestionService | C# | Перевіряє схему повідомлення й частоту датчика, передає показ в агрегат Sensor; якщо датчик перевищує ліміт довше [SRS-PAR-58](srs.md#srs-par-58) (10 с), переводить його в карантин | [OCC.02](srs.md#srs-fun-occ-02)–[OCC.03](srs.md#srs-fun-occ-03), [SEC-11](srs.md#srs-nfr-sec-11) |
| Застосунок | CatalogSyncService | C# | Підтримує локальну репліку майданчиків, місць, геометрії PostGIS і власника за подіями Catalog | [OCC.05](srs.md#srs-fun-occ-05), [OCC.09](srs.md#srs-fun-occ-09), [ADM.02](srs.md#srs-fun-adm-02) |
| Застосунок | SpotStateService | C# | Змінює стан місця в агрегаті Spot за таблицею станів; звіряє дані датчика з сесіями | [OCC.05](srs.md#srs-fun-occ-05)–[OCC.06](srs.md#srs-fun-occ-06), [OCC.14](srs.md#srs-fun-occ-14) |
| Застосунок | PrivacyService | C# | Припиняє обробку за відкликаною згодою; видаляє спостереження суб'єкта й ключі лімітів; агрегує координати через 30 діб | [ACC.10](srs.md#srs-fun-acc-10), [PDP-02](srs.md#srs-nfr-pdp-02), [PDP-04](srs.md#srs-nfr-pdp-04) |
| Застосунок | ReadModelProjector | C# | Оновлює модель читання після commit за версією місця; відновлює модель з PostgreSQL після перезапуску Redis | [REL-04](srs.md#srs-nfr-rel-04)–[REL-05](srs.md#srs-nfr-rel-05), [PAR-47](srs.md#srs-par-47) |
| Застосунок | ChangeBroadcaster | C# | Агрегує зміни у вікні 500 мс і розсилає їх у групи геокомірок не частіше 2 разів/с на групу | [OCC.06](srs.md#srs-fun-occ-06)–[OCC.07](srs.md#srs-fun-occ-07), [PAR-10](srs.md#srs-par-10)–[PAR-12](srs.md#srs-par-12), [PERF-03](srs.md#srs-nfr-perf-03) |
| Домен | Domain | C#, без залежностей | Агрегати Spot (Aggregate Root, скінченний автомат станів), Sensor (монотонність пари (`boot_id`, `seq`), розходження годинника, статус реєстрації, карантин), Observation; стратегії ваги й довіри (Strategy); Value Objects SpotState, SensorSeq, GeoCell | [OCC.03](srs.md#srs-fun-occ-03)–[OCC.05](srs.md#srs-fun-occ-05), [OCC.11](srs.md#srs-fun-occ-11)–[OCC.13](srs.md#srs-fun-occ-13) |
| Інфраструктура | SignalR Publisher | `IHubContext<OccupancyHub, IOccupancyClient>` | Реалізує порт IRealtimePublisher; надсилає зміни клієнтам групи через хаб; backplane Redis | [OCC.07](srs.md#srs-fun-occ-07), [CON-05](srs.md#srs-con-05) |
| Інфраструктура | Redis Store | StackExchange.Redis | Реалізує IReadModelReader, IReadModelWriter (атомарний запис за версією скриптом Lua) і IRateLimiter | [REL-04](srs.md#srs-nfr-rel-04), [PAR-19](srs.md#srs-par-19), [SEC-11](srs.md#srs-nfr-sec-11) |
| Інфраструктура | Persistence & Outbox | EF Core, Npgsql, NetTopologySuite, Wolverine outbox | Реалізує репозиторії й ILotGeometryReader, ILotOwnershipReader; commit і передачу доменних подій в outbox виконує транзакційний middleware Wolverine | [CON-02](srs.md#srs-con-02), [REL-07](srs.md#srs-nfr-rel-07), [REL-11](srs.md#srs-nfr-rel-11) |
| Інфраструктура | BrokerUserAdminClient | HttpClient, Microsoft.Extensions.Http.Resilience | Реалізує IBrokerUserAdmin: створює й видаляє користувачів датчиків через RabbitMQ Management API | [ADM.04](srs.md#srs-fun-adm-04)–[ADM.05](srs.md#srs-fun-adm-05), [SEC-13](srs.md#srs-nfr-sec-13) |
| Інфраструктура | Secrets Provider | Key Vault configuration provider | Постачає секрети в IConfiguration під час запуску; ротація: пароль PostgreSQL — `NpgsqlDataSourceBuilder.UsePeriodicPasswordProvider`, Redis і RabbitMQ — перезапуск реплік по черзі | [SEC-09](srs.md#srs-nfr-sec-09) |
| Інфраструктура | Telemetry & Logging | OpenTelemetry SDK, Serilog | Використовується всіма компонентами через ILogger, ActivitySource, Meter; експортує траси, метрики й журнали за OTLP | [OBS-01](srs.md#srs-nfr-obs-01)–[OBS-03](srs.md#srs-nfr-obs-03) |

Зовнішні елементи: API Gateway, Identity Service (JWKS), брокер повідомлень, схема `occupancy` (PostgreSQL, PostGIS), Redis, контейнер спостережуваності, Azure Key Vault.

#### Основні потоки

1. **Телеметрія датчика.** Брокер → Wolverine Handlers → TelemetryIngestionService (схема, ліміт частоти) → агрегат Sensor (пара (`boot_id`, `seq`), годинник; перевірка й запис — одним атомарним умовним оновленням) → SpotStateService → агрегат Spot. Стан і подія SpotStateChanged фіксуються в одній транзакції; після commit подія надходить через локальну durable-чергу Wolverine у ReadModelProjector → ChangeBroadcaster → SignalR Publisher → клієнти групи. **Карантин датчика.** Якщо частота повідомлень датчика перевищує ліміт довше [SRS-PAR-58](srs.md#srs-par-58), TelemetryIngestionService переводить агрегат Sensor у стан «карантин» і зберігає його разом із командою DeleteBrokerUser в outbox; далі той самий обробник, що й при ручному відкликанні, видаляє користувача брокера, і брокер розриває з'єднання ([SRS-NFR-SEC-11](srs.md#srs-nfr-sec-11)).
2. **Спостереження водія.** API Gateway → конвеєр (обробник винятків, автентифікація, валідація) → ObservationsEndpoint → ObservationService (геометрія майданчика з репліки, ліміт водія, вага, довіра) → SpotStateService для оцінки зони. ObservationConfirmed публікується через outbox ([LOY.04](srs.md#srs-fun-loy-04)).
3. **Реєстрація й відкликання датчика.** SensorsEndpoint → SensorProvisioningService: перевірка власника майданчика, збереження датчика в стані «очікує» і команди ProvisionBrokerUser в outbox. Ім'я користувача брокера містить номер реєстрації: `sensor-{sensorId}-{generation}`; це ім'я є `sensor_id` у топіку й повідомленнях датчика ([SRS-FUN-OCC.01](srs.md#srs-fun-occ-01)). Обробник команди перевіряє, що датчик досі в стані «очікує», і виконує три ідемпотентні виклики: `PUT /api/users/{name}`, `PUT /api/permissions/sensors/{name}`, `PUT /api/topic-permissions/sensors/{name}`. Датчик стає «активним» лише після успіху всіх трьох; якщо хоч один виклик не вдався, команда повторюється повністю. Після виконання статус перевіряється ще раз: якщо датчик тим часом відкликано, одразу виконується видалення користувача. Відкликання: спершу `Sensor.Revoke()` у БД (телеметрія відкликаного датчика відхиляється одразу), потім команда DeleteBrokerUser через outbox; відповідь 404 вважається успіхом. Заплановане повідомлення Wolverine щодоби звіряє користувачів брокера з префіксом `sensor-` із реєстром і видаляє зайвих із записом AuditEvent.
4. **Знімок для клієнта.** OccupancyQueryEndpoint → OccupancyQueryService → Redis Store. Коли Redis недоступний — HTTP 503, модель відновлюється з PostgreSQL.
5. **Персональні дані.** Події ConsentChanged і SubjectErasureRequested від Identity → PrivacyService: припинення обробки, видалення спостережень і ключів лімітів водія; агрегація координат за розкладом.

#### Транзакції, конкурентність і узгодженість

- Межа транзакції — ендпоінт або обробник Wolverine з атрибутом `[Transactional]`. Єдиний власник commit — транзакційний middleware Wolverine; репозиторії лише реєструють зміни. Агрегати накопичують доменні події, які під час commit потрапляють в outbox. Застосування middleware перевіряється інтеграційним тестом і переглядом згенерованого коду Wolverine.
- Агрегати Spot і Sensor мають оптимістичне блокування (`xmin` як concurrency token Npgsql). Для обробників повідомлень конфлікт повторюється політикою Wolverine; для HTTP-ендпоінтів — HTTP 409 Problem Details, клієнт повторює запит.
- Обробка показу датчика змінює два агрегати (Sensor і Spot) в одній транзакції. Це свідомий виняток із правила «один агрегат на транзакцію»: він зберігає мінімальну затримку для [SRS-NFR-PERF-03](srs.md#srs-nfr-perf-03).
- Модель читання оновлюється лише після commit. Запис у Redis атомарний за версією місця (скрипт Lua): подія з версією, не більшою за збережену, відкидається; так само працює відновлення з БД. Кожне повідомлення клієнту містить версію; клієнт відкидає застарілі версії і після перепідключення запитує знімок через REST.
- Репліка Catalog оновлюється за версією майданчика; подія, що прийшла не за порядком, відкидається. Зміна власника стає чинною в Occupancy із затримкою доставки події ([SRS-NFR-PERF-05](srs.md#srs-nfr-perf-05): p95 ≤ 5 с).

#### Обробка помилок і валідація

- HTTP: Global Exception Handler (Problem Details), FluentValidation як middleware Wolverine HTTP; інтеграційний тест «невалідний DTO → 400, Problem Details». Один механізм валідації — FluentValidation (`AddValidation` не підключається).
- SignalR: фільтр хаба (IHubFilter) — винятки, формат геокомірки, ліміт груп на з'єднання.
- Повідомлення: повтор із паузою для перехідних помилок (БД, Redis, конфлікт версій); невалідна схема повідомлення датчика — одразу в чергу помилок; контракти подій інших сервісів — WolverineFx.FluentValidation; ідемпотентність — durable inbox.
- Npgsql — `EnableRetryOnFailure`; HTTP-клієнт брокера — `AddStandardResilienceHandler` з дозволеними повторами для ідемпотентних PUT і DELETE.

#### Безпека

| Ендпоінт | Політика доступу |
| --- | --- |
| OccupancyQueryEndpoint | Анонімно (публічна мапа) |
| ObservationsEndpoint | Роль «водій» |
| SensorsEndpoint | Оператор — лише для власного майданчика (перевірка в шарі застосунку); адміністратор — без перевірки власника, кожна дія записується в AuditEvent |
| OccupancyHub | Анонімно; лише публічні групи геокомірок |

- Перевірка власника майданчика (ABAC) виконується в SensorProvisioningService через ILotOwnershipReader за даними репліки; ідентифікатор оператора передається в команді з claims токена.
- Групи хаба отримують лише агрегований публічний стан зайнятості. Даних для оператора хаб не розсилає: конфлікти «датчик ↔ сесія» надходять оператору листом через Identity ([OCC.14](srs.md#srs-fun-occ-14)).
- Анонімний хаб: ліміт одночасних з'єднань на IP на API Gateway (значення враховує спільні IP мобільних операторів, CGNAT), `KestrelServerLimits.MaxConcurrentUpgradedConnections` на репліці, ліміт частоти викликів методів хаба. Для клієнтів, що надсилають токен: `JwtBearerEvents.OnMessageReceived` для шляху хаба, `CloseOnAuthenticationExpiration`, маскування `access_token` у журналах сервісу й Gateway.
- Ідентичність датчика: `sensorId` визначається з routing key, прив'язаного до автентифікованого користувача брокера (topic permissions зі змінною `{username}`), а не з тіла повідомлення. Датчикам дозволено публікацію лише в `amq.topic` vhost `sensors`. Пароль MQTT генерується з ентропією ≥ 128 біт, видається один раз; команда брокеру містить лише `password_hash`. Видача й відкликання генерують AuditEvent.
- Права облікового запису керування датчиками на брокері (тег `administrator`) — прийнятий ризик демонстраційного середовища. Компенсація: секрет у Key Vault доступний лише Occupancy; Management API лише з внутрішнього ingress; клієнт приймає лише імена з префіксом `sensor-` і vhost `sensors`; плагін `rabbitmq_event_exchange` публікує події користувачів і дозволів; їх споживає Identity Service (журнал аудиту) за ключами `user.#` і `permission.#` і сповіщає адміністратора про зміни поза vhost `sensors`. Споживач розміщено поза Occupancy, щоб контроль не залежав від компонента, компрометацію якого він виявляє. Альтернативи для цільового профілю (HTTP auth backend з cache backend; X.509 і механізм EXTERNAL) фіксуються в ADR. Дозволи сервісного облікового запису обмежено власними exchange-ами й чергами.
- Персональні дані: TTL для ключів Redis з ідентифікатором водія; маскування ідентифікатора водія й координат у журналах і трасах (`Microsoft.Extensions.Compliance.Redaction`).

#### Спостережуваність і стійкість

- Траси: контекст W3C `traceparent` передається в заголовках AMQP; траса повідомлення датчика починається в обробнику, бо MQTT-повідомлення контексту не містять. Журнали експортуються одним шляхом — провайдером журналювання OpenTelemetry.
- Бізнес-метрики (Meter): затримка прийому телеметрії; кількість відхилених показів за причинами ((`boot_id`, `seq`), годинник, ліміт, карантин); кількість конфліктів «датчик ↔ сесія»; кількість об'єднаних і відкинутих сповіщень ChangeBroadcaster; кількість активних з'єднань SignalR на репліку.
- Перевірки стану: `/health/live` — без зовнішніх залежностей; `/health/ready` — лише PostgreSQL. Redis і RabbitMQ звітують стан Degraded для метрик і сповіщень, але не знімають репліку з балансування.
- Відмова Redis: IRateLimiter переходить на локальний лічильник репліки (fail-open; фактичний ліміт = N × ліміт, де N — кількість реплік); знімок — HTTP 503; модель читання відновлюється з PostgreSQL. Backplane SignalR використовує `ChannelPrefix`; повідомлення, втрачені під час недоступності Redis, клієнт відновлює знімком після перепідключення.
- Ліміт ChangeBroadcaster (≤ 2 повідомлення/с на групу) діє в межах однієї репліки; у демонстраційному середовищі одна репліка, тому [SRS-PAR-11](srs.md#srs-par-11) виконується. У цільовому профілі з N репліками верхня межа — 2N повідомлень/с на групу, тобто [SRS-PAR-11](srs.md#srs-par-11) не виконується. Невідповідність і рішення для цільового профілю (розподілений ліміт на групу в Redis або розподіл обробки SpotStateChanged за геокоміркою) фіксуються в ADR.

#### Розміщення в коді

- Порти `I*` оголошено в проєкті Application; Domain не має залежностей; Infrastructure посилається на Application.
- OccupancyHub, IOccupancyClient і SignalR Publisher розміщено в окремій збірці адаптера доставки (Occupancy.Realtime), на яку посилається хост. Так Infrastructure не посилається на хост, і циклічних посилань між проєктами немає. Рамки шарів на діаграмі позначають роль компонента, а не проєкт: SignalR Publisher показано в шарі інфраструктури як реалізацію порту, хоча фізично він у збірці Occupancy.Realtime.
- PrivacyService видаляє спостереження масово через репозиторій без доменних методів: доменних інваріантів у цій операції немає.

#### Трасування на рівень 2

| Зв'язок L3 | Джерело на L2 |
| --- | --- |
| API Gateway → Global Exception Handler | Ребра `gw → occupancy` (REST і SignalR) |
| Authentication & RBAC → Identity Service (JWKS) | Опис L2, «Наскрізні залежності»: ключі JWKS від Identity |
| Secrets Provider → Azure Key Vault | Опис L2, «Наскрізні залежності»: секрети з Key Vault |
| Telemetry & Logging → Спостережуваність | Опис L2, «Наскрізні залежності»: експорт OTLP |
| Wolverine Handlers, Persistence & Outbox → брокер | Ребро `occupancy → rabbit` [AMQP 0-9-1 / TLS]; таблиця подій опису L2 |
| BrokerUserAdminClient → брокер | Ребро `occupancy → rabbit` «Облікові дані датчиків [HTTPS]» |
| Persistence & Outbox → схема `occupancy` | Ребро `occupancy → dbo` [PostgreSQL / TLS] |
| Redis Store, SignalR Publisher → Redis | Ребро `occupancy → redis`; таблиця контейнерів L2: лічильники, модель читання, SignalR backplane |

## 2.3. Документування архітектурних рішень (Architecture Decision Records)

| ADR | Рішення | Статус | Пов'язані вимоги |
| --- | --- | --- | --- |
| [ADR-001](adr/0001-choice-of-technology.md) | Вибір брокера повідомлень для подієвої взаємодії сервісів і приймання телеметрії датчиків: RabbitMQ 4.4.x з плагіном `rabbitmq_mqtt` як єдиний брокер для локального й демонстраційного середовищ; для цільового профілю — керований RabbitMQ і окремий брокер телеметрії | Approved | [CON-04](srs.md#srs-con-04), [OCC.01](srs.md#srs-fun-occ-01)–[OCC.03](srs.md#srs-fun-occ-03), [PERF-03](srs.md#srs-nfr-perf-03), [PERF-05](srs.md#srs-nfr-perf-05), [REL-05](srs.md#srs-nfr-rel-05), [REL-07](srs.md#srs-nfr-rel-07), [REL-11](srs.md#srs-nfr-rel-11), [SEC-11](srs.md#srs-nfr-sec-11), [SEC-13](srs.md#srs-nfr-sec-13) |

Рішення ADR-001 відображено на діаграмах: вузол «Брокер повідомлень» на [рівні 2](#diagram-level2) і зв'язки Occupancy Service з брокером на [рівні 3](#diagram-level3) (Wolverine Handlers, Persistence & Outbox, BrokerUserAdminClient).

## 2.4. Проєктування та документування моделей даних

Схема даних ParkOver v0.2.7: PostgreSQL 18 + PostGIS 3.6 (шість схем за принципом Database per Service) і Redis 8.x. Діаграми подано кодом Mermaid.js (`erDiagram` для PostgreSQL, `classDiagram` для Redis); нормативні рисунки для пояснювальної записки отримано mermaid-cli 11.16.0. Під кожною схемою — специфікація таблиць, полів, обмежень та індексів. Протокол роботи з ШІ-аудитором — на сторінці [AI Insights](https://app.notion.com/p/3f73690c088c81a0bd2ecf7a63f50f75) (ЛР6 — Завдання 1; зміни v0.2.5–v0.2.7 — ЛР6 — Завдання 4).

**Зміни v0.2.7** (за звітом інтеграційного аудиту, ітерація 2, розділ 2.7; протокол — AI Insights, ЛР6 — Завдання 4):

- `payment.payment_incidents`: новий код `refund_queue_blocked` — черга власних повернень платежу заблокована поверненням з невизначеним результатом; рішення оператор фіксує командою ResolveRefund.
- Перевірка DDL доповнена сценаріями С82–С83.

**Зміни v0.2.6** (за звітом інтеграційного аудиту, ітерація 1, розділ 2.7; протокол — AI Insights, ЛР6 — Завдання 4):

- Нові таблиці: `booking.vehicle_replica` (перевірка `VEHICLE_NOT_FOUND`), `payment.payment_incidents` (інциденти Payment і рішення оператора); `booking.idempotency_keys` доповнено орендою `locked_until`, відповіді 5xx не зберігаються.
- `payment.payments`: `closed_at` (форму оплати закрито командою CancelPayment), `order_id` = `id`; індекс звірки охоплює й `failed`.
- `payment.refunds`: власні повернення одного платежу виконуються по черзі (частковий `UNIQUE`).
- `booking.debts`: індекс фонового зняття прострочених блокувань.
- Вилучено недосяжні значення: `bookings.cancel_reason` `payment_failed`, `booking_sagas.last_payment_event` `refunded`.
- Перевірка DDL доповнена сценаріями С72–С81.

**Зміни v0.2.5** (синхронізація з API-контрактом v0.5.2 і алгоритмами підрозділу 2.6 перед інтеграційним аудитом, ЛР6 — Завдання 4):

- `booking.bookings`: `duration_minutes` (початкова тривалість із запиту, API `durationMinutes`), `discount_source` (джерело знижки, API `discountSource`); опис `expires_at` узгоджено з контрактом.
- `booking.booking_sagas`: `payment_id` (ідентифікатор платежу саги, API `paymentId`), `attempts` (лічильник повторів `CommitPoints`); крок `compensating` вилучено; обмеження `booking_sagas_timeout`, `booking_sagas_payment`.
- Нові таблиці: `booking.cancellations` (результат скасування для `getCancellation`), `booking.debt_repayment_sagas` (сага погашення боргу з тайм-аутом 60 с), `booking.processed_reversals` (дедуплікація `PaymentReversed`), `payment.processed_callbacks` (атомарна дедуплікація callback і команд оператора).
- `payment.refunds.attempted_at`: виклик `action=refund` не більше одного разу.
- Вилучено `payment.idempotency_keys`: Payment не має публічної операції `POST`, платіж створюється командою з ідентифікатором, який генерує Booking. `Idempotency-Key` зберігає `booking.idempotency_keys` (`POST /bookings`, `POST /debt-repayments`).
- Перевірка DDL доповнена сценаріями С51–С71.

**Зміни v0.2.2–v0.2.4** (за результатами аудиту API-контракту, розділ 2.5; протокол — AI Insights, ЛР6 — Завдання 2):

- `booking.bookings`: бронювання `immediate` до підтвердження резервує місце на тривалість + 5 хв, під час підтвердження період звужується до \[`confirmed_at`; `confirmed_at` + тривалість); `cancel_reason` + `payment_reversed`.
- `booking.booking_sagas.last_payment_event` + `created` (платіж створено, форма оплати доступна).
- `booking.debts`: джерело боргу `source` (`overstay` \| `payment_reversal`), `charge_id` необов'язковий, `reversal_refund_id`, стан `written_off`; нова таблиця `booking.debt_events` (історія боргу).
- `payment.refunds.reason` + `provider_reversal` (повернення поза системою, статус `reversed` LiqPay).
- Перевірка DDL на PostgreSQL 18 доповнена сценаріями С24–С50.

### Загальні правила схеми даних

- **Database per Service** ([SRS-CON-02](srs.md#srs-con-02)): кожен сервіс має власну схему й обліковий запис БД. FK задано лише в межах однієї схеми. Посилання на сутності інших сервісів — логічні (ЛП), за ідентифікатором.
- **Позначення на діаграмах.** Сірі блоки `ext_*` — зовнішні сутності інших сервісів, а не таблиці схеми. Схеми `identity` і `booking` подано кількома діаграмами за підобластями; жовтий блок — таблиця тієї самої схеми з іншої частини, показана лише ключем, а кожен зв'язок зображено один раз, на діаграмі дочірньої таблиці. Пунктирна лінія означає логічне посилання за ідентифікатором без FK (а не неідентифікувальний зв'язок у стандартному значенні нотації). Суцільна лінія — FK у межах схеми. Обмеження `EXCLUDE`, `CHECK` на рівні таблиці й часткові `UNIQUE` наведено в специфікації під діаграмами.
- **Репліки** (`*_replica`) оновлюються за подіями LotChanged і TariffVersionCreated; подія застосовується лише за умови `catalog_version < :incoming`.
- **Первинні ключі** — `uuid` версії 7: генеруються в застосунку (`Guid.CreateVersion7()`, .NET 10), `uuidv7()` — значення за замовчуванням у БД. Винятки — `occupancy.spot_state_changes` (`bigint IDENTITY`) і `payment.refunds.id`: для повернень, ініційованих повідомленням, ідентифікатор — детермінований UUID версії 5 (`Key(...)` з ідентифікаторів платежу, рядка й підстави), що дає дедуплікацію повторних команд.
- **Час** — `timestamptz` в UTC ([SRS-CON-09](srs.md#srs-con-09)). Константа `Europe/Kyiv` використовується лише для локальної дати дня народження й відображення часу; межі бронювання, буфер і тривалості задаються в хвилинах.
- **Гроші** — `numeric(12,2)` ([SRS-CON-07](srs.md#srs-con-07)), обчислення — у доменному шарі; округлення — [SRS-PAR-33](srs.md#srs-par-33).
- **Статуси** — `text` з `CHECK`. Допустимі переходи контролює доменний шар; гонки виключають умовний `UPDATE ... WHERE status = :expected` і маркер конкурентності `xmin` (Npgsql EF Core). Переходи статусів бронювань, сесій, боргів, інцидентів, платежів, повернень і датчиків записуються в `status_transitions` своєї схеми в тій самій транзакції. Зміна статусів SQL-скриптами в обхід доменного шару заборонена.
- **`updated_at`** встановлює перехоплювач EF Core (`SaveChangesInterceptor`).
- **Не показано** таблиці бібліотек: durable outbox, inbox і заплановані повідомлення Wolverine (у схемі кожного сервісу), таблиці OpenIddict у схемі `identity`.
- **Розширення** встановлюються в схему `extensions` (`GRANT USAGE` ролям сервісів): `postgis`, `btree_gist`, `citext`. `REVOKE ALL ON SCHEMA public FROM PUBLIC`; `search_path` задається на рівні ролі.
- **Права.** Схема `audit`: `INSERT` і `SELECT` лише для ролі `identity`; `REVOKE UPDATE, DELETE, TRUNCATE`. Фінансові таблиці (`payments`, `payment_lines`, `refunds`, `point_transactions`, `debts`, `debt_events`, `overstay_charges`) не мають права `DELETE`; виправлення — компенсуючим записом. Залишковий ризик: права ролей не захищають від адміністратора сервера, а PITR не виявляє підробку журналу.
- **Секціонування** `audit.audit_events` і `occupancy.spot_state_changes` — `PARTITION BY RANGE` за місяцями. Секції створює заплановане повідомлення Wolverine щонайменше на 2 місяці наперед і перевірка під час старту сервісу; старі секції — `DETACH` + `DROP` після строку зберігання. DDL виконує процедура `SECURITY DEFINER` від імені власника таблиці; обробник працює без транзакційного middleware, взаємовиключення — `pg_try_advisory_lock`. `DEFAULT`-секція не використовується.
- **Буфер між бронюваннями** одного місця — 15 хв, константа схеми у функції `booking.with_buffer(tstzrange) IMMUTABLE`; зміна — лише міграцією з перестворенням обмеження. Інтервал без компонентів днів і місяців, тому результат не залежить від часового поясу. Бронювання, завершене достроково, виходить з предиката `EXCLUDE` і буфер не залишає.
- **Погашення боргу (контракт Booking ↔ Payment).** Booking генерує ідентифікатор платежу (UUIDv7), спершу блокує борг умовним `UPDATE debts SET status = 'in_payment', locked_payment_id = :id ... WHERE status = 'open'`, і лише потім надсилає команду створення платежу. Payment не створює рядок `debt` без цієї команди. За PaymentSucceeded `locked_payment_id` переноситься в `paid_by_payment_id`.
- **Повернення коштів.** Суми розраховує Booking (`booking_refunds`), Payment виконує команду RefundRequested. Інваріант «Σ повернень ≤ сума рядка» забезпечує агрегат `payment_lines.refunded_amount` з `CHECK`, який оновлюється в одній транзакції зі створенням повернення.
- **Міграції.** Кожен сервіс створює лише свою схему (`CREATE SCHEMA ... AUTHORIZATION <service>_owner`); `search_path` задається на рівні ролі.
- **З'єднання.** `CONNECTION LIMIT` ролі = Σ (екземпляри × `Max Pool Size`) + з'єднання агентів Wolverine; значення фіксується розрахунком і навантажувальним тестом (бюджет 35 користувацьких з'єднань, [SRS-NFR-REL-06](srs.md#srs-nfr-rel-06), з урахуванням з'єднань, які Azure резервує для службових потреб на SKU B1MS).

### Принципи плану індексування

- **B-tree** — для кожного стовпця FK, за яким відбувається вибірка або перевірка при видаленні батьківського рядка (PostgreSQL не створює такі індекси автоматично), і для сортування за часом (`created_at DESC`, `changed_at DESC`).
- **Часткові B-tree** (`WHERE status = ...`) — для черг фонових обробників: неоплачені бронювання, звірка платежів, тайм-аути саги, прострочені ключі. Індекс охоплює лише активні рядки, тому залишається малим за зростання історії.
- **GiST** — для геометрії PostGIS (`boundary`, `location`) і для діапазонів `tstzrange` в обмеженнях `EXCLUDE` (з `btree_gist` для `uuid`).
- **BRIN** — для таблиць лише з дописуванням, де фізичний порядок збігається з часом (`audit_events`, `spot_state_changes`).
- **Покривний індекс** `occupancy.spots (lot_id) INCLUDE (state, state_version)` — перебудова знімка майданчика без звернення до таблиці.
- **Не застосовуються:** Hash (не підтримує `UNIQUE`, B-tree покриває рівність), GIN для `jsonb` (запитів за вмістом `details` немає), HNSW/IVF (у предметній області немає векторних представлень). Skip scan PostgreSQL 18 перевіряється через `EXPLAIN` перед додаванням індексів за другим стовпцем.

### Схеми `identity` і `audit` (Identity Service)

Облікові записи, ролі, автомобілі, passkey, згоди, запити на стирання персональних даних і журнал аудиту. Схема `audit` належить Identity Service: інші сервіси надсилають подію AuditEvent через брокер, запис виконує лише Identity (inbox).

**Повна діаграма схем identity і audit**

```mermaid
---
title: "Схеми identity і audit (Identity Service)"
config:
  layout: elk
  elk:
    nodePlacementStrategy: NETWORK_SIMPLEX
---
erDiagram
  users {
    uuid id PK "uuidv7"
    citext email UK
    timestamptz email_verified_at
    text password_hash "Argon2id"
    date birth_date "за згодою"
    text status "active | locked"
    int failed_login_count
    timestamptz lockout_until
    uuid security_stamp
    timestamptz password_changed_at
    timestamptz last_login_at
    timestamptz created_at
    timestamptz updated_at
  }
  roles {
    smallint id PK
    text name UK "driver | operator | admin"
  }
  user_roles {
    uuid user_id PK, FK
    smallint role_id PK, FK
    uuid granted_by FK
    timestamptz granted_at
  }
  vehicles {
    uuid id PK
    uuid user_id FK
    bytea plate_ciphertext "AES-256-GCM"
    bytea plate_hmac "HMAC-SHA-256"
    int key_version
    int hmac_key_version
    text label
    timestamptz created_at
    timestamptz updated_at
    timestamptz deleted_at
  }
  passkeys {
    uuid id PK
    uuid user_id FK
    bytea credential_id UK
    bytea public_key "COSE"
    bigint sign_count
    uuid aaguid
    text[] transports
    bool backup_eligible
    bool backup_state
    text nickname
    timestamptz created_at
    timestamptz last_used_at
  }
  consents {
    uuid id PK
    uuid user_id FK
    text purpose "geolocation | push | birth_date"
    text text_version
    timestamptz granted_at
    timestamptz withdrawn_at
  }
  one_time_tokens {
    uuid id PK
    uuid user_id FK
    text purpose "email_confirm | password_reset"
    bytea token_hash UK "SHA-256"
    timestamptz expires_at
    timestamptz used_at
    timestamptz created_at
  }
  erasure_requests {
    uuid id PK
    uuid subject_id "без FK"
    uuid requested_by
    text status "requested | rejected | in_progress | completed | failed"
    text reject_reason
    timestamptz requested_at
    timestamptz completed_at
  }
  erasure_request_steps {
    uuid request_id PK, FK
    text service PK
    text status "pending | completed | rejected"
    text detail
    timestamptz completed_at
  }
  audit_events {
    uuid id PK
    timestamptz occurred_at PK "ключ секціонування"
    uuid actor_id "без FK"
    text actor_role
    text action
    text object_type
    text object_id
    text outcome "success | denied | failed"
    text source_service
    text trace_id
    inet ip_address
    jsonb details
  }

  users ||--o{ user_roles : "має ролі"
  roles ||--o{ user_roles : "призначена"
  users |o--o{ user_roles : "призначив (granted_by)"
  users ||--o{ vehicles : "володіє"
  users ||--o{ passkeys : "реєструє"
  users ||--o{ consents : "надає"
  users ||--o{ one_time_tokens : "отримує"
  erasure_requests ||--|{ erasure_request_steps : "кроки сервісів"
  users |o..o{ audit_events : "actor_id, без FK"
  users |o..o{ erasure_requests : "subject_id, без FK"
```

<details>
<summary>Специфікація таблиць (10)</summary>

**Таблиця `users`.** Облікові записи всіх ролей. Маркер конкурентності — `xmin`. Стирання — фізичне видалення рядка ([SRS-NFR-PDP-04](srs.md#srs-nfr-pdp-04)) після перевірки передумов.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | DEFAULT uuidv7() | Ідентифікатор; генерується в застосунку (`Guid.CreateVersion7()`) |
| `email` | `citext` | UK | NN | Логін; порівняння без урахування регістру |
| `email_verified_at` | `timestamptz` | — | NULL | Підтвердження адреси; NULL — не підтверджено |
| `password_hash` | `text` | — | NULL | Argon2id у форматі PHC ([SRS-NFR-SEC-12](srs.md#srs-nfr-sec-12)) |
| `birth_date` | `date` | — | NULL | Дата народження; лише за згодою `birth_date` |
| `status` | `text` | — | NN, CHECK (status IN ('active','locked')) | Стан облікового запису |
| `failed_login_count` | `int` | — | NN, DEFAULT 0, CHECK (>= 0) | Лічильник невдалих входів ([SRS-PAR-40](srs.md#srs-par-40)) |
| `lockout_until` | `timestamptz` | — | NULL | Кінець тимчасового блокування |
| `security_stamp` | `uuid` | — | NN | Змінюється при зміні пароля чи ролей; відкликає refresh token |
| `password_changed_at` | `timestamptz` | — | NULL | Остання зміна пароля |
| `last_login_at` | `timestamptz` | — | NULL | Останній успішний вхід |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

**Таблиця `roles`.** Довідник ролей.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `smallint` | PK | — | Ідентифікатор ролі |
| `name` | `text` | UK | NN | Назва ролі |

**Таблиця `user_roles`.** Призначення ролей (M:N між `users` і `roles`).

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `user_id` | `uuid` | PK, FK | → users ON DELETE CASCADE | Користувач |
| `role_id` | `smallint` | PK, FK | → roles ON DELETE RESTRICT | Роль |
| `granted_by` | `uuid` | FK | NULL, → users ON DELETE SET NULL | Адміністратор, який призначив роль |
| `granted_at` | `timestamptz` | — | NN | Момент призначення |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(role_id)` | B-tree | Вибірка користувачів за роллю; перевірка «не останній адміністратор» |
| `(granted_by)` | B-tree | Перевірка FK при видаленні користувача |

**Таблиця `vehicles`.** Автомобілі водія. Номер зберігається зашифрованим; пошук — за HMAC.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор автомобіля |
| `user_id` | `uuid` | FK | NN, → users ON DELETE CASCADE | Власник |
| `plate_ciphertext` | `bytea` | — | NN | Номер, зашифрований AES-256-GCM ([SRS-NFR-SEC-08](srs.md#srs-nfr-sec-08)) |
| `plate_hmac` | `bytea` | — | NN | HMAC-SHA-256 номера для пошуку за рівністю |
| `key_version` | `int` | — | NN | Версія ключа шифрування |
| `hmac_key_version` | `int` | — | NN | Версія ключа HMAC |
| `label` | `text` | — | NULL, CHECK (char\_length \<= 50) | Назва автомобіля, задана водієм |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |
| `deleted_at` | `timestamptz` | — | NULL | М'яке видалення: автомобіль прибрано з профілю |

Обмеження таблиці:

- `UNIQUE (user_id, plate_hmac) WHERE deleted_at IS NULL`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(user_id)` | B-tree | Перелік автомобілів водія |
| `(plate_hmac)` | B-tree | Пошук за номером |

**Таблиця `passkeys`.** Облікові дані WebAuthn (обов'язкові для оператора й адміністратора, [SRS-FUN-ACC.03](srs.md#srs-fun-acc-03)).

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор запису |
| `user_id` | `uuid` | FK | NN, → users ON DELETE CASCADE | Власник |
| `credential_id` | `bytea` | UK | NN | Ідентифікатор облікових даних автентифікатора |
| `public_key` | `bytea` | — | NN | Відкритий ключ у форматі COSE |
| `sign_count` | `bigint` | — | NN | Лічильник підписів |
| `aaguid` | `uuid` | — | NULL | Модель автентифікатора |
| `transports` | `text[]` | — | NULL | Транспорти автентифікатора |
| `backup_eligible` | `bool` | — | NN | Прапорець BE WebAuthn |
| `backup_state` | `bool` | — | NN | Прапорець BS WebAuthn |
| `nickname` | `text` | — | NULL, CHECK (char\_length \<= 50) | Назва ключа, задана користувачем |
| `created_at` | `timestamptz` | — | NN | Реєстрація |
| `last_used_at` | `timestamptz` | — | NULL | Останнє використання |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(user_id)` | B-tree | Перелік ключів користувача |

**Таблиця `one_time_tokens`.** Одноразові токени підтвердження адреси й відновлення доступу.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `user_id` | `uuid` | FK | NN, → users ON DELETE CASCADE | Адресат |
| `purpose` | `text` | — | NN, CHECK (purpose IN ('email\_confirm','password\_reset')) | Призначення |
| `token_hash` | `bytea` | UK | NN | SHA-256 токена; відкритий токен не зберігається |
| `expires_at` | `timestamptz` | — | NN | Кінець дії (30 хв для відновлення, [SRS-FUN-ACC.04](srs.md#srs-fun-acc-04)) |
| `used_at` | `timestamptz` | — | NULL | Використання |
| `created_at` | `timestamptz` | — | NN | Створення |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(expires_at)` | B-tree | Видалення прострочених токенів |
| `(user_id, purpose) WHERE used_at IS NULL` | B-tree, частковий | Анулювання попередніх токенів |

**Таблиця `consents`.** Згоди на обробку даних ([SRS-FUN-ACC.09](srs.md#srs-fun-acc-09)). Перед стиранням суб'єкта історія згод записується підсумковою подією в `audit_events`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор згоди |
| `user_id` | `uuid` | FK | NN, → users ON DELETE CASCADE | Суб'єкт даних |
| `purpose` | `text` | — | NN, CHECK (purpose IN ('geolocation','push','birth\_date')) | Мета обробки |
| `text_version` | `text` | — | NN | Версія тексту згоди |
| `granted_at` | `timestamptz` | — | NN | Надання |
| `withdrawn_at` | `timestamptz` | — | NULL | Відкликання; NULL — діє |

Обмеження таблиці:

- `UNIQUE (user_id, purpose) WHERE withdrawn_at IS NULL`

**Таблиця `erasure_requests`.** Запити на стирання персональних даних. FK на `users` немає: запис існує після видалення суб'єкта. Передумови: немає активних бронювань, сесій і відкритих боргів; в оператора немає активних майданчиків; адміністратор не останній.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор запиту |
| `subject_id` | `uuid` | — | NN | Ідентифікатор суб'єкта (без FK) |
| `requested_by` | `uuid` | — | NN | Хто подав запит (суб'єкт або адміністратор) |
| `status` | `text` | — | NN, CHECK (status IN ('requested','rejected','in\_progress','completed','failed')) | Стан запиту |
| `reject_reason` | `text` | — | NULL | Невиконана передумова |
| `requested_at` | `timestamptz` | — | NN | Отримання |
| `completed_at` | `timestamptz` | — | NULL | Завершення |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(status) WHERE status IN ('requested','in_progress')` | B-tree, частковий | Черга обробки |

**Таблиця `erasure_request_steps`.** Підтвердження стирання від кожного сервісу.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `request_id` | `uuid` | PK, FK | → erasure\_requests ON DELETE CASCADE | Запит |
| `service` | `text` | PK | CHECK (service IN ('identity','catalog','occupancy','booking','payment','loyalty')) | Сервіс |
| `status` | `text` | — | NN, CHECK (status IN ('pending','completed','rejected')) | Стан кроку |
| `detail` | `text` | — | NULL | Причина відмови |
| `completed_at` | `timestamptz` | — | NULL | Завершення кроку |

**Таблиця `audit_events`.** Журнал аудиту (схема `audit`, [SRS-NFR-SEC-14](srs.md#srs-nfr-sec-14)). Лише дописування: ролі мають тільки INSERT і SELECT. Секціонування `PARTITION BY RANGE (occurred_at)` за місяцями, строк зберігання 1 рік. Ідемпотентність: `id` = ідентифікатор події AuditEvent, вставка `ON CONFLICT DO NOTHING`. Поле `details` не містить e-mail, телефонів і номерних знаків (перелік дозволених ключів у коді).

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор події |
| `occurred_at` | `timestamptz` | PK | NN, ключ секціонування | Момент події |
| `actor_id` | `uuid` | — | NULL | Ініціатор (логічне посилання на users, без FK) |
| `actor_role` | `text` | — | NULL | Роль ініціатора |
| `action` | `text` | — | NN | Код дії |
| `object_type` | `text` | — | NULL | Тип об'єкта дії |
| `object_id` | `text` | — | NULL | Ідентифікатор об'єкта дії |
| `outcome` | `text` | — | NN, CHECK (outcome IN ('success','denied','failed')) | Результат |
| `source_service` | `text` | — | NN | Сервіс-джерело |
| `trace_id` | `text` | — | NULL, CHECK (trace\_id \~ '\^\[0-9a-f\]\{32\}\$') | Ідентифікатор трасування W3C |
| `ip_address` | `inet` | — | NULL | IP-адреса клієнта |
| `details` | `jsonb` | — | NULL | Додаткові атрибути |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(occurred_at)` | BRIN | Тільки дописування; вибірка за періодом |
| `(actor_id, occurred_at DESC)` | B-tree | Звіт «доступ ідентичності X за період» ([SRS-NFR-SEC-14](srs.md#srs-nfr-sec-14)) |
| `(object_type, object_id, occurred_at DESC)` | B-tree | Розслідування за об'єктом |

</details>

**Частина 1: облікові записи, ролі, автомобілі, автентифікація**

```mermaid
---
title: "Identity, частина 1: облікові записи, ролі, автомобілі, автентифікація"
config:
  layout: elk
  elk:
    nodePlacementStrategy: NETWORK_SIMPLEX
---
erDiagram
  direction LR
  users {
    uuid id PK "uuidv7"
    citext email UK
    timestamptz email_verified_at
    text password_hash "Argon2id"
    date birth_date "за згодою"
    text status "active | locked"
    int failed_login_count
    timestamptz lockout_until
    uuid security_stamp
    timestamptz password_changed_at
    timestamptz last_login_at
    timestamptz created_at
    timestamptz updated_at
  }
  roles {
    smallint id PK
    text name UK "driver | operator | admin"
  }
  user_roles {
    uuid user_id PK, FK
    smallint role_id PK, FK
    uuid granted_by FK
    timestamptz granted_at
  }
  vehicles {
    uuid id PK
    uuid user_id FK
    bytea plate_ciphertext "AES-256-GCM"
    bytea plate_hmac "HMAC-SHA-256"
    int key_version
    int hmac_key_version
    text label
    timestamptz created_at
    timestamptz updated_at
    timestamptz deleted_at
  }
  passkeys {
    uuid id PK
    uuid user_id FK
    bytea credential_id UK
    bytea public_key "COSE"
    bigint sign_count
    uuid aaguid
    text[] transports
    bool backup_eligible
    bool backup_state
    text nickname
    timestamptz created_at
    timestamptz last_used_at
  }
  one_time_tokens {
    uuid id PK
    uuid user_id FK
    text purpose "email_confirm | password_reset"
    bytea token_hash UK "SHA-256"
    timestamptz expires_at
    timestamptz used_at
    timestamptz created_at
  }

  users ||--o{ user_roles : "має ролі"
  roles ||--o{ user_roles : "призначена"
  users |o--o{ user_roles : "призначив (granted_by)"
  users ||--o{ vehicles : "володіє"
  users ||--o{ passkeys : "реєструє"
  users ||--o{ one_time_tokens : "отримує"
```

<details>
<summary>Специфікація таблиць: частина 1 (6)</summary>

**Таблиця `users`.** Облікові записи всіх ролей. Маркер конкурентності — `xmin`. Стирання — фізичне видалення рядка ([SRS-NFR-PDP-04](srs.md#srs-nfr-pdp-04)) після перевірки передумов.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | DEFAULT uuidv7() | Ідентифікатор; генерується в застосунку (`Guid.CreateVersion7()`) |
| `email` | `citext` | UK | NN | Логін; порівняння без урахування регістру |
| `email_verified_at` | `timestamptz` | — | NULL | Підтвердження адреси; NULL — не підтверджено |
| `password_hash` | `text` | — | NULL | Argon2id у форматі PHC ([SRS-NFR-SEC-12](srs.md#srs-nfr-sec-12)) |
| `birth_date` | `date` | — | NULL | Дата народження; лише за згодою `birth_date` |
| `status` | `text` | — | NN, CHECK (status IN ('active','locked')) | Стан облікового запису |
| `failed_login_count` | `int` | — | NN, DEFAULT 0, CHECK (>= 0) | Лічильник невдалих входів ([SRS-PAR-40](srs.md#srs-par-40)) |
| `lockout_until` | `timestamptz` | — | NULL | Кінець тимчасового блокування |
| `security_stamp` | `uuid` | — | NN | Змінюється при зміні пароля чи ролей; відкликає refresh token |
| `password_changed_at` | `timestamptz` | — | NULL | Остання зміна пароля |
| `last_login_at` | `timestamptz` | — | NULL | Останній успішний вхід |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

**Таблиця `roles`.** Довідник ролей.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `smallint` | PK | — | Ідентифікатор ролі |
| `name` | `text` | UK | NN | Назва ролі |

**Таблиця `user_roles`.** Призначення ролей (M:N між `users` і `roles`).

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `user_id` | `uuid` | PK, FK | → users ON DELETE CASCADE | Користувач |
| `role_id` | `smallint` | PK, FK | → roles ON DELETE RESTRICT | Роль |
| `granted_by` | `uuid` | FK | NULL, → users ON DELETE SET NULL | Адміністратор, який призначив роль |
| `granted_at` | `timestamptz` | — | NN | Момент призначення |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(role_id)` | B-tree | Вибірка користувачів за роллю; перевірка «не останній адміністратор» |
| `(granted_by)` | B-tree | Перевірка FK при видаленні користувача |

**Таблиця `vehicles`.** Автомобілі водія. Номер зберігається зашифрованим; пошук — за HMAC.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор автомобіля |
| `user_id` | `uuid` | FK | NN, → users ON DELETE CASCADE | Власник |
| `plate_ciphertext` | `bytea` | — | NN | Номер, зашифрований AES-256-GCM ([SRS-NFR-SEC-08](srs.md#srs-nfr-sec-08)) |
| `plate_hmac` | `bytea` | — | NN | HMAC-SHA-256 номера для пошуку за рівністю |
| `key_version` | `int` | — | NN | Версія ключа шифрування |
| `hmac_key_version` | `int` | — | NN | Версія ключа HMAC |
| `label` | `text` | — | NULL, CHECK (char\_length \<= 50) | Назва автомобіля, задана водієм |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |
| `deleted_at` | `timestamptz` | — | NULL | М'яке видалення: автомобіль прибрано з профілю |

Обмеження таблиці:

- `UNIQUE (user_id, plate_hmac) WHERE deleted_at IS NULL`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(user_id)` | B-tree | Перелік автомобілів водія |
| `(plate_hmac)` | B-tree | Пошук за номером |

**Таблиця `passkeys`.** Облікові дані WebAuthn (обов'язкові для оператора й адміністратора, [SRS-FUN-ACC.03](srs.md#srs-fun-acc-03)).

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор запису |
| `user_id` | `uuid` | FK | NN, → users ON DELETE CASCADE | Власник |
| `credential_id` | `bytea` | UK | NN | Ідентифікатор облікових даних автентифікатора |
| `public_key` | `bytea` | — | NN | Відкритий ключ у форматі COSE |
| `sign_count` | `bigint` | — | NN | Лічильник підписів |
| `aaguid` | `uuid` | — | NULL | Модель автентифікатора |
| `transports` | `text[]` | — | NULL | Транспорти автентифікатора |
| `backup_eligible` | `bool` | — | NN | Прапорець BE WebAuthn |
| `backup_state` | `bool` | — | NN | Прапорець BS WebAuthn |
| `nickname` | `text` | — | NULL, CHECK (char\_length \<= 50) | Назва ключа, задана користувачем |
| `created_at` | `timestamptz` | — | NN | Реєстрація |
| `last_used_at` | `timestamptz` | — | NULL | Останнє використання |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(user_id)` | B-tree | Перелік ключів користувача |

**Таблиця `one_time_tokens`.** Одноразові токени підтвердження адреси й відновлення доступу.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `user_id` | `uuid` | FK | NN, → users ON DELETE CASCADE | Адресат |
| `purpose` | `text` | — | NN, CHECK (purpose IN ('email\_confirm','password\_reset')) | Призначення |
| `token_hash` | `bytea` | UK | NN | SHA-256 токена; відкритий токен не зберігається |
| `expires_at` | `timestamptz` | — | NN | Кінець дії (30 хв для відновлення, [SRS-FUN-ACC.04](srs.md#srs-fun-acc-04)) |
| `used_at` | `timestamptz` | — | NULL | Використання |
| `created_at` | `timestamptz` | — | NN | Створення |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(expires_at)` | B-tree | Видалення прострочених токенів |
| `(user_id, purpose) WHERE used_at IS NULL` | B-tree, частковий | Анулювання попередніх токенів |

</details>

**Частина 2: згоди, стирання персональних даних, журнал аудиту**

```mermaid
---
title: "Identity, частина 2: згоди, стирання персональних даних, журнал аудиту"
config:
  layout: elk
  elk:
    nodePlacementStrategy: NETWORK_SIMPLEX
---
erDiagram
  users {
    uuid id PK "див. іншу частину схеми"
  }
  consents {
    uuid id PK
    uuid user_id FK
    text purpose "geolocation | push | birth_date"
    text text_version
    timestamptz granted_at
    timestamptz withdrawn_at
  }
  erasure_requests {
    uuid id PK
    uuid subject_id "без FK"
    uuid requested_by
    text status "requested | rejected | in_progress | completed | failed"
    text reject_reason
    timestamptz requested_at
    timestamptz completed_at
  }
  erasure_request_steps {
    uuid request_id PK, FK
    text service PK
    text status "pending | completed | rejected"
    text detail
    timestamptz completed_at
  }
  audit_events {
    uuid id PK
    timestamptz occurred_at PK "ключ секціонування"
    uuid actor_id "без FK"
    text actor_role
    text action
    text object_type
    text object_id
    text outcome "success | denied | failed"
    text source_service
    text trace_id
    inet ip_address
    jsonb details
  }

  users ||--o{ consents : "надає"
  erasure_requests ||--|{ erasure_request_steps : "кроки сервісів"
  users |o..o{ audit_events : "actor_id, без FK"
  users |o..o{ erasure_requests : "subject_id, без FK"

  classDef ref fill:#FFF4D6,stroke:#B58900,color:#333333
  class users ref
```

<details>
<summary>Специфікація таблиць: частина 2 (4)</summary>

**Таблиця `consents`.** Згоди на обробку даних ([SRS-FUN-ACC.09](srs.md#srs-fun-acc-09)). Перед стиранням суб'єкта історія згод записується підсумковою подією в `audit_events`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор згоди |
| `user_id` | `uuid` | FK | NN, → users ON DELETE CASCADE | Суб'єкт даних |
| `purpose` | `text` | — | NN, CHECK (purpose IN ('geolocation','push','birth\_date')) | Мета обробки |
| `text_version` | `text` | — | NN | Версія тексту згоди |
| `granted_at` | `timestamptz` | — | NN | Надання |
| `withdrawn_at` | `timestamptz` | — | NULL | Відкликання; NULL — діє |

Обмеження таблиці:

- `UNIQUE (user_id, purpose) WHERE withdrawn_at IS NULL`

**Таблиця `erasure_requests`.** Запити на стирання персональних даних. FK на `users` немає: запис існує після видалення суб'єкта. Передумови: немає активних бронювань, сесій і відкритих боргів; в оператора немає активних майданчиків; адміністратор не останній.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор запиту |
| `subject_id` | `uuid` | — | NN | Ідентифікатор суб'єкта (без FK) |
| `requested_by` | `uuid` | — | NN | Хто подав запит (суб'єкт або адміністратор) |
| `status` | `text` | — | NN, CHECK (status IN ('requested','rejected','in\_progress','completed','failed')) | Стан запиту |
| `reject_reason` | `text` | — | NULL | Невиконана передумова |
| `requested_at` | `timestamptz` | — | NN | Отримання |
| `completed_at` | `timestamptz` | — | NULL | Завершення |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(status) WHERE status IN ('requested','in_progress')` | B-tree, частковий | Черга обробки |

**Таблиця `erasure_request_steps`.** Підтвердження стирання від кожного сервісу.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `request_id` | `uuid` | PK, FK | → erasure\_requests ON DELETE CASCADE | Запит |
| `service` | `text` | PK | CHECK (service IN ('identity','catalog','occupancy','booking','payment','loyalty')) | Сервіс |
| `status` | `text` | — | NN, CHECK (status IN ('pending','completed','rejected')) | Стан кроку |
| `detail` | `text` | — | NULL | Причина відмови |
| `completed_at` | `timestamptz` | — | NULL | Завершення кроку |

**Таблиця `audit_events`.** Журнал аудиту (схема `audit`, [SRS-NFR-SEC-14](srs.md#srs-nfr-sec-14)). Лише дописування: ролі мають тільки INSERT і SELECT. Секціонування `PARTITION BY RANGE (occurred_at)` за місяцями, строк зберігання 1 рік. Ідемпотентність: `id` = ідентифікатор події AuditEvent, вставка `ON CONFLICT DO NOTHING`. Поле `details` не містить e-mail, телефонів і номерних знаків (перелік дозволених ключів у коді).

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор події |
| `occurred_at` | `timestamptz` | PK | NN, ключ секціонування | Момент події |
| `actor_id` | `uuid` | — | NULL | Ініціатор (логічне посилання на users, без FK) |
| `actor_role` | `text` | — | NULL | Роль ініціатора |
| `action` | `text` | — | NN | Код дії |
| `object_type` | `text` | — | NULL | Тип об'єкта дії |
| `object_id` | `text` | — | NULL | Ідентифікатор об'єкта дії |
| `outcome` | `text` | — | NN, CHECK (outcome IN ('success','denied','failed')) | Результат |
| `source_service` | `text` | — | NN | Сервіс-джерело |
| `trace_id` | `text` | — | NULL, CHECK (trace\_id \~ '\^\[0-9a-f\]\{32\}\$') | Ідентифікатор трасування W3C |
| `ip_address` | `inet` | — | NULL | IP-адреса клієнта |
| `details` | `jsonb` | — | NULL | Додаткові атрибути |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(occurred_at)` | BRIN | Тільки дописування; вибірка за періодом |
| `(actor_id, occurred_at DESC)` | B-tree | Звіт «доступ ідентичності X за період» ([SRS-NFR-SEC-14](srs.md#srs-nfr-sec-14)) |
| `(object_type, object_id, occurred_at DESC)` | B-tree | Розслідування за об'єктом |

</details>

### Схема `catalog` (Parking Catalog Service)

Майданчики, місця й версії тарифів. Зміни публікуються подіями LotChanged і TariffVersionCreated.

```mermaid
---
title: "Схема catalog (Parking Catalog Service)"
config:
  layout: elk
  elk:
    nodePlacementStrategy: NETWORK_SIMPLEX
---
erDiagram
  ext_identity_users {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  lots {
    uuid id PK
    uuid owner_operator_id "→ identity.users"
    uuid created_by "→ identity.users"
    text name
    text address
    text contact_phone "службовий"
    geography(Polygon,4326) boundary
    int capacity
    text payment_type "paid | free"
    text payment_type_next
    timestamptz payment_type_effective_from
    text occupancy_source "sensors | drivers"
    text status "active | archived"
    int version
    timestamptz created_at
    timestamptz updated_at
  }
  spots {
    uuid id PK
    uuid lot_id FK
    text number
    geography(Point,4326) location
    text geocell "STORED"
    bool is_active
    timestamptz created_at
    timestamptz updated_at
  }
  tariff_versions {
    uuid id PK
    uuid lot_id FK
    numeric(12,2) hourly_rate "UAH"
    timestamptz valid_from
    uuid created_by "→ identity.users"
    timestamptz created_at
  }

  lots ||--o{ spots : "містить"
  lots ||--o{ tariff_versions : "має версії тарифу"
  ext_identity_users ||..o{ lots : "власник-оператор"

  classDef ext fill:#EEEEEE,stroke:#888888,color:#333333
  class ext_identity_users ext
```

<details>
<summary>Специфікація таблиць (3)</summary>

**Таблиця `lots`.** Паркувальні майданчики. Зміна типу оплати планується: `payment_type_next` діє з `payment_type_effective_from`, яке не раніше ніж через 7 діб від оголошення (горизонт бронювання [SRS-PAR-23](srs.md#srs-par-23)).

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор майданчика |
| `owner_operator_id` | `uuid` | — | NN | Власник-оператор (ЛП → identity.users) |
| `created_by` | `uuid` | — | NN | Автор запису (ЛП → identity.users) |
| `name` | `text` | — | NN, CHECK (char\_length \<= 100) | Назва |
| `address` | `text` | — | NULL, CHECK (char\_length \<= 200) | Адреса |
| `contact_phone` | `text` | — | NULL, CHECK (contact\_phone \~ '\^+\[0-9\]\{10,15\}\$') | Службовий номер майданчика (не особистий номер оператора) |
| `boundary` | `geography(Polygon,4326)` | — | NN, CHECK (ST\_IsValid(boundary::geometry)) | Межа майданчика |
| `capacity` | `int` | — | NN, CHECK (capacity > 0) | Кількість місць; для режиму `sensors` звіряється з кількістю активних місць |
| `payment_type` | `text` | — | NN, CHECK (IN ('paid','free')) | Чинний тип оплати |
| `payment_type_next` | `text` | — | NULL, CHECK (IN ('paid','free')) | Запланований тип оплати |
| `payment_type_effective_from` | `timestamptz` | — | NULL | Початок дії запланованого типу |
| `occupancy_source` | `text` | — | NN, CHECK (IN ('sensors','drivers')) | Джерело даних про зайнятість |
| `status` | `text` | — | NN, CHECK (IN ('active','archived')) | Стан майданчика |
| `version` | `int` | — | NN | Версія агрегата для подій LotChanged (клас `state`) |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Обмеження таблиці:

- `CHECK ((payment_type_next IS NULL) = (payment_type_effective_from IS NULL))`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `boundary` | GiST | Геопошук: ST\_DWithin, ST\_Intersects ([SRS-FUN-MAP.01](srs.md#srs-fun-map-01)) |
| `(owner_operator_id)` | B-tree | Майданчики оператора; перевірка власника ([SRS-FUN-ADM.02](srs.md#srs-fun-adm-02)) |

**Таблиця `spots`.** Паркувальні місця.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор місця |
| `lot_id` | `uuid` | FK | NN, → lots ON DELETE RESTRICT | Майданчик |
| `number` | `text` | — | NN, CHECK (char\_length \<= 20) | Номер місця на майданчику |
| `location` | `geography(Point,4326)` | — | NN | Координати місця; належність межі майданчика перевіряє доменний шар |
| `geocell` | `text` | — | GENERATED ALWAYS AS (ST\_GeoHash(location::geometry, 6)) STORED | Геокомірка geohash-6 для груп SignalR ([SRS-PAR-12](srs.md#srs-par-12)) |
| `is_active` | `bool` | — | NN | Місце використовується |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Обмеження таблиці:

- `UNIQUE (lot_id, number)`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(lot_id)` | B-tree | Місця майданчика |
| `location` | GiST | Просторові запити |
| `(geocell)` | B-tree | Групування за геокоміркою |

**Таблиця `tariff_versions`.** Версії тарифу ([SRS-FUN-ADM.03](srs.md#srs-fun-adm-03)): зміна тарифу створює новий рядок.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор версії |
| `lot_id` | `uuid` | FK | NN, → lots ON DELETE RESTRICT | Майданчик |
| `hourly_rate` | `numeric(12,2)` | — | NN, CHECK (hourly\_rate > 0) | Вартість години, UAH |
| `valid_from` | `timestamptz` | — | NN | Початок дії |
| `created_by` | `uuid` | — | NN | Автор версії (ЛП → identity.users) |
| `created_at` | `timestamptz` | — | NN | Створення |

Обмеження таблиці:

- `UNIQUE (lot_id, valid_from)`

</details>

### Схема `occupancy` (Occupancy Service)

Стан місць, датчики, телеметрія, спостереження водіїв і оцінка заповненості. Occupancy — єдиний детектор фізичної зайнятості: подію SpotOccupiedWithoutSession споживає Booking.

```mermaid
---
title: "Схема occupancy (Occupancy Service)"
config:
  layout: elk
  elk:
    nodePlacementStrategy: NETWORK_SIMPLEX
---
erDiagram
  ext_identity_users {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  ext_catalog_lots {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  ext_catalog_spots {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  lot_replica {
    uuid lot_id PK "= catalog.lots.id"
    uuid owner_operator_id
    geography(Polygon,4326) boundary
    int capacity
    text occupancy_source
    bool is_active
    int catalog_version
    timestamptz received_at
  }
  spots {
    uuid spot_id PK "= catalog.spots.id"
    uuid lot_id FK
    text number
    geography(Point,4326) location
    text geocell "STORED"
    bool is_active
    text state "FREE | OCCUPIED | RESERVED | UNKNOWN"
    text state_source
    bigint state_version
    text sensor_state
    timestamptz reserved_until "з буфером"
    bool has_active_session
    timestamptz updated_at
  }
  sensors {
    uuid id PK
    uuid spot_id FK
    int generation
    text broker_username UK "sensor-{id}-{generation}"
    text status "pending | active | revoked | quarantined"
    bigint last_boot_id
    bigint last_seq
    timestamptz last_published_at
    timestamptz last_seen_at
    uuid created_by "→ identity.users"
    timestamptz created_at
    timestamptz updated_at
    timestamptz revoked_at
  }
  spot_state_changes {
    bigint id PK "IDENTITY"
    timestamptz changed_at PK "ключ секціонування"
    uuid lot_id
    uuid spot_id FK
    text from_state
    text to_state
    bigint state_version
    text source
    uuid sensor_id FK
    uuid correlation_id
  }
  observations {
    uuid id PK
    uuid lot_id FK
    uuid author_id "→ identity.users"
    smallint fill_level "0–100"
    geography(Point,4326) author_position
    real accuracy_m
    text status "pending | confirmed | refuted"
    timestamptz observed_at
    timestamptz resolved_at
    timestamptz created_at
  }
  driver_trust {
    uuid driver_id PK "→ identity.users"
    numeric(3,2) trust "0..1"
    int confirmed_count
    int refuted_count
    timestamptz updated_at
  }
  zone_estimates {
    uuid lot_id PK, FK
    numeric(5,2) fill_pct
    numeric(10,4) total_weight
    int sample_count
    bigint version
    timestamptz computed_at
    timestamptz stale_after
  }
  sensor_session_conflicts {
    uuid id PK
    uuid lot_id FK
    uuid spot_id FK
    uuid sensor_id FK
    uuid session_id "→ booking.parking_sessions"
    text kind
    timestamptz detected_at
    timestamptz resolved_at
    uuid resolved_by
    text resolution
  }
  status_transitions {
    uuid id PK
    text entity_type
    uuid entity_id
    text from_status
    text to_status
    timestamptz changed_at
    uuid actor_id
    text reason
    uuid correlation_id
  }

  lot_replica ||--o{ spots : "містить"
  spots ||--o{ sensors : "обслуговується"
  spots ||--o{ spot_state_changes : "історія станів"
  sensors |o--o{ spot_state_changes : "джерело зміни"
  lot_replica ||--o{ observations : "спостерігається"
  lot_replica ||--o| zone_estimates : "оцінка зони"
  spots ||--o{ sensor_session_conflicts : "конфлікти місця"
  sensors |o--o{ sensor_session_conflicts : "датчик конфлікту"
  sensors ||..o{ status_transitions : "entity_id, без FK"
  ext_catalog_lots ||..o| lot_replica : "репліка за LotChanged"
  ext_catalog_spots ||..o| spots : "репліка за LotChanged"
  ext_identity_users |o..o{ observations : "автор"
  ext_identity_users ||..o| driver_trust : "рейтинг водія"

  classDef ext fill:#EEEEEE,stroke:#888888,color:#333333
  class ext_identity_users ext
  class ext_catalog_lots ext
  class ext_catalog_spots ext
```

<details>
<summary>Специфікація таблиць (9)</summary>

**Таблиця `lot_replica`.** Репліка майданчиків Catalog (подія LotChanged, застосування за `catalog_version`).

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `lot_id` | `uuid` | PK | — | = catalog.lots.id |
| `owner_operator_id` | `uuid` | — | NN | Власник (перевірка прав на датчики, ABAC) |
| `boundary` | `geography(Polygon,4326)` | — | NN | Межа для перевірки позиції спостереження ([SRS-PAR-13](srs.md#srs-par-13)) |
| `capacity` | `int` | — | NN, CHECK (> 0) | Кількість місць для оцінки заповненості |
| `occupancy_source` | `text` | — | NN, CHECK (IN ('sensors','drivers')) | Джерело даних |
| `is_active` | `bool` | — | NN | Майданчик активний |
| `catalog_version` | `int` | — | NN | Остання застосована версія |
| `received_at` | `timestamptz` | — | NN | Отримання події |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `boundary` | GiST | ST\_DWithin для позиції автора спостереження |

**Таблиця `spots`.** Стан місця (агрегат Spot). `state` — матеріалізоване значення за пріоритетом джерел [SRS-FUN-OCC.05](srs.md#srs-fun-occ-05); змінюється одним `UPDATE ... RETURNING` з `state_version + 1`. Маркер конкурентності — `xmin`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `spot_id` | `uuid` | PK | — | = catalog.spots.id |
| `lot_id` | `uuid` | FK | NN, → lot\_replica ON DELETE RESTRICT | Майданчик |
| `number` | `text` | — | NN | Номер місця (для листа оператору) |
| `location` | `geography(Point,4326)` | — | NN | Координати |
| `geocell` | `text` | — | GENERATED ALWAYS AS (ST\_GeoHash(location::geometry, 6)) STORED | Геокомірка |
| `is_active` | `bool` | — | NN | Місце використовується |
| `state` | `text` | — | NN, CHECK (IN ('FREE','OCCUPIED','RESERVED','UNKNOWN')) | Підсумковий стан |
| `state_source` | `text` | — | NN, CHECK (IN ('booking','sensor','session','observations','none')) | Джерело підсумкового стану |
| `state_version` | `bigint` | — | NN | Монотонна версія для моделі читання і подій `state` |
| `sensor_state` | `text` | — | NULL, CHECK (IN ('FREE','OCCUPIED')) | Останній показ датчика |
| `reserved_until` | `timestamptz` | — | NULL | Кінець бронювання разом із буфером 15 хв; до цього моменту стан — RESERVED |
| `has_active_session` | `bool` | — | NN | Є активна паркувальна сесія |
| `updated_at` | `timestamptz` | — | NN | Остання зміна |

Обмеження таблиці:

- `UNIQUE (lot_id, spot_id)`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(lot_id) INCLUDE (state, state_version)` | B-tree, покривний | Перебудова знімка майданчика index-only scan |
| `location` | GiST | Просторові запити |

**Таблиця `sensors`.** Датчики (агрегат Sensor). Маркер конкурентності — `xmin`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор датчика |
| `spot_id` | `uuid` | FK | NN, → spots ON DELETE RESTRICT | Місце |
| `generation` | `int` | — | NN, CHECK (>= 1) | Номер реєстрації |
| `broker_username` | `text` | UK | NN | Користувач брокера `sensor-{id}-{generation}` |
| `status` | `text` | — | NN, CHECK (IN ('pending','active','revoked','quarantined')) | Стан |
| `last_boot_id` | `bigint` | — | NULL | Останній прийнятий `boot_id` ([SRS-FUN-OCC.03](srs.md#srs-fun-occ-03)) |
| `last_seq` | `bigint` | — | NULL | Останній прийнятий `seq` |
| `last_published_at` | `timestamptz` | — | NULL | `published_at` останнього повідомлення |
| `last_seen_at` | `timestamptz` | — | NULL | Останнє повідомлення, включно з heartbeat |
| `created_by` | `uuid` | — | NN | Хто зареєстрував (ЛП → identity.users) |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |
| `revoked_at` | `timestamptz` | — | NULL | Відкликання |

Обмеження таблиці:

- `UNIQUE (spot_id) WHERE status IN ('pending','active')`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(status, last_seen_at) WHERE status = 'active'` | B-tree, частковий | Контроль heartbeat ([SRS-FUN-OCC.04](srs.md#srs-fun-occ-04)) |

**Таблиця `spot_state_changes`.** Історія змін стану місця ([SRS-PAR-51](srs.md#srs-par-51): лише зміни, 90 діб). `PARTITION BY RANGE (changed_at)` за місяцями; секції створюються на 2 місяці наперед.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `bigint` | PK | GENERATED ALWAYS AS IDENTITY | Ідентифікатор (виняток із правила uuid для великої таблиці) |
| `changed_at` | `timestamptz` | PK | NN, ключ секціонування | Момент зміни |
| `lot_id` | `uuid` | — | NN | Майданчик (вибірка конфліктів) |
| `spot_id` | `uuid` | FK | NN, → spots | Місце |
| `from_state` | `text` | — | NN | Попередній стан |
| `to_state` | `text` | — | NN | Новий стан |
| `state_version` | `bigint` | — | NN | Версія після зміни |
| `source` | `text` | — | NN | Джерело зміни |
| `sensor_id` | `uuid` | FK | NULL, → sensors | Датчик, якщо джерело — датчик |
| `correlation_id` | `uuid` | — | NULL | Бронювання, сесія або спостереження, що спричинили зміну |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(spot_id, changed_at DESC)` | B-tree | Історія місця; звірка з сесіями |
| `(changed_at)` | BRIN | Видалення старих секцій |

**Таблиця `observations`.** Спостереження водіїв ([SRS-FUN-OCC.08](srs.md#srs-fun-occ-08)). Через 30 діб координати агрегуються до сітки 100 м, `author_id := NULL` ([SRS-PAR-44](srs.md#srs-par-44)) пакетним `UPDATE` порціями по 5 000 рядків.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор спостереження |
| `lot_id` | `uuid` | FK | NN, → lot\_replica | Майданчик |
| `author_id` | `uuid` | — | NULL | Автор (ЛП → identity.users); NULL після 30 діб |
| `fill_level` | `smallint` | — | NN, CHECK (fill\_level BETWEEN 0 AND 100) | Заявлена заповненість, % |
| `author_position` | `geography(Point,4326)` | — | NN | Позиція автора |
| `accuracy_m` | `real` | — | NN, CHECK (accuracy\_m > 0) | Заявлена похибка позиції, м |
| `status` | `text` | — | NN, CHECK (IN ('pending','confirmed','refuted')) | Результат перевірки |
| `observed_at` | `timestamptz` | — | NN | Момент спостереження |
| `resolved_at` | `timestamptz` | — | NULL | Підтвердження або спростування |
| `created_at` | `timestamptz` | — | NN | Створення |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(lot_id, observed_at DESC)` | B-tree | Розрахунок оцінки зони за останні 60 хв ([SRS-PAR-16](srs.md#srs-par-16)) |
| `(author_id, observed_at DESC)` | B-tree | Ліміти й довіра водія |
| `(observed_at)` | B-tree | Агрегація координат через 30 діб |

**Таблиця `driver_trust`.** Рейтинг довіри водія. Формула суто адитивна: `trust := min(1, trust + 0,05)` за підтвердження, `trust := max(0, trust − 0,10)` за спростування ([SRS-PAR-18](srs.md#srs-par-18)); кроки кратні 0,01, тому `numeric(3,2)` точний. Після псевдонімізації спостережень — кінцевий агрегат.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `driver_id` | `uuid` | PK | — | Водій (ЛП → identity.users) |
| `trust` | `numeric(3,2)` | — | NN, DEFAULT 0.50, CHECK (trust BETWEEN 0 AND 1) | Рейтинг довіри |
| `confirmed_count` | `int` | — | NN, CHECK (>= 0) | Підтверджені спостереження |
| `refuted_count` | `int` | — | NN, CHECK (>= 0) | Спростовані спостереження |
| `updated_at` | `timestamptz` | — | NN | Остання зміна |

**Таблиця `zone_estimates`.** Оцінка заповненості майданчика без датчиків ([SRS-FUN-OCC.12](srs.md#srs-fun-occ-12)); зона = майданчик.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `lot_id` | `uuid` | PK, FK | → lot\_replica | Майданчик |
| `fill_pct` | `numeric(5,2)` | — | NN, CHECK (BETWEEN 0 AND 100) | Оцінка заповненості, % |
| `total_weight` | `numeric(10,4)` | — | NN, CHECK (>= 0) | Сумарна вага джерел |
| `sample_count` | `int` | — | NN | Кількість врахованих сесій і спостережень |
| `version` | `bigint` | — | NN | Версія для моделі читання |
| `computed_at` | `timestamptz` | — | NN | Момент розрахунку |
| `stale_after` | `timestamptz` | — | NN | Після цього моменту оцінка застаріла ([SRS-PAR-16](srs.md#srs-par-16)) |

**Таблиця `sensor_session_conflicts`.** Конфлікти «датчик ↔ сесія» ([SRS-FUN-OCC.14](srs.md#srs-fun-occ-14)); частка за 24 год порівнюється з [SRS-PAR-09](srs.md#srs-par-09).

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `lot_id` | `uuid` | FK | NN, (lot\_id, spot\_id) → spots(lot\_id, spot\_id) | Майданчик |
| `spot_id` | `uuid` | FK | NN | Місце |
| `sensor_id` | `uuid` | FK | NULL, → sensors | Датчик |
| `session_id` | `uuid` | — | NULL | Сесія (ЛП → booking.parking\_sessions) |
| `kind` | `text` | — | NN, CHECK (IN ('sensor\_free\_session\_active','sensor\_occupied\_no\_session')) | Вид конфлікту |
| `detected_at` | `timestamptz` | — | NN | Виявлення |
| `resolved_at` | `timestamptz` | — | NULL | Закриття |
| `resolved_by` | `uuid` | — | NULL | Оператор (ЛП → identity.users) |
| `resolution` | `text` | — | NULL | Висновок оператора |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(lot_id, detected_at DESC)` | B-tree | Частка конфліктів за 24 год |
| `(spot_id, detected_at DESC)` | B-tree | Історія місця |

**Таблиця `status_transitions`.** Журнал переходів статусів датчиків; запис у тій самій транзакції, що й зміна статусу.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `entity_type` | `text` | — | NN, CHECK (entity\_type = 'sensor') | Тип сутності |
| `entity_id` | `uuid` | — | NN | Ідентифікатор сутності |
| `from_status` | `text` | — | NULL | Попередній статус |
| `to_status` | `text` | — | NN | Новий статус |
| `changed_at` | `timestamptz` | — | NN | Момент переходу |
| `actor_id` | `uuid` | — | NULL | Ініціатор |
| `reason` | `text` | — | NULL | Причина |
| `correlation_id` | `uuid` | — | NULL | Ідентифікатор повідомлення-причини |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(entity_type, entity_id, changed_at)` | B-tree | Історія сутності |

</details>

### Схема `booking` (Booking Service)

Бронювання, продовження, сага, паркувальні сесії, донарахування, борги, інциденти. Правило: на платному майданчику сесія створюється лише з бронювання; паркування без завчасного бронювання — бронювання виду `immediate`. Між бронюваннями одного місця діє буфер 15 хв (константа схеми, функція `booking.with_buffer`).

**Повна діаграма схеми booking**

```mermaid
---
title: "Схема booking (Booking Service)"
config:
  layout: elk
  elk:
    nodePlacementStrategy: NETWORK_SIMPLEX
---
erDiagram
  ext_identity_users {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  ext_identity_vehicles {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  ext_catalog_lots {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  ext_catalog_spots {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  ext_catalog_tariff_versions {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  ext_payment_payments {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  lot_replica {
    uuid lot_id PK "= catalog.lots.id"
    uuid owner_operator_id
    text payment_type "paid | free"
    text payment_type_next
    timestamptz payment_type_effective_from
    text occupancy_source "sensors | drivers"
    bool is_active
    int catalog_version
    timestamptz received_at
  }
  spot_replica {
    uuid spot_id PK "= catalog.spots.id"
    uuid lot_id FK
    bool is_active
    int catalog_version
    timestamptz received_at
  }
  tariff_replica {
    uuid tariff_version_id PK "= catalog.tariff_versions.id"
    uuid lot_id FK
    numeric(12,2) hourly_rate
    timestamptz valid_from
    timestamptz received_at
  }
  vehicle_replica {
    uuid vehicle_id PK "= identity.vehicles.id"
    uuid driver_id "→ identity.users"
    bool is_active
    int version
    timestamptz received_at
  }
  bookings {
    uuid id PK "uuidv7"
    uuid driver_id "→ identity.users"
    uuid vehicle_id "→ identity.vehicles"
    uuid lot_id FK
    uuid spot_id FK
    text kind "immediate | advance"
    tstzrange period "[start; end)"
    int duration_minutes "15–1440, крок 15"
    text status "pending_payment | confirmed | cancelled | expired | completed"
    uuid tariff_version_id FK
    numeric(12,2) base_price
    numeric(12,2) discount_amount
    text discount_source "welcome_benefit | birthday_benefit | promo_code"
    int points_used
    numeric(12,2) points_discount
    numeric(12,2) total_price
    timestamptz expires_at "TTL оплати"
    timestamptz confirmed_at
    timestamptz cancelled_at
    text cancel_reason
    timestamptz created_at
    timestamptz updated_at
  }
  booking_extensions {
    uuid id PK
    uuid booking_id FK
    timestamptz previous_upper
    timestamptz new_upper
    numeric(12,2) amount
    text status "pending_payment | confirmed | failed"
    timestamptz expires_at
    timestamptz created_at
    timestamptz updated_at
  }
  booking_sagas {
    uuid booking_id PK, FK
    uuid payment_id UK "→ payment.payments"
    text step "awaiting_benefits | awaiting_payment | committing_points | done"
    text last_payment_event
    bool benefits_reserved
    bool points_committed
    int attempts
    timestamptz timeout_at
    text last_error
    int version
    timestamptz created_at
    timestamptz updated_at
  }
  parking_sessions {
    uuid id PK
    uuid driver_id "→ identity.users"
    uuid vehicle_id "→ identity.vehicles"
    uuid lot_id FK
    text lot_payment_type "знімок"
    uuid spot_id FK
    uuid booking_id FK
    timestamptz started_at
    timestamptz declared_until
    text status "active | awaiting_confirmation | unconfirmed | completed"
    timestamptz ended_at
    text end_source
    timestamptz created_at
    timestamptz updated_at
  }
  spot_occupancy_intervals {
    uuid spot_id PK, FK
    tstzrange occupied PK "WITHOUT OVERLAPS"
    timestamptz received_at
  }
  overstay_charges {
    uuid id PK
    uuid session_id FK
    uuid tariff_version_id FK
    numeric(12,2) quarter_rate
    tstzrange charged_interval
    int started_quarters
    numeric(12,2) amount
    timestamptz created_at
  }
  debts {
    uuid id PK
    uuid driver_id "→ identity.users"
    text source "overstay | payment_reversal"
    uuid charge_id FK "NULL для payment_reversal"
    uuid reversal_refund_id "→ payment.refunds"
    numeric(12,2) amount
    text status "open | in_payment | paid | written_off"
    uuid locked_payment_id "→ payment.payments"
    timestamptz locked_until
    uuid paid_by_payment_id "→ payment.payments"
    timestamptz created_at
    timestamptz updated_at
    timestamptz settled_at
  }
  debt_events {
    uuid id PK
    uuid debt_id FK
    text event "created | locked | unlocked | paid | reopened | written_off"
    uuid payment_id "→ payment.payments"
    uuid refund_id "→ payment.refunds"
    timestamptz occurred_at
  }
  booking_refunds {
    uuid id PK
    uuid booking_id FK
    text reason
    numeric(3,2) money_share "0,50 | 1,00"
    numeric(12,2) money_amount
    int points_returned
    uuid idempotency_key UK
    timestamptz requested_at
  }
  cancellations {
    uuid booking_id PK, FK
    text policy "early | late | immediate_window | unpaid"
    numeric(12,2) money_amount
    int points_returned
    bool benefit_returned
    bool promo_released
    uuid refund_id "→ payment.refunds"
    timestamptz cancelled_at
  }
  debt_repayment_sagas {
    uuid payment_id PK "→ payment.payments"
    uuid driver_id "→ identity.users"
    text step "creating | awaiting_payment | done"
    text last_payment_event
    timestamptz timeout_at
    timestamptz created_at
    timestamptz updated_at
  }
  processed_reversals {
    uuid refund_id PK "→ payment.refunds"
    timestamptz processed_at
  }
  booking_incidents {
    uuid id PK
    uuid booking_id FK
    uuid spot_id FK
    text source "driver | sensor"
    text status "awaiting_driver | open | resolved"
    text resolution
    uuid reassigned_spot_id FK
    timestamptz detected_at
    timestamptz operator_notified_at
    timestamptz resolved_at
    uuid resolved_by
    timestamptz created_at
    timestamptz updated_at
  }
  push_subscriptions {
    uuid id PK
    uuid driver_id "→ identity.users"
    text endpoint UK
    text p256dh
    bytea auth_secret_ciphertext "AES-256-GCM"
    int key_version
    timestamptz expiration_time
    timestamptz last_success_at
    int failure_count
    timestamptz created_at
    timestamptz updated_at
    timestamptz deleted_at
  }
  idempotency_keys {
    uuid user_id PK
    text key PK
    text request_method
    text request_path
    bytea request_hash
    int response_status
    jsonb response_body
    timestamptz locked_until
    timestamptz created_at
    timestamptz expires_at
  }
  status_transitions {
    uuid id PK
    text entity_type
    uuid entity_id
    text from_status
    text to_status
    timestamptz changed_at
    uuid actor_id
    text reason
    uuid correlation_id
  }

  lot_replica ||--o{ spot_replica : "містить"
  lot_replica ||--o{ tariff_replica : "версії тарифу"
  spot_replica ||--o{ bookings : "бронюється"
  tariff_replica ||--o{ bookings : "ціна за версією"
  bookings ||--o{ booking_extensions : "продовження"
  bookings ||--o| booking_sagas : "оркеструється"
  lot_replica ||--o{ parking_sessions : "сесії"
  spot_replica |o--o{ parking_sessions : "місце сесії"
  bookings |o--o| parking_sessions : "переходить у сесію"
  spot_replica ||--o{ spot_occupancy_intervals : "зайнятість за датчиком"
  parking_sessions ||--o{ overstay_charges : "донарахування"
  tariff_replica ||--o{ overstay_charges : "ставка"
  overstay_charges ||--o| debts : "заборгованість"
  debts ||--o{ debt_events : "історія"
  bookings ||--o| booking_refunds : "розрахунок повернення"
  bookings ||--o| cancellations : "результат скасування"
  bookings ||--o{ booking_incidents : "інциденти"
  spot_replica ||--o{ booking_incidents : "початкове місце"
  spot_replica |o--o{ booking_incidents : "нове місце"
  bookings ||..o{ status_transitions : "entity_id, без FK"
  ext_catalog_lots ||..o| lot_replica : "репліка за LotChanged"
  ext_catalog_spots ||..o| spot_replica : "репліка за LotChanged"
  ext_catalog_tariff_versions ||..o| tariff_replica : "репліка за TariffVersionCreated"
  ext_identity_users ||..o{ bookings : "водій"
  ext_identity_users ||..o{ parking_sessions : "водій"
  ext_identity_users ||..o{ debts : "боржник"
  ext_identity_users ||..o{ debt_repayment_sagas : "боржник"
  ext_identity_users ||..o{ push_subscriptions : "підписник"
  ext_identity_users ||..o{ idempotency_keys : "автор запиту"
  ext_identity_vehicles ||..o{ bookings : "автомобіль"
  ext_identity_vehicles ||..o| vehicle_replica : "репліка за VehicleRegistered"
  ext_payment_payments |o..o{ debts : "погашення (locked_payment_id)"
  ext_payment_payments |o..o| booking_sagas : "платіж саги"
  ext_payment_payments ||..o| debt_repayment_sagas : "платіж погашення"

  classDef ext fill:#EEEEEE,stroke:#888888,color:#333333
  class ext_identity_users ext
  class ext_identity_vehicles ext
  class ext_catalog_lots ext
  class ext_catalog_spots ext
  class ext_catalog_tariff_versions ext
  class ext_payment_payments ext
```

<details>
<summary>Специфікація таблиць (20)</summary>

**Таблиця `lot_replica`.** Репліка майданчиків Catalog. Чинний тип оплати обчислюється в одному місці коду: `CASE WHEN now() >= payment_type_effective_from THEN payment_type_next ELSE payment_type END`. Сесія на безкоштовному майданчику, що триває в момент переходу на платний режим, зберігає знімок `free` до `declared_until`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `lot_id` | `uuid` | PK | — | = catalog.lots.id |
| `owner_operator_id` | `uuid` | — | NN | Власник (адресат сповіщень про інциденти) |
| `payment_type` | `text` | — | NN, CHECK (IN ('paid','free')) | Чинний тип оплати |
| `payment_type_next` | `text` | — | NULL | Запланований тип оплати |
| `payment_type_effective_from` | `timestamptz` | — | NULL | Початок дії; бронювання, що закінчуються пізніше, не приймаються |
| `occupancy_source` | `text` | — | NN, CHECK (IN ('sensors','drivers')) | Джерело даних про зайнятість (правило підтвердження інцидентів оператором) |
| `is_active` | `bool` | — | NN | Майданчик активний |
| `catalog_version` | `int` | — | NN | Остання застосована версія |
| `received_at` | `timestamptz` | — | NN | Отримання події |

Обмеження таблиці:

- `CHECK ((payment_type_next IS NULL) = (payment_type_effective_from IS NULL))`
- `CHECK (payment_type_next IS DISTINCT FROM payment_type)`

**Таблиця `spot_replica`.** Репліка місць Catalog.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `spot_id` | `uuid` | PK | — | = catalog.spots.id |
| `lot_id` | `uuid` | FK | NN, → lot\_replica | Майданчик |
| `is_active` | `bool` | — | NN | Місце використовується |
| `catalog_version` | `int` | — | NN | Остання застосована версія |
| `received_at` | `timestamptz` | — | NN | Отримання події |

Обмеження таблиці:

- `UNIQUE (lot_id, spot_id)`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(lot_id)` | B-tree | Застосування LotChanged; пошук вільного місця для переназначення |

**Таблиця `tariff_replica`.** Репліка версій тарифу. Ціна бронювання розраховується лише з цієї таблиці, не з кешу.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `tariff_version_id` | `uuid` | PK | — | = catalog.tariff\_versions.id |
| `lot_id` | `uuid` | FK | NN, → lot\_replica | Майданчик |
| `hourly_rate` | `numeric(12,2)` | — | NN, CHECK (> 0) | Вартість години, UAH |
| `valid_from` | `timestamptz` | — | NN | Початок дії |
| `received_at` | `timestamptz` | — | NN | Отримання події |

Обмеження таблиці:

- `UNIQUE (lot_id, valid_from)`
- `UNIQUE (lot_id, tariff_version_id)`

**Таблиця `vehicle_replica`.** Репліка автомобілів Identity; оновлюється подіями VehicleRegistered і VehicleRemoved і застосовується лише за умови `version < :incoming`. `createBooking` перевіряє, що `R.vehicleId` є в репліці, активний і належить водієві (`422 VEHICLE_NOT_FOUND`). Зовнішнього ключа з `bookings` немає: видалення автомобіля з профілю не зачіпає історію бронювань.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `vehicle_id` | `uuid` | PK | — | = identity.vehicles.id |
| `driver_id` | `uuid` | — | NN | Власник (ЛП → identity.users) |
| `is_active` | `bool` | — | NN | Автомобіль є в профілі водія |
| `version` | `int` | — | NN, CHECK (>= 1) | Остання застосована версія |
| `received_at` | `timestamptz` | — | NN | Отримання події |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(driver_id) WHERE is_active` | B-tree, частковий | Автомобілі водія |

**Таблиця `bookings`.** Бронювання. Маркер конкурентності — `xmin`. Ціна фіксується за тарифом на момент створення ([SRS-FUN-BKG.04](srs.md#srs-fun-bkg-04)). Для бронювання `immediate` паркувальна сесія створюється автоматично після підтвердження оплати: водій уже на місці, тому далі доступне лише дострокове завершення. Сумарна тривалість разом із продовженнями ≤ 24 год ([SRS-PAR-26](srs.md#srs-par-26)). Переназначення місця за інцидентом змінює `spot_id` і проходить ті самі `EXCLUDE` і складений FK. Бронювання `immediate` до підтвердження резервує `[created_at; created_at + тривалість + 5 хв)`; під час підтвердження період звужується до `[confirmed_at; confirmed_at + тривалість)`, де `confirmed_at` = min(час оплати за даними LiqPay, `created_at` + 5 хв), тож звуження не порушує `EXCLUDE`. Повернення `expired` → `confirmed` (оплата до `expires_at` із запізнілим сповіщенням) проходить ту саму перевірку `EXCLUDE`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор бронювання |
| `driver_id` | `uuid` | — | NN | Водій (ЛП → identity.users) |
| `vehicle_id` | `uuid` | — | NN | Автомобіль з профілю (ЛП → identity.vehicles); для звірки при інциденті |
| `lot_id` | `uuid` | FK | NN | Майданчик |
| `spot_id` | `uuid` | FK | NN, (lot\_id, spot\_id) → spot\_replica | Місце |
| `kind` | `text` | — | NN, CHECK (kind IN ('immediate','advance')) | Вид: «зараз» або завчасне |
| `period` | `tstzrange` | — | NN, межі \[) скінченні, непорожній | Оплачений період \[початок; кінець) |
| `duration_minutes` | `int` | — | NN, CHECK (15…1440, крок 15; `advance` ≥ 60) | Початкова тривалість із запиту (API `durationMinutes`, [SRS-PAR-22](srs.md#srs-par-22)); продовження її не змінюють |
| `status` | `text` | — | NN, CHECK (IN ('pending\_payment','confirmed','cancelled','expired','completed')) | Стан бронювання |
| `tariff_version_id` | `uuid` | FK | NN, (lot\_id, tariff\_version\_id) → tariff\_replica | Версія тарифу |
| `base_price` | `numeric(12,2)` | — | NN, CHECK (>= 0) | Первинна вартість за тарифом |
| `discount_amount` | `numeric(12,2)` | — | NN, CHECK (>= 0) | Знижка за пільгою або промокодом (знімок Loyalty) |
| `discount_source` | `text` | — | NULL, CHECK (IN ('welcome\_benefit','birthday\_benefit','promo\_code')) | Джерело знижки (API `discountSource`); визначає, що повертається під час скасування (пільга чи промокод) |
| `points_used` | `int` | — | NN, CHECK (>= 0) | Списані бали |
| `points_discount` | `numeric(12,2)` | — | NN, CHECK (>= 0) | Вартість списаних балів ([SRS-PAR-38](srs.md#srs-par-38)) |
| `total_price` | `numeric(12,2)` | — | NN | До сплати за первинний період |
| `expires_at` | `timestamptz` | — | NN | Межа оплати: `created_at + 10 хв` (advance, [SRS-PAR-21](srs.md#srs-par-21)), `created_at + 5 хв` (immediate); передається Payment у команді створення платежу (`expiresAt`, для бронювання також `notAfter`) |
| `confirmed_at` | `timestamptz` | — | NULL | Підтвердження після оплати |
| `cancelled_at` | `timestamptz` | — | NULL | Скасування |
| `cancel_reason` | `text` | — | NULL, CHECK (IN ('driver','payment\_reversed','ttl','incident')) | Причина скасування; `payment_reversed` — повне повернення платежу поза системою до початку; компенсація саги за будь-якої причини дає `ttl`, а саму причину зберігає `booking_sagas.last_error` |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Обмеження таблиці:

- `EXCLUDE USING gist (spot_id WITH =, (booking.with_buffer(period)) WITH &&) WHERE (status IN ('pending_payment','confirmed'))`
- `CHECK (NOT isempty(period) AND NOT lower_inf(period) AND NOT upper_inf(period) AND lower_inc(period) AND NOT upper_inc(period))`
- `CHECK (upper(period) - lower(period) >= CASE kind WHEN 'immediate' THEN interval '15 minutes' ELSE interval '1 hour' END AND upper(period) - lower(period) <= interval '24 hours' + CASE WHEN kind = 'immediate' AND confirmed_at IS NULL THEN interval '5 minutes' ELSE interval '0' END)` — допуск +5 хв лише для резерву `immediate` до підтвердження
- `CHECK (duration_minutes BETWEEN 15 AND 1440 AND duration_minutes % 15 = 0 AND (kind = 'immediate' OR duration_minutes >= 60))`
- `CHECK ((discount_amount = 0) = (discount_source IS NULL))`
- `CHECK (kind <> 'immediate' OR lower(period) - created_at <= interval '5 minutes')`
- `CHECK (lower(period) >= created_at - interval '1 minute' AND lower(period) - created_at <= interval '7 days')`
- `CHECK (status <> 'confirmed' OR confirmed_at IS NOT NULL)`
- `CHECK ((status IN ('cancelled','expired')) = (cancel_reason IS NOT NULL))`
- `CHECK ((status = 'expired') = (cancel_reason IS NOT DISTINCT FROM 'ttl'))`
- `CHECK ((points_used = 0) = (points_discount = 0))`
- `UNIQUE (id, driver_id)`
- `CHECK (discount_amount <= base_price AND total_price = base_price - discount_amount - points_discount AND total_price >= 0)`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(spot_id, booking.with_buffer(period)) WHERE status IN (...)` | GiST + btree\_gist | Обмеження EXCLUDE: відсутність перетину з буфером ([SRS-CON-03](srs.md#srs-con-03)) |
| `(driver_id, created_at DESC)` | B-tree | Історія водія; ліміт активних бронювань ([SRS-PAR-24](srs.md#srs-par-24)) |
| `(expires_at) WHERE status = 'pending_payment'` | B-tree, частковий | Завершувач неоплачених бронювань ([SRS-NFR-PERF-07](srs.md#srs-nfr-perf-07)) |

**Таблиця `booking_extensions`.** Продовження бронювання ([SRS-FUN-SES.03](srs.md#srs-fun-ses-03)). `period` розширюється в одній транзакції зі створенням рядка, тому `EXCLUDE` резервує час; за PaymentFailed: `upper(period) := previous_upper` умовним `UPDATE ... WHERE upper(period) = new_upper`. Сплачена сума бронювання = `total_price` + Σ `amount` підтверджених продовжень.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор продовження |
| `booking_id` | `uuid` | FK | NN, → bookings ON DELETE RESTRICT | Бронювання |
| `previous_upper` | `timestamptz` | — | NN | Кінець періоду до продовження |
| `new_upper` | `timestamptz` | — | NN, CHECK (new\_upper > previous\_upper) | Новий кінець періоду (крок 15 хв, [SRS-PAR-26](srs.md#srs-par-26)) |
| `amount` | `numeric(12,2)` | — | NN, CHECK (amount > 0) | Доплата |
| `status` | `text` | — | NN, CHECK (IN ('pending\_payment','confirmed','failed')) | Стан |
| `expires_at` | `timestamptz` | — | NN | TTL оплати доплати |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Обмеження таблиці:

- `UNIQUE (booking_id) WHERE status = 'pending_payment'`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(booking_id)` | B-tree | Продовження бронювання; сплачена сума |

**Таблиця `booking_sagas`.** Стан оркестрованої саги «бронювання → оплата → лояльність» (алгоритми 1.1–1.9, підрозділ 2.6). Захищено токеном конкурентності ([SRS-NFR-REL-07](srs.md#srs-nfr-rel-07)). Поле API `Booking.paymentState` не зберігається, а обчислюється в такому порядку: `payment_id IS NULL` → `not_required`; `last_payment_event = 'succeeded'` → `paid`; `last_payment_event = 'failed'` або `bookings.status IN ('cancelled','expired')` → `failed`; `last_payment_event = 'created'` → `awaiting_payment`; інакше → `creating`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `booking_id` | `uuid` | PK, FK | → bookings ON DELETE RESTRICT | Бронювання |
| `payment_id` | `uuid` | UK | NULL | Платіж саги (ЛП → payment.payments); генерує Booking (UUIDv7) до команди CreatePayment; NULL — сума до сплати 0,00 UAH |
| `step` | `text` | — | NN, CHECK (IN ('awaiting\_benefits','awaiting\_payment','committing\_points','done')) | Поточний крок; компенсація виконується в одній транзакції й одразу дає `done` |
| `last_payment_event` | `text` | — | NULL, CHECK (IN ('created','succeeded','failed')) | Остання отримана подія Payment; `created` → `paymentState: awaiting_payment` у контракті |
| `benefits_reserved` | `bool` | — | NN | Пільги й бали зарезервовано |
| `points_committed` | `bool` | — | NN | Бали списано й нараховано |
| `attempts` | `int` | — | NN, DEFAULT 0, CHECK (>= 0) | Повтори `CommitPoints` за тайм-аутом (≤ `N_MAX`, алгоритм 1.7) |
| `timeout_at` | `timestamptz` | — | NULL | Тайм-аут поточного кроку |
| `last_error` | `text` | — | NULL | Остання помилка кроку |
| `version` | `int` | — | NN | Токен оптимістичної конкурентності |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(timeout_at) WHERE step <> 'done'` | B-tree, частковий | Обробка тайм-аутів |

Обмеження таблиці:

- `CHECK ((step = 'done') = (timeout_at IS NULL))` — кожен незавершений крок має тайм-аут
- `CHECK (payment_id IS NOT NULL OR last_payment_event IS NULL)` — без платежу подій Payment немає

**Таблиця `booking_refunds`.** Розрахунок повернень за правилом скасування (виконує Booking; Payment отримує команду RefundRequested з сумами за рядками). Одне повернення на бронювання: після скасування бронювання повторне скасування неможливе.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `booking_id` | `uuid` | FK | NN, → bookings | Бронювання |
| `reason` | `text` | — | NN, CHECK (IN ('cancelled\_early','cancelled\_late','immediate\_cancel','late\_payment','incident')) | Підстава |
| `money_share` | `numeric(3,2)` | — | NN, CHECK (money\_share IN (0.50, 1.00)) | Частка повернення грошей |
| `money_amount` | `numeric(12,2)` | — | NN, CHECK (>= 0) | Сума до повернення, округлена за [SRS-PAR-33](srs.md#srs-par-33) |
| `points_returned` | `int` | — | NN, CHECK (>= 0) | Бали до повернення (floor) |
| `idempotency_key` | `uuid` | UK | NN | Ключ команди RefundRequested (той самий у payment.refunds) |
| `requested_at` | `timestamptz` | — | NN | Надсилання команди |

Обмеження таблиці:

- `UNIQUE (booking_id)`

**Таблиця `cancellations`.** Результат скасування водієм (`cancelBooking`), який повертає `getCancellation` (API `Cancellation`). Створюється для кожного скасування, зокрема для політики `unpaid` без повернень; гроші й бали додатково фіксує `booking_refunds`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `booking_id` | `uuid` | PK, FK | → bookings ON DELETE RESTRICT | Бронювання |
| `policy` | `text` | — | NN, CHECK (IN ('early','late','immediate\_window','unpaid')) | Застосована політика (API `CancellationPolicy`) |
| `money_amount` | `numeric(12,2)` | — | NN, CHECK (>= 0) | Сума до повернення (API `moneyRefund`) |
| `points_returned` | `int` | — | NN, CHECK (>= 0) | Бали до повернення |
| `benefit_returned` | `bool` | — | NN | Пільгу повернуто (API `benefitReturned`) |
| `promo_released` | `bool` | — | NN | Промокод звільнено (API `promoCodeReleased`) |
| `refund_id` | `uuid` | — | NULL | Повернення коштів (= `booking_refunds.idempotency_key` = payment.refunds.id, API `refundId`) |
| `cancelled_at` | `timestamptz` | — | NN | Момент скасування |

Обмеження таблиці:

- `CHECK (policy <> 'unpaid' OR (money_amount = 0 AND points_returned = 0 AND NOT benefit_returned AND NOT promo_released))`
- `CHECK (NOT (benefit_returned OR promo_released) OR policy IN ('early','immediate_window'))` — пільга й промокод повертаються лише за повного повернення
- `CHECK ((money_amount > 0) = (refund_id IS NOT NULL))`

**Таблиця `parking_sessions`.** Паркувальні сесії ([SRS-FUN-SES.01](srs.md#srs-fun-ses-01)–08). На платному майданчику сесія завжди створюється з бронювання; тип оплати фіксується знімком (навмисна денормалізація для CHECK). Маркер конкурентності — `xmin`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор сесії |
| `driver_id` | `uuid` | — | NN | Водій (ЛП → identity.users) |
| `vehicle_id` | `uuid` | — | NULL | Автомобіль (ЛП → identity.vehicles) |
| `lot_id` | `uuid` | FK | NN, → lot\_replica | Майданчик |
| `lot_payment_type` | `text` | — | NN, CHECK (IN ('paid','free')) | Знімок типу оплати на момент створення |
| `spot_id` | `uuid` | FK | NULL, (lot\_id, spot\_id) → spot\_replica(lot\_id, spot\_id) | Місце (для платного майданчика — з бронювання) |
| `booking_id` | `uuid` | FK | NULL, UNIQUE, (booking\_id, driver\_id) → bookings(id, driver\_id) ON DELETE RESTRICT | Бронювання; NULL лише на безкоштовному майданчику |
| `started_at` | `timestamptz` | — | NN | Реєстрація прибуття |
| `declared_until` | `timestamptz` | — | NN, CHECK (declared\_until > started\_at) | Заявлений кінець стоянки: для сесії з бронюванням дорівнює `upper(period)`, для безкоштовного майданчика задається водієм |
| `status` | `text` | — | NN, CHECK (IN ('active','awaiting\_confirmation','unconfirmed','completed')) | Стан ([SRS-FUN-SES.05](srs.md#srs-fun-ses-05)) |
| `ended_at` | `timestamptz` | — | NULL | Завершення |
| `end_source` | `text` | — | NULL, CHECK (IN ('driver','sensor')) | Хто підтвердив виїзд |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Обмеження таблиці:

- `CHECK (lot_payment_type = 'free' OR booking_id IS NOT NULL)`
- `CHECK ((status = 'completed') = (ended_at IS NOT NULL))`
- `CHECK ((ended_at IS NULL) = (end_source IS NULL))`
- `UNIQUE (spot_id) WHERE status IN ('active','awaiting_confirmation')`
- `UNIQUE (vehicle_id) WHERE status = 'active'`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(driver_id, started_at DESC)` | B-tree | Історія водія |
| `(declared_until) WHERE status = 'active'` | B-tree, частковий | Нагадування й перехід «Очікує підтвердження» |

**Таблиця `spot_occupancy_intervals`.** Інтервали `OCCUPIED` за датчиком для розрахунку донарахування ([SRS-FUN-SES.08](srs.md#srs-fun-ses-08)); дані з події SpotStateChanged. Строк зберігання 90 діб.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `spot_id` | `uuid` | PK, FK | → spot\_replica | Місце |
| `occupied` | `tstzrange` | PK | WITHOUT OVERLAPS, межі \[) скінченні | Інтервал зайнятості |
| `received_at` | `timestamptz` | — | NN | Отримання події |

Обмеження таблиці:

- `PRIMARY KEY (spot_id, occupied WITHOUT OVERLAPS)`

**Таблиця `overstay_charges`.** Донарахування за перевищення: 1,5 × тариф за кожні розпочаті 15 хв після пільгового періоду ([SRS-PAR-28](srs.md#srs-par-28), PAR-29).

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `session_id` | `uuid` | FK | NN, → parking\_sessions ON DELETE RESTRICT | Сесія |
| `tariff_version_id` | `uuid` | FK | NN, → tariff\_replica | Тариф, за яким розраховано |
| `quarter_rate` | `numeric(12,2)` | — | NN, CHECK (> 0) | Ставка за 15 хв (знімок) |
| `charged_interval` | `tstzrange` | — | NN, межі \[) скінченні | Інтервал донарахування |
| `started_quarters` | `int` | — | NN, CHECK (> 0) | Кількість розпочатих 15-хвилинних інтервалів |
| `amount` | `numeric(12,2)` | — | NN, CHECK (amount = started\_quarters \* quarter\_rate) | Сума |
| `created_at` | `timestamptz` | — | NN | Створення |

Обмеження таблиці:

- `EXCLUDE USING gist (session_id WITH =, charged_interval WITH &&)`

**Таблиця `debts`.** Заборгованість водія ([SRS-FUN-SES.07](srs.md#srs-fun-ses-07)). `driver_id` незмінний. Послідовність погашення: Booking генерує ідентифікатор платежу (UUIDv7), блокує борг умовним `UPDATE ... SET status = 'in_payment', locked_payment_id = :id WHERE status = 'open'` і лише потім надсилає команду створення платежу; Payment не створює рядок `debt` без цієї команди. Блокування діє до `locked_until`; після цього або за PaymentFailed борг повертається в `open`. Джерела боргу: донарахування за перевищення часу (`overstay`) і повернення платежу поза системою (`payment_reversal`, статус `reversed` LiqPay за вже надану послугу). Повернення поза системою за рядком `debt` відновлює сплачений борг (`paid` → `open`). Оператор може списати борг (`written_off`). Кожна зміна стану записується в `debt_events` у тій самій транзакції. Маркер конкурентності — `xmin`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор боргу |
| `driver_id` | `uuid` | — | NN | Боржник (ЛП → identity.users) |
| `source` | `text` | — | NN, CHECK (IN ('overstay','payment\_reversal')) | Джерело боргу |
| `charge_id` | `uuid` | FK | NULL, UNIQUE, → overstay\_charges | Донарахування (для `overstay`) |
| `reversal_refund_id` | `uuid` | — | NULL, UNIQUE | Повернення поза системою (для `payment_reversal`; ЛП → payment.refunds) |
| `amount` | `numeric(12,2)` | — | NN, CHECK (amount > 0) | Сума |
| `status` | `text` | — | NN, CHECK (IN ('open','in\_payment','paid','written\_off')) | Стан |
| `locked_payment_id` | `uuid` | — | NULL | Платіж, що погашає борг (ЛП → payment.payments) |
| `locked_until` | `timestamptz` | — | NULL | Кінець блокування для платежу |
| `paid_by_payment_id` | `uuid` | — | NULL | Платіж, що погасив борг (ЛП → payment.payments); переноситься з `locked_payment_id` за PaymentSucceeded |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |
| `settled_at` | `timestamptz` | — | NULL | Погашення |

Обмеження таблиці:

- `CHECK ((status = 'in_payment') = (locked_payment_id IS NOT NULL AND locked_until IS NOT NULL))`
- `CHECK ((status = 'paid') = (paid_by_payment_id IS NOT NULL AND settled_at IS NOT NULL))`
- `CHECK ((status = 'written_off') = (settled_at IS NOT NULL AND paid_by_payment_id IS NULL))`
- `CHECK ((source = 'overstay') = (charge_id IS NOT NULL) AND (source = 'payment_reversal') = (reversal_refund_id IS NOT NULL))`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(driver_id) WHERE status IN ('open','in_payment')` | B-tree, частковий | Перевірка боргу перед бронюванням ([SRS-FUN-BKG.07](srs.md#srs-fun-bkg-07)) |
| `(locked_until) WHERE status = 'in_payment'` | B-tree, частковий | Фонове зняття прострочених блокувань (страховка саг) |

**Таблиця `debt_events`.** Історія боргу: блокування, зняття блокування, погашення, відновлення після повернення поза системою, списання. Записи лише додаються (`ON DELETE RESTRICT`), тож відновлення боргу не втрачає відомостей про платіж, яким його було сплачено.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `debt_id` | `uuid` | FK | NN, → debts ON DELETE RESTRICT | Борг |
| `event` | `text` | — | NN, CHECK (IN ('created','locked','unlocked','paid','reopened','written\_off')) | Подія |
| `payment_id` | `uuid` | — | NULL | Платіж (для `locked`, `unlocked`, `paid`; ЛП → payment.payments) |
| `refund_id` | `uuid` | — | NULL | Повернення поза системою (для `reopened`; ЛП → payment.refunds) |
| `occurred_at` | `timestamptz` | — | NN, DEFAULT now() | Момент події |

Обмеження таблиці:

- `CHECK ((event = 'reopened') = (refund_id IS NOT NULL) AND (event IN ('locked','unlocked','paid')) = (payment_id IS NOT NULL))`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(debt_id, occurred_at)` | B-tree | Історія боргу в хронологічному порядку |

**Таблиця `debt_repayment_sagas`.** Стан саги окремого погашення боргів (`createDebtRepayment`). Booking генерує ідентифікатор платежу, блокує борги і надсилає CreatePayment з `notAfter` = `created_at` + 60 с. Якщо PaymentCreated не надійшов до `timeout_at`, блокування знімається (`in_payment` → `open`), а запізніле PaymentCreated для завершеної саги скасовує платіж.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `payment_id` | `uuid` | PK | — | Платіж погашення (ЛП → payment.payments) |
| `driver_id` | `uuid` | — | NN | Водій (ЛП → identity.users) |
| `step` | `text` | — | NN, CHECK (IN ('creating','awaiting\_payment','done')) | Поточний крок |
| `last_payment_event` | `text` | — | NULL, CHECK (IN ('created','succeeded','failed')) | Остання подія Payment |
| `timeout_at` | `timestamptz` | — | NULL | Тайм-аут поточного кроку |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Обмеження таблиці:

- `CHECK ((step = 'done') = (timeout_at IS NULL))`
- `UNIQUE (driver_id) WHERE step <> 'done'` — одне незавершене погашення на водія

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(timeout_at) WHERE step <> 'done'` | B-tree, частковий | Обробка тайм-аутів |

**Таблиця `booking_incidents`.** Інциденти «місце зайняте на початок бронювання». Вікно подання від водія: \[lower(period); lower(period) + 10 хв\]. Інцидент від датчика (подія SpotOccupiedWithoutSession) спершу має стан `awaiting_driver`. Повне повернення на майданчику без датчиків — лише після підтвердження оператором. Маркер конкурентності — `xmin`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `booking_id` | `uuid` | FK | NN, → bookings | Бронювання |
| `spot_id` | `uuid` | FK | NN, → spot\_replica | Початкове місце (знімок) |
| `source` | `text` | — | NN, CHECK (IN ('driver','sensor')) | Джерело |
| `status` | `text` | — | NN, CHECK (IN ('awaiting\_driver','open','resolved')) | Стан |
| `resolution` | `text` | — | NULL, CHECK (IN ('reassigned','refunded','resolved\_on\_site','rejected')) | Рішення |
| `reassigned_spot_id` | `uuid` | FK | NULL, → spot\_replica | Нове місце |
| `detected_at` | `timestamptz` | — | NN | Виявлення або повідомлення |
| `operator_notified_at` | `timestamptz` | — | NULL | Сповіщення оператора |
| `resolved_at` | `timestamptz` | — | NULL | Закриття |
| `resolved_by` | `uuid` | — | NULL | Оператор, що підтвердив (ЛП → identity.users) |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Обмеження таблиці:

- `CHECK ((resolution = 'reassigned') = (reassigned_spot_id IS NOT NULL))`
- `CHECK (reassigned_spot_id <> spot_id)`
- `CHECK ((status = 'resolved') = (resolution IS NOT NULL AND resolved_at IS NOT NULL))`
- `CHECK (status <> 'awaiting_driver' OR source = 'sensor')`
- `UNIQUE (booking_id) WHERE status <> 'resolved'`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(booking_id)` | B-tree | Інциденти бронювання |
| `(status, detected_at) WHERE status <> 'resolved'` | B-tree, частковий | Черга інцидентів оператора |

**Таблиця `push_subscriptions`.** Підписки Web Push водія ([SRS-FUN-NTF.02](srs.md#srs-fun-ntf-02), [NTF.03](srs.md#srs-fun-ntf-03)).

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `driver_id` | `uuid` | — | NN | Водій (ЛП → identity.users) |
| `endpoint` | `text` | UK | NN, CHECK (char\_length \<= 2048) | URL push-сервісу |
| `p256dh` | `text` | — | NN | Відкритий ключ клієнта |
| `auth_secret_ciphertext` | `bytea` | — | NN | Секрет `auth`, зашифрований AES-256-GCM |
| `key_version` | `int` | — | NN | Версія ключа шифрування |
| `expiration_time` | `timestamptz` | — | NULL | Строк дії підписки |
| `last_success_at` | `timestamptz` | — | NULL | Остання успішна доставка |
| `failure_count` | `int` | — | NN, CHECK (>= 0) | Послідовні невдачі |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |
| `deleted_at` | `timestamptz` | — | NULL | Видалення за HTTP 404/410 |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(driver_id) WHERE deleted_at IS NULL` | B-tree, частковий | Розсилка водієві |

**Таблиця `idempotency_keys`.** Ключі `Idempotency-Key` для `POST /bookings` і `POST /debt-repayments` ([SRS-NFR-REL-03](srs.md#srs-nfr-rel-03)), строк 24 год. Ключ створюється з орендою `locked_until` (паралельний запит → `409 IDEMPOTENCY_REQUEST_IN_PROGRESS`); ключ із простроченою орендою може перехопити наступний запит. Відповідь записується в тій самій транзакції, що й бронювання; відповіді 5xx не зберігаються, тож повтор після тимчасового збою обробляється заново. Заголовок `Location` відновлюється з `response_body.id`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `user_id` | `uuid` | PK | — | Автор запиту (ЛП → identity.users) |
| `key` | `text` | PK | CHECK (char\_length \<= 64) | Значення заголовка |
| `request_method` | `text` | — | NN | Метод HTTP |
| `request_path` | `text` | — | NN | Шлях |
| `request_hash` | `bytea` | — | NN | SHA-256 тіла запиту |
| `response_status` | `int` | — | NULL | Збережений код відповіді |
| `response_body` | `jsonb` | — | NULL | Збережене тіло відповіді |
| `locked_until` | `timestamptz` | — | NULL | Оренда незавершеного запиту |
| `created_at` | `timestamptz` | — | NN | Створення |
| `expires_at` | `timestamptz` | — | NN | Кінець зберігання |

Обмеження таблиці:

- `CHECK ((response_status IS NULL) = (locked_until IS NOT NULL))`
- `CHECK (response_status IS NULL OR response_status < 500)`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(expires_at)` | B-tree | Видалення прострочених ключів |

**Таблиця `processed_reversals`.** Оброблені повернення поза системою (дедуплікація повідомлення PaymentReversed, алгоритм 2.7). Обробник вставляє `refund_id` через `INSERT ... ON CONFLICT DO NOTHING`; нуль вставлених рядків означає повторну доставку.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `refund_id` | `uuid` | PK | — | Повернення (ЛП → payment.refunds) |
| `processed_at` | `timestamptz` | — | NN, DEFAULT now() | Обробка |

**Таблиця `status_transitions`.** Журнал переходів статусів бронювань, продовжень, сесій, боргів та інцидентів; запис у тій самій транзакції, що й зміна статусу.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `entity_type` | `text` | — | NN, CHECK (IN ('booking','booking\_extension','parking\_session','debt','booking\_incident')) | Тип сутності |
| `entity_id` | `uuid` | — | NN | Ідентифікатор сутності |
| `from_status` | `text` | — | NULL | Попередній статус |
| `to_status` | `text` | — | NN | Новий статус |
| `changed_at` | `timestamptz` | — | NN | Момент переходу |
| `actor_id` | `uuid` | — | NULL | Ініціатор |
| `reason` | `text` | — | NULL | Причина |
| `correlation_id` | `uuid` | — | NULL | Ідентифікатор повідомлення-причини |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(entity_type, entity_id, changed_at)` | B-tree | Історія сутності |

</details>

**Частина 1: репліки каталогу, бронювання, продовження, сага, повернення**

```mermaid
---
title: "Booking, частина 1: репліки каталогу, бронювання, продовження, сага, повернення"
config:
  layout: elk
  elk:
    nodePlacementStrategy: NETWORK_SIMPLEX
---
erDiagram
  ext_catalog_spots {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  ext_identity_vehicles {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  ext_identity_users {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  ext_catalog_tariff_versions {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  ext_catalog_lots {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  lot_replica {
    uuid lot_id PK "= catalog.lots.id"
    uuid owner_operator_id
    text payment_type "paid | free"
    text payment_type_next
    timestamptz payment_type_effective_from
    text occupancy_source "sensors | drivers"
    bool is_active
    int catalog_version
    timestamptz received_at
  }
  spot_replica {
    uuid spot_id PK "= catalog.spots.id"
    uuid lot_id FK
    bool is_active
    int catalog_version
    timestamptz received_at
  }
  tariff_replica {
    uuid tariff_version_id PK "= catalog.tariff_versions.id"
    uuid lot_id FK
    numeric(12,2) hourly_rate
    timestamptz valid_from
    timestamptz received_at
  }
  vehicle_replica {
    uuid vehicle_id PK "= identity.vehicles.id"
    uuid driver_id "→ identity.users"
    bool is_active
    int version
    timestamptz received_at
  }
  bookings {
    uuid id PK "uuidv7"
    uuid driver_id "→ identity.users"
    uuid vehicle_id "→ identity.vehicles"
    uuid lot_id FK
    uuid spot_id FK
    text kind "immediate | advance"
    tstzrange period "[start; end)"
    int duration_minutes "15–1440, крок 15"
    text status "pending_payment | confirmed | cancelled | expired | completed"
    uuid tariff_version_id FK
    numeric(12,2) base_price
    numeric(12,2) discount_amount
    text discount_source "welcome_benefit | birthday_benefit | promo_code"
    int points_used
    numeric(12,2) points_discount
    numeric(12,2) total_price
    timestamptz expires_at "TTL оплати"
    timestamptz confirmed_at
    timestamptz cancelled_at
    text cancel_reason
    timestamptz created_at
    timestamptz updated_at
  }
  booking_extensions {
    uuid id PK
    uuid booking_id FK
    timestamptz previous_upper
    timestamptz new_upper
    numeric(12,2) amount
    text status "pending_payment | confirmed | failed"
    timestamptz expires_at
    timestamptz created_at
    timestamptz updated_at
  }
  booking_sagas {
    uuid booking_id PK, FK
    uuid payment_id UK "→ payment.payments"
    text step "awaiting_benefits | awaiting_payment | committing_points | done"
    text last_payment_event
    bool benefits_reserved
    bool points_committed
    int attempts
    timestamptz timeout_at
    text last_error
    int version
    timestamptz created_at
    timestamptz updated_at
  }
  booking_refunds {
    uuid id PK
    uuid booking_id FK
    text reason
    numeric(3,2) money_share "0,50 | 1,00"
    numeric(12,2) money_amount
    int points_returned
    uuid idempotency_key UK
    timestamptz requested_at
  }
  cancellations {
    uuid booking_id PK, FK
    text policy "early | late | immediate_window | unpaid"
    numeric(12,2) money_amount
    int points_returned
    bool benefit_returned
    bool promo_released
    uuid refund_id "→ payment.refunds"
    timestamptz cancelled_at
  }

  lot_replica ||--o{ spot_replica : "містить"
  lot_replica ||--o{ tariff_replica : "версії тарифу"
  spot_replica ||--o{ bookings : "бронюється"
  tariff_replica ||--o{ bookings : "ціна за версією"
  bookings ||--o{ booking_extensions : "продовження"
  bookings ||--o| booking_sagas : "оркеструється"
  bookings ||--o| booking_refunds : "розрахунок повернення"
  bookings ||--o| cancellations : "результат скасування"
  ext_catalog_lots ||..o| lot_replica : "репліка за LotChanged"
  ext_catalog_spots ||..o| spot_replica : "репліка за LotChanged"
  ext_catalog_tariff_versions ||..o| tariff_replica : "репліка за TariffVersionCreated"
  ext_identity_users ||..o{ bookings : "водій"
  ext_identity_vehicles ||..o{ bookings : "автомобіль"
  ext_identity_vehicles ||..o| vehicle_replica : "репліка за VehicleRegistered"

  classDef ext fill:#EEEEEE,stroke:#888888,color:#333333
  class ext_catalog_spots ext
  class ext_identity_vehicles ext
  class ext_identity_users ext
  class ext_catalog_tariff_versions ext
  class ext_catalog_lots ext
```

<details>
<summary>Специфікація таблиць: частина 1 (9)</summary>

**Таблиця `lot_replica`.** Репліка майданчиків Catalog. Чинний тип оплати обчислюється в одному місці коду: `CASE WHEN now() >= payment_type_effective_from THEN payment_type_next ELSE payment_type END`. Сесія на безкоштовному майданчику, що триває в момент переходу на платний режим, зберігає знімок `free` до `declared_until`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `lot_id` | `uuid` | PK | — | = catalog.lots.id |
| `owner_operator_id` | `uuid` | — | NN | Власник (адресат сповіщень про інциденти) |
| `payment_type` | `text` | — | NN, CHECK (IN ('paid','free')) | Чинний тип оплати |
| `payment_type_next` | `text` | — | NULL | Запланований тип оплати |
| `payment_type_effective_from` | `timestamptz` | — | NULL | Початок дії; бронювання, що закінчуються пізніше, не приймаються |
| `occupancy_source` | `text` | — | NN, CHECK (IN ('sensors','drivers')) | Джерело даних про зайнятість (правило підтвердження інцидентів оператором) |
| `is_active` | `bool` | — | NN | Майданчик активний |
| `catalog_version` | `int` | — | NN | Остання застосована версія |
| `received_at` | `timestamptz` | — | NN | Отримання події |

Обмеження таблиці:

- `CHECK ((payment_type_next IS NULL) = (payment_type_effective_from IS NULL))`
- `CHECK (payment_type_next IS DISTINCT FROM payment_type)`

**Таблиця `spot_replica`.** Репліка місць Catalog.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `spot_id` | `uuid` | PK | — | = catalog.spots.id |
| `lot_id` | `uuid` | FK | NN, → lot\_replica | Майданчик |
| `is_active` | `bool` | — | NN | Місце використовується |
| `catalog_version` | `int` | — | NN | Остання застосована версія |
| `received_at` | `timestamptz` | — | NN | Отримання події |

Обмеження таблиці:

- `UNIQUE (lot_id, spot_id)`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(lot_id)` | B-tree | Застосування LotChanged; пошук вільного місця для переназначення |

**Таблиця `tariff_replica`.** Репліка версій тарифу. Ціна бронювання розраховується лише з цієї таблиці, не з кешу.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `tariff_version_id` | `uuid` | PK | — | = catalog.tariff\_versions.id |
| `lot_id` | `uuid` | FK | NN, → lot\_replica | Майданчик |
| `hourly_rate` | `numeric(12,2)` | — | NN, CHECK (> 0) | Вартість години, UAH |
| `valid_from` | `timestamptz` | — | NN | Початок дії |
| `received_at` | `timestamptz` | — | NN | Отримання події |

Обмеження таблиці:

- `UNIQUE (lot_id, valid_from)`
- `UNIQUE (lot_id, tariff_version_id)`

**Таблиця `vehicle_replica`.** Репліка автомобілів Identity; оновлюється подіями VehicleRegistered і VehicleRemoved і застосовується лише за умови `version < :incoming`. `createBooking` перевіряє, що `R.vehicleId` є в репліці, активний і належить водієві (`422 VEHICLE_NOT_FOUND`). Зовнішнього ключа з `bookings` немає: видалення автомобіля з профілю не зачіпає історію бронювань.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `vehicle_id` | `uuid` | PK | — | = identity.vehicles.id |
| `driver_id` | `uuid` | — | NN | Власник (ЛП → identity.users) |
| `is_active` | `bool` | — | NN | Автомобіль є в профілі водія |
| `version` | `int` | — | NN, CHECK (>= 1) | Остання застосована версія |
| `received_at` | `timestamptz` | — | NN | Отримання події |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(driver_id) WHERE is_active` | B-tree, частковий | Автомобілі водія |

**Таблиця `bookings`.** Бронювання. Маркер конкурентності — `xmin`. Ціна фіксується за тарифом на момент створення ([SRS-FUN-BKG.04](srs.md#srs-fun-bkg-04)). Для бронювання `immediate` паркувальна сесія створюється автоматично після підтвердження оплати: водій уже на місці, тому далі доступне лише дострокове завершення. Сумарна тривалість разом із продовженнями ≤ 24 год ([SRS-PAR-26](srs.md#srs-par-26)). Переназначення місця за інцидентом змінює `spot_id` і проходить ті самі `EXCLUDE` і складений FK. Бронювання `immediate` до підтвердження резервує `[created_at; created_at + тривалість + 5 хв)`; під час підтвердження період звужується до `[confirmed_at; confirmed_at + тривалість)`, де `confirmed_at` = min(час оплати за даними LiqPay, `created_at` + 5 хв), тож звуження не порушує `EXCLUDE`. Повернення `expired` → `confirmed` (оплата до `expires_at` із запізнілим сповіщенням) проходить ту саму перевірку `EXCLUDE`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор бронювання |
| `driver_id` | `uuid` | — | NN | Водій (ЛП → identity.users) |
| `vehicle_id` | `uuid` | — | NN | Автомобіль з профілю (ЛП → identity.vehicles); для звірки при інциденті |
| `lot_id` | `uuid` | FK | NN | Майданчик |
| `spot_id` | `uuid` | FK | NN, (lot\_id, spot\_id) → spot\_replica | Місце |
| `kind` | `text` | — | NN, CHECK (kind IN ('immediate','advance')) | Вид: «зараз» або завчасне |
| `period` | `tstzrange` | — | NN, межі \[) скінченні, непорожній | Оплачений період \[початок; кінець) |
| `duration_minutes` | `int` | — | NN, CHECK (15…1440, крок 15; `advance` ≥ 60) | Початкова тривалість із запиту (API `durationMinutes`, [SRS-PAR-22](srs.md#srs-par-22)); продовження її не змінюють |
| `status` | `text` | — | NN, CHECK (IN ('pending\_payment','confirmed','cancelled','expired','completed')) | Стан бронювання |
| `tariff_version_id` | `uuid` | FK | NN, (lot\_id, tariff\_version\_id) → tariff\_replica | Версія тарифу |
| `base_price` | `numeric(12,2)` | — | NN, CHECK (>= 0) | Первинна вартість за тарифом |
| `discount_amount` | `numeric(12,2)` | — | NN, CHECK (>= 0) | Знижка за пільгою або промокодом (знімок Loyalty) |
| `discount_source` | `text` | — | NULL, CHECK (IN ('welcome\_benefit','birthday\_benefit','promo\_code')) | Джерело знижки (API `discountSource`); визначає, що повертається під час скасування (пільга чи промокод) |
| `points_used` | `int` | — | NN, CHECK (>= 0) | Списані бали |
| `points_discount` | `numeric(12,2)` | — | NN, CHECK (>= 0) | Вартість списаних балів ([SRS-PAR-38](srs.md#srs-par-38)) |
| `total_price` | `numeric(12,2)` | — | NN | До сплати за первинний період |
| `expires_at` | `timestamptz` | — | NN | Межа оплати: `created_at + 10 хв` (advance, [SRS-PAR-21](srs.md#srs-par-21)), `created_at + 5 хв` (immediate); передається Payment у команді створення платежу (`expiresAt`, для бронювання також `notAfter`) |
| `confirmed_at` | `timestamptz` | — | NULL | Підтвердження після оплати |
| `cancelled_at` | `timestamptz` | — | NULL | Скасування |
| `cancel_reason` | `text` | — | NULL, CHECK (IN ('driver','payment\_reversed','ttl','incident')) | Причина скасування; `payment_reversed` — повне повернення платежу поза системою до початку; компенсація саги за будь-якої причини дає `ttl`, а саму причину зберігає `booking_sagas.last_error` |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Обмеження таблиці:

- `EXCLUDE USING gist (spot_id WITH =, (booking.with_buffer(period)) WITH &&) WHERE (status IN ('pending_payment','confirmed'))`
- `CHECK (NOT isempty(period) AND NOT lower_inf(period) AND NOT upper_inf(period) AND lower_inc(period) AND NOT upper_inc(period))`
- `CHECK (upper(period) - lower(period) >= CASE kind WHEN 'immediate' THEN interval '15 minutes' ELSE interval '1 hour' END AND upper(period) - lower(period) <= interval '24 hours' + CASE WHEN kind = 'immediate' AND confirmed_at IS NULL THEN interval '5 minutes' ELSE interval '0' END)` — допуск +5 хв лише для резерву `immediate` до підтвердження
- `CHECK (duration_minutes BETWEEN 15 AND 1440 AND duration_minutes % 15 = 0 AND (kind = 'immediate' OR duration_minutes >= 60))`
- `CHECK ((discount_amount = 0) = (discount_source IS NULL))`
- `CHECK (kind <> 'immediate' OR lower(period) - created_at <= interval '5 minutes')`
- `CHECK (lower(period) >= created_at - interval '1 minute' AND lower(period) - created_at <= interval '7 days')`
- `CHECK (status <> 'confirmed' OR confirmed_at IS NOT NULL)`
- `CHECK ((status IN ('cancelled','expired')) = (cancel_reason IS NOT NULL))`
- `CHECK ((status = 'expired') = (cancel_reason IS NOT DISTINCT FROM 'ttl'))`
- `CHECK ((points_used = 0) = (points_discount = 0))`
- `UNIQUE (id, driver_id)`
- `CHECK (discount_amount <= base_price AND total_price = base_price - discount_amount - points_discount AND total_price >= 0)`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(spot_id, booking.with_buffer(period)) WHERE status IN (...)` | GiST + btree\_gist | Обмеження EXCLUDE: відсутність перетину з буфером ([SRS-CON-03](srs.md#srs-con-03)) |
| `(driver_id, created_at DESC)` | B-tree | Історія водія; ліміт активних бронювань ([SRS-PAR-24](srs.md#srs-par-24)) |
| `(expires_at) WHERE status = 'pending_payment'` | B-tree, частковий | Завершувач неоплачених бронювань ([SRS-NFR-PERF-07](srs.md#srs-nfr-perf-07)) |

**Таблиця `booking_extensions`.** Продовження бронювання ([SRS-FUN-SES.03](srs.md#srs-fun-ses-03)). `period` розширюється в одній транзакції зі створенням рядка, тому `EXCLUDE` резервує час; за PaymentFailed: `upper(period) := previous_upper` умовним `UPDATE ... WHERE upper(period) = new_upper`. Сплачена сума бронювання = `total_price` + Σ `amount` підтверджених продовжень.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор продовження |
| `booking_id` | `uuid` | FK | NN, → bookings ON DELETE RESTRICT | Бронювання |
| `previous_upper` | `timestamptz` | — | NN | Кінець періоду до продовження |
| `new_upper` | `timestamptz` | — | NN, CHECK (new\_upper > previous\_upper) | Новий кінець періоду (крок 15 хв, [SRS-PAR-26](srs.md#srs-par-26)) |
| `amount` | `numeric(12,2)` | — | NN, CHECK (amount > 0) | Доплата |
| `status` | `text` | — | NN, CHECK (IN ('pending\_payment','confirmed','failed')) | Стан |
| `expires_at` | `timestamptz` | — | NN | TTL оплати доплати |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Обмеження таблиці:

- `UNIQUE (booking_id) WHERE status = 'pending_payment'`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(booking_id)` | B-tree | Продовження бронювання; сплачена сума |

**Таблиця `booking_sagas`.** Стан оркестрованої саги «бронювання → оплата → лояльність» (алгоритми 1.1–1.9, підрозділ 2.6). Захищено токеном конкурентності ([SRS-NFR-REL-07](srs.md#srs-nfr-rel-07)). Поле API `Booking.paymentState` не зберігається, а обчислюється в такому порядку: `payment_id IS NULL` → `not_required`; `last_payment_event = 'succeeded'` → `paid`; `last_payment_event = 'failed'` або `bookings.status IN ('cancelled','expired')` → `failed`; `last_payment_event = 'created'` → `awaiting_payment`; інакше → `creating`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `booking_id` | `uuid` | PK, FK | → bookings ON DELETE RESTRICT | Бронювання |
| `payment_id` | `uuid` | UK | NULL | Платіж саги (ЛП → payment.payments); генерує Booking (UUIDv7) до команди CreatePayment; NULL — сума до сплати 0,00 UAH |
| `step` | `text` | — | NN, CHECK (IN ('awaiting\_benefits','awaiting\_payment','committing\_points','done')) | Поточний крок; компенсація виконується в одній транзакції й одразу дає `done` |
| `last_payment_event` | `text` | — | NULL, CHECK (IN ('created','succeeded','failed')) | Остання отримана подія Payment; `created` → `paymentState: awaiting_payment` у контракті |
| `benefits_reserved` | `bool` | — | NN | Пільги й бали зарезервовано |
| `points_committed` | `bool` | — | NN | Бали списано й нараховано |
| `attempts` | `int` | — | NN, DEFAULT 0, CHECK (>= 0) | Повтори `CommitPoints` за тайм-аутом (≤ `N_MAX`, алгоритм 1.7) |
| `timeout_at` | `timestamptz` | — | NULL | Тайм-аут поточного кроку |
| `last_error` | `text` | — | NULL | Остання помилка кроку |
| `version` | `int` | — | NN | Токен оптимістичної конкурентності |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(timeout_at) WHERE step <> 'done'` | B-tree, частковий | Обробка тайм-аутів |

Обмеження таблиці:

- `CHECK ((step = 'done') = (timeout_at IS NULL))` — кожен незавершений крок має тайм-аут
- `CHECK (payment_id IS NOT NULL OR last_payment_event IS NULL)` — без платежу подій Payment немає

**Таблиця `booking_refunds`.** Розрахунок повернень за правилом скасування (виконує Booking; Payment отримує команду RefundRequested з сумами за рядками). Одне повернення на бронювання: після скасування бронювання повторне скасування неможливе.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `booking_id` | `uuid` | FK | NN, → bookings | Бронювання |
| `reason` | `text` | — | NN, CHECK (IN ('cancelled\_early','cancelled\_late','immediate\_cancel','late\_payment','incident')) | Підстава |
| `money_share` | `numeric(3,2)` | — | NN, CHECK (money\_share IN (0.50, 1.00)) | Частка повернення грошей |
| `money_amount` | `numeric(12,2)` | — | NN, CHECK (>= 0) | Сума до повернення, округлена за [SRS-PAR-33](srs.md#srs-par-33) |
| `points_returned` | `int` | — | NN, CHECK (>= 0) | Бали до повернення (floor) |
| `idempotency_key` | `uuid` | UK | NN | Ключ команди RefundRequested (той самий у payment.refunds) |
| `requested_at` | `timestamptz` | — | NN | Надсилання команди |

Обмеження таблиці:

- `UNIQUE (booking_id)`

**Таблиця `cancellations`.** Результат скасування водієм (`cancelBooking`), який повертає `getCancellation` (API `Cancellation`). Створюється для кожного скасування, зокрема для політики `unpaid` без повернень; гроші й бали додатково фіксує `booking_refunds`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `booking_id` | `uuid` | PK, FK | → bookings ON DELETE RESTRICT | Бронювання |
| `policy` | `text` | — | NN, CHECK (IN ('early','late','immediate\_window','unpaid')) | Застосована політика (API `CancellationPolicy`) |
| `money_amount` | `numeric(12,2)` | — | NN, CHECK (>= 0) | Сума до повернення (API `moneyRefund`) |
| `points_returned` | `int` | — | NN, CHECK (>= 0) | Бали до повернення |
| `benefit_returned` | `bool` | — | NN | Пільгу повернуто (API `benefitReturned`) |
| `promo_released` | `bool` | — | NN | Промокод звільнено (API `promoCodeReleased`) |
| `refund_id` | `uuid` | — | NULL | Повернення коштів (= `booking_refunds.idempotency_key` = payment.refunds.id, API `refundId`) |
| `cancelled_at` | `timestamptz` | — | NN | Момент скасування |

Обмеження таблиці:

- `CHECK (policy <> 'unpaid' OR (money_amount = 0 AND points_returned = 0 AND NOT benefit_returned AND NOT promo_released))`
- `CHECK (NOT (benefit_returned OR promo_released) OR policy IN ('early','immediate_window'))` — пільга й промокод повертаються лише за повного повернення
- `CHECK ((money_amount > 0) = (refund_id IS NOT NULL))`

</details>

**Частина 2: сесії, донарахування, борги, інциденти**

```mermaid
---
title: "Booking, частина 2: сесії, донарахування, борги, інциденти"
config:
  layout: elk
  elk:
    nodePlacementStrategy: NETWORK_SIMPLEX
---
erDiagram
  bookings {
    uuid id PK "див. іншу частину схеми"
  }
  ext_identity_users {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  ext_payment_payments {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  lot_replica {
    uuid lot_id PK "див. іншу частину схеми"
  }
  tariff_replica {
    uuid tariff_version_id PK "див. іншу частину схеми"
  }
  spot_replica {
    uuid spot_id PK "див. іншу частину схеми"
  }
  parking_sessions {
    uuid id PK
    uuid driver_id "→ identity.users"
    uuid vehicle_id "→ identity.vehicles"
    uuid lot_id FK
    text lot_payment_type "знімок"
    uuid spot_id FK
    uuid booking_id FK
    timestamptz started_at
    timestamptz declared_until
    text status "active | awaiting_confirmation | unconfirmed | completed"
    timestamptz ended_at
    text end_source
    timestamptz created_at
    timestamptz updated_at
  }
  spot_occupancy_intervals {
    uuid spot_id PK, FK
    tstzrange occupied PK "WITHOUT OVERLAPS"
    timestamptz received_at
  }
  overstay_charges {
    uuid id PK
    uuid session_id FK
    uuid tariff_version_id FK
    numeric(12,2) quarter_rate
    tstzrange charged_interval
    int started_quarters
    numeric(12,2) amount
    timestamptz created_at
  }
  debts {
    uuid id PK
    uuid driver_id "→ identity.users"
    text source "overstay | payment_reversal"
    uuid charge_id FK "NULL для payment_reversal"
    uuid reversal_refund_id "→ payment.refunds"
    numeric(12,2) amount
    text status "open | in_payment | paid | written_off"
    uuid locked_payment_id "→ payment.payments"
    timestamptz locked_until
    uuid paid_by_payment_id "→ payment.payments"
    timestamptz created_at
    timestamptz updated_at
    timestamptz settled_at
  }
  debt_events {
    uuid id PK
    uuid debt_id FK
    text event "created | locked | unlocked | paid | reopened | written_off"
    uuid payment_id "→ payment.payments"
    uuid refund_id "→ payment.refunds"
    timestamptz occurred_at
  }
  debt_repayment_sagas {
    uuid payment_id PK "→ payment.payments"
    uuid driver_id "→ identity.users"
    text step "creating | awaiting_payment | done"
    text last_payment_event
    timestamptz timeout_at
    timestamptz created_at
    timestamptz updated_at
  }
  booking_incidents {
    uuid id PK
    uuid booking_id FK
    uuid spot_id FK
    text source "driver | sensor"
    text status "awaiting_driver | open | resolved"
    text resolution
    uuid reassigned_spot_id FK
    timestamptz detected_at
    timestamptz operator_notified_at
    timestamptz resolved_at
    uuid resolved_by
    timestamptz created_at
    timestamptz updated_at
  }

  lot_replica ||--o{ parking_sessions : "сесії"
  spot_replica |o--o{ parking_sessions : "місце сесії"
  bookings |o--o| parking_sessions : "переходить у сесію"
  spot_replica ||--o{ spot_occupancy_intervals : "зайнятість за датчиком"
  parking_sessions ||--o{ overstay_charges : "донарахування"
  tariff_replica ||--o{ overstay_charges : "ставка"
  overstay_charges ||--o| debts : "заборгованість"
  debts ||--o{ debt_events : "історія"
  bookings ||--o{ booking_incidents : "інциденти"
  spot_replica ||--o{ booking_incidents : "початкове місце"
  spot_replica |o--o{ booking_incidents : "нове місце"
  ext_identity_users ||..o{ parking_sessions : "водій"
  ext_identity_users ||..o{ debts : "боржник"
  ext_payment_payments |o..o{ debts : "погашення (locked_payment_id)"
  ext_identity_users ||..o{ debt_repayment_sagas : "боржник"
  ext_payment_payments ||..o| debt_repayment_sagas : "платіж погашення"

  classDef ext fill:#EEEEEE,stroke:#888888,color:#333333
  class ext_identity_users ext
  class ext_payment_payments ext
  classDef ref fill:#FFF4D6,stroke:#B58900,color:#333333
  class bookings ref
  class lot_replica ref
  class tariff_replica ref
  class spot_replica ref
```

<details>
<summary>Специфікація таблиць: частина 2 (7)</summary>

**Таблиця `parking_sessions`.** Паркувальні сесії ([SRS-FUN-SES.01](srs.md#srs-fun-ses-01)–08). На платному майданчику сесія завжди створюється з бронювання; тип оплати фіксується знімком (навмисна денормалізація для CHECK). Маркер конкурентності — `xmin`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор сесії |
| `driver_id` | `uuid` | — | NN | Водій (ЛП → identity.users) |
| `vehicle_id` | `uuid` | — | NULL | Автомобіль (ЛП → identity.vehicles) |
| `lot_id` | `uuid` | FK | NN, → lot\_replica | Майданчик |
| `lot_payment_type` | `text` | — | NN, CHECK (IN ('paid','free')) | Знімок типу оплати на момент створення |
| `spot_id` | `uuid` | FK | NULL, (lot\_id, spot\_id) → spot\_replica(lot\_id, spot\_id) | Місце (для платного майданчика — з бронювання) |
| `booking_id` | `uuid` | FK | NULL, UNIQUE, (booking\_id, driver\_id) → bookings(id, driver\_id) ON DELETE RESTRICT | Бронювання; NULL лише на безкоштовному майданчику |
| `started_at` | `timestamptz` | — | NN | Реєстрація прибуття |
| `declared_until` | `timestamptz` | — | NN, CHECK (declared\_until > started\_at) | Заявлений кінець стоянки: для сесії з бронюванням дорівнює `upper(period)`, для безкоштовного майданчика задається водієм |
| `status` | `text` | — | NN, CHECK (IN ('active','awaiting\_confirmation','unconfirmed','completed')) | Стан ([SRS-FUN-SES.05](srs.md#srs-fun-ses-05)) |
| `ended_at` | `timestamptz` | — | NULL | Завершення |
| `end_source` | `text` | — | NULL, CHECK (IN ('driver','sensor')) | Хто підтвердив виїзд |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Обмеження таблиці:

- `CHECK (lot_payment_type = 'free' OR booking_id IS NOT NULL)`
- `CHECK ((status = 'completed') = (ended_at IS NOT NULL))`
- `CHECK ((ended_at IS NULL) = (end_source IS NULL))`
- `UNIQUE (spot_id) WHERE status IN ('active','awaiting_confirmation')`
- `UNIQUE (vehicle_id) WHERE status = 'active'`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(driver_id, started_at DESC)` | B-tree | Історія водія |
| `(declared_until) WHERE status = 'active'` | B-tree, частковий | Нагадування й перехід «Очікує підтвердження» |

**Таблиця `spot_occupancy_intervals`.** Інтервали `OCCUPIED` за датчиком для розрахунку донарахування ([SRS-FUN-SES.08](srs.md#srs-fun-ses-08)); дані з події SpotStateChanged. Строк зберігання 90 діб.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `spot_id` | `uuid` | PK, FK | → spot\_replica | Місце |
| `occupied` | `tstzrange` | PK | WITHOUT OVERLAPS, межі \[) скінченні | Інтервал зайнятості |
| `received_at` | `timestamptz` | — | NN | Отримання події |

Обмеження таблиці:

- `PRIMARY KEY (spot_id, occupied WITHOUT OVERLAPS)`

**Таблиця `overstay_charges`.** Донарахування за перевищення: 1,5 × тариф за кожні розпочаті 15 хв після пільгового періоду ([SRS-PAR-28](srs.md#srs-par-28), PAR-29).

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `session_id` | `uuid` | FK | NN, → parking\_sessions ON DELETE RESTRICT | Сесія |
| `tariff_version_id` | `uuid` | FK | NN, → tariff\_replica | Тариф, за яким розраховано |
| `quarter_rate` | `numeric(12,2)` | — | NN, CHECK (> 0) | Ставка за 15 хв (знімок) |
| `charged_interval` | `tstzrange` | — | NN, межі \[) скінченні | Інтервал донарахування |
| `started_quarters` | `int` | — | NN, CHECK (> 0) | Кількість розпочатих 15-хвилинних інтервалів |
| `amount` | `numeric(12,2)` | — | NN, CHECK (amount = started\_quarters \* quarter\_rate) | Сума |
| `created_at` | `timestamptz` | — | NN | Створення |

Обмеження таблиці:

- `EXCLUDE USING gist (session_id WITH =, charged_interval WITH &&)`

**Таблиця `debts`.** Заборгованість водія ([SRS-FUN-SES.07](srs.md#srs-fun-ses-07)). `driver_id` незмінний. Послідовність погашення: Booking генерує ідентифікатор платежу (UUIDv7), блокує борг умовним `UPDATE ... SET status = 'in_payment', locked_payment_id = :id WHERE status = 'open'` і лише потім надсилає команду створення платежу; Payment не створює рядок `debt` без цієї команди. Блокування діє до `locked_until`; після цього або за PaymentFailed борг повертається в `open`. Джерела боргу: донарахування за перевищення часу (`overstay`) і повернення платежу поза системою (`payment_reversal`, статус `reversed` LiqPay за вже надану послугу). Повернення поза системою за рядком `debt` відновлює сплачений борг (`paid` → `open`). Оператор може списати борг (`written_off`). Кожна зміна стану записується в `debt_events` у тій самій транзакції. Маркер конкурентності — `xmin`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор боргу |
| `driver_id` | `uuid` | — | NN | Боржник (ЛП → identity.users) |
| `source` | `text` | — | NN, CHECK (IN ('overstay','payment\_reversal')) | Джерело боргу |
| `charge_id` | `uuid` | FK | NULL, UNIQUE, → overstay\_charges | Донарахування (для `overstay`) |
| `reversal_refund_id` | `uuid` | — | NULL, UNIQUE | Повернення поза системою (для `payment_reversal`; ЛП → payment.refunds) |
| `amount` | `numeric(12,2)` | — | NN, CHECK (amount > 0) | Сума |
| `status` | `text` | — | NN, CHECK (IN ('open','in\_payment','paid','written\_off')) | Стан |
| `locked_payment_id` | `uuid` | — | NULL | Платіж, що погашає борг (ЛП → payment.payments) |
| `locked_until` | `timestamptz` | — | NULL | Кінець блокування для платежу |
| `paid_by_payment_id` | `uuid` | — | NULL | Платіж, що погасив борг (ЛП → payment.payments); переноситься з `locked_payment_id` за PaymentSucceeded |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |
| `settled_at` | `timestamptz` | — | NULL | Погашення |

Обмеження таблиці:

- `CHECK ((status = 'in_payment') = (locked_payment_id IS NOT NULL AND locked_until IS NOT NULL))`
- `CHECK ((status = 'paid') = (paid_by_payment_id IS NOT NULL AND settled_at IS NOT NULL))`
- `CHECK ((status = 'written_off') = (settled_at IS NOT NULL AND paid_by_payment_id IS NULL))`
- `CHECK ((source = 'overstay') = (charge_id IS NOT NULL) AND (source = 'payment_reversal') = (reversal_refund_id IS NOT NULL))`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(driver_id) WHERE status IN ('open','in_payment')` | B-tree, частковий | Перевірка боргу перед бронюванням ([SRS-FUN-BKG.07](srs.md#srs-fun-bkg-07)) |
| `(locked_until) WHERE status = 'in_payment'` | B-tree, частковий | Фонове зняття прострочених блокувань (страховка саг) |

**Таблиця `debt_events`.** Історія боргу: блокування, зняття блокування, погашення, відновлення після повернення поза системою, списання. Записи лише додаються (`ON DELETE RESTRICT`), тож відновлення боргу не втрачає відомостей про платіж, яким його було сплачено.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `debt_id` | `uuid` | FK | NN, → debts ON DELETE RESTRICT | Борг |
| `event` | `text` | — | NN, CHECK (IN ('created','locked','unlocked','paid','reopened','written\_off')) | Подія |
| `payment_id` | `uuid` | — | NULL | Платіж (для `locked`, `unlocked`, `paid`; ЛП → payment.payments) |
| `refund_id` | `uuid` | — | NULL | Повернення поза системою (для `reopened`; ЛП → payment.refunds) |
| `occurred_at` | `timestamptz` | — | NN, DEFAULT now() | Момент події |

Обмеження таблиці:

- `CHECK ((event = 'reopened') = (refund_id IS NOT NULL) AND (event IN ('locked','unlocked','paid')) = (payment_id IS NOT NULL))`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(debt_id, occurred_at)` | B-tree | Історія боргу в хронологічному порядку |

**Таблиця `debt_repayment_sagas`.** Стан саги окремого погашення боргів (`createDebtRepayment`). Booking генерує ідентифікатор платежу, блокує борги і надсилає CreatePayment з `notAfter` = `created_at` + 60 с. Якщо PaymentCreated не надійшов до `timeout_at`, блокування знімається (`in_payment` → `open`), а запізніле PaymentCreated для завершеної саги скасовує платіж.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `payment_id` | `uuid` | PK | — | Платіж погашення (ЛП → payment.payments) |
| `driver_id` | `uuid` | — | NN | Водій (ЛП → identity.users) |
| `step` | `text` | — | NN, CHECK (IN ('creating','awaiting\_payment','done')) | Поточний крок |
| `last_payment_event` | `text` | — | NULL, CHECK (IN ('created','succeeded','failed')) | Остання подія Payment |
| `timeout_at` | `timestamptz` | — | NULL | Тайм-аут поточного кроку |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Обмеження таблиці:

- `CHECK ((step = 'done') = (timeout_at IS NULL))`
- `UNIQUE (driver_id) WHERE step <> 'done'` — одне незавершене погашення на водія

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(timeout_at) WHERE step <> 'done'` | B-tree, частковий | Обробка тайм-аутів |

**Таблиця `booking_incidents`.** Інциденти «місце зайняте на початок бронювання». Вікно подання від водія: \[lower(period); lower(period) + 10 хв\]. Інцидент від датчика (подія SpotOccupiedWithoutSession) спершу має стан `awaiting_driver`. Повне повернення на майданчику без датчиків — лише після підтвердження оператором. Маркер конкурентності — `xmin`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `booking_id` | `uuid` | FK | NN, → bookings | Бронювання |
| `spot_id` | `uuid` | FK | NN, → spot\_replica | Початкове місце (знімок) |
| `source` | `text` | — | NN, CHECK (IN ('driver','sensor')) | Джерело |
| `status` | `text` | — | NN, CHECK (IN ('awaiting\_driver','open','resolved')) | Стан |
| `resolution` | `text` | — | NULL, CHECK (IN ('reassigned','refunded','resolved\_on\_site','rejected')) | Рішення |
| `reassigned_spot_id` | `uuid` | FK | NULL, → spot\_replica | Нове місце |
| `detected_at` | `timestamptz` | — | NN | Виявлення або повідомлення |
| `operator_notified_at` | `timestamptz` | — | NULL | Сповіщення оператора |
| `resolved_at` | `timestamptz` | — | NULL | Закриття |
| `resolved_by` | `uuid` | — | NULL | Оператор, що підтвердив (ЛП → identity.users) |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Обмеження таблиці:

- `CHECK ((resolution = 'reassigned') = (reassigned_spot_id IS NOT NULL))`
- `CHECK (reassigned_spot_id <> spot_id)`
- `CHECK ((status = 'resolved') = (resolution IS NOT NULL AND resolved_at IS NOT NULL))`
- `CHECK (status <> 'awaiting_driver' OR source = 'sensor')`
- `UNIQUE (booking_id) WHERE status <> 'resolved'`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(booking_id)` | B-tree | Інциденти бронювання |
| `(status, detected_at) WHERE status <> 'resolved'` | B-tree, частковий | Черга інцидентів оператора |

</details>

**Частина 3: службові таблиці**

```mermaid
---
title: "Booking, частина 3: службові таблиці"
config:
  layout: elk
  elk:
    nodePlacementStrategy: NETWORK_SIMPLEX
---
erDiagram
  bookings {
    uuid id PK "див. іншу частину схеми"
  }
  ext_identity_users {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  push_subscriptions {
    uuid id PK
    uuid driver_id "→ identity.users"
    text endpoint UK
    text p256dh
    bytea auth_secret_ciphertext "AES-256-GCM"
    int key_version
    timestamptz expiration_time
    timestamptz last_success_at
    int failure_count
    timestamptz created_at
    timestamptz updated_at
    timestamptz deleted_at
  }
  idempotency_keys {
    uuid user_id PK
    text key PK
    text request_method
    text request_path
    bytea request_hash
    int response_status
    jsonb response_body
    timestamptz locked_until
    timestamptz created_at
    timestamptz expires_at
  }
  processed_reversals {
    uuid refund_id PK "→ payment.refunds"
    timestamptz processed_at
  }
  status_transitions {
    uuid id PK
    text entity_type
    uuid entity_id
    text from_status
    text to_status
    timestamptz changed_at
    uuid actor_id
    text reason
    uuid correlation_id
  }

  bookings ||..o{ status_transitions : "entity_id, без FK"
  ext_identity_users ||..o{ push_subscriptions : "підписник"
  ext_identity_users ||..o{ idempotency_keys : "автор запиту"

  classDef ext fill:#EEEEEE,stroke:#888888,color:#333333
  class ext_identity_users ext
  classDef ref fill:#FFF4D6,stroke:#B58900,color:#333333
  class bookings ref
```

<details>
<summary>Специфікація таблиць: частина 3 (4)</summary>

**Таблиця `push_subscriptions`.** Підписки Web Push водія ([SRS-FUN-NTF.02](srs.md#srs-fun-ntf-02), [NTF.03](srs.md#srs-fun-ntf-03)).

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `driver_id` | `uuid` | — | NN | Водій (ЛП → identity.users) |
| `endpoint` | `text` | UK | NN, CHECK (char\_length \<= 2048) | URL push-сервісу |
| `p256dh` | `text` | — | NN | Відкритий ключ клієнта |
| `auth_secret_ciphertext` | `bytea` | — | NN | Секрет `auth`, зашифрований AES-256-GCM |
| `key_version` | `int` | — | NN | Версія ключа шифрування |
| `expiration_time` | `timestamptz` | — | NULL | Строк дії підписки |
| `last_success_at` | `timestamptz` | — | NULL | Остання успішна доставка |
| `failure_count` | `int` | — | NN, CHECK (>= 0) | Послідовні невдачі |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |
| `deleted_at` | `timestamptz` | — | NULL | Видалення за HTTP 404/410 |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(driver_id) WHERE deleted_at IS NULL` | B-tree, частковий | Розсилка водієві |

**Таблиця `idempotency_keys`.** Ключі `Idempotency-Key` для `POST /bookings` і `POST /debt-repayments` ([SRS-NFR-REL-03](srs.md#srs-nfr-rel-03)), строк 24 год. Ключ створюється з орендою `locked_until` (паралельний запит → `409 IDEMPOTENCY_REQUEST_IN_PROGRESS`); ключ із простроченою орендою може перехопити наступний запит. Відповідь записується в тій самій транзакції, що й бронювання; відповіді 5xx не зберігаються, тож повтор після тимчасового збою обробляється заново. Заголовок `Location` відновлюється з `response_body.id`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `user_id` | `uuid` | PK | — | Автор запиту (ЛП → identity.users) |
| `key` | `text` | PK | CHECK (char\_length \<= 64) | Значення заголовка |
| `request_method` | `text` | — | NN | Метод HTTP |
| `request_path` | `text` | — | NN | Шлях |
| `request_hash` | `bytea` | — | NN | SHA-256 тіла запиту |
| `response_status` | `int` | — | NULL | Збережений код відповіді |
| `response_body` | `jsonb` | — | NULL | Збережене тіло відповіді |
| `locked_until` | `timestamptz` | — | NULL | Оренда незавершеного запиту |
| `created_at` | `timestamptz` | — | NN | Створення |
| `expires_at` | `timestamptz` | — | NN | Кінець зберігання |

Обмеження таблиці:

- `CHECK ((response_status IS NULL) = (locked_until IS NOT NULL))`
- `CHECK (response_status IS NULL OR response_status < 500)`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(expires_at)` | B-tree | Видалення прострочених ключів |

**Таблиця `processed_reversals`.** Оброблені повернення поза системою (дедуплікація повідомлення PaymentReversed, алгоритм 2.7). Обробник вставляє `refund_id` через `INSERT ... ON CONFLICT DO NOTHING`; нуль вставлених рядків означає повторну доставку.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `refund_id` | `uuid` | PK | — | Повернення (ЛП → payment.refunds) |
| `processed_at` | `timestamptz` | — | NN, DEFAULT now() | Обробка |

**Таблиця `status_transitions`.** Журнал переходів статусів бронювань, продовжень, сесій, боргів та інцидентів; запис у тій самій транзакції, що й зміна статусу.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `entity_type` | `text` | — | NN, CHECK (IN ('booking','booking\_extension','parking\_session','debt','booking\_incident')) | Тип сутності |
| `entity_id` | `uuid` | — | NN | Ідентифікатор сутності |
| `from_status` | `text` | — | NULL | Попередній статус |
| `to_status` | `text` | — | NN | Новий статус |
| `changed_at` | `timestamptz` | — | NN | Момент переходу |
| `actor_id` | `uuid` | — | NULL | Ініціатор |
| `reason` | `text` | — | NULL | Причина |
| `correlation_id` | `uuid` | — | NULL | Ідентифікатор повідомлення-причини |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(entity_type, entity_id, changed_at)` | B-tree | Історія сутності |

</details>

### Схема `payment` (Payment Service)

Платежі LiqPay (лише sandbox), рядки платежу, повернення, журнал callback. Посилання одностороннє: payment → booking через `payment_lines`. Фінансові таблиці незмінні: ролі не мають права DELETE.

```mermaid
---
title: "Схема payment (Payment Service)"
config:
  layout: elk
  elk:
    nodePlacementStrategy: NETWORK_SIMPLEX
---
erDiagram
  ext_identity_users {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  ext_booking_bookings {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  ext_booking_booking_extensions {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  ext_booking_debts {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  payments {
    uuid id PK "uuidv7"
    text order_id UK
    uuid payer_ref "→ identity.users"
    text status "pending | paid | failed | refunded | partially_refunded"
    numeric(12,2) amount
    text currency
    bigint liqpay_payment_id UK
    text liqpay_status
    timestamptz expires_at
    timestamptz paid_at
    timestamptz next_reconcile_at
    int reconcile_attempts
    timestamptz closed_at
    timestamptz created_at
    timestamptz updated_at
  }
  payment_lines {
    uuid id PK
    uuid payment_id FK
    text kind "booking | booking_extension | debt"
    uuid reference_id "→ booking"
    numeric(12,2) amount
    numeric(12,2) refunded_amount
    timestamptz created_at
  }
  refunds {
    uuid id PK
    uuid payment_id FK
    uuid payment_line_id FK
    numeric(12,2) amount
    text status "requested | succeeded | failed"
    text reason
    uuid idempotency_key UK
    text liqpay_refund_id
    timestamptz requested_at
    timestamptz attempted_at
    timestamptz completed_at
    timestamptz updated_at
  }
  liqpay_callbacks {
    uuid id PK
    uuid payment_id FK
    text order_id
    text raw_data
    text signature
    jsonb payload
    text liqpay_status
    bool signature_valid
    timestamptz received_at
    timestamptz processed_at
    text processing_error
  }
  processed_callbacks {
    text dedup_key PK
    uuid callback_id FK "NULL для команди оператора"
    timestamptz processed_at
  }
  payment_incidents {
    uuid id PK
    uuid payment_id FK
    uuid callback_id FK
    uuid refund_id "→ refunds"
    text code
    numeric(12,2) amount
    text status "open | resolved"
    text resolution
    uuid resolved_by
    timestamptz resolved_at
    timestamptz created_at
  }
  status_transitions {
    uuid id PK
    text entity_type
    uuid entity_id
    text from_status
    text to_status
    timestamptz changed_at
    uuid actor_id
    text reason
    uuid correlation_id
  }

  payments ||--|{ payment_lines : "складається з"
  payment_lines ||--o{ refunds : "повертається"
  payments ||--o{ liqpay_callbacks : "callback"
  payments |o--o{ payment_incidents : "інциденти"
  liqpay_callbacks |o--o{ payment_incidents : "інцидент callback"
  liqpay_callbacks |o--o| processed_callbacks : "ключ дедуплікації"
  payments ||..o{ status_transitions : "entity_id, без FK"
  ext_identity_users ||..o{ payments : "платник (псевдонім)"
  ext_booking_bookings |o..o{ payment_lines : "рядок booking"
  ext_booking_booking_extensions |o..o{ payment_lines : "рядок booking_extension"
  ext_booking_debts |o..o{ payment_lines : "рядок debt"

  classDef ext fill:#EEEEEE,stroke:#888888,color:#333333
  class ext_identity_users ext
  class ext_booking_bookings ext
  class ext_booking_booking_extensions ext
  class ext_booking_debts ext
```

<details>
<summary>Специфікація таблиць (6)</summary>

**Таблиця `payments`.** Платежі. Маркер конкурентності — `xmin`. Прострочений `pending` переводиться в `failed` з публікацією PaymentFailed.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор платежу |
| `order_id` | `text` | UK | NN, CHECK (order\_id = id::text) | `order_id` LiqPay; дорівнює ідентифікатору платежу, який генерує Booking |
| `payer_ref` | `uuid` | — | NN | Платник (ЛП → identity.users) з команди CreatePayment (`payerId`); `getPayment` повертає платіж лише власнику (`payer_ref = sub`); псевдонімізується за SubjectErasureRequested |
| `status` | `text` | — | NN, CHECK (IN ('pending','paid','failed','refunded','partially\_refunded')) | Внутрішній статус ([SRS-FUN-PAY.04](srs.md#srs-fun-pay-04)) |
| `amount` | `numeric(12,2)` | — | NN, CHECK (amount > 0) | Сума = Σ payment\_lines.amount |
| `currency` | `text` | — | NN, CHECK (currency = 'UAH') | Валюта ([SRS-PAR-32](srs.md#srs-par-32)) |
| `liqpay_payment_id` | `bigint` | UK | NULL | Ідентифікатор транзакції LiqPay |
| `liqpay_status` | `text` | — | NULL | Останній статус LiqPay |
| `expires_at` | `timestamptz` | — | NN | Межа оплати з команди CreatePayment: межа бронювання (`created_at + 5 хв` для `immediate`, `created_at + 10 хв` для `advance`) або `created_at + 10 хв` платежу для погашення боргу |
| `paid_at` | `timestamptz` | — | NULL | Момент оплати |
| `next_reconcile_at` | `timestamptz` | — | NULL | Наступна звірка ([SRS-PAR-34](srs.md#srs-par-34)) |
| `reconcile_attempts` | `int` | — | NN, CHECK (>= 0) | Кількість звірок |
| `closed_at` | `timestamptz` | — | NULL | Форму оплати закрито командою CancelPayment; `checkout = null`, оплата після цього обробляється як пізня (`late_payment`) |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Обмеження таблиці:

- `CHECK ((status IN ('paid','refunded','partially_refunded')) = (paid_at IS NOT NULL))`
- `CHECK (order_id = id::text)`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(next_reconcile_at) WHERE status IN ('pending','failed') AND next_reconcile_at IS NOT NULL` | B-tree, частковий | Звірка ([SRS-FUN-PAY.05](srs.md#srs-fun-pay-05)), зокрема успішного callback з невалідним `end_date` для платежу `failed` |
| `(expires_at) WHERE status = 'pending'` | B-tree, частковий | Завершувач прострочених платежів |
| `(payer_ref, created_at DESC)` | B-tree | Історія платежів водія |

**Таблиця `payment_lines`.** Рядки платежу ([SRS-FUN-PAY.07](srs.md#srs-fun-pay-07)).

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор рядка |
| `payment_id` | `uuid` | FK | NN, → payments ON DELETE RESTRICT | Платіж |
| `kind` | `text` | — | NN, CHECK (IN ('booking','booking\_extension','debt')) | Вид рядка |
| `reference_id` | `uuid` | — | NN | bookings.id, booking\_extensions.id або debts.id (ЛП → booking) |
| `amount` | `numeric(12,2)` | — | NN, CHECK (amount > 0) | Сума рядка |
| `refunded_amount` | `numeric(12,2)` | — | NN, DEFAULT 0, CHECK (refunded\_amount BETWEEN 0 AND amount) | Сума повернень за рядком; збільшується умовним `UPDATE` в одній транзакції зі створенням повернення |
| `created_at` | `timestamptz` | — | NN | Створення |

Обмеження таблиці:

- `UNIQUE (payment_id, id)`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(payment_id)` | B-tree | Рядки платежу |
| `(kind, reference_id)` | B-tree | Пошук платежу за бронюванням або боргом |

**Таблиця `refunds`.** Повернення коштів за командою RefundRequested (суми розраховує Booking). Інваріант «Σ повернень ≤ сума рядка» забезпечує БД: створення повернення і `UPDATE payment_lines SET refunded_amount = refunded_amount + :amount WHERE id = :line` виконуються в одній транзакції, а `CHECK (refunded_amount BETWEEN 0 AND amount)` відхиляє перевищення; невдале повернення (`failed`) зменшує агрегат. Власне повернення переходить `requested` → `succeeded`/`failed` за відповіддю LiqPay на `action=refund` (`liqpay_refund_id`). Callback `reversed` звіряється з власними поверненнями; лише залишок понад них записується з підставою `provider_reversal` (повернення поза системою).

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `payment_id` | `uuid` | FK | NN | Платіж |
| `payment_line_id` | `uuid` | FK | NN, (payment\_id, payment\_line\_id) → payment\_lines(payment\_id, id) | Рядок платежу |
| `amount` | `numeric(12,2)` | — | NN, CHECK (amount > 0) | Сума повернення |
| `status` | `text` | — | NN, CHECK (IN ('requested','succeeded','failed')) | Стан |
| `reason` | `text` | — | NN, CHECK (IN ('cancelled\_early','cancelled\_late','immediate\_cancel','late\_payment','incident','provider\_reversal')) | Підстава |
| `idempotency_key` | `uuid` | UK | NN | Ідентифікатор команди RefundRequested |
| `liqpay_refund_id` | `text` | — | NULL | Ідентифікатор повернення в LiqPay |
| `requested_at` | `timestamptz` | — | NN | Запит |
| `attempted_at` | `timestamptz` | — | NULL | Виклик `action=refund` (фіксується окремою транзакцією до HTTP-виклику); повторна доставка з `attempted_at` ≠ NULL лише перевіряє стан у LiqPay (алгоритм 3.3) |
| `completed_at` | `timestamptz` | — | NULL | Завершення |
| `updated_at` | `timestamptz` | — | NN | Остання зміна |

Обмеження таблиці:

- `CHECK ((status IN ('succeeded','failed')) = (completed_at IS NOT NULL))`
- `CHECK (reason <> 'provider_reversal' OR attempted_at IS NULL)` — повернення поза системою не викликає `action=refund`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(payment_line_id)` | B-tree | Повернення за рядком |
| `(payment_id) WHERE status = 'requested' AND attempted_at IS NOT NULL` | B-tree, частковий, UNIQUE | Власні повернення одного платежу виконуються по черзі: LiqPay розрізняє повернення лише за (`order_id`, сума) |
| `(status) WHERE status = 'requested'` | B-tree, частковий | Черга повернень |

**Таблиця `liqpay_callbacks`.** Журнал callback LiqPay ([SRS-FUN-PAY.02](srs.md#srs-fun-pay-02), [PAY.03](srs.md#srs-fun-pay-03)). Зберігаються початкові `data` і `signature` для повторної перевірки підпису.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `payment_id` | `uuid` | FK | NULL, → payments | Платіж; NULL, якщо `order_id` не знайдено |
| `order_id` | `text` | — | NULL | `order_id` з тіла |
| `raw_data` | `text` | — | NN | Початковий параметр `data` (base64) |
| `signature` | `text` | — | NN | Початковий параметр `signature` |
| `payload` | `jsonb` | — | NULL | Розібрана копія `data` |
| `liqpay_status` | `text` | — | NULL | Статус LiqPay |
| `signature_valid` | `bool` | — | NN | Результат перевірки підпису |
| `received_at` | `timestamptz` | — | NN | Отримання |
| `processed_at` | `timestamptz` | — | NULL | Обробка |
| `processing_error` | `text` | — | NULL | Помилка обробки |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(order_id, received_at)` | B-tree | Розбір інцидентів |
| `(payment_id)` | B-tree | Callback платежу |

**Таблиця `processed_callbacks`.** Ключі дедуплікації callback LiqPay і команд оператора (алгоритми 2.1a, 2.6). Ключ вставляється в тій самій транзакції, що й обробка, через `INSERT ... ON CONFLICT DO NOTHING`: два одночасні однакові callback не можуть обидва пройти перевірку, а збій обробки відкочує і ключ. Формат ключа: `cb|<order_id>|<status>`; для `reversed` — `cb|<order_id>|reversed|<refund_amount>|<refund_date_last>` (сума з двома знаками після крапки, `refund_date_last` приведено до RFC 3339 UTC, бо LiqPay може передати його числом або рядком); для команди `ResolveReversal` — `op|<incident_id>`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `dedup_key` | `text` | PK | CHECK (char\_length \<= 256) | Ключ дедуплікації |
| `callback_id` | `uuid` | FK | NULL, → liqpay\_callbacks | Callback, що дав ключ; NULL для команди оператора |
| `processed_at` | `timestamptz` | — | NN, DEFAULT now() | Обробка |

Обмеження таблиці:

- `CHECK ((dedup_key LIKE 'op|%') = (callback_id IS NULL))`

**Таблиця `payment_incidents`.** Інциденти Payment для оператора (функція `Incident` в алгоритмах 2 і 3). Запис створюється в транзакції обробки разом із повідомленням AuditEvent в outbox (журнал аудиту Identity). Рішення за інцидентом `reversal_during_own_refund` оператор фіксує командою ResolveReversal: вона перевіряє, що інцидент відкритий, належить платежу, а сума не перевищує `amount`, і закриває інцидент у тій самій транзакції.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `payment_id` | `uuid` | FK | NULL, → payments | Платіж; NULL, якщо `order_id` невідомий |
| `callback_id` | `uuid` | FK | NULL, → liqpay\_callbacks | Callback, що спричинив інцидент |
| `refund_id` | `uuid` | — | NULL | Повернення (ЛП → refunds; може бути не створене) |
| `code` | `text` | — | NN, CHECK (IN ('missing\_field','unknown\_order','mismatch','end\_date','reversal\_data','refund\_amount\_mismatch','reversal\_during\_own\_refund','reversal\_unallocated','line\_not\_found','refund\_capped','refund\_rejected','unknown\_outcome','refund\_queue\_blocked')) | Код інциденту; `unknown_outcome` і `refund_rejected` оператор розв'язує командами ResolveRefund і RetryRefund, `refund_queue_blocked` закривається разом із рішенням за поверненням, що блокує чергу |
| `amount` | `numeric(12,2)` | — | NULL, CHECK (> 0) | Сума, якої стосується інцидент |
| `status` | `text` | — | NN, DEFAULT 'open', CHECK (IN ('open','resolved')) | Стан |
| `resolution` | `text` | — | NULL | Рішення оператора |
| `resolved_by` | `uuid` | — | NULL | Оператор (ЛП → identity.users) |
| `resolved_at` | `timestamptz` | — | NULL | Момент рішення |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |

Обмеження таблиці:

- `CHECK (num_nonnulls(payment_id, callback_id, refund_id) >= 1)`
- `CHECK ((status = 'resolved') = (resolution IS NOT NULL AND resolved_at IS NOT NULL AND resolved_by IS NOT NULL))`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(created_at) WHERE status = 'open'` | B-tree, частковий | Черга оператора |
| `(payment_id)` | B-tree | Інциденти платежу |

**Таблиця `status_transitions`.** Журнал переходів статусів платежів і повернень.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `entity_type` | `text` | — | NN, CHECK (IN ('payment','refund')) | Тип сутності |
| `entity_id` | `uuid` | — | NN | Ідентифікатор сутності |
| `from_status` | `text` | — | NULL | Попередній статус |
| `to_status` | `text` | — | NN | Новий статус |
| `changed_at` | `timestamptz` | — | NN | Момент переходу |
| `actor_id` | `uuid` | — | NULL | Ініціатор |
| `reason` | `text` | — | NULL | Причина |
| `correlation_id` | `uuid` | — | NULL | Ідентифікатор повідомлення-причини |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(entity_type, entity_id, changed_at)` | B-tree | Історія сутності |

</details>

### Схема `loyalty` (Loyalty Service)

Рахунки балів, журнал операцій, пільги, промокоди й резервування для саги. Знижки фінансує платформа ([SRS-CON-13](srs.md#srs-con-13)).

```mermaid
---
title: "Схема loyalty (Loyalty Service)"
config:
  layout: elk
  elk:
    nodePlacementStrategy: NETWORK_SIMPLEX
---
erDiagram
  ext_identity_users {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  ext_booking_bookings {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  ext_occupancy_observations {
    uuid id PK "зовнішня сутність, не таблиця схеми"
  }
  accounts {
    uuid driver_id PK "→ identity.users"
    int balance
    int reserved_points
    smallint birth_month "за згодою"
    smallint birth_day "за згодою"
    timestamptz registered_at
    timestamptz created_at
    timestamptz updated_at
  }
  point_transactions {
    uuid id PK
    uuid driver_id FK
    int amount
    text kind "accrual | redeem | reversal"
    text source_type
    uuid source_id
    uuid reverses_id FK
    int balance_after
    timestamptz created_at
  }
  benefit_grants {
    uuid id PK
    uuid driver_id FK
    text kind "welcome | birthday"
    int year
    smallint free_minutes
    timestamptz valid_from
    timestamptz valid_to
    text status "available | used | expired"
    timestamptz created_at
    timestamptz updated_at
  }
  promo_codes {
    uuid id PK
    citext code UK
    numeric(5,2) discount_percent
    timestamptz valid_from
    timestamptz valid_to
    int max_uses
    int used_count
    bool is_active
    uuid created_by "→ identity.users"
    timestamptz created_at
    timestamptz updated_at
  }
  promo_redemptions {
    uuid id PK
    uuid promo_code_id FK
    uuid driver_id FK
    uuid booking_id UK "→ booking.bookings"
    text status "reserved | committed | reversed"
    timestamptz created_at
    timestamptz updated_at
  }
  benefit_reservations {
    uuid id PK
    uuid booking_id UK "→ booking.bookings"
    uuid driver_id FK
    uuid benefit_grant_id FK
    uuid promo_redemption_id FK
    numeric(12,2) discount_amount
    int points_reserved
    text status "reserved | committed | released"
    timestamptz created_at
    timestamptz updated_at
  }

  accounts ||--o{ point_transactions : "журнал балів"
  point_transactions |o--o| point_transactions : "сторнує"
  accounts ||--o{ benefit_grants : "пільги"
  promo_codes ||--o{ promo_redemptions : "використання"
  accounts ||--o{ promo_redemptions : "використовує"
  accounts ||--o{ benefit_reservations : "резервує"
  benefit_grants |o--o{ benefit_reservations : "пільга в резерві"
  promo_redemptions |o--o| benefit_reservations : "промокод у резерві"
  ext_identity_users ||..o| accounts : "рахунок водія"
  ext_identity_users ||..o{ promo_codes : "автор промокоду"
  ext_booking_bookings ||..o| benefit_reservations : "резерв для саги"
  ext_booking_bookings ||..o| promo_redemptions : "застосування"
  ext_booking_bookings |o..o{ point_transactions : "джерело booking"
  ext_occupancy_observations |o..o{ point_transactions : "джерело observation"

  classDef ext fill:#EEEEEE,stroke:#888888,color:#333333
  class ext_identity_users ext
  class ext_booking_bookings ext
  class ext_occupancy_observations ext
```

<details>
<summary>Специфікація таблиць (6)</summary>

**Таблиця `accounts`.** Рахунок водія. `balance` і `reserved_points` змінюються атомарними умовними `UPDATE` у транзакції з переходом статусу `benefit_reservations`; щоденна звірка з журналом. Маркер конкурентності — `xmin`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `driver_id` | `uuid` | PK | — | Водій (ЛП → identity.users) |
| `balance` | `int` | — | NN | Баланс балів; може бути від'ємним ([SRS-FUN-LOY.07](srs.md#srs-fun-loy-07)) |
| `reserved_points` | `int` | — | NN, DEFAULT 0, CHECK (reserved\_points >= 0) | Бали, зарезервовані для бронювань в оплаті |
| `birth_month` | `smallint` | — | NULL, CHECK (BETWEEN 1 AND 12) | Місяць народження (за згодою) |
| `birth_day` | `smallint` | — | NULL, CHECK (BETWEEN 1 AND 31) | День народження (за згодою); 29.02 у невисокосний рік → 28.02 |
| `registered_at` | `timestamptz` | — | NN | Реєстрація (строк вітальної пільги) |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Обмеження таблиці:

- `CHECK ((birth_month IS NULL) = (birth_day IS NULL))`

**Таблиця `point_transactions`.** Журнал операцій з балами. Незмінний; сторнування — окремим записом.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `driver_id` | `uuid` | FK | NN, → accounts | Рахунок |
| `amount` | `int` | — | NN, CHECK (amount \<> 0) | + нарахування, − списання |
| `kind` | `text` | — | NN, CHECK (IN ('accrual','redeem','reversal')) | Вид операції |
| `source_type` | `text` | — | NN, CHECK (IN ('observation','booking')) | Джерело |
| `source_id` | `uuid` | — | NN | Спостереження або бронювання (ЛП) |
| `reverses_id` | `uuid` | FK | NULL, UNIQUE, → point\_transactions | Сторнована операція |
| `balance_after` | `int` | — | NN | Баланс після операції |
| `created_at` | `timestamptz` | — | NN | Момент операції |

Обмеження таблиці:

- `CHECK (reverses_id <> id)`
- `CHECK ((kind = 'reversal') = (reverses_id IS NOT NULL))`
- `UNIQUE (source_type, source_id) WHERE kind = 'accrual'`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(driver_id, created_at DESC)` | B-tree | Виписка; ліміт 20 балів на добу ([SRS-PAR-37](srs.md#srs-par-37)) |

**Таблиця `benefit_grants`.** Пільги водія: вітальна й до дня народження ([SRS-PAR-35](srs.md#srs-par-35), PAR-36).

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `driver_id` | `uuid` | FK | NN, → accounts | Водій |
| `kind` | `text` | — | NN, CHECK (IN ('welcome','birthday')) | Вид пільги |
| `year` | `int` | — | NULL | Рік (для пільги до дня народження) |
| `free_minutes` | `smallint` | — | NN, CHECK (> 0) | Безкоштовний час бронювання (знімок умови) |
| `valid_from` | `timestamptz` | — | NN | Початок дії |
| `valid_to` | `timestamptz` | — | NN, CHECK (valid\_to > valid\_from) | Кінець дії |
| `status` | `text` | — | NN, CHECK (IN ('available','used','expired')) | Стан (резерв — у benefit\_reservations) |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Обмеження таблиці:

- `UNIQUE (driver_id) WHERE kind = 'welcome'`
- `UNIQUE (driver_id, year) WHERE kind = 'birthday'`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(driver_id, status)` | B-tree | Вибір пільги |
| `(valid_to) WHERE status = 'available'` | B-tree, частковий | Закінчення строку |

**Таблиця `promo_codes`.** Промокоди ([SRS-FUN-LOY.03](srs.md#srs-fun-loy-03)). `used_count` збільшується умовним `UPDATE ... WHERE used_count < max_uses`. Маркер конкурентності — `xmin`.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `code` | `citext` | UK | NN, CHECK (char\_length \<= 32) | Код |
| `discount_percent` | `numeric(5,2)` | — | NN, CHECK (> 0 AND \<= 100) | Знижка, % |
| `valid_from` | `timestamptz` | — | NN | Початок дії |
| `valid_to` | `timestamptz` | — | NN, CHECK (valid\_to > valid\_from) | Кінець дії |
| `max_uses` | `int` | — | NN, CHECK (> 0) | Максимум використань |
| `used_count` | `int` | — | NN, CHECK (used\_count BETWEEN 0 AND max\_uses) | Використано |
| `is_active` | `bool` | — | NN | Ознака дії (замість видалення) |
| `created_by` | `uuid` | — | NN | Адміністратор (ЛП → identity.users) |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

**Таблиця `promo_redemptions`.** Використання промокодів. При пізньому скасуванні промокод вважається використаним.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `promo_code_id` | `uuid` | FK | NN, → promo\_codes | Промокод |
| `driver_id` | `uuid` | FK | NN, → accounts | Водій |
| `booking_id` | `uuid` | UK | NN | Бронювання (ЛП → booking.bookings) |
| `status` | `text` | — | NN, CHECK (IN ('reserved','committed','reversed')) | Стан |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(promo_code_id)` | B-tree | Використання промокоду |
| `(driver_id)` | B-tree | Використання водієм |

**Таблиця `benefit_reservations`.** Резервування пільги, знижки й балів для бронювання в сазі. Єдине джерело стану резерву.

| Поле | Тип | Ключ | Обмеження | Опис |
| --- | --- | --- | --- | --- |
| `id` | `uuid` | PK | — | Ідентифікатор |
| `booking_id` | `uuid` | UK | NN | Бронювання (ЛП → booking.bookings) |
| `driver_id` | `uuid` | FK | NN, → accounts | Водій |
| `benefit_grant_id` | `uuid` | FK | NULL, → benefit\_grants | Застосована пільга |
| `promo_redemption_id` | `uuid` | FK | NULL, → promo\_redemptions | Застосований промокод |
| `discount_amount` | `numeric(12,2)` | — | NN, CHECK (>= 0) | Знижка (одна найбільша, [SRS-FUN-LOY.05](srs.md#srs-fun-loy-05)) |
| `points_reserved` | `int` | — | NN, CHECK (>= 0) | Зарезервовані бали (≤ 50 % вартості, [SRS-PAR-39](srs.md#srs-par-39)) |
| `status` | `text` | — | NN, CHECK (IN ('reserved','committed','released')) | Стан |
| `created_at` | `timestamptz` | — | NN, DEFAULT now() | Момент створення |
| `updated_at` | `timestamptz` | — | NN | Момент останньої зміни (перехоплювач EF Core) |

Обмеження таблиці:

- `CHECK (num_nonnulls(benefit_grant_id, promo_redemption_id) <= 1)`

Індекси (крім створених автоматично для PK і UNIQUE):

| Індекс | Тип | Обґрунтування |
| --- | --- | --- |
| `(driver_id)` | B-tree | Резерви водія |
| `(status, created_at) WHERE status = 'reserved'` | B-tree, частковий | Очищення завислих резервів |

</details>

### Redis 8.x

Модель читання оновлюється компонентом ReadModelProjector (C4 L3): подія SpotStateChanged після commit надходить через локальну durable-чергу Wolverine; запис — скриптом Lua лише за версії, більшої за збережену. Відсутність ключа `occ:meta:epoch` означає втрату стану Redis: запускається повна перебудова з PostgreSQL ([SRS-NFR-REL-05](srs.md#srs-nfr-rel-05), [SRS-PAR-47](srs.md#srs-par-47)), а до її завершення знімок майданчика повертає HTTP 503. Політика пам'яті `maxmemory-policy volatile-lru`: витісняються лише ключі з TTL. Розгортання: одна репліка (`minReplicas = maxReplicas = 1`), лише внутрішній TCP-ingress, ACL-користувачі для кожного сервісу з обмеженням шаблонів ключів (`~occ:*`, `~rl:*`, `~cat:*`). Перезапуск контейнера очищує лічильники лімітів — прийнятий наслідок.

```mermaid
---
title: "Ключі Redis 8.x (модель читання, лічильники, кеш)"
config:
  layout: elk
---
classDiagram
  direction LR
  class PgSpots["occupancy.spots"] {
    <<PostgreSQL, джерело>>
  }
  class PgZone["occupancy.zone_estimates"] {
    <<PostgreSQL, джерело>>
  }
  class PgLots["catalog.lots"] {
    <<PostgreSQL, джерело>>
  }
  class PgTariffs["catalog.tariff_versions"] {
    <<PostgreSQL, джерело>>
  }
  class LotSnapshot["occ:{lotId}:spots"] {
    <<Hash, без TTL>>
    +string field_spotId_s = стан
    +string field_spotId_v = версія
    +string field_spotId_ru = reserved_until, epoch мс
  }
  class ZoneEstimate["occ:{lotId}:estimate"] {
    <<Hash, без TTL>>
    +string fill_pct
    +string version
    +string computed_at_ms
  }
  class Epoch["occ:meta:epoch"] {
    <<String, без TTL>>
    +string rebuild_id
    відсутність ключа запускає перебудову
  }
  class CatalogCache["cat:lot:{lotId}"] {
    <<String JSON, TTL 60 с>>
    +json lot_card
  }
  class TariffCache["cat:tariff:{lotId}"] {
    <<String JSON, TTL ≤ 60 с>>
    +json current_tariff
    лише для відображення
  }
  class HttpRateLimit["rl:http:{ip або sub}:{minute}"] {
    <<String counter, TTL 60 с>>
    +int count
    INCR + EXPIRE NX
  }
  class ObservationHourLimit["rl:obs:{driverId}:h"] {
    <<String counter, TTL 3600 с>>
    +int count
  }
  class ObservationLotFlag["rl:obs:{driverId}:{lotId}"] {
    <<String flag, TTL 300 с>>
    SET NX EX 300
  }
  class SensorRateLimit["rl:sensor:{sensorId}"] {
    <<String counter, TTL 1 с>>
    +int count
    INCR + PEXPIRE NX
  }
  class SignalRBackplane["{env}:occupancy:* (канали Pub/Sub)"] {
    <<Pub/Sub>>
    ключі не зберігаються
  }

  PgSpots ..> LotSnapshot : проєкція після commit, Lua за версією
  PgZone ..> ZoneEstimate : проєкція після commit, Lua за версією
  Epoch ..> LotSnapshot : маркер повноти моделі
  PgLots ..> CatalogCache : кешування
  PgTariffs ..> TariffCache : кешування, інвалідація за TariffVersionCreated
  LotSnapshot ..> ZoneEstimate : однаковий lotId
  note "Лічильники rl:* і канали backplane не є проєкціями таблиць. maxmemory-policy volatile-lru: витісняються лише ключі з TTL, модель читання не витісняється"
```

<details>
<summary>Специфікація ключів Redis</summary>

| Ключ | Тип | TTL | Вміст і призначення | Джерело |
| --- | --- | --- | --- | --- |
| `occ:{lotId}:spots` | Hash | — | Поля `{spotId}:s` (стан), `{spotId}:v` (версія), `{spotId}:ru` (кінець бронювання з буфером, epoch мс). Знімок майданчика одним `HGETALL`; мітка хешу `{lotId}` | Проєкція `occupancy.spots` |
| `occ:{lotId}:estimate` | Hash | — | `fill_pct` (рядок з 2 знаками), `version`, `computed_at_ms` | Проєкція `occupancy.zone_estimates` |
| `occ:meta:epoch` | String | — | Ідентифікатор останньої повної перебудови | Записується після перебудови |
| `cat:lot:{lotId}` | String (JSON) | 60 с | Картка майданчика ([SRS-NFR-PERF-04](srs.md#srs-nfr-perf-04)) | Кеш `catalog.lots` |
| `cat:tariff:{lotId}` | String (JSON) | ≤ 60 с, не пізніше `valid_from` наступної версії | Чинний тариф лише для відображення; ціну бронювання рахує Booking з `tariff_replica`. Інвалідація за TariffVersionCreated | Кеш `catalog.tariff_versions` |
| `rl:http:{ip або sub}:{minute}` | String (лічильник) | 60 с | Фіксоване вікно [SRS-NFR-SEC-10](srs.md#srs-nfr-sec-10); `INCR`  • `EXPIRE ... NX` | — |
| `rl:obs:{driverId}:h` | String (лічильник) | 3 600 с | ≤ 10 спостережень за годину ([SRS-PAR-19](srs.md#srs-par-19)) | — |
| `rl:obs:{driverId}:{lotId}` | String (прапорець) | 300 с | ≤ 1 спостереження на майданчик за 5 хв; `SET ... NX EX 300` | — |
| `rl:sensor:{sensorId}` | String (лічильник) | 1 с | ≤ 1 повідомлення/с від датчика ([SRS-NFR-SEC-11](srs.md#srs-nfr-sec-11)); `INCR`  • `PEXPIRE ... NX` | — |
| `{env}:occupancy:*` | Канали Pub/Sub | — | SignalR backplane з префіксом середовища (`ChannelPrefix`); повідомлення не зберігаються, клієнт після перепідключення бере знімок ([SRS-NFR-REL-04](srs.md#srs-nfr-rel-04)) | — |

</details>

### Перевірка DDL на PostgreSQL 18

Ключові обмеження схем `booking` і `payment` подано як DDL (синтаксис PostgreSQL 18). DDL виконано без змін на **PostgreSQL 18.6 + PostGIS 3.6.4** (образ `postgis/postgis:18-3.6`), включно з `uuidv7()` і `PRIMARY KEY (spot_id, occupied WITHOUT OVERLAPS)`; код завершення DDL — 0. Журнал: `ddl_check_pg18.log` (v0.2.7: 83 сценарії і 3 геоперевірки, 55 очікуваних відмов обмежень; stdout і stderr psql об'єднано всередині контейнера, тож кожна помилка виводиться під своїм сценарієм). Після кожної зміни схеми (v0.2.2–v0.2.7) попередні сценарії повторювалися з тими самими результатами; у v0.2.6 `order_id` тестових платежів замінено на їхні ідентифікатори (обмеження `payments_order_id`); у v0.2.5 до всіх бронювань сценаріїв С1–С50 додано обов'язкове поле `duration_minutes`, а до С9 — `discount_source`, щоб сценарій і далі перевіряв саме `bookings_price`. Попередньо ті самі сценарії виконано на PostgreSQL 16.15 + PostGIS 3.4.2 з двома замінами конструкцій 18-ї версії (`ddl_check_pg16.log`); результати збігаються.

| № | Сценарій | Очікування | Результат |
| --- | --- | --- | --- |
| С1 | Бронювання 14:00–15:45 | Прийнято | ✅ |
| С2 | Чуже бронювання 15:50–17:00 (у межах буфера) | `bookings_no_overlap` | ✅ відхилено |
| С3 | Бронювання 16:00–17:00 (після буфера) | Прийнято | ✅ |
| С4 | Перетин зі скасованим бронюванням | Прийнято | ✅ |
| С5 | Порожній період | `bookings_period_bounds` | ✅ відхилено |
| С6 | Завчасне бронювання на 30 хв | `bookings_duration` | ✅ відхилено |
| С7 | «Зараз» на 30 хв, початок через 2 хв | Прийнято | ✅ |
| С8 | «Зараз» з початком через 2 год | `bookings_immediate_start` | ✅ відхилено |
| С9 | Ціна не дорівнює базовій мінус знижки | `bookings_price` | ✅ відхилено |
| С10 | Продовження до 16:00 у буфер чужого бронювання | `bookings_no_overlap` | ✅ відхилено |
| С11 | Продовження до 17:30 і відкат за PaymentFailed | Період повернуто до 17:00, продовження `failed` | ✅ |
| С12 | Сесія на платному майданчику без бронювання | `sessions_paid_requires_booking` | ✅ відхилено |
| С13 | Сесія на безкоштовному майданчику без бронювання | Прийнято | ✅ |
| С14 | Інцидент `reassigned` без нового місця | CHECK | ✅ відхилено |
| С15 | Другий відкритий інцидент на те саме бронювання | `booking_incidents_one_open` | ✅ відхилено |
| С16 | Повернення 50 % за своїм рядком / за рядком іншого платежу | Прийнято / складений FK | ✅ / ✅ відхилено |
| С17 | Борг `in_payment` без блокування | `debts_lock` | ✅ відхилено |
| С18а | Переназначення бронювання на вільне місце того самого майданчика | Прийнято | ✅ |
| С18б | Продовження, що заходить у буфер переназначеного бронювання | `bookings_no_overlap` | ✅ відхилено |
| С18в | Переназначення на місце іншого майданчика | Складений FK `(lot_id, spot_id)` | ✅ відхилено |
| С19 | Друге повернення понад сплачену суму рядка | `payment_lines_refunded` | ✅ відхилено |
| С20 | Борг `paid` без платежу погашення | `debts_paid` | ✅ відхилено |
| С21 | Сесія з бронюванням іншого водія | Складений FK `(booking_id, driver_id)` | ✅ відхилено |
| С22 | Бронювання з початком у минулому | `bookings_horizon` | ✅ відхилено |
| С23 | Інцидент від водія у стані `awaiting_driver` | CHECK | ✅ відхилено |
| Г1 | `geocell GENERATED ... STORED` через `ST_GeoHash` | Обчислено `u8vxn8` | ✅ |
| Г2 | Полігон із самоперетином | `CHECK (ST_IsValid(...))` | ✅ відхилено |
| Г3 | `uuidv7()` у PostgreSQL 18 | Версія UUID = 7 | ✅ |

<details>
<summary>Сценарії v0.2.2–v0.2.4 (С24–С50): резерв immediate, повернення поза системою, борги</summary>

| № | Сценарій | Очікування | Результат |
| --- | --- | --- | --- |
| С24 | `immediate` 30 хв у `pending_payment` резервує \[10:00; 10:35) | Прийнято | ✅ |
| С25 | Сусіднє бронювання з 10:50 (кінець резерву + буфер) | Прийнято | ✅ |
| С26 | Підтвердження о 10:04: звуження до \[10:04; 10:34) | Прийнято | ✅ |
| С27 | Контроль без резерву: зсув \[10:00; 10:30) → \[10:04; 10:34) біля сусіда з 10:45 | `bookings_no_overlap` | ✅ відхилено |
| С28 | `immediate` 24 год у `pending_payment` з резервом 24 год 5 хв | Прийнято | ✅ |
| С29 | Те саме бронювання підтверджене без звуження | `bookings_duration` | ✅ відхилено |
| С30 | Те саме бронювання `expired` за TTL без оплати | Прийнято | ✅ |
| С31 | `advance` тривалістю 24 год 5 хв | `bookings_duration` | ✅ відхилено |
| С32 | Повернення з підставою `provider_reversal` | Прийнято, `refunded_amount` 35 → 45 | ✅ |
| С33 | Невідома підстава повернення | CHECK | ✅ відхилено |
| С34 | `immediate` 30 хв, резерв \[10:00; 10:35) | Прийнято | ✅ |
| С35 | `confirmed_at` = момент обробки події 10:06 (після `created_at`  • 5 хв) | `bookings_immediate_start` | ✅ відхилено |
| С36 | `confirmed_at` = min(час оплати 10:04:50, `created_at`  • 5 хв) | Прийнято | ✅ |
| С37 | Звуження 24-годинного резерву разом із `confirmed_at` одним `UPDATE` | Прийнято | ✅ |
| С38 | Борг `payment_reversal` з посиланням на повернення | Прийнято | ✅ |
| С39 | Борг `payment_reversal` без посилання на повернення | `debts_source` | ✅ відхилено |
| С40 | Борг `overstay` без донарахування | `debts_source` | ✅ відхилено |
| С41 | Борг з обома посиланнями | `debts_source` | ✅ відхилено |
| С42 | Відновлення сплаченого боргу (`paid` → `open`) | Прийнято | ✅ |
| С43 | Списання без `settled_at` | `debts_written_off` | ✅ відхилено |
| С44 | Списання оператором (`written_off`) | Прийнято | ✅ |
| С45 | Відновлення боргу `overstay` з подією `reopened` в одній транзакції | Прийнято, історія `paid` → `reopened` | ✅ |
| С46 | Подія `reopened` без повернення | `debt_events_refs` | ✅ відхилено |
| С47 | Подія `paid` без платежу | `debt_events_refs` | ✅ відхилено |
| С48 | Скасування нерозпочатого бронювання за повним `reversed` (`payment_reversed`) | Прийнято | ✅ |
| С49 | Оплата до `expires_at` після `expired`, місце вільне: `expired` → `confirmed` | Прийнято | ✅ |
| С50 | Те саме, місце вже зайняте іншим водієм | `bookings_no_overlap` | ✅ відхилено |

</details>

<details>
<summary>Сценарії v0.2.5 (С51–С71): тривалість і джерело знижки, сага, скасування, дедуплікація, двофазне повернення</summary>

| № | Сценарій | Очікування | Результат |
| --- | --- | --- | --- |
| С51 | `advance` з `duration_minutes` = 45 | `bookings_duration_minutes` | ✅ відхилено |
| С52 | `immediate` з `duration_minutes` = 20 (не кратне 15) | `bookings_duration_minutes` | ✅ відхилено |
| С53 | Знижка 0 із джерелом `promo_code` | `bookings_discount_source` | ✅ відхилено |
| С54 | Знижка 10,00 без джерела | `bookings_discount_source` | ✅ відхилено |
| С55 | Бронювання з пільгою `welcome_benefit` 10,00 | Прийнято | ✅ |
| С56 | Сага з `payment_id` у кроці `awaiting_benefits` | Прийнято | ✅ |
| С57 | Друга сага з тим самим `payment_id` | `UNIQUE (payment_id)` | ✅ відхилено |
| С58 | Крок `compensating` | CHECK `step` | ✅ відхилено |
| С59 | Сага в кроці `done` з `timeout_at` | `booking_sagas_timeout` | ✅ відхилено |
| С60 | Сага без платежу з подією Payment | `booking_sagas_payment` | ✅ відхилено |
| С61 | `SAVEPOINT` (алгоритм 1.9): `expired` → `confirmed` порушує `EXCLUDE`, відкат до точки збереження, запис у сагу і `COMMIT` | Транзакція завершується `COMMIT`; бронювання лишається `expired` | ✅ |
| С62 | Скасування `unpaid` з поверненням грошей | `cancellations_unpaid` | ✅ відхилено |
| С63 | Скасування `late` із поверненням пільги | `cancellations_full_share` | ✅ відхилено |
| С64 | Скасування з поверненням грошей без `refund_id` | `cancellations_refund` | ✅ відхилено |
| С65 | Скасування `unpaid` без повернень (запис для `getCancellation`) | Прийнято | ✅ |
| С66 | Повторна доставка PaymentReversed: `INSERT ... ON CONFLICT DO NOTHING` | Другий запит вставляє 0 рядків | ✅ |
| С67 | Повторний callback з тим самим ключем; ключ оператора без `callback_id` | 0 рядків для дубля; ключ оператора прийнято | ✅ |
| С68 | Ключ callback без `callback_id` | `processed_callbacks_source` | ✅ відхилено |
| С69 | Двофазне повернення: `attempted_at`, потім `succeeded` | Прийнято | ✅ |
| С70 | Повернення `provider_reversal` з `attempted_at` | `refunds_attempted_at` | ✅ відхилено |
| С71 | Друга незавершена сага погашення боргу того самого водія | `debt_repayment_sagas_one_active` | ✅ відхилено |

</details>

<details>
<summary>Сценарії v0.2.6 (С72–С81): платежі, інциденти, черга повернень, ідемпотентність, вилучені значення</summary>

| № | Сценарій | Очікування | Результат |
| --- | --- | --- | --- |
| С72 | Платіж з `order_id`, що не дорівнює `id` | `payments_order_id` | ✅ відхилено |
| С73 | Платіж, закритий командою CancelPayment (`closed_at`) | Прийнято | ✅ |
| С74 | Інцидент без жодного посилання | `payment_incidents_subject` | ✅ відхилено |
| С75 | Інцидент `reversal_during_own_refund`: відкрито, потім розв'язано оператором | Прийнято | ✅ |
| С76 | Розв'язаний інцидент без рішення | `payment_incidents_resolved` | ✅ відхилено |
| С77 | Друге власне повернення платежу з `attempted_at` у стані `requested` | `refunds_one_in_flight` | ✅ відхилено |
| С78 | Ключ ідемпотентності без оренди; ключ зі збереженою відповіддю 503 | `idempotency_keys_state`; `idempotency_keys_no_5xx` | ✅ відхилено |
| С79 | Ключ з орендою, потім збережена відповідь 201 | Прийнято | ✅ |
| С80 | `cancel_reason = 'payment_failed'` | CHECK `cancel_reason` | ✅ відхилено |
| С81 | `last_payment_event = 'refunded'` | CHECK `last_payment_event` | ✅ відхилено |

</details>

<details>
<summary>Сценарії v0.2.7 (С82–С83): код інциденту черги повернень</summary>

| № | Сценарій | Очікування | Результат |
| --- | --- | --- | --- |
| С82 | Інцидент `refund_queue_blocked` за поверненням у черзі | Прийнято | ✅ |
| С83 | Інцидент із невідомим кодом | CHECK `code` | ✅ відхилено |

</details>

Інтеграційні тести сценаріїв на рівні застосунку (xUnit + Testcontainers, SRS розділ 4) виконуються в Розділі 3.

<details>
<summary>DDL ключових обмежень схем booking і payment (SQL)</summary>

```sql
-- ParkOver: DDL ключових обмежень схем booking і payment, v0.2.7 (цільова СУБД: PostgreSQL 18 + PostGIS 3.6)
-- Скрипт перевірки створює обидві схеми разом. У робочих міграціях кожен сервіс створює лише свою схему
-- (CREATE SCHEMA booking AUTHORIZATION booking_owner), а search_path задається на рівні ролі (ALTER ROLE ... SET search_path).
-- Розширення встановлюються в окрему схему extensions (A-03).
CREATE SCHEMA IF NOT EXISTS extensions;
CREATE EXTENSION IF NOT EXISTS btree_gist WITH SCHEMA extensions;
CREATE SCHEMA booking;
CREATE SCHEMA payment;
SET search_path = booking, payment, extensions, public;

-- Буфер між бронюваннями одного місця: константа схеми (NR-01, NR-02).
-- Інтервал без компонентів днів і місяців, тому результат не залежить від часового поясу і позначка IMMUTABLE коректна.
-- Зміна значення — лише міграцією: нова функція → DROP CONSTRAINT → ADD CONSTRAINT.
CREATE FUNCTION booking.with_buffer(r tstzrange) RETURNS tstzrange
  LANGUAGE sql IMMUTABLE PARALLEL SAFE
  RETURN tstzrange(lower(r), upper(r) + interval '15 minutes', '[)');

CREATE TABLE booking.lot_replica (
  lot_id uuid PRIMARY KEY,
  owner_operator_id uuid NOT NULL,
  payment_type text NOT NULL CHECK (payment_type IN ('paid','free')),
  payment_type_next text CHECK (payment_type_next IN ('paid','free')),
  payment_type_effective_from timestamptz,
  occupancy_source text NOT NULL CHECK (occupancy_source IN ('sensors','drivers')),
  is_active bool NOT NULL,
  catalog_version int NOT NULL,
  received_at timestamptz NOT NULL DEFAULT now(),
  CHECK ((payment_type_next IS NULL) = (payment_type_effective_from IS NULL)),
  CHECK (payment_type_next IS DISTINCT FROM payment_type)
);

CREATE TABLE booking.spot_replica (
  spot_id uuid PRIMARY KEY,
  lot_id uuid NOT NULL REFERENCES booking.lot_replica,
  is_active bool NOT NULL,
  catalog_version int NOT NULL,
  received_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (lot_id, spot_id)
);

CREATE TABLE booking.tariff_replica (
  tariff_version_id uuid PRIMARY KEY,
  lot_id uuid NOT NULL REFERENCES booking.lot_replica,
  hourly_rate numeric(12,2) NOT NULL CHECK (hourly_rate > 0),
  valid_from timestamptz NOT NULL,
  received_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (lot_id, valid_from),
  UNIQUE (lot_id, tariff_version_id)
);

-- v0.2.6: репліка автомобілів Identity (VehicleRegistered, VehicleRemoved): перевірка VEHICLE_NOT_FOUND у createBooking
CREATE TABLE booking.vehicle_replica (
  vehicle_id uuid PRIMARY KEY,  -- = identity.vehicles.id
  driver_id uuid NOT NULL,      -- власник (ЛП → identity.users)
  is_active bool NOT NULL,
  version int NOT NULL CHECK (version >= 1),
  received_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ON booking.vehicle_replica (driver_id) WHERE is_active;

-- v0.2.6: ключі Idempotency-Key для POST /bookings і POST /debt-repayments; locked_until — оренда незавершеного запиту
CREATE TABLE booking.idempotency_keys (
  user_id uuid NOT NULL,
  key text NOT NULL CHECK (char_length(key) <= 64),
  request_method text NOT NULL,
  request_path text NOT NULL,
  request_hash bytea NOT NULL,
  response_status int,
  response_body jsonb,
  locked_until timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(),
  expires_at timestamptz NOT NULL,
  PRIMARY KEY (user_id, key),
  CONSTRAINT idempotency_keys_state CHECK ((response_status IS NULL) = (locked_until IS NOT NULL)),
  CONSTRAINT idempotency_keys_no_5xx CHECK (response_status IS NULL OR response_status < 500)
);
CREATE INDEX ON booking.idempotency_keys (expires_at);

CREATE TABLE booking.bookings (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  driver_id uuid NOT NULL,
  vehicle_id uuid NOT NULL,
  lot_id uuid NOT NULL,
  spot_id uuid NOT NULL,
  kind text NOT NULL CHECK (kind IN ('immediate','advance')),
  period tstzrange NOT NULL,
  -- v0.2.5: початкова тривалість із запиту (API Booking.durationMinutes); після продовжень із period не відновлюється
  duration_minutes int NOT NULL,
  status text NOT NULL CHECK (status IN ('pending_payment','confirmed','cancelled','expired','completed')),
  tariff_version_id uuid NOT NULL,
  base_price numeric(12,2) NOT NULL CHECK (base_price >= 0),
  discount_amount numeric(12,2) NOT NULL DEFAULT 0 CHECK (discount_amount >= 0),
  -- v0.2.5: джерело знижки (API BookingPrice.discountSource); правило повернення пільги чи промокоду під час скасування
  discount_source text CHECK (discount_source IN ('welcome_benefit','birthday_benefit','promo_code')),
  points_used int NOT NULL DEFAULT 0 CHECK (points_used >= 0),
  points_discount numeric(12,2) NOT NULL DEFAULT 0 CHECK (points_discount >= 0),
  total_price numeric(12,2) NOT NULL,
  expires_at timestamptz NOT NULL,
  confirmed_at timestamptz,
  cancelled_at timestamptz,
  -- v0.2.6: 'payment_failed' вилучено — компенсація саги за будь-якої причини дає expired + ttl (причина — booking_sagas.last_error)
  cancel_reason text CHECK (cancel_reason IN ('driver','payment_reversed','ttl','incident')),
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  FOREIGN KEY (lot_id, spot_id) REFERENCES booking.spot_replica (lot_id, spot_id),
  FOREIGN KEY (lot_id, tariff_version_id) REFERENCES booking.tariff_replica (lot_id, tariff_version_id),
  CONSTRAINT bookings_period_bounds CHECK (NOT isempty(period) AND NOT lower_inf(period) AND NOT upper_inf(period)
                                          AND lower_inc(period) AND NOT upper_inc(period)),
  -- immediate до підтвердження резервує місце на тривалість + 5 хв (зсув початку на confirmed_at, v0.2.2)
  CONSTRAINT bookings_duration CHECK (upper(period) - lower(period) >= CASE kind WHEN 'immediate' THEN interval '15 minutes'
                                                                               ELSE interval '1 hour' END
                                      AND upper(period) - lower(period) <= interval '24 hours'
                                        + CASE WHEN kind = 'immediate' AND confirmed_at IS NULL
                                               THEN interval '5 minutes' ELSE interval '0' END),
  CONSTRAINT bookings_duration_minutes CHECK (duration_minutes BETWEEN 15 AND 1440 AND duration_minutes % 15 = 0
                                              AND (kind = 'immediate' OR duration_minutes >= 60)),
  CONSTRAINT bookings_discount_source CHECK ((discount_amount = 0) = (discount_source IS NULL)),
  CONSTRAINT bookings_immediate_start CHECK (kind <> 'immediate' OR lower(period) - created_at <= interval '5 minutes'),
  CONSTRAINT bookings_horizon CHECK (lower(period) >= created_at - interval '1 minute'
                                     AND lower(period) - created_at <= interval '7 days'),
  CONSTRAINT bookings_confirmed_at CHECK (status <> 'confirmed' OR confirmed_at IS NOT NULL),
  CONSTRAINT bookings_cancel_reason CHECK ((status IN ('cancelled','expired')) = (cancel_reason IS NOT NULL)),
  CONSTRAINT bookings_expired_ttl CHECK ((status = 'expired') = (cancel_reason IS NOT DISTINCT FROM 'ttl')),
  CONSTRAINT bookings_points CHECK ((points_used = 0) = (points_discount = 0)),
  UNIQUE (id, driver_id),
  CONSTRAINT bookings_price CHECK (discount_amount <= base_price
                                   AND total_price = base_price - discount_amount - points_discount
                                   AND total_price >= 0),
  CONSTRAINT bookings_no_overlap EXCLUDE USING gist (spot_id WITH =, (booking.with_buffer(period)) WITH &&)
    WHERE (status IN ('pending_payment','confirmed'))
);
CREATE INDEX ON booking.bookings (driver_id, created_at DESC);
CREATE INDEX ON booking.bookings (expires_at) WHERE status = 'pending_payment';

CREATE TABLE booking.booking_extensions (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  booking_id uuid NOT NULL REFERENCES booking.bookings ON DELETE RESTRICT,
  previous_upper timestamptz NOT NULL,
  new_upper timestamptz NOT NULL CHECK (new_upper > previous_upper),
  amount numeric(12,2) NOT NULL CHECK (amount > 0),
  status text NOT NULL CHECK (status IN ('pending_payment','confirmed','failed')),
  expires_at timestamptz NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX booking_extensions_one_pending ON booking.booking_extensions (booking_id) WHERE status = 'pending_payment';
CREATE INDEX ON booking.booking_extensions (booking_id);

-- v0.2.5: стан саги бронювання (алгоритми 1.1–1.9, підрозділ 2.6). payment_id генерує Booking (UUIDv7) до команди CreatePayment;
-- NULL — сума до сплати 0,00 UAH. Крок 'compensating' вилучено: компенсація виконується в одній транзакції й одразу дає 'done'.
CREATE TABLE booking.booking_sagas (
  booking_id uuid PRIMARY KEY REFERENCES booking.bookings ON DELETE RESTRICT,
  payment_id uuid UNIQUE,
  step text NOT NULL CHECK (step IN ('awaiting_benefits','awaiting_payment','committing_points','done')),
  last_payment_event text CHECK (last_payment_event IN ('created','succeeded','failed')),  -- v0.2.6: 'refunded' вилучено
  benefits_reserved bool NOT NULL DEFAULT false,
  points_committed bool NOT NULL DEFAULT false,
  attempts int NOT NULL DEFAULT 0 CHECK (attempts >= 0),
  timeout_at timestamptz,
  last_error text,
  version int NOT NULL DEFAULT 0,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT booking_sagas_timeout CHECK ((step = 'done') = (timeout_at IS NULL)),
  CONSTRAINT booking_sagas_payment CHECK (payment_id IS NOT NULL OR last_payment_event IS NULL)
);
CREATE INDEX ON booking.booking_sagas (timeout_at) WHERE step <> 'done';

CREATE TABLE booking.parking_sessions (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  driver_id uuid NOT NULL,
  vehicle_id uuid,
  lot_id uuid NOT NULL REFERENCES booking.lot_replica,
  lot_payment_type text NOT NULL CHECK (lot_payment_type IN ('paid','free')),
  spot_id uuid,
  booking_id uuid UNIQUE,
  started_at timestamptz NOT NULL,
  declared_until timestamptz NOT NULL,
  status text NOT NULL CHECK (status IN ('active','awaiting_confirmation','unconfirmed','completed')),
  ended_at timestamptz,
  end_source text CHECK (end_source IN ('driver','sensor')),
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  FOREIGN KEY (lot_id, spot_id) REFERENCES booking.spot_replica (lot_id, spot_id),
  FOREIGN KEY (booking_id, driver_id) REFERENCES booking.bookings (id, driver_id) ON DELETE RESTRICT,
  CONSTRAINT sessions_paid_requires_booking CHECK (lot_payment_type = 'free' OR booking_id IS NOT NULL),
  CONSTRAINT sessions_declared CHECK (declared_until > started_at),
  CONSTRAINT sessions_completed CHECK ((status = 'completed') = (ended_at IS NOT NULL)),
  CONSTRAINT sessions_end_source CHECK ((ended_at IS NULL) = (end_source IS NULL))
);
CREATE UNIQUE INDEX sessions_one_active_per_spot ON booking.parking_sessions (spot_id)
  WHERE status IN ('active','awaiting_confirmation');
CREATE UNIQUE INDEX sessions_one_active_per_vehicle ON booking.parking_sessions (vehicle_id) WHERE status = 'active';
CREATE INDEX ON booking.parking_sessions (driver_id, started_at DESC);

-- PostgreSQL 18: часове обмеження первинного ключа (реалізується як EXCLUDE USING gist).
CREATE TABLE booking.spot_occupancy_intervals (
  spot_id uuid NOT NULL REFERENCES booking.spot_replica,
  occupied tstzrange NOT NULL CHECK (NOT lower_inf(occupied) AND NOT upper_inf(occupied)),
  received_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (spot_id, occupied WITHOUT OVERLAPS)
);

CREATE TABLE booking.overstay_charges (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  session_id uuid NOT NULL REFERENCES booking.parking_sessions ON DELETE RESTRICT,
  tariff_version_id uuid NOT NULL REFERENCES booking.tariff_replica,
  quarter_rate numeric(12,2) NOT NULL CHECK (quarter_rate > 0),
  charged_interval tstzrange NOT NULL CHECK (NOT isempty(charged_interval) AND NOT lower_inf(charged_interval)
                                             AND NOT upper_inf(charged_interval)),
  started_quarters int NOT NULL CHECK (started_quarters > 0),
  amount numeric(12,2) NOT NULL CHECK (amount = started_quarters * quarter_rate),
  created_at timestamptz NOT NULL DEFAULT now(),
  EXCLUDE USING gist (session_id WITH =, charged_interval WITH &&)
);

CREATE TABLE booking.debts (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  driver_id uuid NOT NULL,
  -- v0.2.3: джерело боргу — донарахування або повернення коштів, ініційоване поза системою (reversed LiqPay)
  source text NOT NULL CHECK (source IN ('overstay','payment_reversal')),
  charge_id uuid UNIQUE REFERENCES booking.overstay_charges,
  reversal_refund_id uuid UNIQUE,  -- ЛП → payment.refunds (reason = 'provider_reversal')
  amount numeric(12,2) NOT NULL CHECK (amount > 0),
  status text NOT NULL CHECK (status IN ('open','in_payment','paid','written_off')),
  locked_payment_id uuid,
  locked_until timestamptz,
  paid_by_payment_id uuid,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  settled_at timestamptz,
  CONSTRAINT debts_lock CHECK ((status = 'in_payment') = (locked_payment_id IS NOT NULL AND locked_until IS NOT NULL)),
  CONSTRAINT debts_paid CHECK ((status = 'paid') = (paid_by_payment_id IS NOT NULL AND settled_at IS NOT NULL)),
  CONSTRAINT debts_written_off CHECK ((status = 'written_off') = (settled_at IS NOT NULL AND paid_by_payment_id IS NULL)),
  CONSTRAINT debts_source CHECK ((source = 'overstay') = (charge_id IS NOT NULL)
                                 AND (source = 'payment_reversal') = (reversal_refund_id IS NOT NULL))
);
CREATE INDEX ON booking.debts (driver_id) WHERE status IN ('open','in_payment');
-- v0.2.6: фонове зняття прострочених блокувань (страховка саг бронювання й погашення)
CREATE INDEX ON booking.debts (locked_until) WHERE status = 'in_payment';

-- v0.2.5: стан саги погашення боргу (createDebtRepayment): платіж не створено за 60 с → блокування боргів знімається
CREATE TABLE booking.debt_repayment_sagas (
  payment_id uuid PRIMARY KEY,  -- генерує Booking (UUIDv7); ЛП → payment.payments
  driver_id uuid NOT NULL,
  step text NOT NULL CHECK (step IN ('creating','awaiting_payment','done')),
  last_payment_event text CHECK (last_payment_event IN ('created','succeeded','failed')),
  timeout_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT debt_repayment_sagas_timeout CHECK ((step = 'done') = (timeout_at IS NULL))
);
CREATE UNIQUE INDEX debt_repayment_sagas_one_active ON booking.debt_repayment_sagas (driver_id) WHERE step <> 'done';
CREATE INDEX ON booking.debt_repayment_sagas (timeout_at) WHERE step <> 'done';

-- v0.2.4: історія боргу (блокування, погашення, відновлення після reversed, списання)
CREATE TABLE booking.debt_events (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  debt_id uuid NOT NULL REFERENCES booking.debts ON DELETE RESTRICT,
  event text NOT NULL CHECK (event IN ('created','locked','unlocked','paid','reopened','written_off')),
  payment_id uuid,  -- ЛП → payment.payments (locked, unlocked, paid)
  refund_id uuid,   -- ЛП → payment.refunds (reopened)
  occurred_at timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT debt_events_refs CHECK ((event = 'reopened') = (refund_id IS NOT NULL)
                                     AND (event IN ('locked','unlocked','paid')) = (payment_id IS NOT NULL))
);
CREATE INDEX ON booking.debt_events (debt_id, occurred_at);

CREATE TABLE booking.booking_refunds (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  booking_id uuid NOT NULL UNIQUE REFERENCES booking.bookings ON DELETE RESTRICT,
  reason text NOT NULL CHECK (reason IN ('cancelled_early','cancelled_late','immediate_cancel','late_payment','incident')),
  money_share numeric(3,2) NOT NULL CHECK (money_share IN (0.50, 1.00)),
  money_amount numeric(12,2) NOT NULL CHECK (money_amount >= 0),
  points_returned int NOT NULL CHECK (points_returned >= 0),
  idempotency_key uuid NOT NULL UNIQUE,
  requested_at timestamptz NOT NULL DEFAULT now()
);

-- v0.2.5: результат скасування водієм для getCancellation (API Cancellation.terms), зокрема для політики unpaid без повернення
CREATE TABLE booking.cancellations (
  booking_id uuid PRIMARY KEY REFERENCES booking.bookings ON DELETE RESTRICT,
  policy text NOT NULL CHECK (policy IN ('early','late','immediate_window','unpaid')),
  money_amount numeric(12,2) NOT NULL CHECK (money_amount >= 0),
  points_returned int NOT NULL CHECK (points_returned >= 0),
  benefit_returned bool NOT NULL,
  promo_released bool NOT NULL,
  refund_id uuid,  -- = booking_refunds.idempotency_key = payment.refunds.id (API Cancellation.refundId)
  cancelled_at timestamptz NOT NULL,
  CONSTRAINT cancellations_unpaid CHECK (policy <> 'unpaid'
                                         OR (money_amount = 0 AND points_returned = 0 AND NOT benefit_returned AND NOT promo_released)),
  CONSTRAINT cancellations_full_share CHECK (NOT (benefit_returned OR promo_released) OR policy IN ('early','immediate_window')),
  CONSTRAINT cancellations_refund CHECK ((money_amount > 0) = (refund_id IS NOT NULL))
);

-- v0.2.5: оброблені повернення поза системою (дедуплікація PaymentReversed, алгоритм 2.7)
CREATE TABLE booking.processed_reversals (
  refund_id uuid PRIMARY KEY,  -- ЛП → payment.refunds
  processed_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE booking.booking_incidents (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  booking_id uuid NOT NULL REFERENCES booking.bookings,
  spot_id uuid NOT NULL REFERENCES booking.spot_replica,
  source text NOT NULL CHECK (source IN ('driver','sensor')),
  status text NOT NULL CHECK (status IN ('awaiting_driver','open','resolved')),
  resolution text CHECK (resolution IN ('reassigned','refunded','resolved_on_site','rejected')),
  reassigned_spot_id uuid REFERENCES booking.spot_replica,
  detected_at timestamptz NOT NULL,
  operator_notified_at timestamptz,
  resolved_at timestamptz,
  resolved_by uuid,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  CHECK ((resolution = 'reassigned') = (reassigned_spot_id IS NOT NULL)),
  CHECK (reassigned_spot_id <> spot_id),
  CHECK ((status = 'resolved') = (resolution IS NOT NULL AND resolved_at IS NOT NULL)),
  CHECK (status <> 'awaiting_driver' OR source = 'sensor')
);
CREATE UNIQUE INDEX booking_incidents_one_open ON booking.booking_incidents (booking_id) WHERE status <> 'resolved';
CREATE INDEX ON booking.booking_incidents (booking_id);

CREATE TABLE payment.payments (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  order_id text NOT NULL UNIQUE,
  payer_ref uuid NOT NULL,
  status text NOT NULL CHECK (status IN ('pending','paid','failed','refunded','partially_refunded')),
  amount numeric(12,2) NOT NULL CHECK (amount > 0),
  currency text NOT NULL DEFAULT 'UAH' CHECK (currency = 'UAH'),
  liqpay_payment_id bigint UNIQUE,
  liqpay_status text,
  expires_at timestamptz NOT NULL,
  paid_at timestamptz,
  next_reconcile_at timestamptz,
  reconcile_attempts int NOT NULL DEFAULT 0 CHECK (reconcile_attempts >= 0),
  -- v0.2.6: форму оплати закрито командою CancelPayment (checkout = null); пізня оплата обробляється як late_payment
  closed_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT payments_paid_at CHECK ((status IN ('paid','refunded','partially_refunded')) = (paid_at IS NOT NULL)),
  -- v0.2.6: order_id LiqPay = ідентифікатор платежу, який генерує Booking
  CONSTRAINT payments_order_id CHECK (order_id = id::text)
);
-- v0.2.6: звірка охоплює й платежі failed (успішний callback з невалідним end_date)
CREATE INDEX ON payment.payments (next_reconcile_at) WHERE status IN ('pending','failed') AND next_reconcile_at IS NOT NULL;
CREATE INDEX ON payment.payments (expires_at) WHERE status = 'pending';

CREATE TABLE payment.payment_lines (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  payment_id uuid NOT NULL REFERENCES payment.payments ON DELETE RESTRICT,
  kind text NOT NULL CHECK (kind IN ('booking','booking_extension','debt')),
  reference_id uuid NOT NULL,
  amount numeric(12,2) NOT NULL CHECK (amount > 0),
  refunded_amount numeric(12,2) NOT NULL DEFAULT 0,
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (payment_id, id),
  CONSTRAINT payment_lines_refunded CHECK (refunded_amount BETWEEN 0 AND amount)
);
CREATE INDEX ON payment.payment_lines (kind, reference_id);

CREATE TABLE payment.refunds (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  payment_id uuid NOT NULL,
  payment_line_id uuid NOT NULL,
  amount numeric(12,2) NOT NULL CHECK (amount > 0),
  status text NOT NULL CHECK (status IN ('requested','succeeded','failed')),
  reason text NOT NULL CHECK (reason IN ('cancelled_early','cancelled_late','immediate_cancel','late_payment','incident',
                                        'provider_reversal')),
  idempotency_key uuid NOT NULL UNIQUE,
  liqpay_refund_id text,
  requested_at timestamptz NOT NULL DEFAULT now(),
  -- v0.2.5: момент виклику action=refund; повторна доставка з attempted_at ≠ NULL лише перевіряє стан (алгоритм 3.3)
  attempted_at timestamptz,
  completed_at timestamptz,
  updated_at timestamptz NOT NULL DEFAULT now(),
  FOREIGN KEY (payment_id, payment_line_id) REFERENCES payment.payment_lines (payment_id, id),
  CONSTRAINT refunds_completed_at CHECK ((status IN ('succeeded','failed')) = (completed_at IS NOT NULL)),
  CONSTRAINT refunds_attempted_at CHECK (reason <> 'provider_reversal' OR attempted_at IS NULL)
);
CREATE INDEX ON payment.refunds (payment_line_id);
-- v0.2.6: власні повернення одного платежу виконуються по черзі: не більше одного виклику action=refund без результату
CREATE UNIQUE INDEX refunds_one_in_flight ON payment.refunds (payment_id) WHERE status = 'requested' AND attempted_at IS NOT NULL;

-- v0.2.5: журнал callback LiqPay (у DDL — для зовнішнього ключа processed_callbacks)
CREATE TABLE payment.liqpay_callbacks (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  payment_id uuid REFERENCES payment.payments ON DELETE RESTRICT,
  order_id text,
  raw_data text NOT NULL,
  signature text NOT NULL,
  payload jsonb,
  liqpay_status text,
  signature_valid bool NOT NULL,
  received_at timestamptz NOT NULL DEFAULT now(),
  processed_at timestamptz,
  processing_error text
);
CREATE INDEX ON payment.liqpay_callbacks (order_id, received_at);
CREATE INDEX ON payment.liqpay_callbacks (payment_id);

-- v0.2.5: ключі дедуплікації callback і команд оператора (алгоритми 2.1a, 2.6). Формат ключа:
-- 'cb|<order_id>|<status>' або 'cb|<order_id>|reversed|<refund_amount>|<refund_date_last>' (сума з двома знаками після крапки),
-- 'op|<incident_id>' для ResolveReversal (callback_id = NULL).
CREATE TABLE payment.processed_callbacks (
  dedup_key text PRIMARY KEY CHECK (char_length(dedup_key) <= 256),
  callback_id uuid REFERENCES payment.liqpay_callbacks ON DELETE RESTRICT,
  processed_at timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT processed_callbacks_source CHECK ((dedup_key LIKE 'op|%') = (callback_id IS NULL))
);

-- v0.2.6: інциденти Payment для оператора (функція Incident в алгоритмах 2 і 3; рішення — команда ResolveReversal)
CREATE TABLE payment.payment_incidents (
  id uuid PRIMARY KEY DEFAULT uuidv7(),
  payment_id uuid REFERENCES payment.payments ON DELETE RESTRICT,
  callback_id uuid REFERENCES payment.liqpay_callbacks ON DELETE RESTRICT,
  refund_id uuid,  -- ЛП → payment.refunds (повернення може бути не створене: line_not_found)
  code text NOT NULL CHECK (code IN ('missing_field','unknown_order','mismatch','end_date','reversal_data',
                                     'refund_amount_mismatch','reversal_during_own_refund','reversal_unallocated',
                                     'line_not_found','refund_capped','refund_rejected','unknown_outcome',
                                     -- v0.2.7: черга власних повернень платежу заблокована невизначеним поверненням
                                     'refund_queue_blocked')),
  amount numeric(12,2) CHECK (amount > 0),
  status text NOT NULL DEFAULT 'open' CHECK (status IN ('open','resolved')),
  resolution text,
  resolved_by uuid,
  resolved_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT payment_incidents_subject CHECK (num_nonnulls(payment_id, callback_id, refund_id) >= 1),
  CONSTRAINT payment_incidents_resolved CHECK ((status = 'resolved') = (resolution IS NOT NULL AND resolved_at IS NOT NULL AND resolved_by IS NOT NULL))
);
CREATE INDEX ON payment.payment_incidents (created_at) WHERE status = 'open';
CREATE INDEX ON payment.payment_incidents (payment_id);
```

</details>

## 2.5. Специфікація міжсервісних контрактів (API Contracts)

Контракт **ParkOver Public API v0.5.4** описує критичний сценарій «бронювання → оплата → скасування з поверненням коштів» за підходом API-First. Формат — OpenAPI 3.1.1: саме цю версію генерує `Microsoft.AspNetCore.OpenApi` в ASP.NET Core 10 (3.2 стає типовою з .NET 11), тож рукописний контракт і документ, згенерований сервісами, порівнюються інструментом diff без перетворення версій. Деталізовану специфікацію ендпоінтів у форматі OpenAPI 3.1.1 зафіксовано у файлі [openapi.yaml](api/openapi.yaml). Контракт пройшов п'ять ітерацій рев'ю окремим ШІ-агентом (41 → 24 → 13 → 9 → 3 нових зауваження, BLOCKER і MAJOR у самому контракті закрито); протокол — на сторінці [AI Insights](https://app.notion.com/p/3f73690c088c81a0bd2ecf7a63f50f75) (ЛР6 — Завдання 2). Зміни схеми даних, що з'явилися під час рев'ю, внесено в розділ 2.4 (v0.2.4). Версії v0.5.2–v0.5.4 — результат інтеграційного аудиту специфікацій (ЛР6 — Завдання 4, підрозділ 2.7): каталог внутрішніх повідомлень, синхронний запит Booking → Loyalty, оренда ключа ідемпотентності, єдина межа оплати, черга власних повернень коштів зі звіркою їхнього результату, інциденти для оператора; відповідні зміни схеми даних — у розділі 2.4 (v0.2.5–v0.2.7).

### Учасники контракту

| Контейнер | Роль у сценарії |
| --- | --- |
| PWA | Клієнт: створює бронювання, опитує його стан, відправляє форму оплати на сторінку LiqPay, скасовує бронювання, погашає борги |
| API Gateway (YARP) | Єдиний вхід `/api/v1`: перевірка JWT і ролі `driver`, обмеження частоти (`429` із заголовком `Retry-After`), ліміт тіла, `Cache-Control: no-store`, Problem Details для власних помилок (502/503/504, 413); маршрут callback LiqPay — без JWT |
| Booking Service | Бронювання, умови й результат скасування, погашення боргів; оркеструє сагу і сам ініціює створення платежу командою через RabbitMQ (публічної операції створення платежу немає) |
| Payment Service | Платіж і форма LiqPay, приймання callback LiqPay, повернення коштів, звірка стану (`action=status`) |
| Identity Service | Видає access token (OpenIddict, JWT ES256); ключі підпису — JWKS через discovery; публікує зміни автомобілів водія (репліка в Booking), приймає події аудиту й сповіщення оператора |
| Loyalty Service | Пільги, промокоди й бали: синхронний розрахунок умов (`POST /internal/v1/quotes`, лише у внутрішній мережі) і резерв, списання та повернення за командами саги; публічних операцій у контракті немає |
| LiqPay (зовнішня система) | Сторінка оплати; серверний callback на `/payments/liqpay/callback` з підписом `signature` |

Асинхронні повідомлення (RabbitMQ, Wolverine; вибір брокера — [ADR-001](adr/0001-choice-of-technology.md)) не є операціями контракту. Їхній довідковий каталог (27 повідомлень: виробник і споживач, поля, призначення) і синхронний запит Booking → Loyalty наведено в описі контракту ([openapi.yaml](api/openapi.yaml), `info.description`, розділ «Внутрішні повідомлення»); алгоритми, що на них спираються, — у підрозділі 2.6. Канонічні схеми повідомлень (AsyncAPI 3.0) створюються в Розділі 3.

### Операції

| Метод і шлях | operationId | Сервіс | Призначення |
| --- | --- | --- | --- |
| `POST /bookings` | `createBooking` | Booking | Створити бронювання `immediate` або `advance` (`oneOf` за `kind`), за потреби з погашенням боргів (не більше 99); пільгу, промокод і бали Booking розраховує за синхронним запитом до Loyalty; `Idempotency-Key` |
| `GET /bookings` | `listBookings` | Booking | Список бронювань водія, курсорна пагінація |
| `GET /bookings/{bookingId}` | `getBooking` | Booking | Стан бронювання й готовність платежу (`paymentState`) |
| `GET /bookings/{bookingId}/cancellation-quote` | `getCancellationQuote` | Booking | Умови скасування зараз (політика, сума, бали, пільга, промокод) |
| `POST /bookings/{bookingId}/cancellation` | `cancelBooking` | Booking | Скасувати за підтвердженою політикою (`acceptedPolicy`); зміна умов → `409 CANCELLATION_TERMS_CHANGED` |
| `GET /bookings/{bookingId}/cancellation` | `getCancellation` | Booking | Результат скасування водієм і стан передачі повернення коштів |
| `POST /debt-repayments` | `createDebtRepayment` | Booking | Окремий платіж на відкриті борги водія (не більше 99 найстаріших); `Idempotency-Key` |
| `GET /payments/{paymentId}` | `getPayment` | Payment | Стан платежу, рядки, повернення, підписана форма LiqPay |
| `POST /payments/liqpay/callback` | `receiveLiqPayCallback` | Payment | Сповіщення LiqPay (form-urlencoded, підпис замість JWT) |

### Наскрізні правила

- **Автентифікація.** Bearer JWT (ES256, RFC 8725), роль `driver`; ідентифікатор водія — claim `sub`, у запитах не передається. Чужий або неіснуючий ресурс → `404`.
- **Помилки.** Problem Details (RFC 9457) з машинозчитуваним `code`; перелік кодів відкритий (`ErrorCode` — довідник, невідомий код обробляється за `status`). `400` — запит не відповідає схемі, `422` — порушено бізнес-правило, `409` — конфлікт стану. Заборгованість → `402 OUTSTANDING_DEBT` (вимога [SRS-FUN-BKG.07](srs.md#srs-fun-bkg-07); відхилення від RFC 9110 зафіксоване в контракті).
- **Ідемпотентність.** Операції створення приймають `Idempotency-Key` (прив'язка до `sub`, 24 год, [SRS-NFR-REL-03](srs.md#srs-nfr-rel-03)). Ключ створюється з орендою 30 с, відповідь записується в одній транзакції зі створеним ресурсом; відповіді 5xx і `409 IDEMPOTENCY_REQUEST_IN_PROGRESS` не зберігаються.
- **Ідентифікатори.** UUID v7; виняток — детерміновані ідентифікатори повернень коштів (UUID v5 з ключа ідемпотентності повернення).
- **Гроші.** `Money` — рядок із двома знаками після коми (`"120.50"`) і валюта UAH; суми розраховує лише сервер.
- **Сумісність.** Схеми запитів закриті (`unevaluatedProperties: false`), схеми відповідей відкриті: клієнт ігнорує невідомі поля.

### Перевірка контракту

`openapi-spec-validator` — OK; Redocly CLI (`recommended`) — 0 помилок, 1 попередження (адреса `localhost` локального середовища, позначеного `x-internal`); Spectral (`spectral:oas`) — 0 помилок. OWASP API Security ruleset: усі спрацювання рівня error — задокументовані відхилення (заголовки `RateLimit` — IETF draft, same-origin замість CORS, `http` для локального середовища, callback LiqPay без JWT); попередження (відповіді 401 і 500, не описані в окремих операціях, рядки без обмеження довжини) перенесено в беклог Розділу 3. Поведінку схем перевірено 49 тестами `jsonschema` (Draft 2020-12), неочікуваних результатів — 0. До v1.0 відкритий один пункт рівня MAJOR — параметри LiqPay, які документація не підтверджує (алгоритм підпису, формати дат, callback для `action=refund`): вони фіксуються перевіркою в sandbox LiqPay.

Повний текст контракту — у файлі [openapi.yaml](api/openapi.yaml); вбудований перегляд — у вкладці файлу на GitHub.

## 2.6. Моделювання логіки критичних вузлів системи

Підрозділ описує логіку критичних вузлів ParkOver, де відбувається найскладніша координаційна й грошова логіка системи: сагу бронювання й оплати (Booking ↔ Loyalty ↔ Payment, механізм компенсації транзакцій), обробку сповіщень LiqPay з поверненнями, оскарженнями й звіркою платежу, скасування бронювання з поверненням коштів і сагу погашення боргу окремим платежем. Алгоритми спираються на схему даних (2.4) і API-контракт (2.5).

Текст алгоритмів записано за правилами нормоконтролю: присвоювання — лише `:=`, логічні зв'язки — `AND`, `OR`, `NOT`, елементи колекцій — індексами (`Lines[i]`, `Debts[j]`). Редакція v0.4 пройшла три ітерації рев'ю ШІ-нормоконтролера; блок-схеми звірено з текстом окремою перевіркою (протокол — AI Insights). Редакцію v0.4.3 доповнено за результатами інтеграційного аудиту специфікацій (ЛР6 — Завдання 4, підрозділ 2.7): обробники команд Payment (1.10, 1.11), погашення й розблокування боргів (1.12, 1.13), звірка платежу (2.8), команди оператора для повернень (3.4, 3.5) і алгоритм 4. Блок-схеми відповідають редакції v0.4.3. Для кроків, доданих у v0.4.2–v0.4.3 (1.10–1.13, 2.8, 3.4, 3.5, алгоритм 4), окремих схем немає: їх описано псевдокодом.

Блок-схеми побудовано за ISO 5807:1985 (ГОСТ 19.701-90) у Mermaid. Умовні позначення: термінатор — овал; процес — прямокутник; рішення — ромб із виходами «Так» / «Ні»; дані (вхідне повідомлення, HTTP-відповідь, `EMIT`, `SCHEDULE`, виклик LiqPay) — паралелограм; визначений процес (підалгоритм) — прямокутник із подвійними бічними лініями; з'єднувач — коло. Цикл зображено ромбом-умовою, лінія повернення розірвана парою з'єднувачів з однаковою міткою («1», «2»). З'єднувач «К» — перехід до термінатора «Кінець» («Повернення» для підалгоритму). Коментар — пунктирний прямокутник, з'єднаний пунктирною лінією. Номер схеми збігається з номером алгоритму.

### Позначення, константи, відкриті параметри

**Позначення.** `:=` — присвоювання; `=`, `≠`, `<`, `≤`, `>`, `≥` — порівняння; `AND`, `OR`, `NOT` — логічні оператори зі скороченим обчисленням (правий операнд не обчислюється, якщо результат визначає лівий); `∈`, `∉` — належність множині; `∃ j ∈ [1; n]`, `∀ i ∈ [1; n]` — квантори з діапазоном індексу; `Σ_{j=1}^{n} a_j` — сума (для порожньої множини дорівнює 0); `X[i]` — i-й елемент колекції X, нумерація з 1; `|X|` — кількість елементів; `⟨...⟩` — упорядкована колекція; `∅` — порожня колекція; `null` — відсутнє значення; `‖` — конкатенація рядків; `[a; b)` — напівінтервал часу; `lower(P)`, `upper(P)` — межі інтервалу; `now` — серверний час UTC; `t0` — значення `now`, зафіксоване на початку обробника. Десятковий роздільник — кома (`0,50`); аргументи функцій, елементи кортежів і множин розділяються крапкою з комою (`MIN(a; b)`, `{'open'; 'in_payment'}`). `(a; b; …)` — кортеж (інтервал часу записується лише як `[a; b)`); `;` усередині дужок розділяє елементи, поза дужками — оператори; `⧺` — конкатенація упорядкованих колекцій; `2^(x)` — степінь; `X[i]` для `i > |X|` дорівнює `null`. Гілка `THEN a; b.` триває до крапки; гілка `THEN:` — до кінця пронумерованого кроку; `ELSE` належить найближчому незакритому `IF` того самого рівня.

**Функції.** `Round2(x)` — округлення до 0,01 за правилом «половина від нуля» ([SRS-PAR-33](srs.md#srs-par-33)); `Floor(x)` — округлення вниз до цілого; `MIN`, `MAX`; `UUIDv7()`; `Key(...)` — детермінований UUID (v5) з аргументів; `TariffVersion(lot; t)` — версія тарифу майданчика, чинна на момент t (`tariff_replica`, найбільший `valid_from ≤ t`); `Tariff(tv; P)` — вартість інтервалу P за версією тарифу tv; `LoyaltyQuote(drv; code)` — синхронний запит до Loyalty `POST /internal/v1/quotes` з тайм-аутами й повторами за [SRS-PAR-50](srs.md#srs-par-50); повертає запис `q` з полями `bg` (пільга: `grantId`, `kind`, `freeMinutes`, або `null`), `pr` (промокод: `promoCodeId`, `discountPercent`, або `null`), `promoOk` (`false`, якщо код передано, але він недійсний), `avail` (доступні бали) і `err ∈ {null; 'unavailable'; 'timeout'}`; `BKind(k)` — відображення виду пільги: `'welcome'` → `'welcome_benefit'`, `'birthday'` → `'birthday_benefit'`; `Hash` — функція підпису LiqPay; `ConstEq` — порівняння рядків у константному часі; `Base64Encode`, `Base64Decode`, `JsonParse` — у разі помилки повертають `null`; `ParseTime(x)` — ціле число розпізнається як мітка часу Unix у мілісекундах (UTC), рядок — як дата й час; інакше `null`; `NormTime(x)` — `ParseTime(x)` у форматі RFC 3339 UTC, а якщо розпізнати не вдалося, — x без змін; `Fmt2(x)` — число з двома знаками після крапки; `AuditSecurity(код)` — `EMIT AuditEvent` події безпеки; `LockDriver(drv)` — `pg_advisory_xact_lock` за ідентифікатором водія до кінця транзакції; його беруть усі транзакції, що створюють бронювання водія або блокують чи створюють його борги (1.1, 4.1, `NewDebt`, донарахування за перевищення часу); `SaveChanges()` — надсилання змін у БД у поточній транзакції; повертає `EXCLUDE_VIOLATION`, `UNIQUE_VIOLATION`, `CONCURRENCY_CONFLICT` (змінено маркер конкурентності `xmin`) або кількість змінених рядків.

**Керування.** `RETURN (код; тіло)` — HTTP-відповідь і завершення обробника; `END` — завершення обробника; `ON M` — обробник повідомлення M, `M.type` — тип отриманого повідомлення; `CONTINUE` — перехід до наступної ітерації циклу; `EMIT M` — запис повідомлення M в durable outbox у поточній транзакції; `SCHEDULE M на t` — заплановане повідомлення Wolverine; `ok := UPDATE ... WHERE ...` — `ok = true`, якщо змінено рівно один рядок і не порушено обмежень БД; `Incident(об'єкт; код)` або `Incident(об'єкт; код; сума)` — вставка запису `payment_incidents` (Payment; об'єкт — callback, платіж або повернення; для повернення записуються `refund_id` і `payment_id`; стан `open`) і в тій самій транзакції `EMIT AuditEvent`; `Resolve(I; рішення; opId; t0)` — `I.status := 'resolved'`, `I.resolution := рішення`, `I.resolved_by := opId`, `I.resolved_at := t0` і `EMIT AuditEvent('incident_resolved'; I.id)`; номер підалгоритму з літерою (`2.1a`) означає підалгоритм, винесений з алгоритму з тим самим номером; `T(id)` — запис таблиці T за первинним ключем; `T(умова)` — єдиний запис за умовою або `null`; `FOR UPDATE` — читання з блокуванням рядка до кінця транзакції; у підалгоритмі `RETURN v` — повернення значення v, `RETURN` без значення — вихід із підалгоритму; `SAVEPOINT sp` / `ROLLBACK TO SAVEPOINT sp` — точка збереження і відкат до неї в межах транзакції; кроки між ними виконуються SQL-командами поза трекером змін EF Core (`ExecuteUpdate`, `ExecuteSql`), бо відкат до точки збереження не скасовує змін, які відстежує трекер. Кожен обробник `ON` виконується в одній транзакції БД (транзакційний middleware Wolverine), якщо в ньому явно не записано `BEGIN` / `COMMIT`. Змінені поля завантаженої сутності (`B.status := …`) записуються в БД через `SaveChanges()` у тій самій транзакції, тож наступні кроки й підалгоритми бачать новий стан. Кожна зміна `status` записує рядок `status_transitions` у тій самій транзакції (перехоплювач доменного шару); в алгоритмах цей запис не показано. Повторна доставка повідомлення обмежена політикою: `N_MAX` спроб з експоненційною затримкою, далі dead-letter queue і сповіщення оператору.

**Ідемпотентність запиту.** `Idempotency(drv; k; R; t0)` повертає збережену відповідь для ключа k, `422 IDEMPOTENCY_KEY_REUSED` (той самий ключ з іншим тілом) або `409 IDEMPOTENCY_REQUEST_IN_PROGRESS` (ключ в оренді, `locked_until > t0`); інакше створює ключ або перехоплює ключ із простроченою орендою (`locked_until := t0 + T_LEASE`) і повертає `null`. `SaveResponse(k; код; тіло)` записує відповідь (`response_status`, `response_body`, `locked_until := null`). Відповідь 4xx алгоритму зберігається за ключем k, відповідь 201 — у транзакції, що створює ресурс; за відповіді 5xx ключ видаляється, тож повтор обробляється заново. Повторна відповідь 201 відновлює заголовок `Location` з ідентифікатора в збереженому тілі.

**Константи** (значення з контракту або SRS):

| Константа | Значення | Джерело |
| --- | --- | --- |
| `T_IMM` | 5 хв | Контракт `createBooking`: резерв і межа оплати `immediate`; вікно `immediate_window` |
| `T_ADV` | 10 хв | [SRS-PAR-21](srs.md#srs-par-21) |
| `T_EARLY` | 1 год | Контракт `getCancellationQuote` |
| `T_RECON` | 60 с | Контракт: звірка через 60 с після `expiresAt` |
| `T_DEBT_PAY` | 10 хв | Контракт `createDebtRepayment`: межа оплати платежу погашення |
| `T_DEBT_CMD` | 60 с | Контракт `createDebtRepayment`: тайм-аут саги погашення до створення платежу |
| `T_LEASE` | 30 с | Контракт: оренда ключа ідемпотентності |
| `V` | 0,10 UAH | [SRS-PAR-38](srs.md#srs-par-38) |
| `K_PTS` | 0,50 | [SRS-PAR-39](srs.md#srs-par-39) |
| `N_ACT` | 2 | [SRS-PAR-24](srs.md#srs-par-24): максимум активних бронювань водія |
| `N_DEBT` | 99 | Контракт: максимум боргів в одному платежі |
| `T_HTTP` | 10 с | [SRS-PAR-50](srs.md#srs-par-50): тайм-аут спроби зовнішнього виклику (LiqPay) |

**Конфігураційні константи** (у контракті й SRS не зафіксовані; значення прийнято автором): `T_BEN := 30 с`, `T_PTS := 30 с`, `T_GRACE := 60 с`, `T_CHECK := 30 с`, `N_MAX := 5` (збігається з межею повторів [SRS-NFR-REL-03](srs.md#srs-nfr-rel-03)).

**Відкриті параметри (визначаються перевіркою в LiqPay sandbox, як вимагає контракт):**

- алгоритм `Hash` (SHA3-256 або SHA-1);
- множина успішних статусів `S_OK` (щонайменше `{'success'}`; чи потрібні `'sandbox'` і `'wait_accept'`);
- формат `end_date` і `refund_date_last` (число мілісекунд Unix чи рядок; `ParseTime` приймає обидва);
- чи є `refund_amount` накопичувальною сумою;
- чи надсилається callback для `action=refund` (впливає на обробку оскарження під час власного повернення, 2.3 кр.5).

Алгоритми 2.3 і 3.3 припускають, що `refund_amount` — накопичувальна сума. Якщо перевірка це спростує, кр.2–6 алгоритму 2.3 і кр.5 алгоритму 3.3 потрібно переписати.

**Рядок платежу в повідомленнях.** Елемент `Lines[i]` має поля `id` (у `CreatePayment` відсутній), `kind`, `reference_id`, `amount` (`PaymentLineMessage` контракту).

**Узгодженість зі схемою даних і контрактом.** Поля, таблиці й повідомлення, на які спираються алгоритми, відповідають схемі даних v0.2.7 (підрозділ 2.4) і контракту v0.5.4 (підрозділ 2.5, зокрема каталог внутрішніх повідомлень і синхронний запит до Loyalty).

### Алгоритм 1. Сага бронювання й оплати (Booking Service, Payment Service)

Оркестрована сага Booking → Loyalty → Payment (патерн Saga з компенсацією). Кожна подія обробляється окремим обробником у власній транзакції; стан саги зберігається в `booking_sagas`, зависання виключають тайм-аути кроків. Компенсація (1.8) відкочує всі кроки, підтвердження (1.9) виконується з точкою збереження. Команди створення й закриття платежу обробляє Payment (1.10, 1.11).

**Вхід:** запит R (`createBooking`); `driverId := sub` (JWT); ключ ідемпотентності k.

**Вихід:** HTTP-відповідь (201 / 402 / 409 / 422 / 503 / 504 або збережена відповідь); бронювання B, сага якого завершується (`S.step = 'done'`) зі станом `B.status ∈ {'confirmed'; 'expired'; 'cancelled'}`.

**Склад:** 1.1 — `createBooking`; 1.2–1.7 — обробники повідомлень Booking (1.3–1.5 викликає диспетчер 4.0); 1.8 `Compensate`, 1.9 `Confirm`, 1.12 `SettleDebts` і 1.13 `UnlockDebts` — підалгоритми; 1.10–1.11 — обробники команд у Payment.

#### 1.1. `createBooking`

1. `t0 := now`.
2. `(st; body) := Idempotency(driverId; k; R; t0)`. IF `st ≠ null` THEN `RETURN (st; body)`.
3. `err := Validate(R; driverId; t0)`. IF `err ≠ null` THEN `RETURN err`. *(Коди 422 `SPOT_NOT_FOUND`, `SPOT_NOT_BOOKABLE`, `VEHICLE_NOT_FOUND`, `INVALID_START`, `LOT_PAYMENT_TYPE_CHANGE`; 409 `ACTIVE_BOOKING_LIMIT`. `VEHICLE_NOT_FOUND`: `Vh := vehicle_replica(R.vehicleId)`; `Vh = null OR Vh.driver_id ≠ driverId OR NOT Vh.is_active`.)*
4. `Debts := ⟨D ∈ debts : D.driver_id = driverId AND D.status ∈ {'open'; 'in_payment'}⟩`; `n := |Debts|`.
5. IF `∃ j ∈ [1; n]: Debts[j].status = 'in_payment'` THEN `RETURN (409 DEBTS_ALREADY_IN_PAYMENT; paymentId := Debts[j].locked_payment_id)`.
6. `debtSum := Σ_{j=1}^{n} Debts[j].amount`.
7. IF `n > 0 AND NOT R.settleDebts` THEN `RETURN (402 OUTSTANDING_DEBT; debtTotal := debtSum)`. IF `n > N_DEBT` THEN `RETURN 422 DEBT_LIMIT_EXCEEDED`.
8. `d := R.durationMinutes`.<br />IF `R.kind = 'immediate'` THEN `Pb := [t0; t0 + d)`; `P := [t0; t0 + d + T_IMM)`; `deadline := t0 + T_IMM`<br />ELSE `Pb := [R.startsAt; R.startsAt + d)`; `P := Pb`; `deadline := t0 + T_ADV`.
9. `lot := spot_replica(R.spotId).lot_id`; `tv := TariffVersion(lot; t0)`; `base := Round2(Tariff(tv; Pb))`.<br />`q := LoyaltyQuote(driverId; R.promoCode)`. IF `q.err = 'unavailable'` THEN `RETURN 503 UPSTREAM_UNAVAILABLE`. IF `q.err = 'timeout'` THEN `RETURN 504 UPSTREAM_TIMEOUT`. IF `R.promoCode ≠ null AND NOT q.promoOk` THEN `RETURN 422 PROMO_CODE_INVALID`.<br />IF `q.bg ≠ null` THEN `bv := Round2(MIN(base; Tariff(tv; [lower(Pb); lower(Pb) + q.bg.freeMinutes))))` ELSE `bv := 0`.<br />IF `q.pr ≠ null` THEN `pv := Round2(base × q.pr.discountPercent / 100)` ELSE `pv := 0`.<br />`disc := MIN(base; MAX(bv; pv))`; `gid := null`; `pid := null`.<br />IF `MAX(bv; pv) = 0` THEN `src := null` ELSE IF `bv ≥ pv` THEN `src := BKind(q.bg.kind)`; `gid := q.bg.grantId` ELSE `src := 'promo_code'`; `pid := q.pr.promoCodeId`. *(За `bv = pv` застосовується пільга.)*
10. `pts := R.pointsToUse`. IF `pts > 0 AND pts > q.avail` THEN `RETURN 422 INSUFFICIENT_POINTS`. `pmax := Floor(K_PTS × (base − disc) / V)`. IF `pts > pmax` THEN `RETURN 422 POINTS_LIMIT_EXCEEDED`.
11. `ptsDisc := pts × V`; `total := base − disc − ptsDisc`; `due := total + debtSum`.
12. IF `due > 0` THEN `payId := UUIDv7()` ELSE `payId := null`.
13. Транзакція:<br />1. `LockDriver(driverId)`. IF `|⟨B' ∈ bookings : B'.driver_id = driverId AND B'.status ∈ {'pending_payment'; 'confirmed'}⟩| ≥ N_ACT` THEN `ROLLBACK`; `RETURN 409 ACTIVE_BOOKING_LIMIT`.<br />`Debts' := ⟨D ∈ debts : D.driver_id = driverId AND D.status ∈ {'open'; 'in_payment'}⟩`. IF множина ідентифікаторів `Debts'` ≠ множині ідентифікаторів `Debts` THEN `ROLLBACK`; `RETURN 409 CONCURRENT_MODIFICATION`. *(Під блокуванням водія повторюються перевірки кр.3 і кр.4: паралельний запит не обійде ліміт і не пропустить новий борг.)*<br />2. `INSERT B (id := UUIDv7(); driver_id := driverId; vehicle_id := R.vehicleId; kind := R.kind; lot_id := lot; spot_id := R.spotId; tariff_version_id := tv; period := P; duration_minutes := d; status := 'pending_payment'; base_price := base; discount_amount := disc; discount_source := src; points_used := pts; points_discount := ptsDisc; total_price := total; expires_at := deadline; created_at := t0)`.<br />3. `INSERT S (booking_id := B.id; payment_id := payId; step := 'awaiting_benefits'; benefits_reserved := false; points_committed := false; attempts := 0; timeout_at := t0 + T_BEN)`.<br />4. FOR `j := 1` TO `n`:<br />`ok := UPDATE Debts[j] SET (status := 'in_payment'; locked_payment_id := payId; locked_until := deadline + T_RECON + T_GRACE) WHERE status = 'open'`.<br />IF `NOT ok` THEN `lp := debt(Debts[j].id).locked_payment_id`; `ROLLBACK`; `RETURN (409 DEBTS_ALREADY_IN_PAYMENT; paymentId := lp)`.<br />`INSERT debt_events (debt_id := Debts[j].id; event := 'locked'; payment_id := payId)`.<br />5. `EMIT ReserveBenefits(B.id; driverId; base; disc; src; gid; pid; pts)`.<br />6. `res := SaveChanges()`; IF `res = EXCLUDE_VIOLATION` THEN `ROLLBACK`; `RETURN 409 SPOT_UNAVAILABLE`.<br />7. IF `payId = null` THEN `ps := 'not_required'` ELSE `ps := 'creating'`. `body := (B; paymentId := payId; paymentState := ps)`; `SaveResponse(k; 201; body)`; `COMMIT`.
14. `RETURN (201; body; Location := '/bookings/' ‖ B.id)`.

**Блок-схема 1.1.**

```mermaid
---
title: "Схема 1.1. createBooking (Booking Service)"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Початок"]) --> B2[/"R; driverId; k"/]
    B2 --> B3["t0 := now"]
    B3 --> B4[["(st; body) := Idempotency(driverId; k; R; t0)"]]
    B4 --> B5{"st ≠ null?"}
    B5 -- Так --> B6[/"Відповідь (st; body)"/] --> K1((К))
    B5 -- Ні --> B7[["err := Validate(R; driverId; t0)"]]
    B7 -.- C0["VEHICLE_NOT_FOUND: Vh := vehicle_replica(R.vehicleId);<br/>Vh = null OR Vh.driver_id ≠ driverId OR NOT Vh.is_active"]:::note
    B7 --> B8{"err ≠ null?"}
    B8 -- Так --> B9[/"Відповідь err"/] --> K2((К))
    B8 -- Ні --> B10["Debts := ⟨D ∈ debts : D.driver_id = driverId AND D.status ∈ {'open'; 'in_payment'}⟩;<br/>n := |Debts|"]
    B10 --> B11{"∃ j ∈ [1; n]:<br/>Debts[j].status =<br/>'in_payment'?"}
    B11 -- Так --> B12[/"(409 DEBTS_ALREADY_IN_PAYMENT;<br/>paymentId := Debts[j].locked_payment_id)"/] --> K3((К))
    B11 -- Ні --> B13["debtSum := Σ_{j=1}^{n} Debts[j].amount"]
    B13 --> B14{"n > 0<br/>AND NOT R.settleDebts?"}
    B14 -- Так --> B15[/"(402 OUTSTANDING_DEBT;<br/>debtTotal := debtSum)"/] --> K4((К))
    B14 -- Ні --> B14a{"n > N_DEBT?"}
    B14a -- Так --> B14b[/"422 DEBT_LIMIT_EXCEEDED"/] --> K4a((К))
    B14a -- Ні --> B16["d := R.durationMinutes"]
    B16 --> B17{"R.kind = 'immediate'?"}
    B17 -- Так --> B18["Pb := [t0; t0 + d);<br/>P := [t0; t0 + d + T_IMM);<br/>deadline := t0 + T_IMM"]
    B17 -- Ні --> B19["Pb := [R.startsAt; R.startsAt + d);<br/>P := Pb;<br/>deadline := t0 + T_ADV"]
    B18 --> B20["lot := spot_replica(R.spotId).lot_id;<br/>tv := TariffVersion(lot; t0);<br/>base := Round2(Tariff(tv; Pb))"]
    B19 --> B20
    B20 --> Q1[/"q := LoyaltyQuote(driverId; R.promoCode)"/]
    Q1 --> Q2{"q.err = 'unavailable'?"}
    Q2 -- Так --> Q3[/"503 UPSTREAM_UNAVAILABLE"/] --> K8((К))
    Q2 -- Ні --> Q4{"q.err = 'timeout'?"}
    Q4 -- Так --> Q5[/"504 UPSTREAM_TIMEOUT"/] --> K9((К))
    Q4 -- Ні --> Q6{"R.promoCode ≠ null<br/>AND NOT q.promoOk?"}
    Q6 -- Так --> Q7[/"422 PROMO_CODE_INVALID"/] --> K10((К))
    Q6 -- Ні --> Q8["bv := Round2(MIN(base; Tariff(tv; [lower(Pb); lower(Pb) + q.bg.freeMinutes))))<br/>або 0 за q.bg = null;<br/>pv := Round2(base × q.pr.discountPercent / 100) або 0 за q.pr = null;<br/>disc := MIN(base; MAX(bv; pv)); gid := null; pid := null"]
    Q8 --> B21{"MAX(bv; pv) = 0?"}
    B21 -- Так --> B22["src := null"]
    B21 -- Ні --> B23{"bv ≥ pv?"}
    B23 -- Так --> B24["src := BKind(q.bg.kind);<br/>gid := q.bg.grantId"]
    B23 -- Ні --> B25["src := 'promo_code';<br/>pid := q.pr.promoCodeId"]
    B22 --> B26
    B24 --> B26
    B25 --> B26["pts := R.pointsToUse"]
    B26 --> B26a{"pts > 0<br/>AND pts > q.avail?"}
    B26a -- Так --> B26b[/"422 INSUFFICIENT_POINTS"/] --> K11((К))
    B26a -- Ні --> B26c["pmax := Floor(K_PTS × (base − disc) / V)"]
    B26c --> B27{"pts > pmax?"}
    B27 -- Так --> B28[/"422 POINTS_LIMIT_EXCEEDED"/] --> K5((К))
    B27 -- Ні --> B29["ptsDisc := pts × V;<br/>total := base − disc − ptsDisc;<br/>due := total + debtSum"]
    B29 --> B30{"due > 0?"}
    B30 -- Так --> B31["payId := UUIDv7()"]
    B30 -- Ні --> B32["payId := null"]
    B31 --> T1
    B32 --> T1["BEGIN; LockDriver(driverId)"]
    T1 --> T2{"|⟨B' ∈ bookings : B'.driver_id = driverId<br/>AND B'.status ∈ {'pending_payment'; 'confirmed'}⟩|<br/>≥ N_ACT?"}
    T2 -- Так --> T3["ROLLBACK"] --> T4[/"409 ACTIVE_BOOKING_LIMIT"/] --> K12((К))
    T2 -- Ні --> T5["Debts' := ⟨D ∈ debts : D.driver_id = driverId<br/>AND D.status ∈ {'open'; 'in_payment'}⟩"]
    T5 --> T6{"ідентифікатори Debts' ≠<br/>ідентифікатори Debts?"}
    T6 -- Так --> T7["ROLLBACK"] --> T8[/"409 CONCURRENT_MODIFICATION"/] --> K13((К))
    T6 -- Ні --> B33["INSERT B (…; vehicle_id := R.vehicleId; lot_id := lot; tariff_version_id := tv;<br/>discount_source := src; status := 'pending_payment'; expires_at := deadline);<br/>INSERT S (booking_id := B.id; payment_id := payId; step := 'awaiting_benefits'; timeout_at := t0 + T_BEN)"]
    T6 -.- C2["Під блокуванням водія повторюються перевірки кр.3 і кр.4:<br/>паралельний запит не обійде ліміт і не пропустить новий борг"]:::note
    B33 -.- C1["Повний перелік полів B і S —<br/>алгоритм 1.1, кр.13.2–13.3"]:::note
    B33 --> B34["j := 1"]
    B34 --> B35{"j ≤ n?"}
    B35 -- Так --> B36["ok := UPDATE Debts[j] SET (status := 'in_payment'; locked_payment_id := payId;<br/>locked_until := deadline + T_RECON + T_GRACE) WHERE status = 'open'"]
    B36 --> B37{"ok?"}
    B37 -- Ні --> B38["lp := debt(Debts[j].id).locked_payment_id;<br/>ROLLBACK"] --> B39[/"(409 DEBTS_ALREADY_IN_PAYMENT;<br/>paymentId := lp)"/] --> K6((К))
    B37 -- Так --> B40["INSERT debt_events (debt_id := Debts[j].id; event := 'locked'; payment_id := payId);<br/>j := j + 1"]
    B40 --> A1o((1))
    A1i((1)) --> B35
    B35 -- Ні --> B41[/"EMIT ReserveBenefits(B.id; driverId; base; disc; src; gid; pid; pts)"/]
    B41 --> B42["res := SaveChanges()"]
    B42 --> B43{"res =<br/>EXCLUDE_VIOLATION?"}
    B43 -- Так --> B44["ROLLBACK"] --> B45[/"409 SPOT_UNAVAILABLE"/] --> K7((К))
    B43 -- Ні --> B47{"payId = null?"}
    B47 -- Так --> B48["ps := 'not_required'"]
    B47 -- Ні --> B49["ps := 'creating'"]
    B48 --> B50
    B49 --> B50["body := (B; paymentId := payId; paymentState := ps);<br/>SaveResponse(k; 201; body); COMMIT"]
    B50 --> B51[/"(201; body; Location := '/bookings/' ‖ B.id)"/]
    B51 --> E(["Кінець"])
    KE((К)) --> E
```

**Як читати.** Водій надсилає запит на бронювання. Спершу система перевіряє, чи не повтор це того самого запиту (подвійне натискання), і чи коректні дані. Далі — борги: якщо борг уже в іншій оплаті, відповідь 409; якщо борги є, а водій не погодився погасити їх разом із бронюванням, відповідь 402. Потім рахуються період і ціна: умови пільги й промокоду система отримує синхронним запитом до Loyalty (недоступність → 503 або 504), знижка — більша з пільги й промокоду, бали покривають не більше половини. В одній транзакції під блокуванням водія повторно перевіряються ліміт активних бронювань і склад боргів, записуються бронювання й сага, у циклі блокується кожен борг (з'єднувач «1» повертає до наступного боргу), Loyalty отримує запит на резерв пільг. Якщо за мить до цього місце зайняв інший водій, усе відкочується (409); інакше відповідь 201.

#### 1.2. `ON M ∈ {BenefitsReserved(bId; discR; srcR; ptsR); BenefitsRejected(bId)}`

1. `t0 := now`; `S := saga(bId)`; `B := booking(bId)`.
2. IF `S.step ≠ 'awaiting_benefits'` THEN: IF `M.type = 'BenefitsReserved' AND S.step = 'done' AND NOT S.benefits_reserved AND B.status ≠ 'confirmed'` THEN `EMIT ReleaseBenefits(bId)`. `END`.
3. IF `M.type = 'BenefitsRejected' OR discR ≠ B.discount_amount OR srcR ≠ B.discount_source OR ptsR ≠ B.points_used` THEN `Compensate(B; S; t0)`; `END`.
4. `S.benefits_reserved := true`.
5. IF `S.payment_id = null` THEN:<br />IF `B.kind = 'immediate'` THEN `c := MIN(t0; B.created_at + T_IMM)` ELSE `c := t0`.<br />`ok := Confirm(B; S; c; t0)`. IF `NOT ok` THEN `Compensate(B; S; t0)`. `END`.
6. `S.step := 'awaiting_payment'`; `S.timeout_at := B.expires_at + T_RECON + T_GRACE`.<br />IF `B.total_price > 0` THEN `Lb := ⟨('booking'; B.id; B.total_price)⟩` ELSE `Lb := ∅`. `Lines := Lb ⧺ ⟨('debt'; D.id; D.amount) : D ∈ debts AND D.status = 'in_payment' AND D.locked_payment_id = S.payment_id⟩`.<br />`EMIT CreatePayment(S.payment_id; B.driver_id; B.id; Lines; expiresAt := B.expires_at; notAfter := B.expires_at)`. `END`.

**Блок-схема 1.2**

```mermaid
---
title: "Схема 1.2. ON BenefitsReserved / BenefitsRejected (Booking Service)"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Початок"]) --> I[/"M ∈ {BenefitsReserved(bId; discR; srcR; ptsR); BenefitsRejected(bId)}"/]
    I --> P1["t0 := now; S := saga(bId); B := booking(bId)"]
    P1 --> D1{"S.step ≠ 'awaiting_benefits'?"}
    D1 -- Так --> D2{"M.type = 'BenefitsReserved'<br/>AND S.step = 'done'<br/>AND NOT S.benefits_reserved<br/>AND B.status ≠ 'confirmed'?"}
    D2 -- Так --> O1[/"EMIT ReleaseBenefits(bId)"/] --> K1((К))
    D2 -- Ні --> K2((К))
    D1 -- Ні --> D3{"M.type = 'BenefitsRejected'<br/>OR discR ≠ B.discount_amount<br/>OR srcR ≠ B.discount_source<br/>OR ptsR ≠ B.points_used?"}
    D3 -- Так --> C1[["Compensate(B; S; t0)"]] --> K3((К))
    D3 -- Ні --> P2["S.benefits_reserved := true"]
    P2 --> D4{"S.payment_id = null?"}
    D4 -- Так --> D5{"B.kind = 'immediate'?"}
    D5 -- Так --> P3["c := MIN(t0; B.created_at + T_IMM)"]
    D5 -- Ні --> P4["c := t0"]
    P3 --> C2
    P4 --> C2[["ok := Confirm(B; S; c; t0)"]]
    C2 --> D6{"ok?"}
    D6 -- Ні --> C3[["Compensate(B; S; t0)"]] --> K4((К))
    D6 -- Так --> K5((К))
    D4 -- Ні --> P5["S.step := 'awaiting_payment';<br/>S.timeout_at := B.expires_at + T_RECON + T_GRACE"]
    P5 --> D7{"B.total_price > 0?"}
    D7 -- Так --> P6["Lb := ⟨('booking'; B.id; B.total_price)⟩"]
    D7 -- Ні --> P7["Lb := ∅"]
    P6 --> P8
    P7 --> P8["Lines := Lb ⧺ ⟨('debt'; D.id; D.amount) : D ∈ debts AND D.status = 'in_payment'<br/>AND D.locked_payment_id = S.payment_id⟩"]
    P8 --> O2[/"EMIT CreatePayment(S.payment_id; B.driver_id; B.id; Lines;<br/>expiresAt := B.expires_at; notAfter := B.expires_at)"/]
    O2 --> E(["Кінець"])
    D2 -.- N1["Дубль BenefitsReserved після компенсації:<br/>звільнити резерв, що з'явився запізно"]:::note
    KE((К)) --> E
```

**Як читати.** Якщо сага вже не чекає на Loyalty (наприклад, завершилася за тайм-аутом), запізнілий резерв звільняється. Якщо Loyalty відмовила або зарезервувала не ту знижку чи кількість балів, виконується компенсація. Інакше: коли платити нічого (сума 0), бронювання одразу підтверджується; коли платити треба, сага переходить у стан «очікує оплату» і просить Payment створити платіж із рядком бронювання й рядками боргів.

#### 1.3. `ON PaymentCreated(payId; exp)`

*(сага бронювання; виклик з диспетчера 4.0)*

1. `S := saga(payment_id = payId)`.
2. IF `S.last_payment_event ≠ null` THEN `END`.
3. IF `S.step = 'done'` THEN `EMIT CancelPayment(payId)`; `END`.
4. `S.last_payment_event := 'created'`. `END`. *(`exp` дорівнює `B.expires_at`: межу оплати передав Booking.)*

**Блок-схема 1.3**

```mermaid
---
title: "Схема 1.3. ON PaymentCreated (Booking Service)"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Початок"]) --> I[/"PaymentCreated(payId; exp)"/]
    I --> P1["S := saga(payment_id = payId)"]
    P1 --> D3{"S.last_payment_event ≠ null?"}
    D3 -- Так --> K3((К))
    D3 -- Ні --> D4{"S.step = 'done'?"}
    D4 -- Так --> O2[/"EMIT CancelPayment(payId)"/] --> K4((К))
    D4 -- Ні --> P2["S.last_payment_event := 'created'"]
    P2 --> E(["Кінець"])
    P2 -.- N1["exp = B.expires_at: межу оплати передав Booking"]:::note
    KE((К)) --> E
```

**Як читати.** Payment повідомив, що платіж створено; сагу бронювання за платежем знаходить диспетчер 4.0. Повторне повідомлення ігнорується. Якщо сага вже завершилася, платіж скасовується. Інакше сага позначає, що форма оплати готова.

#### 1.4. `ON PaymentSucceeded(payId; paidAt; Lines)`

*(сага бронювання; виклик з диспетчера 4.0)*

1. `t0 := now`; `S := saga(payment_id = payId)`.
2. IF `S.last_payment_event = 'succeeded'` THEN `END`.
3. `B := booking(S.booking_id)`; `S.last_payment_event := 'succeeded'`.
4. IF `B.status = 'cancelled'` THEN `RefundAll(payId; Lines; 'late_payment')`; `END`.
5. IF `B.kind = 'immediate'` THEN `c := MAX(B.created_at; MIN(paidAt; B.created_at + T_IMM))` ELSE `c := paidAt`.
6. `ok := Confirm(B; S; c; t0)`. IF `NOT ok` THEN `RefundAll(payId; Lines; 'late_payment')`; `EMIT NotifyOperator(B.id)`; `END`.
7. `SettleDebts(payId; Lines; t0)`. `END`.

`RefundAll(payId; Lines; r)`: FOR `i := 1` TO `|Lines|`: `EMIT RefundRequested(Key(payId; Lines[i].id; r); payId; Lines[i].kind; Lines[i].reference_id; Lines[i].amount; r)`.

**Блок-схема 1.4.**

```mermaid
---
title: "Схема 1.4. ON PaymentSucceeded (Booking Service)"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Початок"]) --> I[/"PaymentSucceeded(payId; paidAt; Lines)"/]
    I --> P1["t0 := now; S := saga(payment_id = payId)"]
    P1 --> D3{"S.last_payment_event = 'succeeded'?"}
    D3 -- Так --> K3((К))
    D3 -- Ні --> P2["B := booking(S.booking_id);<br/>S.last_payment_event := 'succeeded'"]
    P2 --> D4{"B.status = 'cancelled'?"}
    D4 -- Так --> C1[["RefundAll(payId; Lines; 'late_payment')"]] --> K4((К))
    C1 -.- N1["RefundAll(payId; Lines; r): FOR i := 1 TO |Lines|:<br/>EMIT RefundRequested(Key(payId; Lines[i].id; r); payId;<br/>Lines[i].kind; Lines[i].reference_id; Lines[i].amount; r)"]:::note
    D4 -- Ні --> D5{"B.kind = 'immediate'?"}
    D5 -- Так --> P3["c := MAX(B.created_at; MIN(paidAt; B.created_at + T_IMM))"]
    D5 -- Ні --> P4["c := paidAt"]
    P3 --> C2
    P4 --> C2[["ok := Confirm(B; S; c; t0)"]]
    C2 --> D6{"ok?"}
    D6 -- Ні --> C3[["RefundAll(payId; Lines; 'late_payment')"]] --> O2[/"EMIT NotifyOperator(B.id)"/] --> K5((К))
    D6 -- Так --> C4[["SettleDebts(payId; Lines; t0)"]]
    C4 --> E(["Кінець"])
    KE((К)) --> E
```

**Як читати.** Платіж оплачено. Повторне повідомлення ігнорується. Якщо водій устиг скасувати бронювання, усі гроші повертаються. Для «паркування зараз» момент підтвердження — момент оплати, але не пізніше ніж через 5 хв після створення. Якщо підтвердити не вдалося (місце вже зайняте), гроші повертаються й оператор отримує сповіщення. Інакше підалгоритм `SettleDebts` (1.12) позначає борги платежу сплаченими; борг, який тим часом потрапив в інший платіж, повертається водієві.

#### 1.5. `ON PaymentFailed(payId; reason)`

*(сага бронювання; виклик з диспетчера 4.0)*

1. `t0 := now`; `S := saga(payment_id = payId)`.
2. IF `S.last_payment_event ∈ {'failed'; 'succeeded'}` THEN `END`.
3. `S.last_payment_event := 'failed'`; `B := booking(S.booking_id)`.
4. IF `B.status = 'pending_payment'` THEN `Compensate(B; S; t0)`. `END`.

**Блок-схема 1.5**

```mermaid
---
title: "Схема 1.5. ON PaymentFailed (Booking Service)"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Початок"]) --> I[/"PaymentFailed(payId; reason)"/]
    I --> P1["t0 := now; S := saga(payment_id = payId)"]
    P1 --> D2{"S.last_payment_event ∈<br/>{'failed'; 'succeeded'}?"}
    D2 -- Так --> K2((К))
    D2 -- Ні --> P2["S.last_payment_event := 'failed';<br/>B := booking(S.booking_id)"]
    P2 --> D3{"B.status = 'pending_payment'?"}
    D3 -- Так --> C1[["Compensate(B; S; t0)"]] --> E(["Кінець"])
    D3 -- Ні --> K3((К))
    KE((К)) --> E
```

**Як читати.** Оплата не відбулася. Повторне повідомлення ігнорується. Якщо бронювання ще чекає оплати — компенсація.

#### 1.6. `ON M ∈ {PointsCommitted(bId); PointsCommitFailed(bId; err)}`

1. `S := saga(bId)`. IF `S.step ≠ 'committing_points'` THEN `END`.
2. IF `M.type = 'PointsCommitted'` THEN `S.points_committed := true`<br />ELSE `S.last_error := err`; `EMIT NotifyOperator(bId)`.
3. `S.step := 'done'`; `S.timeout_at := null`. `END`.

**Блок-схема 1.6**

```mermaid
---
title: "Схема 1.6. ON PointsCommitted / PointsCommitFailed (Booking Service)"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Початок"]) --> I[/"M ∈ {PointsCommitted(bId); PointsCommitFailed(bId; err)}"/]
    I --> P1["S := saga(bId)"]
    P1 --> D1{"S.step ≠ 'committing_points'?"}
    D1 -- Так --> K1((К))
    D1 -- Ні --> D2{"M.type = 'PointsCommitted'?"}
    D2 -- Так --> P2["S.points_committed := true"]
    D2 -- Ні --> P3["S.last_error := err"] --> O1[/"EMIT NotifyOperator(bId)"/]
    P2 --> P4
    O1 --> P4["S.step := 'done'; S.timeout_at := null"]
    P4 --> E(["Кінець"])
    KE((К)) --> E
```

**Як читати.** Loyalty списала бали (сага завершується) або не змогла (сага завершується, оператор отримує сповіщення).

#### 1.7. `ON SagaTimeout(bId)`

*(планувальник надсилає для `S.step ≠ 'done' AND S.timeout_at ≤ now`)*

1. `t0 := now`; `S := saga(bId)`; `B := booking(bId)`.
2. IF `S.step = 'done' OR S.timeout_at > t0` THEN `END`.
3. IF `S.step ∈ {'awaiting_benefits'; 'awaiting_payment'}` THEN `Compensate(B; S; t0)`; `END`.
4. *(`S.step = 'committing_points'`)* IF `S.attempts < N_MAX` THEN<br />`S.attempts := S.attempts + 1`; `S.timeout_at := t0 + T_PTS × 2^(S.attempts)`; `EMIT CommitPoints(bId; reapply := NOT S.benefits_reserved)`<br />ELSE `S.last_error := 'points_timeout'`; `S.step := 'done'`; `S.timeout_at := null`; `EMIT NotifyOperator(bId)`.
5. `END`.

**Блок-схема 1.7**

```mermaid
---
title: "Схема 1.7. ON SagaTimeout (Booking Service)"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Початок"]) --> I[/"SagaTimeout(bId)"/]
    I -.- N1["Надсилає планувальник для<br/>S.step ≠ 'done' AND S.timeout_at ≤ now"]:::note
    I --> P1["t0 := now; S := saga(bId); B := booking(bId)"]
    P1 --> D1{"S.step = 'done'<br/>OR S.timeout_at > t0?"}
    D1 -- Так --> K1((К))
    D1 -- Ні --> D2{"S.step ∈ {'awaiting_benefits';<br/>'awaiting_payment'}?"}
    D2 -- Так --> C1[["Compensate(B; S; t0)"]] --> K2((К))
    D2 -- Ні --> D3{"S.attempts < N_MAX?"}
    D3 -.- N2["S.step = 'committing_points'"]:::note
    D3 -- Так --> P2["S.attempts := S.attempts + 1;<br/>S.timeout_at := t0 + T_PTS × 2^(S.attempts)"]
    P2 --> O1[/"EMIT CommitPoints(bId; reapply := NOT S.benefits_reserved)"/] --> K3((К))
    D3 -- Ні --> P3["S.last_error := 'points_timeout';<br/>S.step := 'done'; S.timeout_at := null"]
    P3 --> O2[/"EMIT NotifyOperator(bId)"/]
    O2 --> E(["Кінець"])
    KE((К)) --> E
```

**Як читати.** Планувальник будить сагу, якщо крок затягнувся. Якщо сага чекала Loyalty або оплату — компенсація. Якщо чекала списання балів — повторна спроба з подвоєною паузою, не більше `N_MAX` разів; після цього — оператор.

#### 1.8. `Compensate(B; S; t0)`

1. `EMIT ReleaseBenefits(B.id)` *(команда ідемпотентна; надсилається завжди, бо резерв міг з'явитися після тайм-ауту)*; `S.benefits_reserved := false`.
2. IF `S.payment_id ≠ null AND S.last_payment_event ≠ 'failed'` THEN `EMIT CancelPayment(S.payment_id)`.
3. IF `B.status = 'pending_payment'` THEN `B.status := 'expired'`; `B.cancel_reason := 'ttl'`. *(Бронювання, яке 3.1 уже перевело в `cancelled`, лишається `cancelled`: зміну сутності B видно тут.)*
4. IF `S.payment_id ≠ null` THEN `UnlockDebts(S.payment_id)`.
5. `S.step := 'done'`; `S.timeout_at := null`.

**Блок-схема 1.8.**

```mermaid
---
title: "Схема 1.8. Підалгоритм Compensate(B; S; t0)"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Вхід Compensate(B; S; t0)"]) --> O1[/"EMIT ReleaseBenefits(B.id)"/]
    O1 -.- N1["Команда ідемпотентна; надсилається завжди,<br/>бо резерв міг з'явитися після тайм-ауту"]:::note
    O1 --> P1["S.benefits_reserved := false"]
    P1 --> D1{"S.payment_id ≠ null<br/>AND S.last_payment_event ≠ 'failed'?"}
    D1 -- Так --> O2[/"EMIT CancelPayment(S.payment_id)"/]
    D1 -- Ні --> D2
    O2 --> D2{"B.status = 'pending_payment'?"}
    D2 -- Так --> P2["B.status := 'expired'; B.cancel_reason := 'ttl'"]
    D2 -- Ні --> D3
    P2 --> D3{"S.payment_id ≠ null?"}
    D2 -.- N2["Бронювання, яке 3.1 уже перевело в 'cancelled',<br/>лишається 'cancelled'"]:::note
    D3 -- Так --> C1[["UnlockDebts(S.payment_id)"]]
    D3 -- Ні --> P5
    C1 --> P5["S.step := 'done'; S.timeout_at := null"]
    P5 --> E(["Повернення"])
```

**Як читати.** Відкат саги: звільнити резерв пільг, скасувати платіж (якщо він ще не невдалий), перевести бронювання в `expired` (скасоване водієм лишається `cancelled`), розблокувати борги платежу підалгоритмом `UnlockDebts` (1.13).

#### 1.9. `Confirm(B; S; c; t0)` → `ok`

1. IF `B.kind = 'immediate'` THEN `Pn := [c; c + B.duration_minutes)` ELSE `Pn := B.period`.
2. `SAVEPOINT sp`. *(Кр.2–3 виконуються SQL-командами поза трекером змін; після успіху сутність B перечитується.)* `res := UPDATE B SET (status := 'confirmed'; period := Pn; confirmed_at := c; cancel_reason := null) WHERE status ∈ {'pending_payment'; 'expired'}`.<br />IF `res ≠ 1` THEN `ROLLBACK TO SAVEPOINT sp`; `RETURN false`. *(`res = EXCLUDE_VIOLATION` — місце зайняте; `res = 0` — бронювання вже в іншому стані.)*
3. IF `B.kind = 'immediate'` THEN:<br />`res := INSERT parking_sessions (driver_id := B.driver_id; vehicle_id := B.vehicle_id; lot_id := B.lot_id; lot_payment_type := 'paid'; spot_id := B.spot_id; booking_id := B.id; started_at := c; declared_until := upper(Pn); status := 'active')`.<br />IF `res = UNIQUE_VIOLATION` THEN `ROLLBACK TO SAVEPOINT sp`; `RETURN false`. *(Автомобіль уже має активну сесію. Сесія створюється в тій самій транзакції, тому скасування не може обробитися раніше за її створення.)*
4. `S.step := 'committing_points'`; `S.attempts := 0`; `S.timeout_at := t0 + T_PTS`; `EMIT CommitPoints(B.id; reapply := NOT S.benefits_reserved)`.
5. `RETURN true`.

**Блок-схема 1.9**

```mermaid
---
title: "Схема 1.9. Підалгоритм Confirm(B; S; c; t0) → ok"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Вхід Confirm(B; S; c; t0)"]) --> D1{"B.kind = 'immediate'?"}
    D1 -- Так --> P1["Pn := [c; c + B.duration_minutes)"]
    D1 -- Ні --> P2["Pn := B.period"]
    P1 --> P3
    P2 --> P3["SAVEPOINT sp;<br/>res := UPDATE B SET (status := 'confirmed'; period := Pn; confirmed_at := c;<br/>cancel_reason := null) WHERE status ∈ {'pending_payment'; 'expired'}"]
    P3 -.- N1["Кр.2–3 — SQL-команди поза трекером змін EF Core;<br/>після успіху сутність B перечитується"]:::note
    P3 --> D2{"res ≠ 1?"}
    D2 -.- N2["res = EXCLUDE_VIOLATION — місце зайняте;<br/>res = 0 — бронювання вже в іншому стані"]:::note
    D2 -- Так --> P4["ROLLBACK TO SAVEPOINT sp"] --> R1(["Повернення false"])
    D2 -- Ні --> D3{"B.kind = 'immediate'?"}
    D3 -- Так --> P5["res := INSERT parking_sessions (driver_id := B.driver_id; vehicle_id := B.vehicle_id;<br/>lot_id := B.lot_id; lot_payment_type := 'paid'; spot_id := B.spot_id; booking_id := B.id;<br/>started_at := c; declared_until := upper(Pn); status := 'active')"]
    P5 --> D4{"res = UNIQUE_VIOLATION?"}
    D4 -.- N3["Автомобіль уже має активну сесію"]:::note
    D4 -- Так --> P6["ROLLBACK TO SAVEPOINT sp"] --> R2(["Повернення false"])
    D4 -- Ні --> P7
    D3 -- Ні --> P7["S.step := 'committing_points'; S.attempts := 0;<br/>S.timeout_at := t0 + T_PTS"]
    P7 --> O1[/"EMIT CommitPoints(B.id; reapply := NOT S.benefits_reserved)"/]
    O1 --> E(["Повернення true"])
```

**Як читати.** Підтвердження бронювання. Для «паркування зараз» період зсувається на момент оплати. Якщо місце тим часом зайняте, зміна відкочується до точки збереження й повертається `false`. Для «паркування зараз» у тій самій транзакції відкривається паркувальна сесія; якщо автомобіль уже має активну сесію, зміни теж відкочуються. Інакше бронювання стає `confirmed`, а сага переходить до списання балів.

#### 1.10. `ON CreatePayment(payId; payer; bId; Lines; exp; notAfter)` (Payment)

1. `t0 := now`. IF `payment(payId) ≠ null` THEN `END` *(повторна доставка)*.
2. IF `t0 > notAfter` THEN `END`. *(Прострочена команда: PaymentCreated не надсилається, сага Booking завершується за тайм-аутом.)*
3. IF `exp = null` THEN `e := t0 + T_DEBT_PAY` ELSE `e := exp`. *(`exp = null` — платіж погашення боргу.)*
4. `amt := Σ_{i=1}^{|Lines|} Lines[i].amount`.
5. `INSERT P (id := payId; order_id := payId; payer_ref := payer; status := 'pending'; amount := amt; expires_at := e; next_reconcile_at := e + T_RECON; created_at := t0)`.
6. FOR `i := 1` TO `|Lines|`: `INSERT payment_lines (payment_id := payId; kind := Lines[i].kind; reference_id := Lines[i].reference_id; amount := Lines[i].amount; refunded_amount := 0)`.
7. `EMIT PaymentCreated(payId; e)`. `END`.

#### 1.11. `ON CancelPayment(payId)` (Payment)

1. `UPDATE payments SET closed_at := now WHERE id = payId AND status = 'pending' AND closed_at IS NULL`. `END`.<br />*(Якщо команда надійде раніше за CreatePayment, вона нічого не змінить; тоді Booking отримає PaymentCreated для завершеної саги і надішле CancelPayment повторно: 1.3 кр.3, 4.2 кр.3.)*

**Правило читання `getPayment` (Payment).** Платіж читається умовою `id = paymentId AND payer_ref = sub`, інакше `404 PAYMENT_NOT_FOUND`. `checkout := null`, якщо `P.status ≠ 'pending' OR P.closed_at ≠ null OR now ≥ P.expires_at`.

#### 1.12. `SettleDebts(payId; Lines; t0)`

*(погашення рядків боргу оплаченого платежу; 1.4, 4.3)*

1. FOR `i := 1` TO `|Lines|`:<br />IF `Lines[i].kind = 'debt'` THEN:<br />`D := debt(Lines[i].reference_id)`.<br />IF `(D.status = 'in_payment' AND D.locked_payment_id = payId) OR D.status = 'open'` THEN<br />`D.status := 'paid'`; `D.paid_by_payment_id := payId`; `D.settled_at := t0`; `D.locked_payment_id := null`; `D.locked_until := null`; `INSERT debt_events (D.id; 'paid'; payment_id := payId)`<br />ELSE `EMIT RefundRequested(Key(payId; Lines[i].id; 'late_payment'); payId; 'debt'; D.id; Lines[i].amount; 'late_payment')`.

#### 1.13. `UnlockDebts(payId)`

*(1.8, 4.4)*

1. `Locked := ⟨D ∈ debts : D.status = 'in_payment' AND D.locked_payment_id = payId⟩`; `q := |Locked|`.
2. FOR `j := 1` TO `q`: `Locked[j].status := 'open'`; `Locked[j].locked_payment_id := null`; `Locked[j].locked_until := null`; `INSERT debt_events (Locked[j].id; 'unlocked'; payment_id := payId)`.

### Алгоритм 2. Обробка callback LiqPay і звірка платежу (Payment Service), наслідки повернення (Booking Service)

Прийом сповіщень LiqPay: перевірка підпису, захист від дублів, фіксація оплати й пізньої оплати, звірка повернень (`reversed`) із власними поверненнями ParkOver і розподіл оскарження водієм за рядками платежу з наслідками в Booking. Платежі без сповіщення або з нерозпізнаним часом оплати звіряються запитом стану (2.8).

**Вхід:** форма `F = (data; signature)`; PK, SK — публічний і приватний ключі мерчанта поточного середовища.

**Вихід:** HTTP-відповідь (200 / 400 / 500); змінений платіж P; повідомлення для Booking.

#### 2.1. `receiveLiqPayCallback`

1. `t0 := now`.
2. IF `F.data ∈ {null; ''} OR F.signature ∈ {null; ''}` THEN `RETURN 400 MALFORMED_CALLBACK`.
3. `sig := Base64Encode(Hash(SK ‖ F.data ‖ SK))`.
4. IF `NOT ConstEq(sig; F.signature)` THEN `INSERT liqpay_callbacks (raw_data := F.data; signature := F.signature; signature_valid := false; received_at := t0)`; `AuditSecurity('invalid_signature')`; `RETURN 400 INVALID_SIGNATURE`.
5. `D := JsonParse(Base64Decode(F.data))`.<br />IF `D = null` THEN `INSERT liqpay_callbacks (raw_data := F.data; signature := F.signature; signature_valid := true; processing_error := 'malformed'; received_at := t0)`; `RETURN 400 MALFORMED_CALLBACK`.
6. `cb := INSERT liqpay_callbacks (raw_data := F.data; signature := F.signature; payload := D; order_id := D.order_id; liqpay_status := D.status; signature_valid := true; received_at := t0)`.
7. IF `∃ f ∈ {public_key; order_id; status; amount; currency}: D.f = null` THEN `Incident(cb; 'missing_field')`; `RETURN 200`.
8. `r := ProcessCallback(cb; D; t0)`. IF `r = 'error'` THEN `RETURN 500` *(LiqPay повторить сповіщення)* ELSE `RETURN 200`.

**Блок-схема 2.1**

```mermaid
---
title: "Схема 2.1. receiveLiqPayCallback (Payment Service)"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Початок"]) --> I[/"F = (data; signature)"/]
    I --> P1["t0 := now"]
    P1 --> D1{"F.data ∈ {null; ''}<br/>OR F.signature ∈ {null; ''}?"}
    D1 -- Так --> O1[/"400 MALFORMED_CALLBACK"/] --> K1((К))
    D1 -- Ні --> P2["sig := Base64Encode(Hash(SK ‖ F.data ‖ SK))"]
    P2 --> D2{"NOT ConstEq(sig; F.signature)?"}
    D2 -- Так --> P3["INSERT liqpay_callbacks (raw_data := F.data; signature := F.signature;<br/>signature_valid := false; received_at := t0);<br/>AuditSecurity('invalid_signature')"]
    P3 --> O2[/"400 INVALID_SIGNATURE"/] --> K2((К))
    D2 -- Ні --> P4["D := JsonParse(Base64Decode(F.data))"]
    P4 --> D3{"D = null?"}
    D3 -- Так --> P5["INSERT liqpay_callbacks (raw_data := F.data; signature := F.signature;<br/>signature_valid := true; processing_error := 'malformed'; received_at := t0)"]
    P5 --> O3[/"400 MALFORMED_CALLBACK"/] --> K3((К))
    D3 -- Ні --> P6["cb := INSERT liqpay_callbacks (raw_data := F.data; signature := F.signature;<br/>payload := D; order_id := D.order_id; liqpay_status := D.status;<br/>signature_valid := true; received_at := t0)"]
    P6 --> D4{"∃ f ∈ {public_key; order_id;<br/>status; amount; currency}:<br/>D.f = null?"}
    D4 -- Так --> P7["Incident(cb; 'missing_field')"] --> O4[/"200"/] --> K4((К))
    D4 -- Ні --> C1[["r := ProcessCallback(cb; D; t0)"]]
    C1 --> D5{"r = 'error'?"}
    D5 -- Так --> O5[/"500"/]
    O5 -.- N1["LiqPay повторить сповіщення"]:::note
    D5 -- Ні --> O6[/"200"/]
    O5 --> E
    O6 --> E(["Кінець"])
    KE((К)) --> E
```

**Як читати.** LiqPay надсилає сервер-сервер сповіщення з двома полями: `data` і `signature`. Порожні поля → 400. Система сама обчислює підпис і порівнює його з отриманим (у константному часі, щоб не можна було підбирати підпис за часом відповіді); не збігся → запис у журнал, подія безпеки, 400. Не вдалося розібрати `data` → 400. Інакше сповіщення зберігається в журналі `liqpay_callbacks`. Бракує обов'язкових полів → інцидент і 200 (щоб LiqPay не повторював марно). Далі обробка (2.1a): збій БД → 500, і LiqPay повторить сповіщення; інакше 200.

#### 2.1a. `ProcessCallback(cb; D; t0)` → `r`

*(одна транзакція; будь-який виняток БД → `ROLLBACK`, `r := 'error'`)*

1. `P := payment(order_id = D.order_id) FOR UPDATE`.
2. IF `P = null` THEN `Incident(cb; 'unknown_order')`; `COMMIT`; `RETURN 'ok'`.
3. IF `D.public_key ≠ PK OR D.currency ≠ P.currency OR Round2(D.amount) ≠ P.amount` THEN `Incident(cb; 'mismatch')`; `COMMIT`; `RETURN 'ok'`.
4. IF `D.status = 'reversed'` THEN `key := 'cb|' ‖ D.order_id ‖ '|reversed|' ‖ Fmt2(D.refund_amount) ‖ '|' ‖ NormTime(D.refund_date_last)` ELSE `key := 'cb|' ‖ D.order_id ‖ '|' ‖ D.status`.
5. `ins := INSERT processed_callbacks (dedup_key := key; callback_id := cb.id) ON CONFLICT DO NOTHING`. IF `ins = 0` THEN `COMMIT`; `RETURN 'ok'`.
6. `P.liqpay_status := D.status`; `cb.payment_id := P.id`.
7. Розгалуження за статусом:<br />7.1. IF `D.status ∈ S_OK` THEN: `paidAt := ParseTime(D.end_date)`. IF `paidAt = null` THEN `P.next_reconcile_at := t0`; `Incident(P; 'end_date')` ELSE `HandleSuccess(P; paidAt; D.payment_id; t0)`.<br />7.2. IF `D.status = 'reversed'` THEN `HandleReversal(P; D; key; t0)`.<br />7.3. IF `D.status ∈ {'failure'; 'error'} AND P.status = 'pending'` THEN `P.next_reconcile_at := t0`.<br />*(Статуси, що не входять у `S_OK ∪ {'reversed'; 'failure'; 'error'}`, проміжні: стан платежу не змінюється.)*
8. `cb.processed_at := t0`; `COMMIT`; `RETURN 'ok'`.

**Блок-схема 2.1a.**

```mermaid
---
title: "Схема 2.1a. Підалгоритм ProcessCallback(cb; D; t0) → r"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Вхід ProcessCallback(cb; D; t0)"]) --> P1["P := payment(order_id = D.order_id) FOR UPDATE"]
    S -.- N0["Одна транзакція; будь-який виняток БД →<br/>ROLLBACK; r := 'error'"]:::note
    P1 --> D1{"P = null?"}
    D1 -- Так --> P2["Incident(cb; 'unknown_order'); COMMIT; r := 'ok'"] --> K1((К))
    D1 -- Ні --> D2{"D.public_key ≠ PK<br/>OR D.currency ≠ P.currency<br/>OR Round2(D.amount) ≠ P.amount?"}
    D2 -- Так --> P3["Incident(cb; 'mismatch'); COMMIT; r := 'ok'"] --> K2((К))
    D2 -- Ні --> D3{"D.status = 'reversed'?"}
    D3 -- Так --> P4["key := 'cb|' ‖ D.order_id ‖ '|reversed|' ‖ Fmt2(D.refund_amount)<br/>‖ '|' ‖ NormTime(D.refund_date_last)"]
    D3 -- Ні --> P5["key := 'cb|' ‖ D.order_id ‖ '|' ‖ D.status"]
    P4 --> P6
    P5 --> P6["ins := INSERT processed_callbacks (dedup_key := key;<br/>callback_id := cb.id) ON CONFLICT DO NOTHING"]
    P6 --> D4{"ins = 0?"}
    D4 -- Так --> P7["COMMIT; r := 'ok'"] --> K3((К))
    D4 -- Ні --> P8["P.liqpay_status := D.status; cb.payment_id := P.id"]
    P8 --> D5{"D.status ∈ S_OK?"}
    D5 -- Так --> P11["paidAt := ParseTime(D.end_date)"]
    P11 --> D8{"paidAt = null?"}
    D8 -- Так --> P12["P.next_reconcile_at := t0; Incident(P; 'end_date')"]
    D8 -- Ні --> C1[["HandleSuccess(P; paidAt; D.payment_id; t0)"]]
    P12 --> P10
    D5 -- Ні --> D6{"D.status = 'reversed'?"}
    D6 -- Так --> C2[["HandleReversal(P; D; key; t0)"]]
    D6 -- Ні --> D7{"D.status ∈ {'failure'; 'error'}<br/>AND P.status = 'pending'?"}
    D7 -- Так --> P9["P.next_reconcile_at := t0"]
    D7 -- Ні --> P10
    D7 -.- N1["Інші статуси проміжні:<br/>стан платежу не змінюється"]:::note
    C1 --> P10
    C2 --> P10
    P9 --> P10["cb.processed_at := t0; COMMIT; r := 'ok'"]
    P10 --> E(["Повернення r"])
    KE((К)) --> E
```

**Як читати.** Одна транзакція з блокуванням рядка платежу. Невідомий платіж або розбіжність ключа, валюти чи суми → інцидент. Далі — захист від дублів: ключ сповіщення записується в таблицю з унікальним ключем; якщо такий ключ уже є, сповіщення вже оброблено. Потім розгалуження за статусом: успішна оплата → 2.2 (якщо час оплати `end_date` не розібрано — позачергова звірка й інцидент), повернення (`reversed`) → 2.3, `failure` / `error` → позачергова звірка з LiqPay. Решта статусів проміжні й нічого не змінюють.

#### 2.2. `HandleSuccess(P; paidAt; lpId; t0)`

1. IF `P.status ∉ {'pending'; 'failed'}` THEN `RETURN` *(оплату вже враховано)*.
2. `P.status := 'paid'`; `P.paid_at := paidAt`; `P.liqpay_payment_id := lpId`; `P.next_reconcile_at := null`; `P.reconcile_attempts := 0`.
3. IF `paidAt ≤ P.expires_at AND P.closed_at = null` THEN `EMIT PaymentSucceeded(P.id; paidAt; P.lines)`<br />ELSE:<br />FOR `i := 1` TO `|P.lines|`: `free := P.lines[i].amount − P.lines[i].refunded_amount`; IF `free > 0` THEN `RequestRefund(P; P.lines[i]; free; 'late_payment'; Key(P.id; P.lines[i].id; 'late_payment'); t0)`.<br />`EMIT PaymentFailed(P.id; 'late_payment')`.<br />*(Оплата після `expiresAt` або оплата закритого платежу — форму закрив Booking після скасування чи компенсації — повертається повністю.)*

**Блок-схема 2.2**

```mermaid
---
title: "Схема 2.2. Підалгоритм HandleSuccess(P; paidAt; lpId; t0)"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Вхід HandleSuccess(P; paidAt; lpId; t0)"]) --> D1{"P.status ∉ {'pending'; 'failed'}?"}
    D1 -- Так --> K1((К))
    D1 -.- N1["Так — оплату вже враховано"]:::note
    D1 -- Ні --> P3["P.status := 'paid'; P.paid_at := paidAt; P.liqpay_payment_id := lpId;<br/>P.next_reconcile_at := null; P.reconcile_attempts := 0"]
    P3 --> D3{"paidAt ≤ P.expires_at<br/>AND P.closed_at = null?"}
    D3 -.- N3["Ні — оплата після expiresAt або оплата закритого платежу<br/>(форму закрив Booking): повертається повністю"]:::note
    D3 -- Так --> O1[/"EMIT PaymentSucceeded(P.id; paidAt; P.lines)"/] --> K3((К))
    D3 -- Ні --> P4["i := 1"]
    P4 --> D4{"i ≤ |P.lines|?"}
    A1i((1)) --> D4
    D4 -- Так --> P5["free := P.lines[i].amount − P.lines[i].refunded_amount"]
    P5 --> D5{"free > 0?"}
    D5 -- Так --> C1[["RequestRefund(P; P.lines[i]; free; 'late_payment';<br/>Key(P.id; P.lines[i].id; 'late_payment'); t0)"]]
    C1 -.- N2["RequestRefund — див. алгоритм 3.2"]:::note
    D5 -- Ні --> P6
    C1 --> P6["i := i + 1"]
    P6 --> A1o((1))
    D4 -- Ні --> O2[/"EMIT PaymentFailed(P.id; 'late_payment')"/]
    O2 --> E(["Повернення"])
    KE((К)) --> E
```

**Як читати.** Якщо оплату вже враховано — нічого не робимо. Платіж стає `paid`; час оплати взято з даних LiqPay, а не з моменту отримання сповіщення. Оплата вчасно → Booking отримує `PaymentSucceeded`. Оплата після строку або оплата форми, яку Booking уже закрив, → у циклі за рядками платежу на кожен неповернений залишок створюється повернення, а Booking отримує `PaymentFailed`.

#### 2.3. `HandleReversal(P; D; key; t0)`

1. IF `P.paid_at = null OR D.refund_amount = null` THEN `Incident(P; 'reversal_data')`; `RETURN`.
2. `Ra := D.refund_amount`; `Own := {r ∈ P.refunds : r.reason ≠ 'provider_reversal' AND r.status = 'succeeded'}`; `covered := Σ_{r ∈ Own} r.amount`;<br />`Pend := {r ∈ P.refunds : r.reason ≠ 'provider_reversal' AND r.status = 'requested' AND r.attempted_at ≠ null}`; `pending := Σ_{r ∈ Pend} r.amount`. *(Лише повернення в польоті, не більше одного (`refunds_one_in_flight`); повернення в черзі LiqPay ще не викликав.)*
3. IF `covered > Ra` THEN `Incident(P; 'refund_amount_mismatch')`.
4. `Rv := {r ∈ P.refunds : r.reason = 'provider_reversal'}`; `prev := Σ_{r ∈ Rv} r.amount`; `ext := Ra − covered − prev`.
5. IF `pending > 0` THEN: IF `ext > 0 AND ext ≠ pending` THEN `Incident(P; 'reversal_during_own_refund'; ext)`. `RETURN`.<br />*(За `ext = pending` сповіщення підтверджує власне повернення або збігається з ним за сумою; остаточний стан фіксує алгоритм 3.3. Рішення за інцидентом оператор фіксує командою `ResolveReversal` (алгоритм 2.6).)*
6. IF `ext > 0` THEN `Distribute(P; ext; key; t0)`.
7. `UpdateRefundStatus(P)`.

**Блок-схема 2.3.**

```mermaid
---
title: "Схема 2.3. Підалгоритм HandleReversal(P; D; key; t0)"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Вхід HandleReversal(P; D; key; t0)"]) --> D1{"P.paid_at = null<br/>OR D.refund_amount = null?"}
    D1 -- Так --> P1["Incident(P; 'reversal_data')"] --> K1((К))
    D1 -- Ні --> P2["Ra := D.refund_amount;<br/>Own := {r ∈ P.refunds : r.reason ≠ 'provider_reversal' AND r.status = 'succeeded'};<br/>covered := Σ_{r ∈ Own} r.amount;<br/>Pend := {r ∈ P.refunds : r.reason ≠ 'provider_reversal' AND r.status = 'requested'<br/>AND r.attempted_at ≠ null};<br/>pending := Σ_{r ∈ Pend} r.amount"]
    P2 -.- N2["Pend — лише повернення в польоті, не більше одного<br/>(refunds_one_in_flight); повернення в черзі LiqPay ще не викликав"]:::note
    P2 --> D2{"covered > Ra?"}
    D2 -- Так --> P3["Incident(P; 'refund_amount_mismatch')"]
    D2 -- Ні --> P4
    P3 --> P4["Rv := {r ∈ P.refunds : r.reason = 'provider_reversal'};<br/>prev := Σ_{r ∈ Rv} r.amount;<br/>ext := Ra − covered − prev"]
    P4 --> D3{"pending > 0?"}
    D3 -- Так --> D4{"ext > 0 AND ext ≠ pending?"}
    D4 -- Так --> P5["Incident(P; 'reversal_during_own_refund'; ext)"] --> K2((К))
    D4 -- Ні --> K3((К))
    D4 -.- N1["ext = pending: сповіщення підтверджує власне повернення;<br/>остаточний стан фіксує алгоритм 3.3"]:::note
    D3 -- Ні --> D5{"ext > 0?"}
    D5 -- Так --> C1[["Distribute(P; ext; key; t0)"]]
    D5 -- Ні --> C2
    C1 --> C2[["UpdateRefundStatus(P)"]]
    C2 --> E(["Повернення"])
    KE((К)) --> E
```

**Як читати.** LiqPay повідомив про повернення коштів. Система рахує, скільки з цієї суми пояснюють наші власні повернення (`covered`), скільки вже розподілено раніше (`prev`), і що лишається «чужим» поверненням — оскарженням водія (`ext`). Якщо наше власне повернення ще виконується (`pending > 0`), автоматики немає: сума, що збігається з нашим поверненням, просто підтверджує його; будь-яка інша сума → інцидент для оператора. Інакше «чуже» повернення розподіляється за рядками (2.5), і оновлюється статус платежу (2.4).

#### 2.4. `UpdateRefundStatus(P)`

1. `Sok := Σ_{r ∈ P.refunds : r.status = 'succeeded'} r.amount`.
2. IF `Sok = P.amount` THEN `P.status := 'refunded'` ELSE IF `Sok > 0` THEN `P.status := 'partially_refunded'`.

**Блок-схема 2.4**

```mermaid
---
title: "Схема 2.4. Підалгоритм UpdateRefundStatus(P)"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Вхід UpdateRefundStatus(P)"]) --> P1["Sok := Σ_{r ∈ P.refunds : r.status = 'succeeded'} r.amount"]
    P1 --> D1{"Sok = P.amount?"}
    D1 -- Так --> P2["P.status := 'refunded'"]
    D1 -- Ні --> D2{"Sok > 0?"}
    D2 -- Так --> P3["P.status := 'partially_refunded'"]
    D2 -- Ні --> E
    P2 --> E
    P3 --> E(["Повернення"])
```

**Як читати.** Сума успішних повернень дорівнює сумі платежу → `refunded`; більша за нуль → `partially_refunded`.

#### 2.5. `Distribute(P; amount; dk; t0)`

1. `Lines := P.lines`, упорядковано за ключем (ранг виду: `'debt'` = 1, `'booking'` = 2, `'booking_extension'` = 3; `created_at`; `id`); `hn := |Lines|`; `X[i] := 0` для `i ∈ [1; hn]`; `rest := amount`; `i := 1`.
2. WHILE `i ≤ hn AND rest > 0`:<br />`free := Lines[i].amount − Lines[i].refunded_amount`; `X[i] := MIN(rest; free)`.<br />IF `X[i] > 0` THEN `Rf[i] := INSERT refunds (payment_id := P.id; payment_line_id := Lines[i].id; amount := X[i]; reason := 'provider_reversal'; status := 'succeeded'; idempotency_key := Key(dk; Lines[i].id); requested_at := t0; completed_at := t0)`; `Lines[i].refunded_amount := Lines[i].refunded_amount + X[i]`; `rest := rest − X[i]`.<br />`i := i + 1`.
3. IF `rest > 0` THEN `Incident(P; 'reversal_unallocated'; rest)`.
4. `Items := ⟨(kind := Lines[i].kind; reference_id := Lines[i].reference_id; x := X[i]; refund_id := Rf[i].id; line_amount := Lines[i].amount; line_refunded := Lines[i].refunded_amount) : i ∈ [1; hn] AND X[i] > 0⟩`.
5. IF `|Items| > 0` THEN `EMIT PaymentReversed(P.id; Items)`.

**Блок-схема 2.5**

```mermaid
---
title: "Схема 2.5. Підалгоритм Distribute(P; amount; dk; t0)"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Вхід Distribute(P; amount; dk; t0)"]) --> P1["Lines := P.lines, упорядковано за (rank(kind); created_at; id),<br/>rank: 'debt' = 1; 'booking' = 2; 'booking_extension' = 3;<br/>hn := |Lines|; X[i] := 0 для i ∈ [1; hn]; rest := amount; i := 1"]
    P1 --> D1{"i ≤ hn AND rest > 0?"}
    A1i((1)) --> D1
    D1 -- Так --> P2["free := Lines[i].amount − Lines[i].refunded_amount;<br/>X[i] := MIN(rest; free)"]
    P2 --> D2{"X[i] > 0?"}
    D2 -- Так --> P3["Rf[i] := INSERT refunds (payment_id := P.id; payment_line_id := Lines[i].id;<br/>amount := X[i]; reason := 'provider_reversal'; status := 'succeeded';<br/>idempotency_key := Key(dk; Lines[i].id); requested_at := t0; completed_at := t0);<br/>Lines[i].refunded_amount := Lines[i].refunded_amount + X[i];<br/>rest := rest − X[i]"]
    D2 -- Ні --> P4
    P3 --> P4["i := i + 1"]
    P4 --> A1o((1))
    D1 -- Ні --> D3{"rest > 0?"}
    D3 -- Так --> P5["Incident(P; 'reversal_unallocated'; rest)"]
    D3 -- Ні --> P6
    P5 --> P6["Items := ⟨(kind := Lines[i].kind; reference_id := Lines[i].reference_id; x := X[i];<br/>refund_id := Rf[i].id; line_amount := Lines[i].amount;<br/>line_refunded := Lines[i].refunded_amount) : i ∈ [1; hn] AND X[i] > 0⟩"]
    P6 --> D4{"|Items| > 0?"}
    D4 -- Так --> O1[/"EMIT PaymentReversed(P.id; Items)"/]
    D4 -- Ні --> E
    O1 --> E(["Повернення"])
```

**Як читати.** Сума оскарження розподіляється за рядками платежу в порядку: спершу борги, потім бронювання, потім продовження. Цикл іде, доки є рядки і нерозподілена сума; на кожен рядок — не більше, ніж за ним ще не повернено. Залишок, що не вмістився, → інцидент. Booking отримує `PaymentReversed` з переліком розподілених сум.

#### 2.6. `ON ResolveReversal(payId; amount; incidentId; opId)` (Payment, команда оператора)

1. `t0 := now`; `P := payment(payId) FOR UPDATE`; `I := payment_incidents(incidentId) FOR UPDATE`; `dk := 'op|' ‖ incidentId`.
2. IF `I = null OR I.status ≠ 'open' OR I.code ≠ 'reversal_during_own_refund' OR I.payment_id ≠ payId OR amount ≤ 0 OR amount > I.amount` THEN `EMIT NotifyOperator(incidentId; 'resolve_rejected')`; `END`.
3. `ins := INSERT processed_callbacks (dedup_key := dk; callback_id := null; processed_at := t0) ON CONFLICT DO NOTHING`. IF `ins = 0` THEN `END`.
4. `Distribute(P; amount; dk; t0)`; `UpdateRefundStatus(P)`.
5. `Resolve(I; 'distributed ' ‖ Fmt2(amount); opId; t0)`. `END`.

**Блок-схема 2.6**

```mermaid
---
title: "Схема 2.6. ON ResolveReversal (Payment Service, команда оператора)"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Початок"]) --> I[/"ResolveReversal(payId; amount; incidentId; opId)"/]
    I --> P1["t0 := now; P := payment(payId) FOR UPDATE;<br/>I := payment_incidents(incidentId) FOR UPDATE;<br/>dk := 'op|' ‖ incidentId"]
    P1 --> D0{"I = null OR I.status ≠ 'open'<br/>OR I.code ≠ 'reversal_during_own_refund'<br/>OR I.payment_id ≠ payId<br/>OR amount ≤ 0 OR amount > I.amount?"}
    D0 -- Так --> O1[/"EMIT NotifyOperator(incidentId; 'resolve_rejected')"/] --> K0((К))
    D0 -- Ні --> P2["ins := INSERT processed_callbacks (dedup_key := dk;<br/>callback_id := null; processed_at := t0) ON CONFLICT DO NOTHING"]
    P2 --> D1{"ins = 0?"}
    D1 -- Так --> K1((К))
    D1 -- Ні --> C1[["Distribute(P; amount; dk; t0)"]]
    C1 --> C2[["UpdateRefundStatus(P)"]]
    C2 --> C3[["Resolve(I; 'distributed ' ‖ Fmt2(amount); opId; t0)"]]
    C3 --> E(["Кінець"])
    KE((К)) --> E
```

**Як читати.** Команда оператора після розгляду інциденту. Спершу перевіряється, що інцидент відкритий, належить цьому платежу і сума не перевищує спірну; інакше оператор отримує відмову. Далі — та сама процедура розподілу (2.5) під власним ключем, а інцидент закривається з рішенням оператора; ключ потрібен, щоб повторна команда не розподілила суму вдруге, а наступні сповіщення LiqPay урахували вже розподілене.

#### 2.7. `ON PaymentReversed(payId; Items)` (Booking)

1. `t0 := now`; `w := |Items|`.
2. FOR `i := 1` TO `w`:<br />2.1. `It := Items[i]`; `ins := INSERT processed_reversals (refund_id := It.refund_id; processed_at := t0) ON CONFLICT DO NOTHING`. IF `ins = 0` THEN `CONTINUE`.<br />2.2. IF `It.kind = 'debt'` THEN:<br />`D := debt(It.reference_id)`. IF `NOT (D.status = 'paid' AND D.paid_by_payment_id = payId)` THEN `EMIT NotifyOperator(D.id; It)`; `CONTINUE`.<br />IF `It.x = It.line_amount` THEN `D.status := 'open'`; `D.paid_by_payment_id := null`; `D.settled_at := null`; `INSERT debt_events (D.id; 'reopened'; refund_id := It.refund_id)` ELSE `NewDebt(D.driver_id; It.x; It.refund_id; t0)`.<br />2.3. IF `It.kind ∈ {'booking'; 'booking_extension'}` THEN:<br />IF `It.kind = 'booking'` THEN `B := booking(It.reference_id)` ELSE `B := booking(extension(It.reference_id).booking_id)`.<br />IF `(∃ I ∈ booking_incidents: I.booking_id = B.id) OR B.status ∉ {'confirmed'; 'completed'}` THEN `EMIT NotifyOperator(B.id; It)`<br />ELSE IF `It.kind = 'booking' AND It.x = It.line_amount AND t0 < lower(B.period)` THEN `CancelByReversal(B; t0)`<br />ELSE `NewDebt(B.driver_id; It.x; It.refund_id; t0)`.
3. `END`.

`CancelByReversal(B; t0)`: `B.status := 'cancelled'`; `B.cancel_reason := 'payment_reversed'`; `B.cancelled_at := t0`; `S := saga(B.id)`; IF `S.step = 'committing_points'` THEN `S.step := 'done'`; `S.timeout_at := null`. `benR := B.discount_source ∈ {'welcome_benefit'; 'birthday_benefit'}`; `proR := (B.discount_source = 'promo_code')`; IF `B.points_used > 0 OR benR OR proR` THEN `EMIT ReturnLoyalty(B.id; B.points_used; benR; proR)` *(правило політики `early`)*.

`NewDebt(drv; a; rf; t0)`: `LockDriver(drv)`; `INSERT debts (driver_id := drv; source := 'payment_reversal'; reversal_refund_id := rf; amount := a; status := 'open'; created_at := t0)`; `INSERT debt_events (debt_id := новий борг; event := 'created')`.

**Блок-схема 2.7**

```mermaid
---
title: "Схема 2.7. ON PaymentReversed (Booking Service)"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Початок"]) --> I[/"PaymentReversed(payId; Items)"/]
    I --> P1["t0 := now; w := |Items|; i := 1"]
    P1 --> D1{"i ≤ w?"}
    A1i((1)) --> D1
    D1 -- Ні --> E(["Кінець"])
    D1 -- Так --> P2["It := Items[i];<br/>ins := INSERT processed_reversals (refund_id := It.refund_id;<br/>processed_at := t0) ON CONFLICT DO NOTHING"]
    P2 --> D2{"ins = 0?"}
    D2 -- Так --> C2o1((2))
    D2 -- Ні --> D3{"It.kind = 'debt'?"}
    D3 -- Так --> P3["D := debt(It.reference_id)"]
    P3 --> D4{"NOT (D.status = 'paid'<br/>AND D.paid_by_payment_id = payId)?"}
    D4 -- Так --> O1[/"EMIT NotifyOperator(D.id; It)"/] --> C2o2((2))
    D4 -- Ні --> D5{"It.x = It.line_amount?"}
    D5 -- Так --> P4["D.status := 'open'; D.paid_by_payment_id := null; D.settled_at := null;<br/>INSERT debt_events (D.id; 'reopened'; refund_id := It.refund_id)"] --> C2o3((2))
    D5 -- Ні --> C1[["NewDebt(D.driver_id; It.x; It.refund_id; t0)"]] --> C2o4((2))
    D3 -- Ні --> D6{"It.kind = 'booking'?"}
    D6 -- Так --> P5["B := booking(It.reference_id)"]
    D6 -- Ні --> P6["B := booking(extension(It.reference_id).booking_id)"]
    P5 --> D7
    P6 --> D7{"(∃ I ∈ booking_incidents: I.booking_id = B.id)<br/>OR B.status ∉ {'confirmed'; 'completed'}?"}
    D7 -- Так --> O2[/"EMIT NotifyOperator(B.id; It)"/] --> C2o5((2))
    D7 -- Ні --> D8{"It.kind = 'booking'<br/>AND It.x = It.line_amount<br/>AND t0 < lower(B.period)?"}
    D8 -- Так --> C3[["CancelByReversal(B; t0)"]] --> C2o6((2))
    C3 -.- N2["CancelByReversal: B.status := 'cancelled'; B.cancel_reason := 'payment_reversed';<br/>B.cancelled_at := t0; S := saga(B.id); IF S.step = 'committing_points'<br/>THEN S.step := 'done'; S.timeout_at := null; benR, proR — за B.discount_source;<br/>IF B.points_used > 0 OR benR OR proR THEN EMIT ReturnLoyalty(B.id; B.points_used; benR; proR)"]:::note
    D8 -- Ні --> C2[["NewDebt(B.driver_id; It.x; It.refund_id; t0)"]] --> C2o7((2))
    C2 -.- N1["NewDebt(drv; a; rf; t0): LockDriver(drv); INSERT debts (driver_id := drv;<br/>source := 'payment_reversal'; reversal_refund_id := rf; amount := a;<br/>status := 'open'; created_at := t0); INSERT debt_events (…; event := 'created')"]:::note
    C2i((2)) --> PI["i := i + 1"] --> A1o((1))
```

**Як читати.** Booking обробляє розподілені суми в циклі. Повторна подія відсіюється таблицею `processed_reversals` (з'єднувач «2» — перехід до наступного елемента). Рядок боргу: якщо борг сплачено саме цим платежем — повністю повернений борг відновлюється, частково повернений стає новим боргом; інакше — оператор. Рядок бронювання: є інцидент або бронювання не `confirmed` / `completed` → оператор; повне повернення до початку бронювання → бронювання скасовується без боргу (сага зупиняється, Loyalty повертає бали й пільгу); інакше повернена сума стає боргом водія.

#### 2.8. `ON ReconcilePayment(payId)` (Payment)

*(планувальник надсилає для `P.status ∈ {'pending'; 'failed'} AND P.next_reconcile_at ≤ now`; HTTP-виклик LiqPay виконується між двома транзакціями БД)*

1. `BEGIN`; `P := payment(payId) FOR UPDATE`. IF `P.next_reconcile_at = null OR P.next_reconcile_at > now` THEN `COMMIT`; `END`. `COMMIT`.
2. `res := LiqPayStatus(P.order_id; T_HTTP)`. *(`res.outcome ∈ {'ok'; 'unknown'}`; за `'ok'` — поля `status`, `end_date`, `payment_id` відповіді `action=status`.)*
3. `BEGIN`; `t0 := now`; `P := payment(payId) FOR UPDATE`. IF `P.next_reconcile_at = null` THEN `COMMIT`; `END` *(стан уже змінив callback)*.
4. IF `res.outcome = 'unknown'` THEN: `P.reconcile_attempts := P.reconcile_attempts + 1`. IF `P.reconcile_attempts < N_MAX` THEN `P.next_reconcile_at := t0 + T_CHECK × 2^(P.reconcile_attempts)` ELSE `P.next_reconcile_at := null`; `Incident(P; 'unknown_outcome')`. `COMMIT`; `END`.
5. `P.reconcile_attempts := 0`.<br />IF `res.status ∈ S_OK` THEN: `paidAt := ParseTime(res.end_date)`. IF `paidAt = null` THEN `P.next_reconcile_at := null`; `Incident(P; 'end_date')` ELSE `HandleSuccess(P; paidAt; res.payment_id; t0)`.<br />ELSE IF `P.status = 'pending' AND t0 ≥ P.expires_at` THEN `P.status := 'failed'`; `P.next_reconcile_at := null`; `EMIT PaymentFailed(P.id; 'failed')`<br />ELSE IF `P.status = 'pending'` THEN `P.next_reconcile_at := P.expires_at + T_RECON` *(межа ще не настала: водій може повторити оплату)*<br />ELSE `P.next_reconcile_at := null`.
6. `COMMIT`; `END`.

### Алгоритм 3. Скасування бронювання з поверненням (Booking Service → Payment Service)

Скасування водієм за підтвердженою політикою (`acceptedPolicy`) з розрахунком повернення грошей і балів та двофазним виконанням повернення в LiqPay, яке виключає подвійне повернення. Власні повернення одного платежу виконуються по черзі; результат повернення, який не вдалося з'ясувати автоматично, фіксує оператор (3.4, 3.5).

**Вхід:** `bookingId`; `acceptedPolicy`; `driverId := sub` (JWT).

**Вихід:** HTTP-відповідь (200 `Cancellation` / 404 / 409); повідомлення для Loyalty і Payment; повернення `Refund` у стані `succeeded`, `failed` або `requested` з інцидентом, який оператор розв'язує командами `ResolveRefund` (3.4) і `RetryRefund` (3.5).

#### 3.1. `cancelBooking`

1. `t0 := now`.
2. `B := booking(id = bookingId AND driver_id = driverId)`. IF `B = null` THEN `RETURN 404 BOOKING_NOT_FOUND`.
3. IF `B.status = 'cancelled' AND B.cancel_reason = 'driver'` THEN `RETURN (200; Cancellation(cancellations(B.id)))` *(збережений результат, крок 10.5)*.
4. IF `B.status ∉ {'pending_payment'; 'confirmed'}` THEN `RETURN 409 BOOKING_NOT_CANCELLABLE`.
5. `s := lower(B.period)`.<br />IF `B.status = 'pending_payment'` THEN `p := 'unpaid'`<br />ELSE IF `B.kind = 'advance' AND t0 ≤ s − T_EARLY` THEN `p := 'early'`<br />ELSE IF `B.kind = 'advance' AND t0 < s` THEN `p := 'late'`<br />ELSE IF `B.kind = 'immediate' AND t0 ≤ B.confirmed_at + T_IMM` THEN `p := 'immediate_window'`<br />ELSE `RETURN 409 BOOKING_ALREADY_STARTED`.
6. IF `∃ e ∈ booking_extensions: e.booking_id = B.id AND e.status ∈ {'pending_payment'; 'confirmed'}` THEN `RETURN 409 BOOKING_NOT_CANCELLABLE`.
7. IF `p ≠ acceptedPolicy` THEN `RETURN (409 CANCELLATION_TERMS_CHANGED; quote := Quote(B; t0))`.
8. IF `p ∈ {'early'; 'immediate_window'}` THEN `share := 1,00` ELSE IF `p = 'late'` THEN `share := 0,50` ELSE `share := 0`.
9. `money := Round2(B.total_price × share)`; `pts := Floor(B.points_used × share)`;<br />`benR := (share = 1,00) AND (B.discount_source ∈ {'welcome_benefit'; 'birthday_benefit'})`;<br />`proR := (share = 1,00) AND (B.discount_source = 'promo_code')`;<br />IF `p = 'early'` THEN `reason := 'cancelled_early'` ELSE IF `p = 'late'` THEN `reason := 'cancelled_late'` ELSE IF `p = 'immediate_window'` THEN `reason := 'immediate_cancel'` ELSE `reason := null`.
10. Транзакція:<br />1. `B.status := 'cancelled'`; `B.cancel_reason := 'driver'`; `B.cancelled_at := t0`; `res := SaveChanges()`. IF `res = CONCURRENCY_CONFLICT` THEN `ROLLBACK`; `RETURN 409 CONCURRENT_MODIFICATION`.<br />2. `S := saga(B.id)`; `key := null`.<br />3. IF `p = 'unpaid'` THEN: IF `S.step ≠ 'done'` THEN `Compensate(B; S; t0)` *(підалгоритм 1.8: знімає резерв, закриває форму оплати, розблоковує борги; стан `cancelled` не змінює)*.<br />4. ELSE:<br />IF `S.step = 'committing_points'` THEN `S.step := 'done'`; `S.timeout_at := null`. *(Повтор CommitPoints не надсилатиметься; порядок CommitPoints і ReturnLoyalty узгоджує Loyalty.)*<br />IF `money > 0 OR pts > 0 OR benR OR proR` THEN `key := UUIDv7()`; `INSERT booking_refunds (booking_id := B.id; reason := reason; money_share := share; money_amount := money; points_returned := pts; idempotency_key := key; requested_at := t0)`.<br />IF `money > 0` THEN `EMIT RefundRequested(key; S.payment_id; 'booking'; B.id; money; reason)`.<br />IF `pts > 0 OR benR OR proR` THEN `EMIT ReturnLoyalty(B.id; pts; benR; proR)`.<br />IF `B.kind = 'immediate'` THEN `UPDATE parking_sessions SET (status := 'completed'; ended_at := t0; end_source := 'driver') WHERE booking_id = B.id AND status = 'active'`.<br />5. IF `money > 0` THEN `rid := key` ELSE `rid := null`.<br />`INSERT cancellations (booking_id := B.id; policy := p; money_amount := money; points_returned := pts; benefit_returned := benR; promo_released := proR; refund_id := rid; cancelled_at := t0)`; `COMMIT`.
11. IF `money > 0` THEN `rs := 'requested'` ELSE `rs := 'not_required'`.<br />`RETURN (200; Cancellation(bookingId := B.id; status := 'cancelled'; cancelledAt := t0; terms := (p; money; pts; benR; proR); refundStatus := rs; refundId := rid))`.

`Quote(B; t0)` — розрахунок `CancellationQuote` без зміни стану; ним же відповідає операція `getCancellationQuote` (після кр.2). Кроки 4–6 і 8–9 виконуються так само, але замість `RETURN 409` формується `cancellable := false` з `notCancellableReason` (`BOOKING_ALREADY_STARTED` або `BOOKING_NOT_CANCELLABLE`), `terms := null`, `validUntil := null`. Для доступного скасування `cancellable := true`, `terms := (p; money; pts; benR; proR)`; `validUntil := s − T_EARLY` для `early`, `s` для `late`, `B.confirmed_at + T_IMM` для `immediate_window`, `B.expires_at` для `unpaid`.

**Блок-схема 3.1.**

```mermaid
---
title: "Схема 3.1. cancelBooking (Booking Service)"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Початок"]) --> I[/"bookingId; acceptedPolicy; driverId"/]
    I --> P1["t0 := now;<br/>B := booking(id = bookingId AND driver_id = driverId)"]
    P1 --> D1{"B = null?"}
    D1 -- Так --> O1[/"404 BOOKING_NOT_FOUND"/] --> K1((К))
    D1 -- Ні --> D2{"B.status = 'cancelled'<br/>AND B.cancel_reason = 'driver'?"}
    D2 -- Так --> O2[/"(200; Cancellation(cancellations(B.id)))"/] --> K2((К))
    D2 -- Ні --> D3{"B.status ∉ {'pending_payment';<br/>'confirmed'}?"}
    D3 -- Так --> O3[/"409 BOOKING_NOT_CANCELLABLE"/] --> K3((К))
    D3 -- Ні --> P2["s := lower(B.period)"]
    P2 --> D4{"B.status = 'pending_payment'?"}
    D4 -- Так --> P3["p := 'unpaid'"]
    D4 -- Ні --> D5{"B.kind = 'advance'<br/>AND t0 ≤ s − T_EARLY?"}
    D5 -- Так --> P4["p := 'early'"]
    D5 -- Ні --> D6{"B.kind = 'advance'<br/>AND t0 < s?"}
    D6 -- Так --> P5["p := 'late'"]
    D6 -- Ні --> D7{"B.kind = 'immediate'<br/>AND t0 ≤ B.confirmed_at + T_IMM?"}
    D7 -- Так --> P6["p := 'immediate_window'"]
    D7 -- Ні --> O4[/"409 BOOKING_ALREADY_STARTED"/] --> K4((К))
    P3 --> D8
    P4 --> D8
    P5 --> D8
    P6 --> D8{"∃ e ∈ booking_extensions:<br/>e.booking_id = B.id AND e.status ∈<br/>{'pending_payment'; 'confirmed'}?"}
    D8 -- Так --> O5[/"409 BOOKING_NOT_CANCELLABLE"/] --> K5((К))
    D8 -- Ні --> D9{"p ≠ acceptedPolicy?"}
    D9 -- Так --> O6[/"(409 CANCELLATION_TERMS_CHANGED;<br/>quote := Quote(B; t0))"/] --> K6((К))
    D9 -- Ні --> D10{"p = 'early'?"}
    D10 -.- N2["Кр.8–9 тексту: частка share і підстава reason"]:::note
    D10 -- Так --> P7["share := 1,00; reason := 'cancelled_early'"]
    D10 -- Ні --> D11{"p = 'immediate_window'?"}
    D11 -- Так --> P8["share := 1,00; reason := 'immediate_cancel'"]
    D11 -- Ні --> D12{"p = 'late'?"}
    D12 -- Так --> P9["share := 0,50; reason := 'cancelled_late'"]
    D12 -- Ні --> P10["share := 0; reason := null"]
    P7 --> P11
    P8 --> P11
    P9 --> P11
    P10 --> P11["money := Round2(B.total_price × share);<br/>pts := Floor(B.points_used × share);<br/>benR := (share = 1,00) AND (B.discount_source ∈ {'welcome_benefit'; 'birthday_benefit'});<br/>proR := (share = 1,00) AND (B.discount_source = 'promo_code')"]
    P11 --> P12["BEGIN;<br/>B.status := 'cancelled'; B.cancel_reason := 'driver'; B.cancelled_at := t0;<br/>res := SaveChanges()"]
    P12 --> D13{"res = CONCURRENCY_CONFLICT?"}
    D13 -- Так --> P13["ROLLBACK"] --> O7[/"409 CONCURRENT_MODIFICATION"/] --> K7((К))
    D13 -- Ні --> P14["S := saga(B.id); key := null"]
    P14 --> D14{"p = 'unpaid'?"}
    D14 -- Так --> D15{"S.step ≠ 'done'?"}
    D15 -- Так --> C1[["Compensate(B; S; t0)"]]
    D15 -- Ні --> P20
    C1 --> P20
    C1 -.- N3["Compensate не змінює стан 'cancelled'"]:::note
    D14 -- Ні --> D14a{"S.step = 'committing_points'?"}
    D14a -- Так --> P14a["S.step := 'done'; S.timeout_at := null"]
    D14a -- Ні --> D16
    P14a --> D16{"money > 0 OR pts > 0<br/>OR benR OR proR?"}
    D16 -- Так --> P15["key := UUIDv7();<br/>INSERT booking_refunds (booking_id := B.id; reason := reason; money_share := share;<br/>money_amount := money; points_returned := pts; idempotency_key := key; requested_at := t0)"]
    D16 -- Ні --> D17
    P15 --> D17{"money > 0?"}
    D17 -- Так --> O8[/"EMIT RefundRequested(key; S.payment_id;<br/>'booking'; B.id; money; reason)"/]
    D17 -- Ні --> D18
    O8 --> D18{"pts > 0 OR benR OR proR?"}
    D18 -- Так --> O9[/"EMIT ReturnLoyalty(B.id; pts; benR; proR)"/]
    D18 -- Ні --> D19
    O9 --> D19{"B.kind = 'immediate'?"}
    D19 -- Так --> O10["UPDATE parking_sessions SET (status := 'completed'; ended_at := t0;<br/>end_source := 'driver') WHERE booking_id = B.id AND status = 'active'"]
    D19 -- Ні --> P20
    O10 --> P20{"money > 0?"}
    P20 -- Так --> P20a["rid := key"]
    P20 -- Ні --> P20b["rid := null"]
    P20a --> P20c
    P20b --> P20c["INSERT cancellations (booking_id := B.id; policy := p; money_amount := money;<br/>points_returned := pts; benefit_returned := benR; promo_released := proR;<br/>refund_id := rid; cancelled_at := t0); COMMIT"]
    P20c --> D20{"money > 0?"}
    D20 -- Так --> P21["rs := 'requested'"]
    D20 -- Ні --> P22["rs := 'not_required'"]
    P21 --> O11
    P22 --> O11[/"(200; Cancellation(bookingId := B.id; status := 'cancelled'; cancelledAt := t0;<br/>terms := (p; money; pts; benR; proR); refundStatus := rs; refundId := rid))"/]
    O11 --> E(["Кінець"])
    KE((К)) --> E
```

**Як читати.** Водій скасовує бронювання. Чужого або неіснуючого бронювання «не видно» (404). Повторне скасування повертає той самий результат (200). Скасувати можна лише бронювання, що чекає оплати або підтверджене. Далі визначається політика: не оплачене → `unpaid`; завчасне не пізніше ніж за 1 год до початку → `early`; завчасне до початку → `late`; «зараз» протягом 5 хв після підтвердження → `immediate_window`; інакше вже почалося (409). Бронювання з продовженням не скасовується. Якщо політика змінилась відносно тієї, яку бачив водій, → 409 з новими умовами. Частка повернення: 100 % для `early` і `immediate_window`, 50 % для `late`, 0 для `unpaid`; з неї рахуються гроші, бали, повернення пільги або промокоду. Транзакція: бронювання → `cancelled` (паралельна зміна → 409). Для `unpaid` — компенсація саги; інакше сага зупиняється, записується розрахунок повернення й надсилаються команди: Payment — повернути гроші, Loyalty — повернути бали й пільгу; для «зараз» паркувальна сесія завершується в тій самій транзакції. Результат зберігається, тож повторне скасування повертає його ж. Відповідь 200.

#### 3.2. `ON RefundRequested(key; payId; kind; refId; money; reason)` (Payment)

1. `t0 := now`.
2. IF `∃ r ∈ refunds: r.idempotency_key = key` THEN `END`.
3. `P := payment(payId) FOR UPDATE`; `L := ⟨x ∈ P.lines : x.kind = kind AND x.reference_id = refId⟩[1]`. IF `L = null` THEN `Incident(P; 'line_not_found'; money)`; `END`.
4. `a := MIN(money; L.amount − L.refunded_amount)`. IF `a < money` THEN `Incident(P; 'refund_capped'; money − a)`. IF `a ≤ 0` THEN `END`.
5. `RequestRefund(P; L; a; reason; key; t0)`. `END`.<br />*(За кр.3 і кр.4 з `a ≤ 0` запис `refunds` не створюється: ідентифікатор `key`, який Booking повернув у `Cancellation.refundId`, у `Payment.refunds` відсутній, а оператор отримує інцидент; так описано в контракті.)*

`RequestRefund(P; L; a; reason; key; t0)`: `INSERT refunds (id := key; payment_id := P.id; payment_line_id := L.id; amount := a; status := 'requested'; reason := reason; idempotency_key := key; requested_at := t0)`; `L.refunded_amount := L.refunded_amount + a`; `EMIT ExecuteRefund(key; 0)`.

**Блок-схема 3.2**

```mermaid
---
title: "Схема 3.2. ON RefundRequested (Payment Service)"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Початок"]) --> I[/"RefundRequested(key; payId; kind; refId; money; reason)"/]
    I --> P1["t0 := now"]
    P1 --> D1{"∃ r ∈ refunds:<br/>r.idempotency_key = key?"}
    D1 -- Так --> K1((К))
    D1 -- Ні --> P2["P := payment(payId) FOR UPDATE;<br/>L := ⟨x ∈ P.lines : x.kind = kind AND x.reference_id = refId⟩[1]"]
    P2 --> D2{"L = null?"}
    D2 -- Так --> P3["Incident(P; 'line_not_found'; money)"] --> K2((К))
    D2 -- Ні --> P4["a := MIN(money; L.amount − L.refunded_amount)"]
    P4 --> D3{"a < money?"}
    D3 -- Так --> P5["Incident(P; 'refund_capped'; money − a)"]
    D3 -- Ні --> D4
    P5 --> D4{"a ≤ 0?"}
    D4 -- Так --> K3((К))
    D4 -.- N2["L = null або a ≤ 0: запис refunds не створюється;<br/>refundId з Cancellation у Payment.refunds відсутній, оператор отримує інцидент"]:::note
    D4 -- Ні --> C1[["RequestRefund(P; L; a; reason; key; t0)"]]
    C1 -.- N1["RequestRefund: INSERT refunds (id := key; payment_id := P.id;<br/>payment_line_id := L.id; amount := a; status := 'requested';<br/>reason := reason; idempotency_key := key; requested_at := t0);<br/>L.refunded_amount := L.refunded_amount + a; EMIT ExecuteRefund(key; 0)"]:::note
    C1 --> E(["Кінець"])
    KE((К)) --> E
```

**Як читати.** Payment отримав команду повернути гроші. Повторна команда з тим самим ключем ігнорується (захист від подвійного повернення). Знаходиться рядок платежу; не знайдено → інцидент. Сума обрізається до того, що за рядком ще не повернено (решта → інцидент). Створюється повернення в стані `requested`, і запускається його виконання (3.3).

#### 3.3. `ON M ∈ {ExecuteRefund(key; an); CheckRefund(key; an)}` (Payment)

*(HTTP-виклик LiqPay виконується між двома транзакціями БД)*

1. `BEGIN`; `P := payment(refund(key).payment_id) FOR UPDATE`; `Rf := refund(key)`. IF `Rf.status ≠ 'requested'` THEN `COMMIT`; `END`.
2. IF `M.type = 'ExecuteRefund' AND Rf.attempted_at = null` THEN:<br />IF `∃ r ∈ P.refunds: r.id ≠ Rf.id AND r.status = 'requested' AND r.attempted_at ≠ null` THEN:<br />IF `an < N_MAX` THEN `SCHEDULE ExecuteRefund(key; an + 1) на now + T_CHECK × 2^(an)` ELSE IF `NOT ∃ I ∈ payment_incidents: I.refund_id = Rf.id AND I.code = 'refund_queue_blocked' AND I.status = 'open'` THEN `Incident(Rf; 'refund_queue_blocked')`. `COMMIT`; `END`.<br />*(Власні повернення одного платежу виконуються по черзі; паралельний запуск відхилить і частковий UNIQUE `refunds_one_in_flight`. Після завершення повернення в польоті черга продовжується через `KickQueue`.)*<br />`Rf.attempted_at := now`; `mode := 'refund'`<br />ELSE `mode := 'status'`. `COMMIT`.
3. IF `mode = 'refund'` THEN `res := LiqPayRefund(P.order_id; Rf.amount; T_HTTP)` *(`res.outcome ∈ {'success'; 'rejected'; 'unknown'}`; `'unknown'` — тайм-аут, мережева помилка або 5xx)*<br />ELSE `res := LiqPayStatus(P.order_id; T_HTTP)` *(`res.outcome ∈ {'ok'; 'unknown'}`; за `'ok'` — `res.refund_amount`, накопичувальна сума повернень за платежем)*.
4. `BEGIN`; `P := payment(P.id) FOR UPDATE`; `Rf := refund(key)`; `L := line(Rf.payment_line_id)`. IF `Rf.status ≠ 'requested'` THEN `COMMIT`; `END`.
5. IF `mode = 'status' AND res.outcome = 'ok'` THEN:<br />`done := Σ_{r ∈ P.refunds : r.status = 'succeeded'} r.amount` *(власні повернення й повернення поза системою)*.<br />IF `res.refund_amount = done + Rf.amount` THEN `res.outcome := 'success'`; `res.id := null`<br />ELSE IF `res.refund_amount = done` THEN `res.outcome := 'unknown'` *(повернення ще не виконано)*<br />ELSE `Incident(Rf; 'unknown_outcome')`; `COMMIT`; `END`. *(Сума не пояснюється відомими поверненнями; рішення приймає оператор.)*
6. IF `res.outcome = 'success'` THEN `Rf.status := 'succeeded'`; `Rf.liqpay_refund_id := res.id`; `Rf.completed_at := now`; `UpdateRefundStatus(P)`; `KickQueue(P)`; `COMMIT`; `END`.
7. IF `res.outcome = 'rejected'` THEN `Rf.status := 'failed'`; `Rf.completed_at := now`; `L.refunded_amount := L.refunded_amount − Rf.amount`; `Incident(Rf; 'refund_rejected')`; `KickQueue(P)`; `COMMIT`; `END`.
8. IF `an < N_MAX` THEN `SCHEDULE CheckRefund(key; an + 1) на now + T_CHECK × 2^(an)` ELSE `Incident(Rf; 'unknown_outcome')`. `COMMIT`; `END`.<br />*(`action=refund` для одного `Refund` виконується не більше одного разу: повторна доставка з `attempted_at ≠ null` лише перевіряє стан.)*

`KickQueue(P)`: `Rq := ⟨r ∈ P.refunds : r.status = 'requested' AND r.attempted_at = null⟩`, упорядковано за (`requested_at`; `id`). IF `|Rq| > 0` THEN `EMIT ExecuteRefund(Rq[1].id; 0)`. *(Запускає наступне повернення черги; дубль із запланованим повідомленням безпечний, бо 3.3 кр.1–2 перевіряє стан під блокуванням платежу.)*

**Блок-схема 3.3.**

```mermaid
---
title: "Схема 3.3. ON ExecuteRefund / CheckRefund (Payment Service)"
config:
  theme: neutral
  flowchart:
    wrappingWidth: 420
    curve: stepAfter
---
flowchart TD
    classDef note fill:#ffffff,stroke:#888888,stroke-dasharray:4 3,color:#333333
    S(["Початок"]) --> I[/"M ∈ {ExecuteRefund(key; an); CheckRefund(key; an)}"/]
    I --> P1["BEGIN; P := payment(refund(key).payment_id) FOR UPDATE;<br/>Rf := refund(key)"]
    P1 --> D1{"Rf.status ≠ 'requested'?"}
    D1 -- Так --> P2["COMMIT"] --> K1((К))
    D1 -- Ні --> D2{"M.type = 'ExecuteRefund'<br/>AND Rf.attempted_at = null?"}
    D2 -- Так --> Q1{"∃ r ∈ P.refunds: r.id ≠ Rf.id<br/>AND r.status = 'requested'<br/>AND r.attempted_at ≠ null?"}
    Q1 -.- NQ["Власні повернення платежу — по черзі (refunds_one_in_flight);<br/>після завершення повернення в польоті чергу продовжує KickQueue"]:::note
    Q1 -- Так --> Q2{"an < N_MAX?"}
    Q2 -- Так --> Q3[/"SCHEDULE ExecuteRefund(key; an + 1)<br/>на now + T_CHECK × 2^(an)"/]
    Q2 -- Ні --> Q4{"NOT ∃ I ∈ payment_incidents: I.refund_id = Rf.id<br/>AND I.code = 'refund_queue_blocked' AND I.status = 'open'?"}
    Q4 -- Так --> Q5["Incident(Rf; 'refund_queue_blocked')"]
    Q4 -- Ні --> Q6
    Q3 --> Q6
    Q5 --> Q6["COMMIT"] --> K5((К))
    Q1 -- Ні --> P3["Rf.attempted_at := now; mode := 'refund'"]
    D2 -- Ні --> P4["mode := 'status'"]
    P3 --> P5
    P4 --> P5["COMMIT"]
    P5 --> D3{"mode = 'refund'?"}
    D3 -- Так --> O1[/"res := LiqPayRefund(P.order_id; Rf.amount; T_HTTP)"/]
    D3 -- Ні --> O2[/"res := LiqPayStatus(P.order_id; T_HTTP)"/]
    O1 -.- N1["res.outcome ∈ {'success'; 'rejected'; 'unknown'};<br/>'unknown' — тайм-аут, мережева помилка або 5xx"]:::note
    O2 -.- N3["res.outcome ∈ {'ok'; 'unknown'}; за 'ok' — res.refund_amount,<br/>накопичувальна сума повернень за платежем"]:::note
    O1 --> P6
    O2 --> P6["BEGIN; P := payment(P.id) FOR UPDATE;<br/>Rf := refund(key); L := line(Rf.payment_line_id)"]
    P6 --> D4{"Rf.status ≠ 'requested'?"}
    D4 -- Так --> P7["COMMIT"] --> K2((К))
    D4 -- Ні --> R1{"mode = 'status'<br/>AND res.outcome = 'ok'?"}
    R1 -- Ні --> D5
    R1 -- Так --> R2["done := Σ_{r ∈ P.refunds : r.status = 'succeeded'} r.amount"]
    R2 --> R3{"res.refund_amount =<br/>done + Rf.amount?"}
    R3 -- Так --> R4["res.outcome := 'success'; res.id := null"] --> D5
    R3 -- Ні --> R5{"res.refund_amount = done?"}
    R5 -- Так --> R6["res.outcome := 'unknown'"] --> D5
    R5 -- Ні --> R7["Incident(Rf; 'unknown_outcome'); COMMIT"] --> K6((К))
    R5 -.- NR["Сума не пояснюється відомими поверненнями;<br/>рішення приймає оператор (алгоритм 3.4)"]:::note
    D5{"res.outcome = 'success'?"}
    D5 -- Так --> P8["Rf.status := 'succeeded'; Rf.liqpay_refund_id := res.id;<br/>Rf.completed_at := now"]
    P8 --> C1[["UpdateRefundStatus(P)"]] --> C3[["KickQueue(P)"]] --> P9["COMMIT"] --> K3((К))
    D5 -- Ні --> D6{"res.outcome = 'rejected'?"}
    D6 -- Так --> P10["Rf.status := 'failed'; Rf.completed_at := now;<br/>L.refunded_amount := L.refunded_amount − Rf.amount;<br/>Incident(Rf; 'refund_rejected')"] --> C4[["KickQueue(P)"]] --> P13["COMMIT"] --> K4((К))
    D6 -- Ні --> D7{"an < N_MAX?"}
    D7 -- Так --> O3[/"SCHEDULE CheckRefund(key; an + 1)<br/>на now + T_CHECK × 2^(an)"/]
    D7 -- Ні --> P11["Incident(Rf; 'unknown_outcome')"]
    O3 --> P12
    P11 --> P12["COMMIT"]
    P12 --> E(["Кінець"])
    C3 -.- NK["KickQueue(P): Rq := ⟨r ∈ P.refunds : r.status = 'requested' AND r.attempted_at = null⟩<br/>за (requested_at; id); IF |Rq| > 0 THEN EMIT ExecuteRefund(Rq[1].id; 0)"]:::note
    KE((К)) --> E
```

**Як читати.** Виконання повернення у дві фази. Фаза 1 (транзакція): повернення одного платежу виконуються по черзі — якщо інше повернення ще в польоті, спроба відкладається (після `N_MAX` спроб — інцидент `refund_queue_blocked`); інакше позначити, що спроба почалася (`attempted_at`). Між фазами — виклик LiqPay: перший раз `action=refund`, а будь-яка повторна доставка лише перевіряє стан, тож гроші ніколи не повертаються двічі. Фаза 2 (транзакція): під час перевірки стану результат визначається за накопичувальною сумою повернень (сума, яку не пояснюють відомі повернення, → інцидент); успіх → `succeeded`, оновлення статусу платежу й запуск наступного повернення черги; LiqPay відмовив → `failed`, сума знову доступна, інцидент; результат невідомий (тайм-аут, мережа) → повторна перевірка з подвоєною паузою, не більше `N_MAX` разів, далі інцидент для оператора.

#### 3.4. `ON ResolveRefund(refundId; outcome; lrId; incidentId; opId)` (Payment, команда оператора)

1. `t0 := now`; `P := payment(refund(refundId).payment_id) FOR UPDATE`; `Rf := refund(refundId)`; `L := line(Rf.payment_line_id)`; `I := payment_incidents(incidentId) FOR UPDATE`.
2. IF `I ≠ null AND I.status = 'resolved'` THEN `END` *(повторна доставка)*.
3. IF `I = null OR I.code ≠ 'unknown_outcome' OR I.refund_id ≠ Rf.id OR Rf.status ≠ 'requested' OR Rf.attempted_at = null OR outcome ∉ {'succeeded'; 'failed'}` THEN `EMIT NotifyOperator(incidentId; 'resolve_rejected')`; `END`.
4. IF `outcome = 'succeeded'` THEN `Rf.status := 'succeeded'`; `Rf.liqpay_refund_id := lrId`<br />ELSE `Rf.status := 'failed'`; `L.refunded_amount := L.refunded_amount − Rf.amount`.<br />`Rf.completed_at := t0`; `UpdateRefundStatus(P)`.
5. `Resolve(I; 'refund ' ‖ outcome; opId; t0)`. FOR кожного `J ∈ payment_incidents: J.payment_id = P.id AND J.code = 'refund_queue_blocked' AND J.status = 'open'`: `Resolve(J; 'queue_released'; opId; t0)`.
6. `KickQueue(P)`. `END`.<br />*(Повернення, яке оператор позначив `failed`, можна повторити командою `RetryRefund`.)*

#### 3.5. `ON RetryRefund(refundId; incidentId; opId)` (Payment, команда оператора)

1. `t0 := now`; `P := payment(refund(refundId).payment_id) FOR UPDATE`; `Rf := refund(refundId)`; `L := line(Rf.payment_line_id)`; `nk := Key(Rf.id; 'retry')`.
2. IF `∃ r ∈ refunds: r.idempotency_key = nk` THEN `END` *(повторна доставка; наступну спробу оператор запускає за новим поверненням)*.
3. IF `Rf.status ≠ 'failed'` THEN `EMIT NotifyOperator(refundId; 'retry_rejected')`; `END`.
4. `a := MIN(Rf.amount; L.amount − L.refunded_amount)`. IF `a ≤ 0` THEN `EMIT NotifyOperator(refundId; 'nothing_to_refund')`; `END`.
5. `RequestRefund(P; L; a; Rf.reason; nk; t0)` *(нове повернення стає в чергу платежу, 3.3)*.
6. IF `incidentId ≠ null` THEN: `I := payment_incidents(incidentId) FOR UPDATE`. IF `I ≠ null AND I.status = 'open' AND I.refund_id = Rf.id` THEN `Resolve(I; 'retried'; opId; t0)`.
7. `END`.

### Алгоритм 4. Сага погашення боргу окремим платежем (Booking Service)

Оркестрована сага погашення відкритих боргів окремим платежем ([SRS-FUN-BKG.08](srs.md#srs-fun-bkg-08)): борги блокуються під час створення платежу, погашаються після оплати й розблоковуються за відмови оплати, тайм-ауту або фоновим завданням для завислих блокувань. Події Payment між сагами бронювання й погашення розподіляє диспетчер 4.0.

**Вхід:** запит `createDebtRepayment` без тіла; `driverId := sub` (JWT); ключ ідемпотентності k.

**Вихід:** HTTP-відповідь (201 `DebtRepayment` / 409 / 422 або збережена відповідь); сага R (`debt_repayment_sagas`), що завершується (`R.step = 'done'`) погашенням боргів або зняттям їхнього блокування.

**Склад:** 4.0 — диспетчер подій Payment у Booking; 4.1 — `createDebtRepayment`; 4.2–4.4 — обробники; 4.5 — фонове зняття завислих блокувань.

#### 4.0. Диспетчер `ON M ∈ {PaymentCreated(payId; exp); PaymentSucceeded(payId; paidAt; Lines); PaymentFailed(payId; reason)}` (Booking)

1. IF `saga(payment_id = payId) ≠ null` THEN виконати 1.3, 1.4 або 1.5 за `M.type`; `END`.
2. IF `debt_repayment_sagas(payId) ≠ null` THEN виконати 4.2, 4.3 або 4.4 за `M.type`; `END`.
3. IF `M.type = 'PaymentCreated'` THEN `EMIT CancelPayment(payId)` ELSE IF `M.type = 'PaymentSucceeded'` THEN `EMIT NotifyOperator(payId)`. `END`. *(Платіж без саги в Booking.)*

#### 4.1. `createDebtRepayment`

1. `t0 := now`.
2. `(st; body) := Idempotency(driverId; k; ∅; t0)`. IF `st ≠ null` THEN `RETURN (st; body)`.
3. Транзакція:<br />1. `LockDriver(driverId)`.<br />2. IF `∃ D ∈ debts: D.driver_id = driverId AND D.status = 'in_payment'` THEN `lp := D.locked_payment_id`; `ROLLBACK`; `RETURN (409 DEBTS_ALREADY_IN_PAYMENT; paymentId := lp)`.<br />3. `Debts := ⟨D ∈ debts : D.driver_id = driverId AND D.status = 'open'⟩`, упорядковано за (`created_at`; `id`), перші `N_DEBT` елементів; `n := |Debts|`. IF `n = 0` THEN `ROLLBACK`; `RETURN 422 NO_OPEN_DEBTS`.<br />4. `payId := UUIDv7()`; `INSERT R (payment_id := payId; driver_id := driverId; step := 'creating'; timeout_at := t0 + T_DEBT_CMD)`.<br />5. FOR `j := 1` TO `n`: `Debts[j].status := 'in_payment'`; `Debts[j].locked_payment_id := payId`; `Debts[j].locked_until := R.timeout_at`; `INSERT debt_events (Debts[j].id; 'locked'; payment_id := payId)`.<br />6. `Lines := ⟨('debt'; Debts[j].id; Debts[j].amount) : j ∈ [1; n]⟩`; `EMIT CreatePayment(payId; driverId; null; Lines; expiresAt := null; notAfter := R.timeout_at)`.<br />7. `body := DebtRepayment(paymentId := payId; debts := Debts; total := Σ_{j=1}^{n} Debts[j].amount)`; `SaveResponse(k; 201; body)`; `COMMIT`.
4. `RETURN (201; body; Location := '/payments/' ‖ payId)`.

#### 4.2. `ON PaymentCreated(payId; exp)`

*(сага погашення; виклик з диспетчера 4.0)*

1. `R := debt_repayment_sagas(payId) FOR UPDATE`.
2. IF `R.last_payment_event ≠ null` THEN `END`.
3. IF `R.step = 'done'` THEN `EMIT CancelPayment(payId)`; `END`. *(Платіж створено після тайм-ауту саги: блокування боргів уже знято.)*
4. `R.last_payment_event := 'created'`; `R.step := 'awaiting_payment'`; `R.timeout_at := exp + T_RECON + T_GRACE`.
5. `UPDATE debts SET locked_until := R.timeout_at WHERE locked_payment_id = payId AND status = 'in_payment'`. `END`.

#### 4.3. `ON PaymentSucceeded(payId; paidAt; Lines)`

*(сага погашення; виклик з диспетчера 4.0)*

1. `t0 := now`; `R := debt_repayment_sagas(payId) FOR UPDATE`.
2. IF `R.last_payment_event = 'succeeded'` THEN `END`.
3. `R.last_payment_event := 'succeeded'`; `R.step := 'done'`; `R.timeout_at := null`.
4. `SettleDebts(payId; Lines; t0)`. `END`. *(Борг, який після тайм-ауту саги вже погашено іншим платежем, повертається з підставою `late_payment`.)*

#### 4.4. `ON M ∈ {PaymentFailed(payId; reason); DebtRepaymentTimeout(payId)}`

*(PaymentFailed — з диспетчера 4.0; DebtRepaymentTimeout планувальник надсилає для `R.step ≠ 'done' AND R.timeout_at ≤ now`)*

1. `t0 := now`; `R := debt_repayment_sagas(payId) FOR UPDATE`.
2. IF `R.step = 'done' OR R.last_payment_event ∈ {'failed'; 'succeeded'}` THEN `END`.
3. IF `M.type = 'DebtRepaymentTimeout' AND R.timeout_at > t0` THEN `END`.
4. IF `M.type = 'PaymentFailed'` THEN `R.last_payment_event := 'failed'` ELSE `EMIT CancelPayment(payId)`.
5. `UnlockDebts(payId)`; `R.step := 'done'`; `R.timeout_at := null`. `END`.

#### 4.5. Зняття завислих блокувань боргів

*(фонове завдання планувальника, не повідомлення; використовує частковий індекс `debts (locked_until) WHERE status = 'in_payment'`)*

1. `t0 := now`; `Stale := ⟨D ∈ debts : D.status = 'in_payment' AND D.locked_until < t0⟩`.
2. FOR `j := 1` TO `|Stale|` (кожен борг в окремій транзакції):<br />`D := debt(Stale[j].id) FOR UPDATE`. IF `D.status ≠ 'in_payment' OR D.locked_until ≥ t0` THEN `CONTINUE`.<br />IF `(∃ S ∈ booking_sagas: S.payment_id = D.locked_payment_id AND S.step ≠ 'done') OR (∃ R ∈ debt_repayment_sagas: R.payment_id = D.locked_payment_id AND R.step ≠ 'done')` THEN `CONTINUE` *(блокування зніме тайм-аут саги)*.<br />`D.status := 'open'`; `D.locked_payment_id := null`; `D.locked_until := null`; `INSERT debt_events (D.id; 'unlocked'; payment_id := Stale[j].locked_payment_id)`; `EMIT NotifyOperator(D.id; 'stale_lock')`.
3. `END`.

## 2.7. Інтеграційний аудит та верифікація цілісності доменів

Підрозділ фіксує проходження інтеграційного «quality gate» перед розділом 3: перехресну перевірку схеми даних (підрозділ 2.4), API-контракту (2.5) і алгоритмів (2.6) на відсутність конфліктів інтеграції. Аудит виконував окремий агент ШІ з чистим контекстом у ролі Data & Logic Gatekeeper за промптом методички; у проєктуванні артефактів цей агент участі не брав. Повний журнал сесії аудиту, виявлені розбіжності й трек їх виправлення наведено в блоці AI Insights («ЛР6 — Завдання 4»).

### Об'єкт і метод аудиту

| Артефакт | Ітерація 1 | Ітерація 2 | Фінальна редакція |
| --- | --- | --- | --- |
| Схема даних (2.4) і DDL схем `booking`, `payment` | v0.2.5 | v0.2.6 | v0.2.7 |
| API-контракт OpenAPI 3.1.1 з каталогом внутрішніх повідомлень (2.5) | v0.5.2 | v0.5.3 | v0.5.4 |
| Алгоритми критичних вузлів (2.6) | v0.4.1 | v0.4.2 | v0.4.3 |

**Первинний самоконтроль.** До першої ітерації автор вручну звірив поля схеми даних із полями запитів і відповідей контракту та з атрибутами алгоритмів. За результатами схему доведено до v0.2.5: додано `bookings.duration_minutes` і `discount_source` (поля API `durationMinutes`, `discountSource`), `booking_sagas.payment_id`, таблиці `cancellations`, `debt_repayment_sagas`, `processed_reversals`, `processed_callbacks`; вилучено `payment.idempotency_keys`, бо Payment не має публічних операцій `POST`. Контракт і алгоритми синхронізовано у v0.5.2 і v0.4.1.

**Метод аудитора.**

1. Поля API зіставлено зі стовпцями, типами й обмеженнями DDL (розмірність, точність, переліки, `NULL`).
2. Атрибути, колекції й повідомлення алгоритмів зіставлено зі схемою даних і каталогом контракту.
3. Переходи станів перевірено проти обмежень `CHECK`, `EXCLUDE`, `UNIQUE`.
4. Пошук гонок, неоднозначностей і незакритих сценаріїв.
5. В ітерації 2 кожен пункт ітерації 1 вважався закритим лише тоді, коли зміна є в усіх артефактах, яких вона стосується, і вони узгоджені між собою; окремо простежено побічні ефекти нових механізмів.

Класифікація: **блокер** (специфікація нереалізовна або основний сценарій гарантовано хибний), **суттєва**, **незначна**, **зауваження**.

### Хід аудиту

| Ітерація | Об'єкт | Блокери | Суттєві | Незначні | Зауваження | Результат |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | v0.2.5, v0.5.2, v0.4.1 | 4 | 9 | 9 | 3 | Усі пункти прийнято; виправлено у v0.2.6, v0.5.3, v0.4.2 |
| 2 | v0.2.6, v0.5.3, v0.4.2 | 0 | 7 | 4 | 2 | Закриття пунктів ітерації 1 підтверджено (M3 — частково); L15, L16, L18, L19 виправлено у v0.2.7, v0.5.4, v0.4.3; решту перенесено в беклог розділу 3 |
| 3 | — | — | — | — | — | Не проводилася |

**Ітерацію 3 не проводили.** Запит на перевірку закриття L15, L16, L18 і L19 підготовлено, але аудиторові не надіслано. Тому ці чотири виправлення фінальної редакції підтверджено інструментальними перевірками (DDL, валідатори контракту, схемні тести), але не повторним аудитом.

### Розбіжності ітерації 1 і їх усунення

| ID | Клас | Що змінено (v0.2.6, v0.5.3, v0.4.2) |
| --- | --- | --- |
| B1 | Блокер | `CreatePayment` передає платника (`payerId`); `payments.order_id` = `id`; `getPayment` читає платіж умовою `payer_ref = sub` (алгоритм 1.10, правило після 1.11) |
| B2 | Блокер | Одна межа оплати: `bookings.expires_at` → `CreatePayment.expiresAt` → `payments.expires_at` → `paymentDeadline`; `notAfter` — лише строк дійсності команди; для погашення боргу — `T_DEBT_PAY` |
| B3 | Блокер | Синхронний запит `POST /internal/v1/quotes`: Loyalty повертає факти (пільга, промокод, доступні бали), суму знижки рахує Booking (1.1 кр.9); `ReserveBenefits` і `BenefitsReserved` передають джерело знижки |
| B4 | Блокер | Алгоритм 4 (сага погашення боргу) з диспетчером подій Payment 4.0 і фоновим зняттям завислих блокувань 4.5; повідомлення `DebtRepaymentTimeout` |
| M1 | Суттєва | `payments.closed_at` і обробник `CancelPayment` (1.11); оплата закритого платежу повертається як пізня (2.2) |
| M2 | Суттєва | Таблиця `payment_incidents`; команда оператора `ResolveReversal` перевіряє стан, код, платіж і суму (2.6) |
| M3 | Суттєва | Сесія паркування створюється в транзакції `Confirm` (1.9), сага в `committing_points` завершується під час скасування; сторнування нарахування балів закрито частково (L20) |
| M4 | Суттєва | `end_date`, `refund_date_last` — `[integer, string]`; нормалізація `ParseTime`, `NormTime` у ключі дедуплікації |
| M5 | Суттєва | Репліка `vehicle_replica` і події `VehicleRegistered`, `VehicleRemoved` для перевірки `VEHICLE_NOT_FOUND` |
| M6 | Суттєва | Власні повернення платежу виконуються по черзі (`refunds_one_in_flight`); 3.3 звіряє накопичувальну суму повернень |
| M7 | Суттєва | Оренда ключа ідемпотентності (`locked_until`), відповіді 5xx не зберігаються, відповідь 201 записується в транзакції ресурсу |
| M8 | Суттєва | Блокування водія `LockDriver` і повторна перевірка ліміту й боргів у 1.1 кр.13.1, 4.1 і `NewDebt` |
| M9 | Суттєва | Каталог повідомлень доповнено (`PaymentLineMessage`, `AuditEvent`, `ReconcilePayment`, `DebtRepaymentTimeout`, події автомобілів); алгоритм звірки 2.8 |

Незначні пункти й зауваження ітерації 1 (A6–A8, A10, A11, L8–L14) закрито: недосяжні значення переліків вилучено, `N_DEBT` = 99 узгоджено з `maxItems`, виправлено приклади контракту, уточнено правила `endsAt`, UUID повернень і видимості змін сутності.

### Розбіжності ітерації 2 і рішення

| ID | Клас | Суть | Рішення |
| --- | --- | --- | --- |
| L15 | Суттєва | 2.3 рахує поверненнями «в польоті» й ті, що стоять у черзі: хибний інцидент і ризик хибного боргу | Виправлено: 2.3 кр.2 враховує лише повернення з `attempted_at ≠ null` |
| L16 | Суттєва | Повернення з невизначеним результатом блокує чергу платежу назавжди; оператор не має команди для рішення | Виправлено: межа очікування в черзі й інцидент `refund_queue_blocked` (DDL v0.2.7, С82–С83), `KickQueue`, команди `ResolveRefund` (3.4) і `RetryRefund` (3.5) |
| L18 | Суттєва | Водій із від'ємним балансом балів отримує `INSUFFICIENT_POINTS` навіть без використання балів | Виправлено: 1.1 кр.10 перевіряє бали лише за `pointsToUse` > 0; `availablePoints` = MAX(0; баланс − зарезервовані) |
| L19 | Суттєва | Відкат до `SAVEPOINT` у `Confirm` не скасовує змін у трекері EF Core | Виправлено: кроки між `SAVEPOINT` і відкатом виконуються SQL-командами поза трекером (розділ 0, 1.9 кр.2); інтеграційний тест — у беклозі |
| A12 | Суттєва | `AuditEvent` не заповнює обов'язкові стовпці `audit.audit_events` | Беклог |
| L17 | Суттєва | Оренду ключа ідемпотентності можна перехопити, поки перший запит ще виконується | Беклог |
| L20 | Суттєва | Нарахування балів сторнується не за кожного оплаченого скасування (залишок M3) | Беклог |
| A13 | Незначна | Поле `version` подій автомобілів не має джерела в `identity.vehicles` | Беклог; рішення: `VehicleRemoved` — термінальна подія |
| A15 | Незначна | Запит `POST /internal/v1/quotes` описано лише текстом | Беклог; рішення: схеми `LoyaltyQuoteRequest`, `LoyaltyQuoteResponse` з `x-internal: true` |
| L21 | Незначна | Тимчасові 409 зберігаються за ключем ідемпотентності | Беклог |
| L22 | Незначна | Алгоритм 2.6 перевіряє умови раніше за дедуплікацію | Беклог |
| A14 | Зауваження | Неточне правило «повернення мають UUID v5» | Беклог |
| L23 | Зауваження | Нотація не визначає порівняння з `null` | Беклог |

### Інструментальна перевірка фінальної редакції

- **DDL v0.2.7.** PostgreSQL 18.6 + PostGIS 3.6.4: код завершення 0; 83 сценарії й 3 геоперевірки, 55 очікуваних відмов обмежень. Результати всіх 85 блоків збігаються з прогоном на PostgreSQL 16.15 + PostGIS 3.4.2.
- **Контракт v0.5.4.** `openapi-spec-validator` — OK; Redocly — 0 помилок, 1 попередження (сервер localhost з `x-internal`); Spectral `oas` — 0 помилок; Spectral OWASP — помилки лише за задокументованими відхиленнями (2.5); схемні тести `jsonschema` — 49, неочікуваних результатів 0.
- **Алгоритми v0.4.3.** Поля, таблиці, повідомлення й коди помилок звірено зі схемою v0.2.7 і контрактом v0.5.4 (2.6, абзац «Узгодженість зі схемою даних і контрактом»).

### Production Readiness Report

Чек-лист аудитора (ітерація 2) із фінальним станом. Позначка \* — пункт виправлено після ітерації 2 без повторного аудиту.

| № | Критерій | Ітерація 2 (аудитор) | Фінальна редакція |
| --- | --- | --- | --- |
| 1 | Типи даних API ↔ БД | Відповідає | Відповідає |
| 2 | Переліки API ↔ `CHECK` | Відповідає | Відповідає |
| 3 | Обов'язкові стовпці мають джерело даних | Відповідає, крім `audit_events` | Без змін; A12 — беклог |
| 4 | Вимоги контракту, що потребують збереженого стану | Відповідає | Відповідає |
| 5 | Повнота міжсервісних повідомлень | Частково | Частково; A12, A13 — беклог |
| 6 | Специфікація синхронних міжсервісних викликів | Частково (лише текстом) | Частково; A15 — беклог |
| 7 | Покриття операцій контракту алгоритмами | Відповідає | Відповідає; додано 3.4, 3.5 |
| 8 | Дедуплікація callback, повернень, команд | Відповідає | Відповідає; L22 — беклог |
| 9 | Ідемпотентність публічних `POST` | Частково | Частково; L17, L21 — беклог |
| 10 | Конкурентність і гонки | Частково | L15 виправлено\*; L20 — беклог |
| 11 | Транзакційні межі | Частково | Відповідає\* (L19); тест — беклог |
| 12 | Переходи станів ↔ `CHECK`, `EXCLUDE` | Відповідає | Відповідає (С1–С83) |
| 13 | Інтеграція з LiqPay | Частково | Частково: черга повернень виправлена\* (L15, L16), параметри sandbox не перевірено |
| 14 | Операторські процеси | Частково | Відповідає\* (L16: `ResolveRefund`, `RetryRefund`) |
| 15 | Коди помилок і Problem Details | Відповідає; правило балів хибне | Відповідає\* (L18) |
| 16 | Приклади контракту | Відповідає | Відповідає |

**Висновок аудитора (ітерація 2):**

> **Специфікації готові до передачі в розробку (розділ 3): блокерів немає.** Усі пункти ітерації 1 закрито, M3 — частково, а зміни внесено узгоджено в схему даних, DDL, контракт і алгоритми. Схему перевірено на PostgreSQL 18.6, контракт — валідаторами й схемними тестами. Між API і БД немає розбіжностей ні в типах, ні в переліченнях, ні в джерелах обов'язкових стовпців (за межами `audit_events`).

> **Умова передачі.** Чотири суттєві пункти, що стосуються грошових потоків (L15, L16, L18, L19), слід внести в алгоритми до початку кодування відповідних обробників Booking і Payment. Кожна з цих правок займає один-два рядки псевдокоду або одне правило реалізації, і без них команда закодує дефект прямо зі специфікації. Пункти A12, L17, L20 і всі незначні пункти можна перенести в беклог першого спринту як задачі з критеріями приймання, наведеними в розділах 1.2 і 2.2.

**Стан фінальної редакції.** Умову передачі виконано: L15, L16, L18 і L19 виправлено у v0.4.3, v0.5.4 і v0.2.7, схему повторно перевірено на PostgreSQL 18.6, контракт — валідаторами й схемними тестами. Повторного аудиту ці виправлення не проходили. Блокерів немає; специфікації передаються в розробку (розділ 3) разом із беклогом нижче.

### Беклог розділу 3

| № | Задача | Джерело |
| --- | --- | --- |
| 1 | Повторний аудит виправлень L15, L16, L18, L19 і нових механізмів (`KickQueue`, `ResolveRefund`, `RetryRefund`) | Пропущена ітерація 3 |
| 2 | Перевірки в sandbox LiqPay: формат `end_date`, накопичувальність `refund_amount`, callback для `action=refund` | Відкриті параметри 2.5, 2.6; L15 |
| 3 | Інтеграційний тест EF Core + Wolverine: `Confirm` із порушенням `EXCLUDE` → `RefundAll` в outbox, бронювання `expired` | L19 |
| 4 | Повне повідомлення `AuditEvent` (`eventId`, `action`, `outcome`, `sourceService`, `actorId`, `actorRole`, `objectType`, `objectId`, `traceId`, `ipAddress`, `details`) | A12 |
| 5 | Маркер оренди `idempotency_keys.lease_token`; `SaveResponse` з умовою токена; `T_LEASE` більший за бюджет повторів [SRS-PAR-50](srs.md#srs-par-50) | L17 |
| 6 | `ReturnLoyalty` за кожного скасування з політикою, відмінною від `unpaid`, і в `CancelByReversal` | L20 |
| 7 | `VehicleRemoved` — термінальна подія; поле `version` вилучити з подій автомобілів | A13 |
| 8 | Схеми `LoyaltyQuoteRequest`, `LoyaltyQuoteResponse` (`x-internal: true`): типи, `discountPercent` десятковим рядком, `availablePoints ≥ 0`, відповідь для водія без рахунку, автентифікація між сервісами | A15 |
| 9 | Не зберігати `409 CONCURRENT_MODIFICATION` за ключем ідемпотентності; правило «новий намір — новий ключ» у контракті | L21 |
| 10 | Алгоритм 2.6 (`ResolveReversal`): повторна доставка виконаної команди завершується без сповіщення оператора | L22 |
| 11 | Правило `refunds.id`: UUID v7, крім повернень за пізньою оплатою й повторних спроб (UUID v5) | A14 |
| 12 | Нотація алгоритмів: `=` і `≠` порівнюють `null` як значення (`IS NOT DISTINCT FROM`) | L23 |
| 13 | Попередження Spectral OWASP: відповіді 401 і 500 для операцій, обмеження довжини рядків | Перевірка контракту v0.5.4 |
