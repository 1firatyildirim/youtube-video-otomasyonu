# 🎬 YouTube Video Otomasyon Sistemleri

İnsan müdahalesine ihtiyaç duymadan kısa video (YouTube Shorts / Instagram Reels, 9:16) üreten, kalite kontrolünden geçiren ve zamanlanmış şekilde yayınlayan otomasyon sistemleri.

> 🔒 Bu sistemler bir müşteri için ücret karşılığı geliştirildi; tüm hakları müşteriye devredildi. Kaynak kodu gizlidir, bu sayfa yalnızca tanıtım içindir.

## Kanallar ve sistemler

| Sistem | İçerik | Öne çıkanlar |
|---|---|---|
| **Kıyasmatik** | Türkçe TOP 5 ve VS karşılaştırma videoları | Ekrandaki her sayı kaynaklı veriden gelir; adil karşılaştırma kuralları; Remotion ile otomatik render |
| **POFFI — A World Without Words** | Diyalogsuz animasyon kısa videolar | Hikâye → storyboard → animasyon → özgün müzik/efekt → FFmpeg montaj → QC → yayın |
| **Hidden Truth Files** | İngilizce "perde arkası" içerik kanalı | Aynı otomasyon altyapısı |

## Akış

```
Konu / veri  →  senaryo + storyboard  →  görsel / animasyon  →  müzik + ses efekti
     →  otomatik montaj (FFmpeg / Remotion)  →  kalite kontrol (QC)  →  başlık + açıklama  →  zamanlanmış yayın
```

## Teknik özellikler
- 🧮 **Veri doğruluğu:** her bilgi kaynağıyla birlikte saklanır, kaynaksız sayı ekrana çıkmaz
- 💸 **Maliyet koruması:** ücretli servis çağrılarını engelleyen bütçe korumaları ve testleri
- ✅ **Kalite kontrol:** yayından önce otomatik QC ve görsel inceleme adımı
- 🕒 **Zamanlama:** videolar belirlenen saat planına göre otomatik yayınlanır
- 🖥️ **Yönetim paneli:** üretim, onay ve yükleme kayıtları için web paneli
- 🧪 Otomatik testler (lint, tip kontrolü, render testleri)

## Teknolojiler
TypeScript · Node.js · Remotion · Python · FFmpeg · YouTube Data API · SQLite

📅 Kasım 2026
