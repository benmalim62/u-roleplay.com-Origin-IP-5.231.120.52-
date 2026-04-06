# Güvenlik Analiz ve Zafiyet Raporu: U-Roleplay Forum

**Tarih:** 6 Nisan 2026  
**Hedef:** `u-roleplay.com` (Origin: `5.231.120.52`)  
**Sistem:** SMF 2.0.19 / Nginx / Ubuntu  
**Kanal:** Cloudflare Bypass üzerinden Origin Erişimi

---

## 1. Giriş

1.  **Altyapı Analizi:** Hedefin Cloudflare arkasında olduğu tespit edilmiş, ancak gerçek sunucu IP'sine (Origin IP) `5.231.120.52` üzerinden ulaşılarak koruma katmanları bypass edilmiştir.
2.  **Bilgi Toplama (Recon):** Sunucu üzerindeki halka açık dosya ve dizinler taranmış, `Host` header manipülasyonu ile subdomain yapılandırmaları test edilmiştir.
3.  **Hata Analizi:** Sunucu tarafından döndürülen `error_log` ve uygulama hataları analiz edilerek iç dizin yapısı ve özel geliştirilen kodların (repository) lokasyonları tespit edilmiştir.
4.  **Yapılandırma Testleri:** Nginx seviyesindeki dosya erişim kısıtlamaları ve yedekleme disiplini kontrol edilmiştir.

---

## 2. Bulgular

### 2.1. Kritik Dizin ve Kaynak Kodu İfşası (Information Disclosure)
**Zafiyet:** Halka Açık Hata Günlükleri (`error_log`)  
**Önem Derecesi:** Yüksek

**Detaylar:**
Sunucunun PHP hata günlükleri (`error_log`) web kök dizininde erişilebilir durumda bırakılmıştır. Bu dosyanın analizi sonucunda şu bilgiler elde edilmiştir:
-   **Sunucu Yolları:** Uygulamanın `/home/urpgcom/public_html/forum.u-rpg.com/` dizininde çalıştığı tespit edilmiştir.
-   **Özel Kod Yapısı:** Standart SMF dışında, `/Themes/urp/repository/` dizini altında özel veritabanı sınıfları (`Mysql.php`, `Config.php`) olduğu görülmüştür.
-   **Kritik Hata Mesajları:** `mysqli::__construct()` hataları, sistemin veritabanına bağlanırken zaman aşımına uğradığını ve bağlantı parametrelerinin `eval()` üzerinden işlendiğini ortaya koymuştur.

---

### 2.2. Güvenlik Yanlış Yapılandırması
**Zafiyet:** Hassas Yedek ve Konfigürasyon Dosyaları  
**Önem Derecesi:** Orta-Yüksek

**Detaylar:**
`Settings_bak.php`, `Config.php` ve `Mysql.php` gibi hassas dosyaların erişilebilir olduğu saptanmıştır. 
-   Nginx, `.bak` uzantılı dosyaları (örn: `Mysql.php.bak`) engellese de, isimlendirme stratejisi (örn: `Settings_bak.php`) yanlış kurgulanmıştır.
-   Sona eklenen `.php` uzantısı nedeniyle bu dosyalar PHP yorumcusu tarafından çalıştırılmakta, kaynak kodu doğrudan okunmasa bile dosyanın varlığı ve çalışma mantığı teyit edilebilmektedir.

---

### 2.3. Cloudflare Bypass (Alt Yapı Riski)
**Zafiyet:** Doğrudan Sunucu Erişimi  
**Önem Derecesi:** Orta

**Detaylar:**
Platformun gerçek IP adresi (`5.231.120.52`) internete doğrudan açıktır. Saldırganlar Cloudflare'in WAF (Web Application Firewall) ve DDoS korumalarını bypass ederek doğrudan sunucuya yüklenmektedir. Bu durum exploit denemelerine açık hale getirmektedir.

---

## 3. Çalışma Mantığımız ve Teknik Analiz

Sistemin **Simple Machines Forum (SMF)** tabanlı olduğu ancak üzerine **özel bir RPG altyapısı** (repository sistemi) inşa edildiği görülmüştür. 

`error_log` içindeki şu satır, sistemin nasıl çalıştığını özetlemektedir:
`#0 .../Sources/Load.php(2335) : eval()'d code(817): MysqlRepository->charDetails('45')`

Bu çıktıdan anlaşıldığı üzere:
1.  Uygulama, tema dosyaları içindeki kodları `eval()` fonksiyonu ile çalıştırmaktadır (`Load.php` satır 2335).
2.  `MysqlRepository` adında özel bir PHP karakter detaylarını (`charDetails`) çekmek için veritabanı sorguları yapmaktadır.
3.  Zafiyet, bu özel sınıfların ve hata günlüklerinin yetkisiz erişime açık olmasından kaynaklanmaktadır.

---

## 4. Çözüm Önerileri (Remediation)

1.  **Günlükleri Web Kökünden Kaldırın:** `error_log` dosyası `public_html` dışına taşınmalı ve web üzerinden erişilemez hale getirilmelidir.
2.  **Nginx Kısıtlamalarını Sıkılaştırın:** Hassas dosya türleri için Nginx konfigürasyonuna aşağıdaki kurallar eklenmelidir:
    ```nginx
    location ~* \.(bak|old|save|swp|dist|log|conf|env|git|sql|ini)$ {
        deny all;
    }
    ```
3.  **Repository Erişimini Engelleyin:** `/Themes/urp/repository/` dizinine web üzerinden doğrudan erişimi tamamen kapatın. Bu dosyalar sadece sistem içinden `include` edilmelidir.
4.  **PHP Hatalarını Gizleyin:** `php.ini` dosyasında `display_errors = Off` ve `log_errors = On` ayarlarının yapıldığından emin olun.
5.  **IP Sınırlaması:** Origin sunucunun sadece Cloudflare IP'lerinden gelen trafiği kabul etmesini sağlayın (IP Whitelisting).


Author rakin
