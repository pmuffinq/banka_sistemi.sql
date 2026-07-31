# Banka Veritabanı Yönetim Sistemi (SQL)

Bu proje, SQL kullanılarak sıfırdan inşa edilmiş, kendi güvenlik kurallarına sahip temel bir banka veritabanı mimarisidir. Sistem, müşteri hesaplarını ve para transferlerini yönetirken, **Tetikleyiciler (Triggers)** aracılığıyla işlemleri otomatikleştirir ve hatalı işlemleri engeller.

## Proje Özellikleri

*   **İlişkisel Veritabanı Tasarımı:** Müşteri bakiyelerini tutan `HESAPLAR` tablosu ile para hareketlerinin kaydını tutan `TRANSFER_GECMISI` tablosu arasında kurulan mantıksal yapı.
*   **Otomatik Bakiye Güncelleme (`AFTER INSERT` Trigger):** Transfer geçmişine yeni bir kayıt eklendiğinde, gönderenin bakiyesinden tutarı düşen ve alıcının bakiyesine ekleyen otomatik SQL kuralı.
*   **Güvenlik Duvarı (`BEFORE INSERT` Trigger):** Gönderenin hesabında yeterli bakiye olup olmadığını kontrol eden, eğer bakiye yetersizse işlemi iptal edip **"Hata: Yetersiz bakiye!"** uyarısı fırlatan kontrol mekanizması.

---

## Ekran Görüntüleri

### 1. Veritabanı Kayıtları (Hesaplar Tablosu)
Aşağıdaki görselde, sisteme kayıtlı müşterilerin hesap numaraları ve mevcut bakiyeleri listelenmektedir:
![Hesaplar Tablosu](Ekran%20görüntüsü%202026-07-31%20152456.png)

### 2. Güvenlik Duvarı Testi (Yetersiz Bakiye Hatası)
500 TL bakiyesi olan 1 numaralı hesabın, 1000 TL'lik bir transfer yapmaya çalışması sonucunda tetikleyicinin (Trigger) işlemi durdurup hata verdiği an:
![Güvenlik Hatası](Ekran%20görüntüsü%202026-07-31%20152537.png)

---

## Kullanılan SQL Kodları (SQLite)

Projeyi kendi ortamınızda test etmek için aşağıdaki kod bloklarını sırasıyla çalıştırabilirsiniz.

### Tabloların Oluşturulması
```sql
CREATE TABLE HESAPLAR (
    HESAP_ID INTEGER PRIMARY KEY,
    MUSTERI_ID INTEGER,
    HESAP_NO VARCHAR UNIQUE,
    BAKIYE INTEGER
);

CREATE TABLE TRANSFER_GECMISI (
    TRANSFER_ID INTEGER PRIMARY KEY,
    GONDEREN_HESAP_ID INTEGER,
    ALICI_HESAP_ID INTEGER,
    TUTAR INTEGER
);
