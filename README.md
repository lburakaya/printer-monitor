# Printer Monitor

Fabrika ve ofis ağlarındaki yazıcıların toner ve sarf seviyelerini SNMP protokolü ile takip eden, C# ve ASP.NET Core ile geliştirilmiş modern, yerel bir izleme uygulamasıdır.

> **Önemli:** Docker, Node.js veya harici bir veritabanı sunucusu gerekmez. BT ekibi uygulamayı kendi ağına kurar, cihazların IP ve SNMP bilgilerini arayüzden yönetir.

---

## 🚀 Öne Çıkan Özellikler

- **Yerel ve Hafif Mimari:** .NET 10 / ASP.NET Core ve gömülü SQLite veritabanı ile çalışır. Harici bağımlılıklar barındırmaz.
- **SNMP Entegrasyonu:** Standart `Lextm.SharpSnmpLib` kütüphanesi kullanarak yazıcıların Printer-MIB tablolarından toner, sarf malzemesi ve cihaz bilgilerini `GET`/`GETNEXT` komutlarıyla okur (Salt okunur, `SET` komutu gönderilmez).
- **Görsel Arayüz:** Yazıcı simgeli kartlar üzerinden durum takibi, arama, filtreleme, son ölçüm ve bağlantı durumu gösterimi.
- **Arka Plan Denetimi:** `BackgroundService` ile periyodik otomatik tarama ve web arayüzünden anlık yenileme desteği.
- **Güvenli Yapılandırma:** Şifreli erişim bilgisi saklama ve `appsettings.Local.json` üzerinden ağ kısıtlamaları (`AllowedNetworks`).
- **Demo ve Simülasyon Desteği:** Yazıcısız ön izleme ve gerçek UDP simülatörü ile test imkanı (`Start-Demo.ps1`).

---

## 🛠️ Mimari ve Teknolojiler

```text
Tarayıcı ── HTTP(S) ── ASP.NET Core
                          ├── Web arayüzü ve REST API
                          ├── BackgroundService → SNMP / UDP → Yazıcılar
                          └── SQLite + Şifreli erişim bilgileri
```

- **Backend:** C# / .NET 10 / ASP.NET Core
- **Veri Katmanı:** SQLite (Yerel dosya tabanlı veritabanı)
- **Ağ Protokolü:** SNMP (UDP Port 161 - Standart Printer-MIB)
- **Arayüz:** Türkçe HTML5 / CSS3 / Vanilla JavaScript (Harici CDN veya harici frontend derleme aracı gerekmez)
- **Çalıştırma Modları:** Konsol, Windows Service veya Linux systemd

---

## 📋 Kurulum ve Hızlı Başlangıç

### 1. Ön Gereksinimler
- [.NET 10 SDK](https://dotnet.microsoft.com/) yüklü olmalıdır.

### 2. Depoyu Klonlama ve Çalıştırma
```bash
git clone https://github.com/lburakaya/printer-monitor.git
cd printer-monitor
dotnet run --project src/PrinterMonitor/PrinterMonitor.csproj
```

### 3. Demo Modunda Test Etme
Proje kök dizinindeki PowerShell betiğini kullanarak simülatör eşliğinde demoyu başlatabilirsiniz:
```powershell
./Start-Demo.ps1
```

---

## 🌐 Gerçek Ağa Geçiş ve Yapılandırma

1. Uygulamayı çalıştıracak Windows veya Linux sunucusunu belirleyin (sunucunun hedef yazıcı VLAN/ağlarına yönlendirilmiş SNMP erişimi olmalıdır).
2. BT ekibiyle görüşerek yazıcılar üzerinde SNMP'nin etkin olduğunu, salt okunur topluluk adının (`community string`) bilindiğini ve sunucudan yazıcılara **UDP 161** çıkışına izin verildiğini doğrulayın.
3. `src/PrinterMonitor/appsettings.Local.example.json` dosyasını kopyalayarak aynı dizinde `appsettings.Local.json` oluşturun.
4. `AllowedNetworks` ayarlarını kendi yerel ağ / VLAN IP bloklarınıza göre güncelleyin.
