# Pazaryeri Entegrasyonlu E-Ticaret Scripti kurulumu (cPanel)

Bu belge, [pazaryeri entegrasyonlu e-ticaret scripti](https://hazirsiteler.com/scriptler/ultra-e-ticaret-scripti) paketini kendi hostinginize nasıl kuracağınızı anlatır. Uğraşmak istemezseniz hosting bilgilerinizi iletin, [kurulumu ücretsiz yapalım](https://hazirsiteler.com/ucretsiz-kurulum).

## Gerekenler

- PHP 8.4 ve üzeri
- MySQL 8.0.21 veya MariaDB 10.6 ve üzeri
- Alan adınızın hostinge yönlendirilmiş olması
- SSL sertifikası

## Adımlar

1. **PHP sürümü:** cPanel'de MultiPHP Yöneticisi ekranından alan adınız için uygun PHP sürümünü seçin.
2. **Veritabanı:** MySQL Veritabanı Sihirbazı ile veritabanı ve kullanıcı açın, kullanıcıya tüm yetkileri verin.
3. **Dosyalar:** ZIP dosyasını `public_html` içine yükleyip orada çıkarın. Dosyalar alt klasörde kalmasın.
4. **Sihirbaz:** Tarayıcıda `alanadiniz.com/install` adresini açın, veritabanı bilgilerini ve yönetici hesabını girin.
5. **Temizlik:** Kurulum bitince `install` klasörünü silin.
6. **E-posta:** Panelde SMTP bilgilerini girip deneme e-postası gönderin.

## İlk ayarlar

- Ürünleri Excel veya CSV ile yükleyip depolara dağıtın.
- Pazaryeri satıcı panellerinden aldığınız API bilgilerini girip bağlantıyı test edin.
- Kargo ve ödeme kuruluşu hesaplarınızı bağlayın.
- Bayi fiyat listelerini ve açık hesap sınırlarını tanımlayın.
- Zamanlanmış görevi dakikada bir çalışacak şekilde ekleyin.

## Sık görülen hatalar

| Belirti | Olası neden |
| --- | --- |
| 500 hatası | PHP sürümü eski ya da `.htaccess` yüklenmemiş |
| Veritabanına bağlanılamadı | Kullanıcı veritabanına eklenmemiş veya şifre yanlış |
| Sayfalar 404 veriyor | `.htaccess` eksik ya da mod_rewrite kapalı |
| E-posta gelmiyor | SMTP bilgileri girilmemiş |

[Pazaryeri Entegrasyonlu E-Ticaret Scripti sayfasına dön ve satın al](https://hazirsiteler.com/scriptler/ultra-e-ticaret-scripti)
