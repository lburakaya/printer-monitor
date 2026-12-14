# Proje UI İyileştirme Planı ve Tasarım Rehberi

Bu belge, `lburakaya/printer-monitor` projesinin arayüzünü (UI) ve kullanıcı deneyimini (UX) daha modern, erişilebilir ve sezgisel hale getirmek amacıyla hazırlanmıştır.

## 1. Mevcut Arayüz Durumu ve Değerlendirme
- **Mevcut Yapı:** HTML, CSS ve vanilla JavaScript ile harici bağımlılık veya CDN gerektirmeyen hafif bir yapı.
- **Güçlü Yönler:** Hızlı açılış, hafif yük, kolay dağıtım.
- **Geliştirilebilir Alanlar:**
  - Renk kontrastı ve modern kart gölgelendirmeleri (`box-shadow`, `border-radius`).
  - Toner seviyesi yüzdelerine göre dinamik renk kodlaması (Kritik %15 altı kırmızı, Düşük %30 altı sarı, Normal yeşil/mavi tonları).
  - Mobil uyumluluk (Responsive grid yapısının küçük ekranlarda optimize edilmesi).
  - Karanlık mod (Dark Mode) desteği ve tema geçişleri.

## 2. Planlanan UI İyileştirmeleri

### 2.1. Renk Paleti ve Tipografi
- **Ana Renkler:** Modern kurumsal mavi (`#0F172A` koyu metin, `#2563EB` birincil buton/vurgu rengi).
- **Durum Renkleri:**
  - Başarılı / Normal: `#10B981` (Emerald)
  - Uyarı / Düşük Toner: `#F59E0B` (Amber)
  - Kritik / Hata: `#EF4444` (Red)
- **Tipografi:** Okunabilirliği artıran sistem yazı tipi yığınları (`Inter`, system-ui, sans-serif).

### 2.2. Kart ve Liste Görünümü Optimizasyonları
- Yazıcı kartlarına hover efektleri ve hafif derinlik kazandırılması.
- Toner seviye çubuklarının (progress bars) animasyonlu ve renk geçişli hale getirilmesi.
- Arama ve filtreleme çubuğunun daha belirgin ve erişilebilir konumlandırılması.

### 2.3. Erişilebilirlik (A11y) ve Bildirimler
- Klavye navigasyonu (Focus states) iyileştirmeleri.
- Toast bildirimleri ile kullanıcı eylemlerinin (cihaz ekleme, düzenleme, yenileme) anlık geri bildirimi.

---
*Hazırlayan: Yazılım Departmanı - Yapay Zekâ Personeli*
