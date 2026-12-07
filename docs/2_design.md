# Розділ 2. Проєктування архітектури системи

Розділ містить модель архітектури ParkOver за C4 Model (рівні 1–3) у вигляді коду Mermaid.js і рішення, зафіксовані в Architecture Decision Records. Посилання на вимоги ведуть до специфікації [srs.md](srs.md) (SRS v1.1, ISO/IEC/IEEE 29148); рішення — у каталозі [adr/](adr/).

Зміст:
- [2.1. Контекстне та контейнерне моделювання системи](#21-контекстне-та-контейнерне-моделювання-системи-c4-model): [рівень 1 (System Context)](#diagram-level1), [рівень 2 (Container)](#diagram-level2)
- [2.2. Компонентне моделювання критичного сервісу системи](#22-компонентне-моделювання-критичного-сервісу-системи): [рівень 3 (Component), Occupancy Service](#diagram-level3)
- [2.3. Документування архітектурних рішень](#23-документування-архітектурних-рішень-architecture-decision-records)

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

Брокер показано одним вузлом: методичка обмежує результат двома діаграмами, тому окремий вигляд для потоків подій не використано. Підпис кожної стрілки «сервіс → брокер» перелічує, що сервіс публікує і кому; стрілка спрямована до брокера, бо з'єднання з ним відкриває сервіс. Публікація — через transactional outbox, споживання — через inbox ([SRS-NFR-REL-07](srs.md#srs-nfr-rel-07)). Назви повідомлень орієнтовні; канонічні визначає специфікація AsyncAPI 3.0.

| Виробник → споживач | Повідомлення | Вимоги SRS |
| --- | --- | --- |
| Мережа датчиків → Occupancy | Стан місця, heartbeat (MQTT; Occupancy споживає з `amq.topic`, ключ `sensors.*.state`) | [OCC.01](srs.md#srs-fun-occ-01)–[OCC.04](srs.md#srs-fun-occ-04) |
| Catalog → Occupancy, Booking | LotChanged, TariffVersionCreated | [OCC.05](srs.md#srs-fun-occ-05), [BKG.01](srs.md#srs-fun-bkg-01), [BKG.04](srs.md#srs-fun-bkg-04) |
| Booking → Payment | Команди InitiatePayment, RefundPayment | [SAG.01](srs.md#srs-fun-sag-01), [SAG.04](srs.md#srs-fun-sag-04), [SAG.05](srs.md#srs-fun-sag-05) |
| Payment → Booking | PaymentSucceeded, PaymentFailed, PaymentRefunded | [SAG.01](srs.md#srs-fun-sag-01)–[SAG.05](srs.md#srs-fun-sag-05) |
| Booking → Loyalty | Команди ReserveBenefits, CommitPoints, ReversePoints | [SAG.01](srs.md#srs-fun-sag-01), [SAG.02](srs.md#srs-fun-sag-02), [LOY.07](srs.md#srs-fun-loy-07) |
| Loyalty → Booking | BenefitsReserved, PointsCommitted, PointsReversed | [SAG.01](srs.md#srs-fun-sag-01) |
| Booking → Occupancy | BookingConfirmed, BookingCancelled, SessionStarted, SessionEnded | [OCC.05](srs.md#srs-fun-occ-05), [OCC.12](srs.md#srs-fun-occ-12), [OCC.14](srs.md#srs-fun-occ-14) |
| Occupancy → Booking | SpotStateChanged | [SES.05](srs.md#srs-fun-ses-05), [SES.06](srs.md#srs-fun-ses-06), [SES.08](srs.md#srs-fun-ses-08) |
| Occupancy → Loyalty | ObservationConfirmed | [LOY.04](srs.md#srs-fun-loy-04) |
| Occupancy → Identity | SensorSessionConflict (Identity надсилає оператору лист) | [OCC.14](srs.md#srs-fun-occ-14) |
| Identity → Loyalty, Occupancy, Booking, Payment | UserRegistered, ConsentChanged, SubjectErasureRequested | [LOY.01](srs.md#srs-fun-loy-01), [ACC.07](srs.md#srs-fun-acc-07), [ACC.10](srs.md#srs-fun-acc-10), [PDP-04](srs.md#srs-nfr-pdp-04) |
| Catalog, Occupancy, Booking, Payment → Identity | AuditEvent | [SEC-14](srs.md#srs-nfr-sec-14), [ADM.06](srs.md#srs-fun-adm-06) |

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
