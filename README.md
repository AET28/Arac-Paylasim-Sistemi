
# DriveShare - Araç Paylaşım Sistemi

Araçların farklı kullanıcılar tarafından saatlik olarak kiralanabildiği, modern ve minimalist bir masaüstü araç paylaşım otomasyonudur. PyQt5 altyapısı üzerinde "editorial" tasarım dili kullanılarak, Nesne Yönelimli Programlama (OOP) prensipleriyle geliştirilmiştir.

## Teknolojiler

* **Python 3** - Temel programlama dili
* **PyQt5 (>=5.15.0)** - Masaüstü GUI kütüphanesi
* **JSON** - Veri kalıcılığı ve yerel veritabanı
* **PBKDF2-HMAC-SHA256** - Şifreleme ve kimlik doğrulama güvenliği

## Proje Yapısı

` ` `text
arac_paylasim/
├── main.py                          # Ana giriş noktası
├── requirements.txt                 # Bağımlılıklar
├── data/                            # JSON dosyaları
│   ├── araclar.json
│   ├── kullanicilar.json
│   ├── kiralamalar.json
│   └── sistem_kullanicilari.json
├── backend/
│   ├── __init__.py
│   ├── veri_yoneticisi.py           # CRUD işlemleri ve ana iş mantığı
│   ├── arac.py                      # Araç modeli
│   ├── kullanici.py                 # Kullanıcı modeli
│   ├── kiralama.py                  # Kiralama modeli
│   ├── auth.py                      # Kimlik doğrulama modülü
│   └── seed.py                      # Örnek veri yükleyici
└── frontend/
    ├── __init__.py
    ├── ana_pencere.py               # Ana menü ve sidebar yönetimi
    ├── login.py                     # Giriş ekranı
    ├── tema.py                      # Editorial tasarım yönergeleri
    ├── views/
    │   ├── __init__.py
    │   ├── dashboard.py             # Kontrol paneli
    │   ├── araclar.py               # Araç listesi ve filtreleme
    │   ├── kullanicilar.py          # Kullanıcı listesi
    │   ├── kiralamalar.py           # Kiralama geçmişi ve aktif işlemler
    │   └── raporlar.py              # İstatistikler ve grafikler
    └── widgets/
        ├── __init__.py
        ├── bilesenler.py            # Özel UI bileşenleri (Kart, Rozet vb.)
        └── diyaloglar.py            # İşlem pencereleri (Modal)
` ` `
*(Not: Yukarıdaki ağaç yapısının başındaki ve sonundaki üç tırnak arasındaki boşlukları silebilirsin.)*

## Ana Sınıflar ve Modeller

### Araç (`backend/arac.py`)
* **Özellikler:** `arac_id`, `marka`, `model`, `kilometre`, `musait_mi`, `saatlik_ucret`
* **Metodlar:** `arac_durumu_guncelle()`, `kilometre_guncelle()`, `to_dict()`, `from_dict()`

### Kullanıcı (`backend/kullanici.py`)
* **Özellikler:** `kullanici_id`, `ad`, `ehliyet_no` (6 haneli validasyon)
* **Metodlar:** `kiralama_gecmisi()`, `to_dict()`, `from_dict()`

### Kiralama (`backend/kiralama.py`)
* **Özellikler:** `kiralama_id`, `arac_id`, `kullanici_id`, `baslangic_saati`, `bitis_saati`
* **Metodlar:** `kiralama_baslat()`, `kiralama_bitir()`, `sure_saat()`, `tutar()`, `aktif_mi()`, `kiralama_bilgisi()`

## Temel Özellikler

* **Kontrol Paneli (Dashboard):** Toplam Araç, Müsait Araç, Aktif Kiralama ve Toplam Gelir metrikleri. Aktif kiralamaların anlık takibi.
* **Atomik Kiralama İşlemleri:** Kiralama başlatıldığında araç durumunun otomatik güncellenmesi, hata durumunda "rollback" koruması. Çakışma önleyici (bir kullanıcının aynı anda tek aktif kiralaması olabilir).
* **Araç ve Kullanıcı Yönetimi:** Araç ekleme/çıkarma, müsaitlik durumu filtreleme, ehliyet numarası doğrulamalı kullanıcı kayıtları. İlişkisel veri koruması (aktif kiralaması olan araç/kullanıcı silinemez).
* **Raporlama:** Marka dağılımı grafikleri, en aktif kullanıcılar listesi ve gelir analizleri. CSV formatında dışa aktarma.
* **Editorial Tasarım:** Kağıt beyazı (`#fdfdfb`) ve mürekkep siyahı temeline oturan, köşesiz (0px radius), temiz tipografik hiyerarşiye sahip modern arayüz.

## Kurulum ve Çalıştırma

Gerekli kütüphaneleri yüklemek ve projeyi başlatmak için terminalde şu komutları çalıştırın:

` ` `bash
pip install -r requirements.txt
python main.py
` ` `

## Varsayılan Giriş Bilgileri

Sistem ilk kez çalıştırıldığında yetkili hesabı otomatik olarak oluşturulur:
* **Kullanıcı Adı:** `admin`
* **Şifre:** `admin123`

## Örnek Veri (Seed)

Veritabanı boşsa ilk açılışta sistem otomatik olarak test verilerini yükler:
* 10 farklı modelde araç (Renault, Toyota, Fiat vb.)
* 8 kayıtlı kullanıcı
* 4'ü aktif, 8'i tamamlanmış toplam 12 kiralama kaydı
