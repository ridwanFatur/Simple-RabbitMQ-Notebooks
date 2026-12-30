# RabbitMQ Notebooks

Kumpulan Jupyter Notebook untuk belajar dasar **RabbitMQ** dengan Python (`pika`):
menjalankan broker via Docker, membuat queue & exchange, publish/consume pesan,
sampai memantau kondisi broker lewat Management API.

## Struktur

| Notebook | Isi |
|----------|-----|
| [`01-docker-setup.ipynb`](01-docker-setup.ipynb) | Start/stop RabbitMQ dengan Docker Compose |
| [`02-declare-queue.ipynb`](02-declare-queue.ipynb) | Membuat queue `my_queue` dan `traffic` |
| [`03-exchange-setup.ipynb`](03-exchange-setup.ipynb) | Membuat topic exchange `taxi_topics` + binding ke `queue_1_taxi_topics` |
| [`04-publisher.ipynb`](04-publisher.ipynb) | Publish ke queue langsung dan ke topic exchange (termasuk loop publisher) |
| [`05-consumer.ipynb`](05-consumer.ipynb) | Consume pesan dari queue dengan manual ack |
| [`06-monitoring.ipynb`](06-monitoring.ipynb) | Melihat queues, channels, exchanges, bindings via HTTP API |

```
.
├── 01-docker-setup.ipynb
├── 02-declare-queue.ipynb
├── 03-exchange-setup.ipynb
├── 04-publisher.ipynb
├── 05-consumer.ipynb
├── 06-monitoring.ipynb
├── docker-compose.yml
├── requirements.txt
├── .env.example
└── README.md
```

## Prasyarat

- Docker + Docker Compose
- Python 3.10+

## Setup

```bash
# 1. Virtual environment & dependency
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 2. Konfigurasi koneksi (opsional, default sudah guest/guest@localhost)
cp .env.example .env

# 3. Jalankan RabbitMQ
docker compose up -d

# 4. Buka Jupyter
jupyter lab
```

Management UI: <http://localhost:15672> (user `guest`, password `guest`).

## Urutan Belajar

1. **01** – nyalakan RabbitMQ.
2. **02** dan **03** – siapkan queue, exchange, dan binding.
3. Buka **04-publisher** dan **05-consumer** berdampingan (dua tab/kernel), lalu
   jalankan consumer terlebih dahulu dan publisher setelahnya untuk melihat pesan mengalir.
4. **06** – cek jumlah pesan, consumer, dan binding di broker.

> Cell `start_consuming()` dan loop publisher berjalan terus. Hentikan dengan
> **Interrupt Kernel** (tombol ■ atau `I, I`).

## Konsep Singkat

```
Producer ──► Exchange ──(binding / routing key)──► Queue ──► Consumer
```

- **Queue** – tempat pesan menunggu diproses. `durable=True` membuat queue bertahan setelah restart.
- **Default exchange** (`""`) – publish dengan `routing_key` = nama queue untuk kirim langsung ke queue tersebut.
- **Topic exchange** – routing berdasarkan pola: `*` = satu kata, `#` = nol atau lebih kata
  (contoh `taxi.#` cocok dengan `taxi.bandung`).
- **Persistent message** – `delivery_mode=2` agar pesan disimpan ke disk.
- **Ack** – `basic_ack` menandai pesan sudah diproses sehingga dihapus dari queue.

## Konfigurasi

Variabel environment yang dibaca notebook (lihat `.env.example`):

| Variabel | Default | Keterangan |
|----------|---------|------------|
| `RABBITMQ_HOST` | `localhost` | Host broker |
| `RABBITMQ_PORT` | `5672` | Port AMQP |
| `RABBITMQ_MANAGEMENT_PORT` | `15672` | Port Management UI/API |
| `RABBITMQ_USER` | `guest` | Username |
| `RABBITMQ_PASS` | `guest` | Password |
| `RABBITMQ_VHOST` | `/` | Virtual host |

## Membersihkan

```bash
docker compose down      # stop container, data tetap ada
docker compose down -v   # stop container dan hapus volume data
```
