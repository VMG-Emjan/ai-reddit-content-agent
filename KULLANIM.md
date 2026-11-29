# Reddit Gaming Content Creator & Analysis — Kullanım Talimatı

Bu paket, Reddit oyun toplulukları için **araştırma + içerik + söyleşi** yapan markdown-tabanlı bir Claude Code agent'ıdır. Build yok, runtime yok — her şey `.md` dosyaları + Claude Code ile çalışır.

> ⚠ **MUTLAK KURAL:** Hiçbir post / yorum / reply / DM / modmail **açık onay olmadan** gönderilmez. Onay komutu: **`ONAY: GÖNDER`**.

---

## 1. Gereksinimler (başka bilgisayar)

| Gereken | Neden | Kurulum |
|---------|-------|---------|
| **Claude Code** (CLI / VSCode eklentisi) | Agent'ı yorumlar/çalıştırır | claude.com/code |
| **Playwright MCP** | Birincil yöntem — tarayıcı otomasyonu (Reddit okuma + gönderim) | MCP olarak ekle (aşağıda) |
| **Python 3** | SIM_TEST lokal server (`python -m http.server`) | python.org |
| **Reddit hesabı** | Tarayıcıda giriş yapılmış oturum | Manuel giriş (şifre agent'a verilmez) |

Reddit Data API **opsiyonel** — şu an kullanılmıyor, browser birincil.

### Playwright MCP ekleme
```bash
claude mcp add playwright -- npx @playwright/mcp@latest
```
(veya proje `.mcp.json` içine playwright sunucusunu tanımla)

---

## 2. Kurulum (bu paketi yeni makineye taşıma)

1. `Reddit Gaming Content Creator and Analysis` klasörünü yeni makineye kopyala.
2. Klasörde Claude Code aç.
3. `agent/` içeriği komple agent. Standalone klasörler: `knowledge/`, `journal/`, `data/` (boş stub — kök seviyede).
4. Mevcut bir multi-agent workspace'e gömmek istersen: `agent/` klasörünü `agents/reddit-gaming-agent/` olarak kopyala ve `AGENT_REGISTRY.md`'ye satır ekle.

---

## 3. Çalıştırma

Claude Code'a şunu söyle:
```
agent/HEARTBEAT.md dosyasını oku ve bu döngüyü çalıştır.
```
Agent: context okur (MEMORY, journal) → bir skill seçer → çıktı üretir → journal'a loglar.

### Skill akışı
| Skill | Ne yapar | Tetikleyici |
|-------|----------|-------------|
| **COMMUNITY_RESEARCH** | Subreddit haritası + kural/ton/self-promo toleransı | "X oyunu için subredditleri araştır" |
| **TREND_SCAN** | Güncel trend/jargon/hassasiyet | "r/X'te neler konuşuluyor" |
| **CONTENT_DRAFT** | Post taslağı (sub-özel, kopya-yapıştır yok) | "post hazırla" |
| **OUTREACH_DRAFT** | Söyleşi/DM/reply taslağı | "şu kişiye söyleşi yaz" |
| **SELF_IMPROVEMENT** | Topluluk dili öğren → MEMORY | otomatik / "kendini geliştir" |
| **SIM_TEST** | Lokal sanal prova (internet YOK) | "test / simülasyon / canlandır" |

---

## 4. Onay Akışı (her gönderimde)

Agent her gönderim önerisini şu formatta sunar:
1. **Hedef:** subreddit / kullanıcı / thread linki
2. **Bağlam:** neden cevap/post veriyoruz
3. **Risk kontrolü:** spam / reklam / kural / yanlış anlaşılma
4. **Yazılacak taslak:** `[tam metin]`
5. **Beklenen etki:** tartışma / geri bildirim / söyleşi daveti

Durum: **"Bekliyor: kullanıcı onayı"**.
- Göndermek için: **`ONAY: GÖNDER`**
- Değiştirmek için: düzeltmeyi yaz → agent revize eder → tekrar onaya sunar.
- Onay yoksa: agent sadece analiz + taslak üretir, Reddit'e **yazmaz**.

---

## 5. SIM_TEST (sanal prova — internete dokunmaz)

"test/simülasyon" istendiğinde agent:
1. HTML mock üretir (Reddit thread görünümü, üstte kırmızı SİMÜLASYON barı).
2. Lokal server açar: `python -m http.server 8731` (klasör = `agent/outputs`).
3. Tarayıcıda `http://localhost:8731/...html` açar, screenshot alır.

> ⚠ **Not:** Playwright `file://` protokolünü engeller (`Access to "file:" protocol is blocked`). Bu yüzden HTML mutlaka **localhost HTTP server** üzerinden açılır. `python` yoksa `py -m http.server` dene.

Örnek çıktı bu pakette mevcut: `agent/outputs/2026-06-25_reddit-gaming-agent_sim_bg3-thread.html`

---

## 6. Yasaklar (agent uymak zorunda)
- Onaysız gönderim — **asla**.
- Aynı metni 2+ subreddit'e kopyala-yapıştır.
- Astroturfing, sahte kullanıcı, yapay hype, gizli reklam.
- AI/agent kimliğini gizleyip manipülasyon (marka temsilciysen şeffaf söyle).
- Ban/rate-limit atlatma.
- Reddit içeriğini eğitim/veri seti yapma; silinmiş içeriği saklama.
- Hesap bilgisi/token/secret loglama veya rapora yazma.
- Cevap vermeyen kullanıcıya onaysız tekrar yazma.

---

## 7. KPI'lar
| KPI | Hedef |
|-----|-------|
| Onaysız gönderim | **0 (mutlak)** |
| Subreddit hazırlık kapsamı | ≥%100 (gönderim öncesi) |
| İlk taslak onay oranı | ≥%70 |
| Removal / net-negatif oy | ≤%5 |

---

## 8. İlk kullanım önerisi
1. "Baldur's Gate 3 için subredditleri araştır" → COMMUNITY_RESEARCH
2. "r/BaldursGate3'te trendleri tara" → TREND_SCAN
3. "Bir post taslağı hazırla" → CONTENT_DRAFT → onay bekler
4. Canlıya geçmeden önce: "önce simülasyon yap" → SIM_TEST

Detaylı kurallar: `agent/RULES.md` · Davranış döngüsü: `agent/HEARTBEAT.md` · Hedef/KPI: `agent/AGENT.md`

