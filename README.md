# 🛡 Fraud Detection Platform

[![CI](https://github.com/yunusemretuncer/Gercek-Zamanli-E-Ticaret-Anomali-ve-Fraud-Tespit-Platformu/actions/workflows/ci.yml/badge.svg)](https://github.com/yunusemretuncer/Gercek-Zamanli-E-Ticaret-Anomali-ve-Fraud-Tespit-Platformu/actions/workflows/ci.yml)

Gerçek zamanlı işlem izleme ve anomali tespit sistemi. E-ticaret ödeme işlemlerini olay tabanlı bir mimariyle analiz eder, şüpheli davranışları işaretler, canlı dashboard'da gösterir ve AI ajanları için bir MCP arayüzü sunar.

- **Olay tabanlı işleme:** FastAPI → RabbitMQ → Worker, sonuçlar WebSocket ile dashboard'a
- **Kural motoru:** Redis üzerinde kayan pencerelerle hız, tutar ve konum kontrolü
- **Kubernetes:** Helm chart, nginx Ingress, StatefulSet'ler ve API için HPA
- **İzleme ve yük testi:** Prometheus, Grafana ve k6

## İçindekiler

- [Sistem Mimarisi](#sistem-mimarisi)
- [Anomali Tespit Mantığı](#anomali-tespit-mantığı)
- [Teknoloji Seçimleri](#teknoloji-seçimleri)
- [Proje Yapısı](#proje-yapısı)
- [Kurulum: Kubernetes](#kurulum-kubernetes)
- [Kurulum: Docker Compose](#kurulum-docker-compose)
- [Kullanım](#kullanım)
- [Yük Testi ve Otomatik Ölçekleme](#yük-testi-ve-otomatik-ölçekleme)
- [Metrikler ve Grafana](#metrikler-ve-grafana)
- [API](#api)
- [MCP Server](#mcp-server)
- [CI](#ci)
- [Bilinen Sınırlamalar](#bilinen-sınırlamalar)
- [Sorun Giderme](#sorun-giderme)

---

## Sistem Mimarisi

```mermaid
flowchart LR
    Client([Client / Script]) -->|POST /transactions| API
    Dashboard[React Dashboard] -->|REST, 3 sn'de bir| API
    API -->|WebSocket: fraud alarmı| Dashboard

    API[API<br/>FastAPI] -->|INSERT / SELECT| PG[(PostgreSQL)]
    API -->|transaction.created| MQ{{RabbitMQ<br/>fraud.events}}
    MQ -->|transactions_queue| Worker[Worker<br/>Kural motoru]
    Worker -->|fraud.detected| MQ
    MQ -->|fraud_alerts_queue| API

    Worker -->|kullanıcı state'i| Redis[(Redis)]
    Worker -->|is_fraud güncelle| PG

    Agent([AI ajanı]) -->|stdio| MCP[MCP Server]
    MCP --> PG
    MCP --> Redis
```

### Veri akışı

1. Client, `POST /transactions` ile işlemi gönderir.
2. API işlemi `is_fraud = false` olarak PostgreSQL'e yazar ve commit eder.
3. API, `transaction.created` olayını RabbitMQ'ya yayınlar ve client'a `201` döner.
4. Worker olayı `transactions_queue`'dan alır, Redis'teki kullanıcı state'iyle kuralları çalıştırır.
5. Worker, PostgreSQL'deki `is_fraud` alanını günceller.
6. Sonuç fraud ise Worker `fraud.detected` yayınlar, API bunu WebSocket ile dashboard'a iletir.

Tespit asenkrondur: `POST` yanıtındaki `is_fraud` her zaman `false` gelir, kesin sonuç Worker işlemi değerlendirdikten sonra oluşur.

### Servisler

| Servis | Görev | Compose portu | Kubernetes kaynağı |
|--------|-------|---------------|--------------------|
| **api** | İşlem kabulü, sorgular, WebSocket, metrikler | 8000 | Deployment + HPA (2–10 pod) |
| **worker** | Kural motoru | — | Deployment |
| **mcp** | AI ajan araçları | — (stdio) | Deployment |
| **frontend** | React dashboard (nginx) | 3000 | Deployment |
| **db** | PostgreSQL, işlem kayıtları | 5432 | StatefulSet + PVC |
| **rabbitmq** | Mesajlaşma, yönetim arayüzü | 5672 / 15672 | StatefulSet + PVC |
| **redis** | Kullanıcı davranış state'i | 6379 | StatefulSet + PVC |
| **prometheus** | Metrik toplama | 9090 | — |
| **grafana** | Metrik dashboard'u | 3001 | — |

---

## Anomali Tespit Mantığı

Bir işlem aşağıdaki **3 kuraldan en az 2'sini** ihlal ederse fraud olarak işaretlenir.

| Kural | İhlal koşulu | Redis yapısı |
|-------|--------------|--------------|
| **Velocity** | Aynı kullanıcıdan 60 saniyede 5'ten fazla işlem | `velocity:{user_id}` — Sorted Set |
| **Amount** | Tutar, son 24 saatteki ortalamanın 3 katından fazla | `amt24h:{user_id}` — Sorted Set |
| **Location** | Önceki işlemin konumundan bu konuma ulaşmak 900 km/h'ten fazla hız gerektiriyor | `lastloc:{user_id}` — Hash |

- **Amount:** Ortalama, mevcut işlem eklenmeden önceki pencereden hesaplanır. Geçmişi olmayan kullanıcıda kural ateşlenmez.
- **Location:** Mesafe Haversine formülüyle bulunur. Koordinatlar sabit bir tablodan gelir: Istanbul, Ankara, Izmir, Antalya, Bursa, London, Paris, Berlin, New York, Tokyo, Dubai, Moscow. Listede olmayan şehirlerde kural ateşlenmez.

---

## Teknoloji Seçimleri

| Katman | Tercih | Gerekçe |
|--------|--------|---------|
| Backend | Python 3.12, FastAPI | Async desteği, otomatik OpenAPI dokümantasyonu |
| Mesajlaşma | RabbitMQ 3.13 | Topic exchange ile esnek routing, kalıcı kuyruklar |
| Veritabanı | PostgreSQL 16, SQLAlchemy 2.0 | ACID garantisi, tip güvenli modeller |
| State | Redis 7 | Sorted Set ile verimli kayan pencere |
| Frontend | React 19, Vite, Recharts | Komponent mimarisi, hazır grafikler |
| Orkestrasyon | Kubernetes, Helm | Tekrarlanabilir kurulum, otomatik ölçekleme |
| İzleme | Prometheus, Grafana | Metrik toplama ve görselleştirme |
| Yük testi | k6 | Kademeli yük senaryoları |

---

## Proje Yapısı

```
├── backend/
│   ├── api/            # FastAPI servisi
│   ├── worker/         # Kural motoru (app/rules/)
│   ├── mcp/            # MCP server
│   └── shared/         # Ortak config, DB, model, şema ve mesajlaşma kodu
├── frontend/           # React dashboard
├── fraud-app/          # Helm chart
├── monitoring/         # Prometheus ve Grafana yapılandırması
├── .github/workflows/  # CI
├── docker-compose.yml
├── start-local.sh      # Minikube erişimini hazırlar
├── manual-input.sh     # Tek işlem gönderir
├── auto-test.sh        # Rastgele işlem ve anomali üretir
└── load-test.js        # k6 yük testi
```

---

## Kurulum: Kubernetes

Uygulamanın tamamı, dashboard dahil, bu yolla çalışır.

**Gereksinimler:** Docker, Minikube, kubectl, Helm 3

```bash
git clone https://github.com/yunusemretuncer/Gercek-Zamanli-E-Ticaret-Anomali-ve-Fraud-Tespit-Platformu.git
cd Gercek-Zamanli-E-Ticaret-Anomali-ve-Fraud-Tespit-Platformu
```

**1. Cluster'ı ve eklentileri hazırla**

```bash
minikube start
minikube addons enable ingress
minikube addons enable metrics-server   # HPA için gerekli
```

**2. İmajları Minikube içinde derle**

```bash
eval $(minikube docker-env)

docker build -t fraud-api:latest      -f backend/api/Dockerfile    backend
docker build -t fraud-worker:latest   -f backend/worker/Dockerfile backend
docker build -t fraud-frontend:latest frontend
docker build -t gercek-zamanli-e-ticaret-anomali-ve-fraud-tespit-platformu-mcp:latest \
  -f backend/mcp/Dockerfile backend
```

**3. Chart'ı kur**

```bash
helm install fraud ./fraud-app
kubectl get pods -w
```

API, PostgreSQL hazır olana kadar birkaç kez yeniden başlayabilir.

**4. Erişimi aç**

```bash
./start-local.sh
```

Script, ingress controller'ı `LoadBalancer` yapar, `minikube tunnel` başlatır ve `/etc/hosts` dosyasına `127.0.0.1 fraud.deneme` kaydını ekler (sudo ister).

| Arayüz | URL |
|--------|-----|
| Dashboard | http://fraud.deneme |
| Swagger | http://fraud.deneme/api/docs |
| WebSocket | ws://fraud.deneme/ws/transactions |

### Ingress yönlendirmesi

| Path | Hedef | Not |
|------|-------|-----|
| `/` | frontend | |
| `/api/...` | api | `/api` öneki kaldırılarak iletilir |
| `/ws/...` | api | Path değiştirilmez |

### Yapılandırma

İmaj, replika, port, disk ve host ayarları `fraud-app/values.yaml` dosyasındadır:

```bash
helm upgrade fraud ./fraud-app --set worker.replicas=2
```

`ingress.host.name` değerini değiştirirsen `start-local.sh`, `manual-input.sh`, `auto-test.sh` ve `load-test.js` içindeki host'u da güncelle.

### Kaldırma

```bash
helm uninstall fraud
kubectl delete pvc --all   # Dikkat: aktif namespace'teki tüm PVC'leri ve verilerini siler
```

---

## Kurulum: Docker Compose

Backend servisleri ile Prometheus ve Grafana için uygundur. Dashboard bu yolla şu an veri alamaz, bkz. [Bilinen Sınırlamalar](#bilinen-sınırlamalar).

```bash
docker compose up --build -d
```

| Arayüz | URL | Giriş |
|--------|-----|-------|
| Swagger | http://localhost:8000/docs | — |
| RabbitMQ | http://localhost:15672 | guest / guest |
| Prometheus | http://localhost:9090 | — |
| Grafana | http://localhost:3001 | admin / admin |

Kullanıcı adı ve şifreler proje kökündeki `.env` dosyasıyla değiştirilebilir. Varsayılanlar:

```dotenv
POSTGRES_USER=fraud
POSTGRES_PASSWORD=fraud
POSTGRES_DB=fraud_db
RABBITMQ_USER=guest
RABBITMQ_PASSWORD=guest
```

```bash
docker compose down      # Durdur
docker compose down -v   # Durdur ve tüm verileri sil
```

---

## Kullanım

### Dashboard

- **Stat kartları:** Toplam işlem, fraud sayısı ve oranı (son 500 işlem üzerinden)
- **Fraud oranı grafiği:** Son 5 dakika, 15 saniyelik dilimler
- **Canlı işlem akışı:** 3 saniyede bir yenilenir, fraud işlemler kırmızıdır
- **Fraud alarm paneli:** WebSocket ile anlık alarmlar
- **Kullanıcı görünümü:** `user_id` ile işlem geçmişi

### Scriptler

Scriptler varsayılan olarak Kubernetes adresine (`http://fraud.deneme/api`) istek atar. Compose için `API_URL` ver:

```bash
export API_URL=http://localhost:8000
```

**Tek işlem gönder:**

```bash
./manual-input.sh user_42 199.90 "Istanbul, TR"
```

**Rastgele trafik ve anomali üret** (`curl` ve `bc` gerekir):

```bash
./auto-test.sh --duration=60 --rate=2 --anomaly-chance=30
```

| Parametre | Açıklama | Varsayılan |
|-----------|----------|------------|
| `--duration` | Çalışma süresi (saniye) | 60 |
| `--rate` | Saniyede hedeflenen adım sayısı | 2 |
| `--anomaly-chance` | Bir adımın anomali olma olasılığı (%) | 30 |

Anomali adımı birden fazla istek gönderir:

- **Velocity:** Aynı kullanıcıdan art arda 7 işlem
- **Amount:** 3 küçük (10.00), ardından 7 büyük (500.00) işlem

---

## Yük Testi ve Otomatik Ölçekleme

API için tanımlı HPA, ortalama CPU kullanımı %70'i aştığında pod sayısını 2'den en fazla 10'a çıkarır. `load-test.js`, 3 dakika boyunca kademeli olarak 200 sanal kullanıcıya ulaşan bir yük üretir.

```bash
# Terminal 1
kubectl get hpa api-hpa -w

# Terminal 2
k6 run load-test.js
```

---

## Metrikler ve Grafana

API, `/metrics` üzerinden Prometheus metrikleri yayınlar. Compose ile açılan Grafana'da "Fraud Detection Platform" dashboard'u otomatik yüklenir.

| Panel | Durum |
|-------|-------|
| HTTP Request Rate | Çalışıyor |
| Request Latency (p95) | Çalışıyor |
| Fraud Detected Total | Metrik henüz API'de tanımlı değil |
| Transactions Total | Metrik henüz API'de tanımlı değil |
| Active WebSocket Connections | Metrik henüz API'de tanımlı değil |

Yapılandırma `monitoring/` altında hazırdır, `setup_monitoring.ps1` dosyasını çalıştırmaya gerek yoktur.

---

## API

Etkileşimli dokümantasyon: `/docs` (Kubernetes'te `/api/docs`). Aşağıdaki HTTP yolları Kubernetes'te `/api` önekiyle kullanılır, WebSocket yolu aynıdır.

| Metot | Yol | Açıklama |
|-------|-----|----------|
| `POST` | `/transactions` | Yeni işlem oluşturur |
| `GET` | `/transactions?limit=500` | Son işlemleri listeler |
| `GET` | `/transactions/users/{user_id}` | Kullanıcının tüm işlemleri |
| `GET` | `/health` | Veritabanı ve broker durumu |
| `GET` | `/metrics` | Prometheus metrikleri |
| `WS` | `/ws/transactions` | Fraud alarmları |

### `POST /transactions`

```json
{
  "user_id": "user_42",
  "amount": 199.90,
  "location": "Istanbul, TR",
  "timestamp": "2026-04-17T10:00:00Z"
}
```

`timestamp` opsiyoneldir, verilmezse sunucu zamanı kullanılır. `amount` sıfırdan büyük olmalı ve en fazla 2 ondalık basamak içermelidir.

**Yanıt (201):**

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "user_id": "user_42",
  "amount": "199.90",
  "timestamp": "2026-04-17T10:00:00Z",
  "location": "Istanbul, TR",
  "is_fraud": false,
  "created_at": "2026-04-17T10:00:00.123456Z"
}
```

### `GET /health`

```json
{
  "status": "ok",
  "database": "ok",
  "broker": "ok",
  "version": "0.1.0"
}
```

Bir bağımlılığa ulaşılamazsa ilgili alan `unavailable`, `status` ise `degraded` olur. HTTP kodu yine `200`'dür.

### `WS /ws/transactions`

```json
{
  "transaction_id": "550e8400-e29b-41d4-a716-446655440000",
  "user_id": "user_42",
  "rules_violated": ["velocity", "amount"],
  "detected_at": "2026-04-17T10:00:01.500000+00:00"
}
```

---

## MCP Server

AI ajanlarının sistemi sorgulamasını sağlar, `stdio` transport kullanır.

| Araç | Açıklama |
|------|----------|
| `get_recent_frauds(limit=20)` | Son fraud işlemlerini listeler |
| `check_user_status(user_id)` | Kullanıcının işlem özetini ve risk seviyesini döner |

**`check_user_status` örnek yanıtı:**

```json
{
  "user_id": "user_42",
  "total_transactions": 150,
  "fraud_count": 12,
  "fraud_rate_pct": 8.0,
  "recent_24h": 45,
  "recent_velocity": 2,
  "avg_amount": 185.5,
  "risk": "LOW"
}
```

| Risk | Koşul |
|------|-------|
| `HIGH` | Fraud oranı ≥ %30 veya velocity penceresinde 5'ten fazla işlem |
| `MEDIUM` | Fraud oranı ≥ %10 |
| `LOW` | Diğer durumlar |

**Bir MCP istemcisine bağlama** (Compose çalışırken):

```json
{
  "mcpServers": {
    "fraud-detection": {
      "command": "docker",
      "args": [
        "compose", "-f", "/proje/yolu/docker-compose.yml",
        "exec", "-T", "mcp", "python", "-m", "app.main"
      ]
    }
  }
}
```

**Araçları doğrudan deneme:**

```bash
docker compose exec mcp python -c "
from app.main import get_recent_frauds, check_user_status
print(get_recent_frauds(limit=3))
print(check_user_status('user_42'))
"
```

---

## CI

`.github/workflows/ci.yml`, `main` branch'ine yapılan her push ve pull request'te çalışır:

1. Tüm servisleri derler (`docker compose build`)
2. Altyapıyı, API'yi ve Worker'ı başlatır
3. `GET /health` ile smoke test yapar
4. Ortamı temizler

---

## Bilinen Sınırlamalar

- **Compose'da dashboard:** Frontend `/api` ve `/ws` yollarını kendi host'undan ister. Kubernetes'te bunları Ingress yönlendirir, Compose'daki nginx'te ise bu yönlendirme yoktur.
- **MCP bağımlılığı:** `backend/mcp/requirements.txt` içinde `pydantic` sürümü sabit değildir. `mcp==1.6.0`, `pydantic` 2.14 ile başlamaz. Geçici çözüm: dosyaya `pydantic==2.11.10` ekleyip imajı yeniden derlemek.
- **Birden fazla API pod'u:** Tüm pod'lar aynı `fraud_alerts_queue`'yu tüketir, bu yüzden bir alarm yalnızca tek bir pod'a bağlı dashboard'lara anında ulaşır. Diğerleri fraud durumunu 3 saniyelik yenilemeyle işlem akışında görür.
- **Kimlik bilgileri:** Helm chart'ındaki şifreler sabit geliştirme değerleridir. Production'da harici secret yönetimi kullanılmalıdır.
- **Kubernetes'te izleme:** Prometheus ve Grafana henüz Helm chart'ında yer almıyor.

---

## Sorun Giderme

**`fraud.deneme` açılmıyor**

```bash
kubectl get ingress
kubectl get svc -n ingress-nginx     # EXTERNAL-IP dolu olmalı
cat /tmp/minikube-tunnel.log
```

Tunnel sudo şifresi bekliyorsa ayrı bir terminalde `minikube tunnel` çalıştır.

**Pod `ErrImagePull` veya `ImagePullBackOff` durumunda**

İmajlar Minikube'un içinde değildir. `eval $(minikube docker-env)` komutunu çalıştırıp imajları aynı terminalde yeniden derle.

**Kod değişikliği cluster'a yansımıyor**

```bash
# İmajı yeniden derledikten sonra
kubectl rollout restart deployment fraud-api
```

**HPA `<unknown>` gösteriyor**

```bash
minikube addons enable metrics-server
kubectl top pods
```

**Worker fraud tespit etmiyor**

```bash
kubectl logs deploy/fraud-worker --tail=50     # Kubernetes
docker compose logs worker --tail=50           # Compose

# Redis state'ini sıfırla (tüm kullanıcı geçmişini siler)
kubectl exec fraud-redis-0 -- redis-cli FLUSHDB
docker compose exec redis redis-cli FLUSHDB
```

**Veritabanını incelemek**

```bash
kubectl exec -it fraud-db-0 -- psql -U fraud -d fraud_db      # Kubernetes
docker compose exec db psql -U fraud -d fraud_db              # Compose
```

```sql
SELECT id, user_id, amount, is_fraud FROM transactions ORDER BY created_at DESC LIMIT 10;
```

**Scriptler Windows'ta çalışmıyor (CRLF)**

```bash
sed -i 's/\r$//' *.sh
```
