# BM Global Gümrükleme - Tasarım Felsefesi

## Seçilen Tasarım Yaklaşımı: Kurumsal Minimalizm + Güven Odaklı Tasarım

### Design Movement
**Kurumsal Minimalizm** - Modern iş dünyasının profesyonelliğini, temizliğini ve güvenilirliğini yansıtan tasarım. Gümrük işlemlerinin karmaşıklığını basit, anlaşılır bir arayüzle sunmak.

### Core Principles
1. **Güven Üzerinden Tasarım**: Her görsel eleman, metin ve renk seçimi müşterinin "bu şirkete işimi emanet edebilirim" hissini yaratmak için tasarlanmıştır.
2. **Hiyerarşik Netlik**: Bilgi hiyerarşisi net ve açık. Başlıklar, alt başlıklar ve içerik kademeli olarak sunulur.
3. **Profesyonel Sakinlik**: Agresif renkler, aşırı animasyon veya dekoratif öğeler yok. Tasarım, işin ciddiyetini yansıtır.
4. **Eylem Odaklılık**: Her bölüm, "Teklif Al" CTA'sına doğru yönlendirilir. Kullanıcı yolculuğu kesintisiz ve amaçlıdır.

### Color Philosophy
- **Koyu Mavi (#1E3A8A)**: Güven, profesyonellik, istikrar. Başlıklar ve CTA butonları.
- **Beyaz (#FFFFFF)**: Temizlik, açıklık, sadelik. Arka plan.
- **Açık Gri (#F3F4F6)**: Bölüm ayırıcı, kart arka planları. Görsel dinlenme sağlar.
- **Orta Gri (#6B7280)**: Yardımcı metin, açıklamalar.
- **Yeşil (#10B981)**: Başarı, onay, pozitif eylem. Checkmark'lar ve accent.

### Layout Paradigm
- **Dikey Akış**: Doğrusal, kesintisiz bir aşağı kaydırma deneyimi.
- **Asimetrik Bölüm Tasarımı**: Her bölüm farklı bir görsel hiyerarşi kullanır (metin-resim, resim-metin, metin-form).
- **Geniş Beyaz Alan**: Bölümler arasında bol boşluk. Bilgi yoğunluğu kontrol edilir.
- **Kart Sistemi**: Hizmetler, sosyal kanıt ve özellikler kart formatında sunulur (hafif gölge, yumuşak köşeler).

### Signature Elements
1. **Checkmark İkonları**: Yeşil checkmark'lar, güven ve tamamlanmış işlemleri simgeler.
2. **Gradient Accent**: Koyu mavi'den açık maviye hafif gradient, CTA butonlarında ve başlıklarda.
3. **Yatay Çizgiler**: Bölümleri ayıran ince, gri yatay çizgiler. Yapı ve düzen hissi verir.

### Interaction Philosophy
- **Buton Hover**: CTA butonları hover'da renk derinleşir, hafif yukarı hareket eder.
- **Kart Hover**: Hizmet kartları hover'da hafif gölge artışı ve yukarı kaydırma.
- **Form Odağı**: Form alanları odaklandığında koyu mavi border ile vurgulanır.
- **Scroll Animasyonu**: Bölümler sayfa aşağı kaydırıldıkça hafif fade-in animasyonu ile görünür.

### Animation
- **Fade-in on Scroll**: Bölümler ekrana girdiğinde 0.6 saniyede fade-in.
- **Button Lift**: CTA butonları hover'da 2px yukarı hareket eder, gölge artışı.
- **Smooth Transitions**: Tüm renk ve pozisyon değişimleri 0.3 saniye smooth transition.
- **No Distraction**: Animasyonlar zarif ve profesyonel, dikkat dağıtıcı değil.

### Typography System
- **Başlıklar (H1-H3)**: "Poppins" Bold (700) - Modern, güçlü, profesyonel.
- **Alt Başlıklar (H4-H5)**: "Poppins" SemiBold (600) - Hiyerarşi oluşturur.
- **Body Text**: "Inter" Regular (400) - Okunabilir, nötr, kurumsal.
- **Accent Text**: "Inter" Medium (500) - Vurgu için kullanılır.
- **Ölçekler**: 
  - H1: 48px (desktop), 32px (mobile)
  - H2: 36px (desktop), 24px (mobile)
  - Body: 16px (desktop), 14px (mobile)

---

## Tasarım Kararları

### Neden Bu Yaklaşım?
BM Global Gümrükleme, B2B hizmet sağlayıcısı. Müşteriler (ithalatçılar, ihracatçılar) karmaşık, yasal işlemleri yönetmek için bir ortağa ihtiyaç duyarlar. Bu nedenle:

- **Güven Tasarımı**: Renk, tipografi ve layout, profesyonelliği ve güvenilirliği iletir.
- **Açıklık**: Hizmetler, faydalar ve süreç net bir şekilde açıklanır.
- **Eylem Odaklılık**: Her bölüm "Teklif Al" CTA'sına yönlendirilir. Dönüşüm maksimize edilir.
- **Minimal Dekorasyon**: Gümrük işlemleri ciddi bir konudur. Tasarım, bu ciddiyeti yansıtır.

### Görsel Varlıklar
- **Hero Bölümü**: Profesyonel, kurumsal bir arka plan görüntüsü (gümrük, lojistik, uluslararası ticaret teması).
- **Hizmetler Bölümü**: Her hizmet için basit, anlaşılır ikonlar.
- **Sosyal Kanıt**: Müşteri testimonial kartları, hafif gölge ile.
- **Konum Bölümü**: Google Maps embed, profesyonel stil.

---

## Uygulama Detayları

### CSS Değişkenleri
- `--primary: #1E3A8A` (Koyu Mavi)
- `--primary-light: #3B82F6` (Açık Mavi)
- `--success: #10B981` (Yeşil)
- `--text-primary: #111827` (Çok Koyu Gri)
- `--text-secondary: #6B7280` (Orta Gri)
- `--bg-light: #F3F4F6` (Açık Gri)
- `--border: #E5E7EB` (Hafif Gri)

### Bölüm Yapısı
1. **Header/Navigation**: Sticky, minimal, koyu mavi arka plan.
2. **Hero**: Başlık, alt başlık, 4 fayda bullet, CTA.
3. **Hizmetler**: 4 kart, her biri başlık + açıklama + CTA.
4. **Sosyal Kanıt**: Metrikler + 3 testimonial kart.
5. **Neden BM Global**: 4 madde, ikonlar ile.
6. **Form**: Başlık + 5 form alanı + submit butonu.
7. **Konum**: Google Maps + iletişim bilgileri.
8. **Footer**: Logo, kısa açıklama, CTA, sosyal linkler.

---

## Başarı Kriterleri
- ✅ Tüm bölümler net ve anlaşılır
- ✅ "Teklif Al" CTA her bölümde görünür
- ✅ Mobil responsive ve hızlı yükleme
- ✅ Profesyonel, güven veren görünüm
- ✅ Form kolay doldurulabilir ve gönderme başarılı
