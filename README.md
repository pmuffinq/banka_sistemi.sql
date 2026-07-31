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
![Hesaplar Tablosu] 


<img width="897" height="121" alt="Ekran görüntüsü 2026-07-31 152456" src="https://github.com/user-attachments/assets/8536a7ee-6f34-4e6c-82a1-35b3f1169e43" />


### 2. Güvenlik Duvarı Testi (Yetersiz Bakiye Hatası)
500 TL bakiyesi olan 1 numaralı hesabın, 1000 TL'lik bir transfer yapmaya çalışması sonucunda tetikleyicinin (Trigger) işlemi durdurup hata verdiği an:
![Güvenlik Hatası] 


<img width="372" height="77" alt="Ekran görüntüsü 2026-07-31 152537" src="https://github.com/user-attachments/assets/6f88fb78-97d0-4de7-aedb-0aef4da8f3e1" />


