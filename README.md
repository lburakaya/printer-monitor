# Printer Monitor

Fabrika ve ofis ağlarındaki yazıcıların toner/sarf seviyelerini tarayıcıdan takip eden, C# ve ASP.NET Core ile geliştirilmiş modern ve hafif yerel uygulama.

**Docker, Node.js ve ayrı bir veritabanı sunucusu gerekmez.** Yazıcı IP’lerini proje geliştiricisine göndermeniz gerekmez: BT ekibi uygulamayı kendi ağına kurar, cihazların IP ve SNMP bilgilerini arayüzden girer.

> v0.1 bir pilot sürümüdür. Yazıcısız demo ve gerçek UDP kullanan simülatörle doğrulandı. Fiziksel yazıcıda ve gerçek SNMPv3 cihazında henüz doğrulanmadı. Tüm marka/modellerin toner yüzdesi vereceği garanti edilmez.

Arayüz, yazıcı simgeli kartlardan oluşur. Her kart cihaz adını, konumunu, bağlantı durumunu ve adlarıyla toner seviyelerini gösterir. IP, SNMP bilgileri ve sorgu geçmişi karta tıklayınca açılan detay ekranındadır.

> **Gerçek yazıcı kurulumu:** Kurulum adımları için [Gerçek ağa geçiş](#gerçek-ağa-geçiş) bölümünden başlayın. Demo modu yalnızca yazıcısız önizlemedir; uygulama varsayılan olarak demo modunda açılır ve bu modda gerçek yazıcıya SNMP isteği göndermez.

---

## 🚀 Öne Çıkan Özellikler

- **Sıfır Ek Bağımlılık:** Docker veya harici veritabanı gerektirmez, doğrudan yerel SQLite ile çalışır.
- **Kapsamlı SNMP Desteği:** SNMP v1, v2c ve v3 (authPriv - SHA-256/SHA-1 & AES-128) desteği.
- **Gelişmiş Kart Görünümü:** Cihazların durumunu, konumunu ve toner seviyelerini renkli göstergelerle anlık takip.
- **Güvenli Oturum Yönetimi:** Şifrelenmiş hassas veriler, CSRF koruması ve parola korumalı yönetici paneli.
- **Hızlı Simülatör ve Test Araçları:** Fiziksel donanım olmadan UDP/SNMP testleri için yerleşik simülatör.

---

## 📋 İçindekiler

- [Fabrikadaki ekibe nasıl yardımcı olur?](#fabrikadaki-ekibe-nasıl-yardımcı-olur)
- [Mimari](#mimari)
- [SNMP bağlantısı ve toner seviyesi nasıl okunur?](#snmp-bağlantısı-ve-toner-seviyesi-nasıl-okunur)
- [Gerçek ağa geçiş](#gerçek-ağa-geçiş)
- [Yazıcısız önizleme (Demo modu)](#yazıcısız-önizleme-demo-modu)
- [Fiziksel yazıcı olmadan gerçek SNMP testi](#fiziksel-yazıcı-olmadan-gerçek-snmp-testi)
- [Yapılandırma ve Ayarlar](#yapılandırma)
- [Sorun Giderme](#sorun-giderme)
- [Proje Dizini](#proje-dizini)

---

## Fabrikadaki ekibe nasıl yardımcı olur?

- Yazıcılara tek tek girerek sarf durumu kontrol etme ihtiyacını azaltır.
- Yazıcıları simgeli kartlarda gösterir; cihaz adı, IP ve konumla arama ve durum filtresi sunar.
- Düşük toner ve dolmak üzere olan atık haznesini ayırır.
- Son ölçümü ve son bağlantı denemesini ayrı gösterir.
- Başarısız sorguda önceki ölçümü korur, ekranda eski olduğunu belirtir.
- Son sorguları incelemek ve teknik ekiple paylaşmak için parola içermeyen JSON raporu sunar. Rapor yine IP, konum, cihaz açıklaması ve seri numarası içerir; herkese açık paylaşılmamalıdır.
- Üreticiye özel destek gerektiğinde C# adaptörü eklenebilecek bir başlangıç sunar.

İlk sürümde manuel ekleme/düzenleme/silme, kayıt sonrası bağlantı testi, periyodik sorgulama, anlık yenileme, sarf uyarıları, geçmiş, yönetici girişi ve JSON dışa aktarma vardır. Otomatik alt ağ taraması, e-posta/Teams bildirimleri, çok kullanıcıyı yetki yönetimi, baskı işleri, sayfa sayacı ve kağıt sıkışması takibi bu sürümün kapsamına dahil değildir.

---

## Mimari

```text
Tarayıcı ─── HTTP(S) ─── ASP.NET Core
                          ├── Web arayüzü ve REST API
                          ├── BackgroundService → SNMP / UDP → Yazıcılar
                          └── SQLite + Şifreli erişim bilgileri
```

- **Sunucu:** .NET 10 / ASP.NET Core; web arayüzüyle sorgulama aynı süreçte.
- **Arayüz:** Türkçe HTML/CSS/JavaScript; frontend derlemesi ve harici CDN yok.
- **SNMP:** `Lextm.SharpSnmpLib` 12.5.7; GET ve GETNEXT. SET gönderilmez.
- **Veri:** SQLite, parametreli sorgular; tek uygulama süreci için tasarlanmıştır.
- **Çalıştırma:** Konsol, Windows Service veya Linux systemd. Docker isteğe bağlıdır ve bu projede gerekmemektedir.

Sayfa açılışı cihazları sorgulamaz, kaydedilmiş ölçümleri okur. Arayüz açıkken 15 saniyede bir kayıtları yeniler. Arka plan servisi varsayılan olarak 5 dakikada bir cihazlara sorgu yapar. “Yenile” beklemeden yeni bir tur başlatır.

---

## SNMP bağlantısı ve toner seviyesi nasıl okunur?

Yazıcı yönetimi için kullanılan protokol **SNMP**’dir; SMTP e-posta gönderme protokolüdür. Yazıcıların SNMP sorgularında kullanılan standart hedef portu **UDP 161**’dir. Uygulama, çalıştığı sunucudan yazıcının IP adresine bu porta okuma isteği gönderir. Arayüzde port alanı değiştirilebilir; farklı port yalnızca yazıcı veya ağ ekibi özel olarak yapılandırdıysa kullanılmalıdır. Simülatör örneğinde `1161` kullanılması, gerçek yazıcıların da bu portu kullandığı anlamına gelmez.

Uygulama standart Printer-MIB tablosundan sarf malzemesinin adını, birimini, kapasitesini ve yazıcının bildirdiği mevcut seviyeyi SNMP GET/GETNEXT istekleriyle okur. Seviye geçerli ve kapasite biliniyorsa ekrandaki yaklaşık yüzde şu şekilde hesaplanır:

```text
kalan yüzde = mevcut seviye / maksimum kapasite × 100
```

Uygulama her baskıyı izlemez ve sayfa başına toner tüketimi hesabı yapmaz. Değeri yazıcı bildirir; bu değerin sensör, kartuş çipi veya üreticinin kullanım tahmininden hangisiyle üretildiği modele ve üreticiye bağlıdır. Dolayısıyla yüzde yaklaşık olabilir, gecikmeli güncellenebilir ya da bazı cihazlarda hiç sunulmayabilir. SNMP bağlantısı başarılı olsa bile toner seviyesi alınamaması mümkündür. Bilinmeyen değerler sıfır toner gibi gösterilmez.

SNMP sorguları salt okunurdur: uygulama toner seviyesini ve standart cihaz bilgilerini GET/GETNEXT ile alır; yazıcı ayarlarını değiştiren SNMP SET isteği göndermez. SNMP okuma yetkisi ve sunucudan yazıcılara UDP çıkışı BT ekibince açılmalıdır. Geniş inbound erişim yerine yalnızca uygulama sunucusundan gerekli yazıcı VLAN’larına erişim tanımlayın.

---

## Gerçek ağa geçiş

Sunucu yazıcılara erişebilmeli; aynı alt ağda olması zorunlu değildir, yönlendirme ve güvenlik duvarı izinleri yeterlidir. Tarayıcı çalıştıran bilgisayarın yazıcılara doğrudan erişmesi gerekmez.

1. Uygulamayı çalıştıracak Windows/Linux sunucusunu seçin. Bu sunucunun yazıcılara yönlendirilmiş ağ erişimi olmalıdır.
2. BT ekibiyle yazıcılarda SNMP’nin etkin olduğunu, salt okunur erişim bilgisini ve sunucudan yazıcılara **UDP 161** çıkışına izin verildiğini doğrulayın.
3. `src/PrinterMonitor/appsettings.Local.example.json` dosyasını aynı klasörde `appsettings.Local.json` adına kopyalayın.
4. Örnekteki `AllowedNetworks` değerlerini gerçek yazıcı VLAN’larıyla değiştirin. Bu aralıklar sadece uygulamanın sorgu gönderebileceği hedefleri sınırlar; ağ taraması başlatmaz.
5. `DemoMode` değerini `false` yapın ve en az 12 karakterli yönetici parolasını sunucu ortam değişkeninde tanımlayın.
6. Uygulamayı başlatın, giriş yapın ve önce tek bir yazıcı ekleyerek bağlantıyı test edin.

### Hazır Windows paketiyle kurulum

GitHub Releases bölümündeki `PrinterMonitor-win-x64.zip` paketini kullanıyorsanız ZIP’in tamamını sunucuda bir klasöre çıkarın. `Baslat-Demo.cmd` dosyası her zaman demo modunu açar; gerçek kullanımda bu dosya yerine klasörde PowerShell açın. Örnek ağ aralığını kendi yazıcı ağınızla değiştirin:

```powershell
Copy-Item appsettings.Local.example.json appsettings.Local.json
# appsettings.Local.json içindeki AllowedNetworks değerini kurum ağınıza göre düzenleyin.
$env:Monitor__DemoMode = 'false'
$env:Monitor__AllowedNetworks__0 = '192.168.20.0/24'
$credential = Get-Credential -UserName 'admin' -Message 'Yönetici parolası (en az 12 karakter)'
$env:Monitor__AdminPassword = $credential.GetNetworkCredential().Password
.\PrinterMonitor.exe --contentRoot . --urls http://localhost:5080
```

Bu örnek arayüze yalnızca sunucunun kendisinden eriştirir. Fabrika kullanıcıları başka bilgisayarlardan bağlanacaksa dinleme adresi, Windows güvenlik duvarı ve HTTPS/TLS yapılandırmasını BT ekibi yapmalıdır. Yönetici parolasını HTTP üzerinden başka bilgisayarlardan göndermeyin. Bu PowerShell ortam değişkenleri pencere kapatılınca kaybolur; kalıcı Windows Service kurulumu için servis hesabının ortam değişkenlerini veya erişimi kısıtlanmış yerel ayarları ayrıca yapılandırın.

### Desteklenen bağlantılar

| Sürüm | Gerekli bilgiler | Durum |
|---|---|---|
| SNMP v1 | Read-only community | Yerel UDP simülatörüyle test edildi |
| SNMP v2c | Read-only community | Yerel UDP simülatörüyle test edildi |
| SNMP v3 | Kullanıcı, SHA-256 veya SHA-1 auth parolası, AES-128 privacy parolası | Uygulandığı doğrulandı |

---

## Yazıcısız önizleme (Demo modu)

Bu bölüm yalnızca arayüzü fiziksel yazıcı olmadan görmek içindir. Demo modu sahte örnek veriler gösterir, gerçek SNMP/UDP sorgusu göndermez ve sadece aynı bilgisayardan açılabilir. Fabrika ağa kurulum için yukarındaki gerçek ağ adımlarını izleyin.

Gereksinim: [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0). Komutları depo kökünde çalıştırın:

```powershell
dotnet restore PrinterMonitor.slnx
dotnet run --project src/PrinterMonitor
```

Tarayıcıda **http://localhost:5080** adresini açın. Windows’ta `Start-Demo.ps1` aynı demo modunu başlatır. İlk açılışta normal, düşük tonerli, yanıt vermeyen ve toner seviyesi bildirmeyen dört örnek cihaz oluşturulur. Demo kayıtları `data/demo.db` dosyasında tutulur.

---

## Fiziksel yazıcı olmadan gerçek SNMP testi

Demo modu uygulama davranışını gösterir. Aşağıdaki simülatör ise **gerçek UDP/SNMP paketlerine** cevap vererek SNMP okuyucusunu test eder. Yalnızca `127.0.0.1` üzerinde dinler, SNMPv1/v2c destekler.

Terminal 1:
```powershell
dotnet run --project tools/PrinterSimulator -- 1161 low
```

Terminal 2 — uygulamayı gerçek okuyucu ile fakat sadece loopback hedeflerine izin vererek başlatın:
```powershell
$env:Monitor__DemoMode = 'false'
$env:Monitor__AllowedNetworks__0 = '127.0.0.1/32'
$credential = Get-Credential -UserName 'admin' -Message 'Yerel test için en az 12 karakterli yönetici parolası'
$env:Monitor__AdminPassword = $credential.GetNetworkCredential().Password
dotnet run --project src/PrinterMonitor
```

---

## Yapılandırma

`Monitor` bölümü ve ortam değişkeni karşılıkları (`Monitor__PollSeconds` gibi):

| Ayar | Varsayılan | Sınır / anlam |
|---|---|---|
| DemoMode | true | Gerçek SNMP için false |
| AdminPassword | tanımsız | Gerçek modda en az 12 karakter |
| AllowedNetworks | boş | Gerçek modda en az bir IPv4 CIDR |
| PollSeconds | 300 | 30–86400 saniye |
| TimeoutMs | 2500 | Her paket için 100–10000 ms |
| Retries | 1 | İlk denemeden sonra 0–2 ek deneme |
| MaxConcurrency | 4 | Aynı anda 1–16 cihaz |
| LowThreshold | 20 | 1–99; tüketilen sarf için kalan ≤ eşik, hazne için doluluk ≥ 100-eşik |
| HistoryDays | 30 | 1–365 gün saklama |
| DataDirectory | data | İçerik köküne göre klasör veya mutlak yol |

---

## Sorun Giderme

| Belirti | Kontrol |
|---|---|
| SNMP yanıtı yok | IP/UDP portu, SNMP açık mı, read-only bilgileri, VLAN/ACL |
| Ping çalışıyor, SNMP çalışmıyor | ICMP ve UDP farklıdır; UDP 161 izinlerini kontrol edin |
| SNMP var, toner yok | Standart Printer-MIB desteği veya üreticiye özel MIB gerekebilir |
| Hedef engellendi | `AllowedNetworks` CIDR listesi ve DNS’nings çözüldüğü adres |
| Eski ölçüm görünüyor | Son deneme hatasını, servis erişimini ve zamanını kontrol edin |
| Gerçek mod başlamıyor | En az 12 karakterli yönetici parolası ve izinli ağ listesi gerekli |

---

## Proje Dizini

```text
src/PrinterMonitor/       Uygulama, servisler, SQLite ve web arayüzü
tests/PrinterMonitor.Tests/  Otomatik API ve UDP testleri
tools/PrinterSimulator/   Loopback SNMP v1/v2c simülatörü
docs/                    Dağıtım örnekleri ve doğrulama notları
.github/workflows/       Windows/Linux CI
```

Referanslar: [Printer-MIB RFC 3805](https://www.rfc-editor.org/rfc/rfc3805), [SharpSnmpLib kaynak kodu](https://github.com/lextudio/sharpsnmplib).
