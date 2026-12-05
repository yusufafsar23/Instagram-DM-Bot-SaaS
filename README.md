
# DM Botu — Instagram E-Ticaret DM Chatbot SaaS

[![Live Site](https://img.shields.io/badge/Live-dmbotu.com.tr-E1306C?style=for-the-badge&logo=instagram&logoColor=white)](https://dmbotu.com.tr)

Instagram üzerinden satış yapan e-ticaret mağazaları için geliştirilmiş, **çok kiracılı (multi-tenant)** yapay zeka destekli DM otomasyon ve müşteri destek platformu.

> **Not:** Bu depo ürünün mimarisini ve yeteneklerini sergilemek amacıyla hazırlanmış vitrin reposudur. Ticari kaynak kodları gizli tutulmaktadır.

---

## Çözdüğü Problem

E-ticaret mağazaları Instagram DM üzerinden gün içinde yüzlerce tekrarlayan soru ("Fiyatı ne?", "Stoğu var mı?", "Kargo kaç günde gelir?", "Bu görseldeki ürün hangisi?") alır. Geç yanıtlar doğrudan satış kaybına yol açar.

**DM Botu**, gelen mesajları 7/24 anlayıp mağazanın gerçek ürün kataloğu ve politika belgeleri üzerinden anında yanıt verir; sipariş bilgilerini toplar ve karmaşık durumlarda konuşmayı canlı destek temsilcisine devreder.

---

## Temel Özellikler

- **7/24 Akıllı DM Yanıtlama:** Meta Webhook entegrasyonu ile gelen mesajları niyet (intent) sınıflandırmasından geçirerek bağlama uygun yanıtlar üretir.
- **Semantik ve Hibrit Ürün Arama:** pgvector tabanlı vektör arama + stok/varyant kontrolü ile doğru ürünü bulur ve önerir.
- **Görsel Ürün Arama (Vision AI):** Müşterinin gönderdiği ürün fotoğrafını analiz edip katalogdaki en benzer ürünleri eşleştirir.
- **Otomatik Sipariş Toplama:** Ürün seçimi, adet, varyant ve adres bilgilerini sohbet akışı içinde toplar.
- **RAG Bilgi Bankası:** Mağazaya özel PDF, DOCX ve metin belgelerinden (iade, kargo, SSS) kaynaklı yanıtlar üretir.
- **Canlı Temsilci Devri (Human Handoff):** Botun çözemediği veya müşterinin talep ettiği durumlarda konuşmayı panele düşürür ve botu duraklatır.
- **Multi-Tenant İzolasyon:** Supabase RLS (Row-Level Security) ile her mağazanın verisi, kataloğu ve Instagram bağlantısı izole edilir.
- **Yüksek Erişilebilirlik (LLM Failover):** Tek bir sağlayıcıya bağımlı kalmamak için çoklu LLM fallback zinciri (Gemini → Groq → Cerebras) kullanır.

---

## Mimari Diyagram

```mermaid
flowchart LR
    IG["Instagram DM (Meta Webhook)"] --> API["FastAPI Backend"]
    API -->|"Asenkron İş Kuyruğu"| Worker["Redis + ARQ Worker"]
    Worker --> Brain["Intent Router & Bot Brain"]
    Brain -->|"Semantik / Görsel Arama + RAG"| DB["PostgreSQL + pgvector (Supabase)"]
    Brain -->|"Çoklu Sağlayıcı Failover"| LLM["LLM Router (Gemini -> Groq -> Cerebras)"]
    Brain -->|"Meta Graph API Yanıt"| IG
    Web["Next.js 15 Dashboard"] <-->|"REST API"| API
    Web <-->|"Supabase Auth + RLS"| DB
```

---

## Teknoloji Yığını

| Katman | Teknolojiler |
|---|---|
| **Backend API** | Python 3.12, FastAPI, SQLAlchemy 2.0 (async), Alembic |
| **Worker & Kuyruk** | ARQ, Redis (Upstash) |
| **Veritabanı & Arama** | PostgreSQL, pgvector, Supabase (Auth + RLS) |
| **Yapay Zeka** | Gemini, Groq, Cerebras (Failover), Vision AI, Multilingual Sentence Embeddings |
| **Frontend** | Next.js 15, React 19, Tailwind CSS v4, Radix UI / shadcn/ui, Recharts |
| **Gözlemlenebilirlik** | Structlog, Sentry, OpenTelemetry |

---

## Demo & Ekran Görüntüleri

<!-- GitHub issue/PR alanına sürükleyip yüklediğin video linkini buraya yapıştırabilirsin -->
### Canlı DM Demo
_Kısa demo videosu buraya eklenecek._

### Yönetim Paneli
![Dashboard](assets/dashboard.png)
![Canlı Destek Devri](assets/handoff.png)
![Ürün Kataloğu ve RAG](assets/catalog-rag.png)

---

## Canlı Platform

Ürünü incelemek ve denemek için: **[dmbotu.com.tr](https://dmbotu.com.tr)**