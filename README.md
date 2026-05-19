# Tanomi — Akıllı Otomat Yönetim Platformu

Tanomi, akıllı otomat makinelerini uçtan uca yöneten bir IoT platformudur. Gerçek zamanlı telemetri izleme, stok takibi, saha elemanı operasyonları, web yönetim paneli ve donanım simülatöründen oluşur.

---

## Mimari Genel Bakış

```
┌─────────────────────────────────────────────────────────────────┐
│                        EDGE (Sahada)                            │
│   Raspberry Pi 4 + LTE HAT (Sixfab)                            │
│   Python 3.11 · Paho-MQTT · SQLite (offline cache)             │
│   GPIO: motor kontrol · sensörler · ödeme okuyucu              │
└───────────────────────────┬─────────────────────────────────────┘
                            │ MQTT over LTE
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                      EMQX MQTT Broker                           │
│   Topic: tanomi/machines/{id}/telemetry                         │
│   Topic: tanomi/machines/{id}/stock                             │
│   Topic: tanomi/machines/{id}/transactions                      │
│   Topic: tanomi/machines/{id}/status                            │
│   Topic: tanomi/machines/{id}/commands   (backend → pi)         │
└───────────────┬───────────────────────────────┬─────────────────┘
                │ aiomqtt (async subscribe)      │ (simülatör yayını)
                ▼                               ▼
┌──────────────────────────────┐   ┌────────────────────────────┐
│      FastAPI Backend         │   │    Python Simülatör        │
│  Python 3.11 · Uvicorn       │   │  VirtualMachine sınıfı     │
│  SQLAlchemy async ORM        │   │  asyncio.gather (N makine) │
│  Pydantic v2 şemaları        │   │  Senaryo: satış, offline,  │
│  JWT auth (3 rol)            │   │  ödeme hatası, low_stock   │
│  WebSocket (ws_manager)      │   └────────────────────────────┘
│  REST API /api/v1/...        │
└──────┬────────────┬──────────┘
       │            │
       ▼            ▼
┌──────────┐  ┌──────────────────────────────────────────────┐
│  Redis   │  │           PostgreSQL 16 + TimescaleDB        │
│  cache   │  │  machines · slots · products · transactions  │
│  pubsub  │  │  alerts · tasks · users · field_employees    │
└──────────┘  │  maintenance_logs                            │
              │  machine_telemetry (TimescaleDB hypertable)  │
              └──────────────────────────────────────────────┘
                            │
              ┌─────────────┴──────────────────────┐
              ▼                                    ▼
┌──────────────────────────┐        ┌─────────────────────────┐
│   Next.js 15 Dashboard   │        │   Flutter Mobile App    │
│  TypeScript · Tailwind   │        │  Saha Elemanı Uygulaması│
│  shadcn/ui · Zustand     │        │  Riverpod · GoRouter    │
│  React Query · Sonner    │        │  Drift (SQLite offline) │
│  OpenStreetMap harita    │        │  Barkod tarama          │
└──────────────────────────┘        └─────────────────────────┘
```

---

## Teknoloji Yığını

### Edge (Raspberry Pi)
| Bileşen | Teknoloji |
|---------|-----------|
| Dil | Python 3.11 |
| MQTT istemci | Paho-MQTT |
| Donanım | Raspberry Pi 4 |
| Bağlantı | Sixfab LTE HAT |
| Offline depolama | SQLite |
| Güncelleme | OTA firmware _(Faz 5)_ |

### Backend
| Bileşen | Teknoloji / Kütüphane |
|---------|-----------------------|
| Framework | FastAPI 0.115 |
| Sunucu | Uvicorn (standard) |
| ORM | SQLAlchemy 2.0 async |
| Migrations | Alembic 1.14 |
| Şema doğrulama | Pydantic v2 |
| MQTT istemci | aiomqtt 2.3 (async) |
| Auth | python-jose (JWT) · passlib (bcrypt) |
| HTTP istemci | httpx (Open Food Facts proxy) |
| Ortam | pydantic-settings · python-dotenv |

### Veritabanı
| Bileşen | Teknoloji |
|---------|-----------|
| Ana veritabanı | PostgreSQL 16 |
| Zaman serisi | TimescaleDB (telemetri hypertable) |
| Cache / PubSub | Redis 5 (asyncio) |

### MQTT Broker
| Bileşen | Teknoloji |
|---------|-----------|
| Broker | EMQX |
| Yönetim UI | http://localhost:18083 |

### Web Dashboard
| Bileşen | Teknoloji |
|---------|-----------|
| Framework | Next.js 15 (App Router) |
| Dil | TypeScript |
| Stil | Tailwind CSS |
| Bileşen kütüphanesi | shadcn/ui |
| Durum yönetimi | Zustand |
| Veri fetching | React Query (TanStack) |
| Bildirimler | Sonner (toast) |
| Harita | OpenStreetMap |
| Real-time | WebSocket (native) |

### Mobile (Saha Elemanı Uygulaması)
| Bileşen | Teknoloji |
|---------|-----------|
| Framework | Flutter (Dart SDK ^3.11) |
| Durum yönetimi | flutter_riverpod 3.x |
| Routing | go_router 17.x |
| HTTP | Dio 5.x |
| Offline DB | Drift (SQLite, code-gen) |
| Barkod | mobile_scanner 7.x |
| Kalıcı oturum | shared_preferences |

### Simülatör
| Bileşen | Teknoloji |
|---------|-----------|
| Dil | Python 3.11 |
| Eşzamanlılık | asyncio (N makine aynı anda) |
| Konfigürasyon | `machines.yaml` |
| CLI | start · scenario komutları |

### Altyapı
| Bileşen | Teknoloji |
|---------|-----------|
| Konteyner | Docker + Docker Compose |
| CI/CD | GitHub Actions _(planlı)_ |
| Monitoring | Grafana + Prometheus _(Faz 6)_ |
| Log | Loki / Papertrail _(Faz 6)_ |

---

## Proje Yapısı

```
tanomi/
├── backend/                  # FastAPI REST API + MQTT handler
│   ├── app/
│   │   ├── main.py           # Uygulama giriş noktası, lifespan
│   │   ├── config.py         # Pydantic settings
│   │   ├── database.py       # SQLAlchemy async engine
│   │   ├── ws_manager.py     # WebSocket bağlantı yöneticisi
│   │   ├── models/           # SQLAlchemy ORM modelleri
│   │   │   ├── machine.py    # Machine, MachineSlot
│   │   │   ├── product.py    # Product
│   │   │   ├── transaction.py
│   │   │   ├── telemetry.py  # TimescaleDB hypertable
│   │   │   ├── alert.py
│   │   │   ├── task.py       # FieldOps görevi
│   │   │   └── user.py       # User, FieldEmployee
│   │   ├── routers/          # FastAPI router'lar
│   │   │   ├── auth.py       # POST /auth/login
│   │   │   ├── machines.py   # CRUD + telemetri + komut
│   │   │   ├── products.py   # Katalog + Open Food Facts proxy
│   │   │   ├── tasks.py      # Saha görevi CRUD
│   │   │   ├── alerts.py     # Uyarı listesi + resolve
│   │   │   ├── transactions.py
│   │   │   ├── users.py      # Admin user yönetimi
│   │   │   ├── field_employees.py
│   │   │   ├── maintenance_logs.py
│   │   │   └── ws.py         # /ws/machines WebSocket
│   │   ├── mqtt/
│   │   │   ├── client.py     # aiomqtt bağlantı + auto-reconnect
│   │   │   └── handlers.py   # Topic mesajlarını DB'ye yaz
│   │   ├── schemas/          # Pydantic v2 request/response şemaları
│   │   └── seed.py           # Geliştirme seed verisi
│   ├── alembic/              # DB migration'ları
│   └── requirements.txt
│
├── web-dashboard/            # Next.js 15 yönetim paneli
│   └── src/
│       ├── app/              # App Router sayfaları
│       │   ├── dashboard/    # Genel bakış + harita
│       │   ├── machines/     # Liste + [id] detay (6 sekme)
│       │   ├── stock/        # Kritik stok tablosu
│       │   ├── alerts/       # Aktif / kapatılan uyarılar
│       │   ├── analytics/    # Satış grafikleri
│       │   ├── products/     # Ürün kataloğu + barkod arama
│       │   ├── field-ops/    # Görev yönetimi
│       │   ├── users/        # Kullanıcı yönetimi
│       │   └── simulator/    # Sanal otomat durumu
│       ├── components/       # shadcn/ui bileşenleri
│       └── lib/              # API client, WebSocket, stores
│
├── simulator/                # Python sanal otomat motoru
│   ├── main.py               # CLI giriş noktası
│   ├── virtual_machine.py    # VirtualMachine sınıfı
│   ├── config.py             # Simülatör ayarları
│   └── machines.yaml         # Sanal makine tanımları
│
├── mobile/                   # Flutter saha elemanı uygulaması
│   └── lib/
│       ├── core/
│       │   ├── api/          # API client (Dio), auth_api, task_api
│       │   ├── auth/         # JWT auth servisi (Riverpod)
│       │   ├── db/           # Drift SQLite offline DB (code-gen)
│       │   └── models/       # Dart data modelleri
│       └── features/
│           ├── auth/         # Login ekranı
│           ├── tasks/        # Görev listesi + detay
│           └── stock/        # Barkod tarama ekranı
│
├── edge/                     # Raspberry Pi firmware (Faz 5)
├── docs/                     # Mimari, şema, API, deployment dokümantasyonu
├── infra/                    # Terraform / cloud config (planlı)
├── docker-compose.yml        # PostgreSQL + TimescaleDB + Redis + EMQX
└── Makefile                  # Geliştirme kısayolları
```

---

## MQTT Konu Yapısı

```
tanomi/machines/{machine_id}/telemetry     # Pi → Broker  (sıcaklık, güç, uptime)
tanomi/machines/{machine_id}/stock         # Pi → Broker  (slot doluluk oranları)
tanomi/machines/{machine_id}/transactions  # Pi → Broker  (satış olayı)
tanomi/machines/{machine_id}/status        # Pi → Broker  (online/offline/error)
tanomi/machines/{machine_id}/commands      # Broker → Pi  (ikmal, yeniden başlat, vb.)
```

---

## REST API Özeti

| Yöntem | Endpoint | Açıklama |
|--------|----------|----------|
| POST | `/api/v1/auth/login` | JWT token al |
| GET/POST/PATCH/DELETE | `/api/v1/machines` | Otomat CRUD |
| GET | `/api/v1/machines/{id}/telemetry` | Geçmiş telemetri |
| GET/PATCH | `/api/v1/machines/{id}/slots` | Slot stok durumu |
| GET/POST | `/api/v1/products` | Ürün kataloğu |
| GET | `/api/v1/products/lookup/{barcode}` | Open Food Facts proxy |
| GET | `/api/v1/transactions` | Satış kayıtları |
| GET/PATCH | `/api/v1/alerts` | Uyarılar + resolve |
| GET/POST/PATCH/DELETE | `/api/v1/tasks` | Saha görevi CRUD |
| GET | `/api/v1/field-employees` | Saha elemanı listesi |
| GET/POST/PATCH/DELETE | `/api/v1/users` | Admin user yönetimi |
| GET/POST | `/api/v1/maintenance-logs` | Bakım kaydı |
| WS | `/api/v1/ws/machines` | Real-time makine durumu |

Interaktif dokümantasyon: `http://localhost:8000/docs`

---

## Kullanıcı Rolleri

| Rol | Yetki |
|-----|-------|
| `admin` | Tüm CRUD, kullanıcı yönetimi |
| `saha_elemani` | Görev görme/güncelleme, stok işlemleri, bakım kaydı |
| `viewer` | Salt okunur erişim |

---

## Veritabanı Temel Tablolar

```
machines            — otomat bilgisi, konum, model
machine_slots       — slot → ürün ilişkisi, mevcut stok
products            — ürün kataloğu (barkod, besin değerleri, görsel)
machine_telemetry   — TimescaleDB hypertable (zaman serisi)
transactions        — satış olayları
alerts              — low_stock, offline, payment_fail uyarıları
tasks               — saha görevi (restock, maintenance, fault)
users               — hesap (tüm roller)
field_employees     — saha elemanı profili (users ile 1:1)
maintenance_logs    — bakım ziyaret kayıtları
```

---

## Geliştirme Fazları

| Faz | Kapsam | Durum |
|-----|--------|-------|
| **0 — Altyapı** | Docker Compose, PostgreSQL, Redis, EMQX, ortam yönetimi | Tamamlandı |
| **1 — Backend Core** | FastAPI, DB şema, Alembic, MQTT handler, REST API, WebSocket, JWT auth | Tamamlandı |
| **2 — Simülatör** | VirtualMachine, asyncio multi-machine, senaryo sistemi, CLI | Tamamlandı |
| **3 — Web Dashboard** | Next.js 15, tüm sayfalar, real-time WS, OpenStreetMap | Tamamlandı |
| **4 — Saha Operasyonları** | Görev yönetimi, Flutter mobile, barkod, offline cache, bakım kaydı | Tamamlandı |
| **5 — Donanım** | Pi firmware, GPIO, LTE, OTA güncelleme | Beklemede |
| **6 — Prodüksiyon** | Cloud deploy, SSL, Grafana, log yönetimi, yedekleme | Planlandı |

---

## Hızlı Başlangıç

### Gereksinimler

- Python 3.11+
- Node.js 20+
- Flutter SDK 3.x
- Docker & Docker Compose

### Kurulum

```bash
# 1. Altyapıyı başlat
docker compose up -d
# PostgreSQL :5432 · TimescaleDB · Redis :6379 · EMQX :1883 + :18083

# 2. Backend
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
alembic upgrade head          # migration çalıştır
python -m app.seed            # örnek veri yükle
uvicorn app.main:app --reload # http://localhost:8000

# 3. Simülatör (yeni terminal)
cd simulator
pip install -r requirements.txt
python main.py start          # sanal otomatları başlat

# 4. Web Dashboard (yeni terminal)
cd web-dashboard
npm install
npm run dev                   # http://localhost:3000

# 5. Flutter Mobile (isteğe bağlı)
cd mobile
flutter pub get
flutter run
```

### Servis URL'leri

| Servis | URL |
|--------|-----|
| Web Dashboard | http://localhost:3000 |
| API + Swagger | http://localhost:8000/docs |
| EMQX Yönetim UI | http://localhost:18083 |

---

## Flutter Mobile Uygulama — Özellikler

- **Görev listesi** — atanan görevler, durum filtreleme, pull-to-refresh
- **Görev detay** — makine bilgisi, durum ilerletme (Başlat → Tamamla)
- **Bakım notu** — tamamlama sonrası tip seçimi + notlar
- **Barkod tarama** — ürün arama (Tanomi DB → Open Food Facts fallback)
- **Offline-first** — Drift SQLite ile yerel cache, bağlantı kesilince çalışmaya devam eder

---

## Simülatör Senaryoları

```bash
python main.py start                    # Tüm makineleri başlat
python main.py scenario offline M001    # Makine offline'a düş
python main.py scenario payment_fail    # Ödeme başarısız senaryosu
python main.py scenario low_stock M002  # Düşük stok uyarısı
```

---

## Dokümantasyon

- [Mimari](docs/ARCHITECTURE.md)
- [Teknoloji Seçimleri](docs/TECH-STACK.md)
- [Veritabanı Şeması](docs/DATABASE.md)
- [API Referansı](docs/API.md)
- [Edge / Raspberry Pi](docs/EDGE.md)
- [Simülatör Kullanımı](docs/SIMULATOR.md)
- [Deployment](docs/DEPLOYMENT.md)
- [Docker & Altyapı](docs/DOCKER.md)
- [Environment Variables](docs/ENVIRONMENT.md)
- [Roadmap](ROADMAP.md)

---

## Lisans

MIT
