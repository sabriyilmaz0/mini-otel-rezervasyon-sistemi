# Mini Otel Rezervasyon Sistemi

Python ve **Tkinter** kullanılarak geliştirilen, **Müşteri** ve **Yönetici (Admin)** panellerine sahip, JSON tabanlı veri kalıcılığı sunan masaüstü **Mini Otel Rezervasyon Sistemi**.

---

## Proje Amacı ve Kapsamı

Bu proje; nesne yönelimli programlama (OOP), fonksiyonlar, veri yapıları (listeler, sözlükler), dosya işlemleri (JSON), hata yönetimi, tarih çakışması algoritması ve Tkinter grafik arayüz bileşenlerini gerçek bir otel rezervasyon problemi üzerinde uygulamak amacıyla **3 kişilik ekip çalışması** olarak geliştirilmektedir.

### Temel Özellikler
- **Ana Giriş Ekranı:** Müşteri Paneli ve Yönetici Giriş ekranına yönlendirme.
- **Müşteri Paneli:**
  - Tüm odaları (oda numarası, oda tipi, kapasite, gecelik fiyat) görüntüleme.
  - Giriş/çıkış tarihi ve kişi sayısına göre uygun oda arama (kapasite ve tarih çakışması kontrolü).
  - Otomatik gece sayısı ve toplam tutar hesaplama, benzersiz rezervasyon numarası ile rezervasyon oluşturma.
  - Rezervasyon numarası ile sorgulama ve iptal etme.
- **Yönetici (Admin) Paneli:**
  - Kullanıcı adı ve şifre doğrulamalı ayrı yönetici girişi.
  - **Özet Dashboard & Doluluk Oranı:** Seçilen tarihe göre dolu/boş odalar, aktif müşteriler ve `%` doluluk oranı.
  - **Oda Yönetimi:** Oda ekleme (benzersiz oda no kontrolü), güncelleme, silme (aktif rezervasyonu olan odayı koruma).
  - **Rezervasyon Yönetimi:** Tablo görünümü, filtreleme/arama, tarih veya oda değişikliğinde yeniden çakışma kontrolü, iptal.
  - **Müşteri Listesi & Arama:** Rezervasyon no, ad-soyad, telefon veya oda numarasına göre arama.
  - **Gelir ve İstatistikler:** Toplam/aktif/iptal rezervasyon sayıları ve toplam gelir (iptaller hariç).

---

## Klasör Mimarisi

```text
mini-otel-rezervasyon-sistemi/
├── main.py                                  # Uygulama başlangıç noktası
├── .gitignore                               # Git tarafından yoksayılacak dosyalar
├── README.md                                # Proje dokümantasyonu ve ekip rehberi
├── data/                                    # JSON veri dosyaları (rooms.json, reservations.json, admins.json)
├── docs/                                    # Teslim bileşenleri
│   ├── akis_semalari/                       # Zorunlu akış şemaları (Flowchart)
│   ├── rapor/                               # Detaylı yazılım proje raporu ve ekran görüntüleri
│   └── sunum/                               # Proje sunum dosyaları
├── src/
│   ├── __init__.py
│   ├── config.py                            # Sabitler, dosya yolları ve arayüz tema ayarları
│   ├── models/                              # OOP Veri Modelleri
│   │   ├── __init__.py
│   │   ├── room.py                          # Oda sınıfı (Room)
│   │   ├── customer.py                      # Müşteri sınıfı (Customer)
│   │   └── reservation.py                   # Rezervasyon sınıfı (Reservation)
│   ├── storage/                             # Dosya İşlemleri ve Veri Kalıcılığı
│   │   ├── __init__.py
│   │   └── json_manager.py                  # JSON okuma ve kaydetme işlemleri
│   ├── services/                            # İş Mantığı ve Algoritmalar
│   │   ├── __init__.py
│   │   ├── auth_service.py                  # Yönetici giriş doğrulama
│   │   ├── room_service.py                  # Oda CRUD ve silme kısıtı kontrolleri
│   │   ├── reservation_service.py           # Tarih çakışması algoritması, uygunluk ve ücret hesaplama
│   │   └── report_service.py                # Doluluk oranı (%) ve gelir/istatistik hesaplamaları
│   ├── utils/                               # Doğrulama ve Yardımcı Araçlar
│   │   ├── __init__.py
│   │   └── validators.py                    # Tarih, kapasite, sayısal giriş ve format kontrolleri
│   └── ui/                                  # Tkinter Grafik Kullanıcı Arayüzü
│       ├── __init__.py
│       ├── app.py                           # Ana pencere ve Frame geçiş yöneticisi
│       ├── welcome_view.py                  # Ana karşılama ekranı
│       ├── customer/                        # Müşteri Paneli ekranları
│       │   ├── __init__.py
│       │   ├── customer_panel.py
│       │   ├── room_search_view.py
│       │   └── reservation_query_view.py
│       └── admin/                           # Yönetici Paneli ekranları
│           ├── __init__.py
│           ├── admin_login_view.py
│           ├── admin_dashboard.py
│           ├── room_mgmt_view.py
│           ├── reservation_mgmt_view.py
│           ├── customer_list_view.py
│           └── stats_view.py
└── tests/                                   # Algoritma ve senaryo testleri
    ├── __init__.py
    └── test_reservation_algorithm.py
```

---

## 3 Kişilik Önerilen Görev Dağılımı

Çakışma (merge conflict) yaşamadan paralel geliştirme yapabilmek için modüller 3 ana sorumluluk alanına ayrılmıştır:

| Ekip Üyesi | Sorumluluk Alanı | İlgili Dosyalar |
| :--- | :--- | :--- |
| **1. Kişi** | **OOP Modeller, JSON Veri Katmanı, Doğrulama & Ana Çerçeve** | `main.py`, `src/config.py`, `src/models/*`, `src/storage/*`, `src/utils/validators.py`, `src/ui/app.py`, `src/ui/welcome_view.py` |
| **2. Kişi** | **Rezervasyon Algoritması & Müşteri Paneli (Tkinter)** | `src/services/reservation_service.py`, `src/ui/customer/*`, `tests/test_reservation_algorithm.py` |
| **3. Kişi** | **Oda/Rapor/Auth Servisleri & Yönetici Paneli (Tkinter)** | `src/services/auth_service.py`, `src/services/room_service.py`, `src/services/report_service.py`, `src/ui/admin/*` |

> **Ortak Görev:** `docs/akis_semalari/`, `docs/rapor/` (yazılım proje dokümanı) ve `docs/sunum/` hazırlığı.

---

## Kurulum ve Çalıştırma

Proje Python standart kütüphanesi ile gelen **Tkinter** arayüzünü kullanır.

```bash
# 1. Depoyu klonlayın
git clone https://github.com/sabriyilmaz0/mini-otel-rezervasyon-sistemi.git
cd mini-otel-rezervasyon-sistemi

# 2. Uygulamayı başlatın
python3 main.py
```

---

## Ekip İçi Git Çalışma Akışı

1. Güncel `main` dalını çekin:
   ```bash
   git checkout main
   git pull origin main
   ```
2. Kendi göreviniz için yeni bir dal (branch) açın:
   ```bash
   git checkout -b feature/modeller-ve-json
   ```
3. Değişikliklerinizi ekleyin ve anlamlı bir mesajla commit alın:
   ```bash
   git add .
   git commit -m "feat: Room, Customer ve Reservation modelleri eklendi"
   git push -u origin feature/modeller-ve-json
   ```
4. GitHub üzerinden **Pull Request (PR)** açarak `main` dalına birleştirin.
