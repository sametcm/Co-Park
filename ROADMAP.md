# ZenPark — Takvimsiz, Hedef Bazlı Flow-Hibrit Sprint Süreci

## 1. Sürecin Amacı ve Temel Çalışma Modeli

Bu süreç; iki kişinin farklı şehirlerde, asenkron ve değişken kapasiteyle çalışmasına göre tasarlanmıştır.

- **Epic = Stage:** Belirli bir ürün hedefi tamamlanmadan kapanmayan çalışma aşamasıdır.
- **Sabit sprint süresi yoktur:** Stage, takvim dolduğu için değil, çıkış kriterleri sağlandığı için kapanır.
- **Aynı anda tek aktif Stage bulunur:** Stage 1 kapanmadan Stage 2 başlamaz.
- **Her Stage beş ana Story içerir:** Gerekli hata ve alt işler, Ready WIP sınırını aşmadan bu Story’lerin altında yürütülür.
- **Her Story’nin tek sahibi vardır:** Diğer kişi asenkron reviewer olur; kişi kendi işini onaylayamaz.
- **Kod veya dosya üretmek tek başına “Bitti” anlamına gelmez:** Çalıştırılabilir çıktı, kabul kontrolü, kanıt ve reviewer onayı gerekir.
- **Sınav ve yoğunluk dönemi Stage’i bozmaz:** `mode:low-load` ile akış yavaşlatılır veya dondurulur.
- **Story’ler Stage’ler arasında otomatik taşınmaz:** Carry-over yalnızca aynı Stage içinde kontrollü şekilde yapılabilir.

### Stage durumları

```text
TASLAK
  → AÇILIŞ ONAYI BEKLİYOR
  → AKTİF
  → KAPANIŞ KONTROLÜ
  → KAPANDI
```

Goal artık geçerli değilse Stage, iki kişinin yazılı onayıyla `DURDURULDU` olur. Açık işler Aday Havuzu’na döner; yeni Stage Goal’u yazılır.

### Stage açılış paketi

Stage başlamadan önce sohbette şunlar yazılır:

1. Stage Goal.
2. Beş Story ve her Story’nin sahibi/reviewer’ı.
3. Story çıktılarının dosya veya klasör adları.
4. Bütünleşik kapanış kanıtı.
5. Varsa dış veri veya servis bağımlılıkları.
6. İki kişinin `ONAY` mesajı.

İki onay gelmeden Story’ler `Bu Aşama (Ready)` kolonuna alınmaz.

---

## 2. Roller ve Sorumluluklar

Kurumsal rol veya toplantı yapısı kullanılmaz.

| Rol | Sorumluluk |
|---|---|
| **Story sahibi** | Çıktıyı üretir, öz kontrolünü yapar, kanıtı ekler ve bırakma notunu yazar. |
| **Reviewer** | Kabul kontrollerini inceler, çıktıyı mümkünse kendi ortamında çalıştırır ve `ONAY` veya `DEĞİŞİKLİK` verir. |
| **Ortak Stage sorumluluğu** | Goal, kapsam kilidi, WIP kuralları, düşük kapasite modu ve Stage kapanışı iki kişi tarafından yürütülür. |

Kişi A/B eşleşmeleri her Story için Stage açılışında belirlenir. Aynı kişi sürekli üretici, diğeri sürekli reviewer olmak zorunda değildir.

---

## 3. Önerilen Program, Uygulama ve Kütüphaneler

Araçlar başlangıçta zorunlu standart olarak değil, önerilen çalışma seti olarak ele alınır. Her program Stage başında toplu kurulmaz; ilgili Story’ye gelindiğinde kurulur.

| Araç | Kullanım amacı | Kullanılacağı işler | Beklenen çıktı / not |
|---|---|---|---|
| **Git + GitHub** | Kod, SQL, script, test ve dokümantasyon sürümleme; Pull Request üzerinden review | Tüm Stage | Story bazlı branch, commit, PR ve reviewer onayı |
| **GitHub Projects** | Board, WIP ve Story takibi | Tüm Stage | Ready / Yapılıyor / İncelemede / Bitti görünümü |
| **GitHub Discussions veya mevcut sohbet** | Asenkron karar, check-in, bırakma ve kapanış kayıtları | Tüm Stage | Kararların ve devirlerin yazılı izi |
| **Visual Studio Code** | Python, SQL, JSON, Markdown ve yapılandırma düzenleme | Tüm Stage | Ortak, hafif geliştirme ortamı |
| **Python + sanal ortam** | Veri çekme, geometri, API, CV ve ML scriptleri | Stage 1–2 | Tekrar üretilebilir scriptler ve requirements dosyası |
| **Jupyter Notebook** | Keşif, formül denemesi ve model analizi | Geometri, POS, CV, DBSCAN | Keşif notu; nihai üretim scriptinin yerine geçmez |
| **PostgreSQL** | Park, kapasite, geri bildirim ve güven verilerinin saklanması | Stage 1–2 | Şema ve migration SQL dosyaları |
| **PostGIS** | Buffer, kesişim, mekânsal sorgu ve segment işlemleri | Stage 1–2 | Mekânsal tablolar, indexler ve test sorguları |
| **pgAdmin veya DBeaver** | Veritabanını görsel inceleme ve SQL çalıştırma | Stage 1–2 | Şema ve sorgu kontrolü; ikisinden biri yeterli |
| **QGIS** | Koordinat, poligon, segment ve hotspot sonuçlarını harita üzerinde kontrol etme | Stage 1–2 | Görsel doğrulama ekran görüntüleri |
| **Excel, LibreOffice Calc veya Google Sheets** | Saha envanterinin ham biçimde toplanması | E1-S1 | `park_envanteri_raw.xlsx` |
| **OpenStreetMap + Overpass Turbo** | `highway` ve `parking:lane` verilerini sorgulama ve ön inceleme | E1-S3 | OSM ham verisi ve sorgu kaydı |
| **GeoPandas, Shapely, pyproj** | Geometri işleme, 50 metrelik segmentlere ayırma ve koordinat dönüşümü | E1-S3 | Segment ve kapasite çıktıları |
| **Figma** | Karanlık tema ve sürücü arayüzü wireframe/prototipi | E2-S2 | `dark_theme_wireframes_v1.fig` |
| **Android Studio + Kotlin** | Android arayüzü, APK üretimi ve cihaz/emülatör testi | E2-S2, E2-S5 | Test APK’sı ve `zenpark_mvp_v1.0.apk` |
| **FastAPI** | POS/rota hesaplarını mobil uygulamanın kullanabileceği API hâline getirme | E2-S1 ve sonrası | Versiyonlanmış API ve örnek istek/yanıtlar |
| **OpenCV + Python ML kütüphaneleri** | Görüntü işleme, OCR/nesne tespiti ve kapasite doğrulama desteği | E1-S5 | Model scripti, kanıt görselleri ve hata analizi |
| **scikit-learn** | Doluluk profilleri, POS v2 ve DBSCAN çalışmaları | E2-S4 | Model dosyası, parametreler ve değerlendirme raporu |
| **pytest** | Formül, veri dönüşümü, API ve sınır durumu testleri | Stage 1–2 | Otomatik test sonuçları |
| **GitHub Actions** | Pull Request üzerinde temel testleri otomatik çalıştırma | İlk testler oluştuktan sonra | Başarılı/başarısız CI kontrolü |

### Araç kullanım ilkeleri

- Aynı işi yapan iki aracı zorunlu tutma; örneğin pgAdmin veya DBeaver’dan biri seçilir.
- Notebook’taki keşif kodu, kabul edilen çıktı için okunabilir `.py` scriptine dönüştürülür.
- API anahtarı, veritabanı parolası ve kişisel konum verisi GitHub’a yüklenmez.
- Büyük ham veri ve model dosyalarının nerede saklanacağı ilgili Story’de belirtilir.
- Reviewer, yalnızca ekran görüntüsüne değil, mümkünse çalıştırma adımlarına ve örnek girdi/çıktıya bakar.

---

## 4. Önerilen Repository Yapısı

```text
zenpark/
├── README.md
├── .gitignore
├── requirements.txt
├── docs/
│   ├── stage-1-acilis.md
│   ├── stage-1-kapanis.md
│   ├── stage-2-acilis.md
│   ├── stage-2-kapanis.md
│   ├── veri-sozlugu.md
│   └── karar-kayitlari.md
├── data/
│   ├── raw/
│   ├── processed/
│   └── samples/
├── sql/
│   ├── veritabani_tablo_semasi_v1.sql
│   ├── postgis_buffer_poligonlari.sql
│   ├── timestamp_entegre_db.sql
│   └── guncellenmis_kesin_kapasiteler.sql
├── scripts/
│   ├── osm_veri_cekme_scripti.py
│   ├── geometrik_dilimleme_algoritmasi.py
│   ├── cv_dogrulama_modeli.py
│   ├── pos_v1_skor_hesaplayici.py
│   ├── map_matching_ve_geofence.py
│   └── dbscan_clustering_modeli.py
├── outputs/
│   ├── sandbox_koordinat_sinirlari.json
│   ├── park_kapasite_atama.json
│   ├── probabilistic_routing_api.json
│   └── model-degerlendirme/
├── mobile/
├── tests/
└── evidence/
    ├── stage-1/
    └── stage-2/
```

Dosya adları, önceki ZenPark çıktılarıyla izlenebilirliği korumak için kullanılmıştır. Klasör yapısı ilk Story’de oluşturulur; sonraki Story’lerde ihtiyaca göre genişletilir.

---

## 5. Board ve WIP Limitleri

| Kolon | WIP limiti | Giriş koşulu | Çıkış koşulu |
|---|---:|---|---|
| **Aday Havuzu** | Aktif WIP dışı | Fikir, hata veya kapsam değişikliği kısaca yazılmış. | İlgili Stage Goal’una hizmet ettiği ve kapsam değişikliği gerektiği iki kişi tarafından yazılı onaylanmış. |
| **Bu Aşama (Ready)** | **En fazla 8** | Story Goal ile ilişkili; sahibi, reviewer’ı, çıktısı, kabul kontrolü ve bağımlılık durumu belli. Stage açılışında beş ana Story bulunur. | Sahip işi çekmeye hazır; Yapılıyor ve kişi başı WIP sınırı uygun. |
| **Yapılıyor** | **Toplam en fazla 2; kişi başı 1** | Tek sahip işi üzerine almış; sıradaki somut adım belli. | Çıktı üretilmiş, öz kontrol yapılmış, test/örnek kanıtı eklenmiş ve review istenmiş. |
| **İncelemede** | **En fazla 2** | İncelenebilir çıktı ve kanıt mevcut; reviewer işi yapmayan diğer kişi. | `ONAY` ile Bitti’ye veya somut `DEĞİŞİKLİK` notuyla Yapılıyor’a geçiş. |
| **Bitti** | WIP yok | Reviewer onayı, kabul kontrolü ve kanıtın tamamı mevcut. | Stage kapanış kontrolünde Goal kanıtına dâhil edilmiş. |

### Geçiş kuralları

1. Önce bekleyen review, sonra mevcut Story, en son yeni Story ele alınır.
2. Ready’deki üç ek kapasite, keyfi yeni özellikler için değil; Goal için zorunlu alt işler ve hatalar içindir.
3. `Blocked` ayrı kolon değildir. Kart bulunduğu kolonda `BLOCKED` bayrağı alır ve WIP hesabında kalır.
4. Review’daki Story’ye `DEĞİŞİKLİK` verilirse kart Yapılıyor’a döner; reviewer işi sessizce devralmaz.
5. Stage kapsamı kilitlidir. Yeni öneri doğrudan Aday Havuzu’na yazılır.
6. Goal veya zorunlu Story kapsamı değişecekse Stage duraklatılır ve iki kişinin yazılı onayıyla yeniden açılış yapılır.
7. Beş Story dışındaki bir iş Goal için zorunluysa iki kişi onayıyla mevcut Story’nin alt işi olarak eklenir; Ready sınırı aşılmaz.

---

## 6. Story Hazırlık ve Bitiş Standardı

### Story’ye başlamadan önce — DoR

- [ ] Story’nin Stage Goal ile ilişkisi açık.
- [ ] Tek sahip ve diğer kişiden oluşan reviewer belli.
- [ ] Somut çıktı ve dosya/klasör adı yazılmış.
- [ ] En az bir başarılı durum ve bir hata/sınır durumu için kabul kontrolü var.
- [ ] Gerekli önceki Story veya dış veri hazır.
- [ ] Kullanılacak veri varsa kaynağı, zamanı ve doğrulama durumu belli.
- [ ] Örnek girdi veya test verisi tanımlanmış.
- [ ] Efor aralığı ve ortalama efor yazılmış.

### Story’yi Bitti saymadan önce — DoD

- [ ] Kabul kontrollerinin tamamı sağlanmış.
- [ ] Çıktı reviewer tarafından açılabilmiş veya çalıştırılabilmiş.
- [ ] En az bir başarılı durum ve bir hata/sınır durumu kontrol edilmiş.
- [ ] Kanıt `evidence/` altında veya ilgili PR/sohbet mesajında bağlantılanmış.
- [ ] Çalıştırma komutu ve gerekli bağımlılıklar README veya Story notunda yazılmış.
- [ ] Veri/model çıktısında kaynak, sürüm ve doğrulama durumu belirtilmiş.
- [ ] Goal’u bozan açık hata bulunmuyor.
- [ ] Reviewer’dan açık `ONAY` alınmış.

---

## 7. Veri ve Model Doğrulama Durumları

`estimated`, `observed`, `candidate` ve `verified` durumları birbirinin yerine kullanılmaz.

| Durum | Anlamı |
|---|---|
| **estimated** | Formül, geometri veya model tarafından üretilmiş tahmin. |
| **observed** | Saha, kullanıcı geri bildirimi veya başka bir gözlemle kaydedilmiş; henüz doğrulanmamış veri. |
| **candidate** | CV, DBSCAN veya başka bir algoritmanın doğrulama bekleyen aday sonucu. |
| **verified** | Tanımlı kanıt ve reviewer/insan kontrolü üzerinden geçmiş kayıt. |

### Değişmez kurallar

- Geometrik kapasite otomatik olarak `verified` olmaz.
- CV modelinin bulduğu araç veya çizgi sayısı tek başına “kesin kapasite” sayılmaz.
- DBSCAN hotspot’u veya yeni park alanı otomatik olarak doğrulanmış harita gerçeği olmaz.
- Kullanıcı geri bildirimi, doğrulanmış kapasitenin üzerine doğrudan yazılmaz.
- Her doğrulanmış kayıtta kaynak, gözlem/doğrulama zamanı ve kanıt referansı bulunur.
- Ham GPS izleri ve kişisel veriler public repository’ye yüklenmez.

---

## 8. Efor Tahmini Nasıl Kullanılır?

Aşağıdaki değerler:

- **Kişi-saat cinsinden toplam ekip eforudur.**
- Öğrenme, kurulum, geliştirme, test, dokümantasyon ve review eforunu kapsar.
- Review bekleme, sınav, ders, seyahat ve dış servis bekleme süresini kapsamaz.
- Taahhüt veya son teslim süresi değildir.
- “Ortalama”, verilen aralığın yaklaşık orta noktasıdır; kesin süre vaadi değildir.

Örnek: `12–18 / ortalama 15 kişi-saat`, iki kişinin toplam yaklaşık 15 saatlik ortak eforunu ifade eder; işin takvimde ne kadar açık kalacağını belirlemez.

Bir Story tamamlandığında gerçekleşen efor ve sapma nedeni kısaca not edilir. Sonraki Story’nin tahmini bu nota göre güncellenir; geçmiş performans sınav veya düşük kapasite nedeniyle cezalandırma ölçütü yapılmaz.

---

# 9. Epic 1 / Stage 1 — Doğrulanabilir Park Verisi ve Mekânsal Temel

## Stage Goal

Pilot bölgedeki park envanterini ve OSM tabanlı geometrik kapasite tahminini; veri durumları ayrılmış, tekrar çalıştırılabilir ve reviewer tarafından doğrulanabilir bir PostGIS/JSON veri zincirinde birleştirmek.

## Efor özeti

| Story | İş | Efor aralığı | Ortalama |
|---|---|---:|---:|
| E1-S1 | Pilot envanter ve çekirdek şema | 12–18 kişi-saat | 15 |
| E1-S2 | PostGIS, tolerans poligonları ve zaman damgası | 12–18 kişi-saat | 15 |
| E1-S3 | OSM verisi ve geometrik kapasite motoru | 16–24 kişi-saat | 20 |
| E1-S4 | Standart JSON ve statik başlangıç kapasitesi | 8–12 kişi-saat | 10 |
| E1-S5 | Görüntüyle doğrulama ve temel sertleştirme | 20–30 kişi-saat | 25 |
| **Toplam** |  | **68–102 kişi-saat** | **85 kişi-saat** |

## Bağımlılık sırası

```text
E1-S1 → E1-S2 → E1-S3 → E1-S4 → E1-S5
```

UI veya dokümantasyon gibi bağımsız hazırlıklar paralel yürütülebilir; ancak kişi başı tek Yapılıyor Story kuralı korunur.

---

## E1-S1 — Pilot Envanter ve Çekirdek Şema

**Amaç:** Mekânsal hesaplamaların kullanacağı ilk veri kaynağını ve ortak alan sözlüğünü oluşturmak.

**Ana araçlar:** Excel/Sheets, PostgreSQL, VS Code, GitHub.

### Yapılacaklar

1. Pilot bölgenin sınırlarını ve koordinatlarını belirle.
2. PostgreSQL tablolarını ve alan tiplerini oluştur.
3. `Yol Tipi` alanını ekle; örnek değerlerin nasıl kullanılacağını veri sözlüğüne yaz.
4. `Ödeme Tipi` alanını ekle; `Ücretsiz`, `İSPARK` gibi değerlerin anlamını netleştir.
5. Saha envanterinde şu alanları topla:
   - Enlem/boylam.
   - Tahmini kapasite.
   - Engelli kontenjanı.
   - Araç tipi kısıtı: SUV/Binek.
6. Her kayda kaynak ve veri toplama zamanı ekle.
7. Boş, geçersiz veya pilot bölge dışında kalan kayıtları işaretle.
8. Şema ile Excel sütunları arasında eşleştirme tablosu oluştur.

### Çıktılar

- `sandbox_koordinat_sinirlari.json`
- `veritabani_tablo_semasi_v1.sql`
- `park_envanteri_raw.xlsx`
- `docs/veri-sozlugu.md`

### Kabul kontrolleri

- Şema SQL’i boş bir veritabanında çalıştırılabiliyor.
- JSON geçerli biçimde parse edilebiliyor.
- Excel’deki zorunlu sütunlar şema ve veri sözlüğüyle eşleşiyor.
- Koordinatı veya zorunlu alanı eksik kayıtlar sessizce silinmiyor; hatalı olarak işaretleniyor.
- Reviewer örnek bir envanter kaydını JSON sınırı ve veritabanı alanıyla ilişkilendirebiliyor.

---

## E1-S2 — PostGIS, Tolerans Poligonları ve Zaman Damgası

**Amaç:** GPS sapmalarını ve park noktası–yol ilişkisini test edilebilir mekânsal sorgularla ele almak.

**Ana araçlar:** PostgreSQL, PostGIS, pgAdmin/DBeaver, QGIS, SQL testleri.

### Yapılacaklar

1. PostGIS eklentisini kur ve migration adımlarını belgele.
2. Park noktaları için 2–3 metrelik buffer poligonları üret.
3. Nokta–poligon intersection sorgularını yaz.
4. Koordinat referans sistemini, birimleri ve dönüşüm kurallarını dokümante et.
5. Kayıtlara timestamp alanları ekle.
6. Zaman dilimi yaklaşımını netleştir; aynı örnek kaydın farklı ortamlarda farklı anlam kazanmasını önle.
7. QGIS üzerinde nokta, buffer ve kesişim sonuçlarını görsel kontrol et.
8. Sık kullanılan mekânsal alanlar için gerekli indexleri değerlendir.

### Çıktılar

- `postgis_buffer_poligonlari.sql`
- `timestamp_entegre_db.sql`
- Örnek intersection sorguları.
- QGIS kontrol görüntüsü veya kısa doğrulama notu.

### Kabul kontrolleri

- Migration adımları reviewer tarafından tekrar çalıştırılabiliyor.
- Örnek nokta buffer içinde ve dışında olacak şekilde test ediliyor.
- 2–3 metre toleransın birimi ve uygulandığı geometri açık.
- Timestamp’in yazılması ve okunması örnek kayıtla doğrulanıyor.
- Görsel kontrol, sayısal sorgu sonucuyla çelişmiyor.

---

## E1-S3 — OSM Verisi ve Geometrik Kapasite Motoru

**Amaç:** Pilot alan dışına ölçeklenebilecek kapasite tahmininin ilk tekrar üretilebilir sürümünü oluşturmak.

**Ana araçlar:** Python, Jupyter, Overpass Turbo, OSM, GeoPandas, Shapely, pyproj, pytest.

### Yapılacaklar

1. OSM’den `highway` ve `parking:lane` etiketlerini içeren veriyi çek.
2. Ham OSM verisini dönüştürülmüş veriden ayrı sakla.
3. Yol geometrilerini metre hesabına uygun biçimde işle.
4. Yolları 50 metrelik segmentlere ayır; son kısa segmentin davranışını tanımla.
5. Şu formülü koda aktar:

   `Kapasite = (Yol Uzunluğu − Buffer) / (Araç Boyu + Boşluk)`

6. Formüldeki bütün uzunlukları aynı birime getir.
7. Sıfır veya negatif uzunluk, geçersiz geometri, mükerrer segment ve aşırı kapasite gibi sınır durumlarını ele al.
8. Her segmente kaynak yol ve geometri referansı ekle.
9. Örnek ve elle hesaplanmış test vakalarıyla formülü doğrula.

### Çıktılar

- `osm_veri_cekme_scripti.py`
- `geometrik_dilimleme_algoritmasi.py`
- Örnek segment/kapasite çıktısı.
- Formül ve segment testleri.

### Kabul kontrolleri

- Aynı ham veri ve parametrelerle yeniden çalıştırıldığında aynı sonuç üretiliyor.
- 50 metrelik segment kuralı ve kısa kalan son parça açıklanmış.
- Formül birim testleri geçiyor.
- Negatif kapasite veya sıfıra bölme kontrolsüz biçimde sonuca yazılmıyor.
- Sonuçlar `estimated` durumunda kalıyor.
- Reviewer en az bir segmenti örnek girdi üzerinden bağımsız kontrol edebiliyor.

---

## E1-S4 — Standart JSON ve Statik Başlangıç Kapasitesi

**Amaç:** Park ve kapasite verilerini mobil/API tarafının kullanabileceği ortak bir yapıya dönüştürmek.

**Ana araçlar:** Python, JSON Schema veya şema doğrulama scripti, PostgreSQL/PostGIS.

### Yapılacaklar

1. Her park kaydına benzersiz ID ata.
2. JSON alanlarını ve veri tiplerini tanımla.
3. Geometri, kapasite, kaynak, timestamp ve doğrulama durumunu kayda ekle.
4. Geometrik kapasiteleri `estimated` olarak aktar.
5. Mükerrer ID ve eksik referans kontrolleri yap.
6. Statik başlangıç kapasitesini harita/API tarafının okuyabileceği çıktıya dönüştür.

### Çıktılar

- `park_kapasite_atama.json`
- JSON şeması veya doğrulama scripti.
- Hatalı kayıt raporu.

### Kabul kontrolleri

- Tüm kayıt ID’leri benzersiz.
- Her tahmini kapasite kaynak segmentiyle eşleştirilebiliyor.
- Eksik veya hatalı kayıtlar sessizce atlanmıyor.
- JSON doğrulaması başarılı.
- Hiçbir geometrik tahmin `verified` olarak işaretlenmemiş.

---

## E1-S5 — Görüntüyle Doğrulama ve Temel Sertleştirme

**Amaç:** Tahmini kapasiteyi görsel kanıtla karşılaştırmak ve Stage 1 kodunu tekrar çalıştırılabilir, anlaşılır hâle getirmek.

**Ana araçlar:** Python, OpenCV/uygun görüntü işleme kütüphaneleri, QGIS, PostgreSQL/PostGIS, pytest.

### Yapılacaklar

1. Kullanılacak uydu/hava görüntüsünün kaynağını ve kullanım koşullarını kaydet.
2. Görüntü–koordinat eşleştirmesini doğrula.
3. OCR/nesne tespiti veya kontrollü görsel inceleme için örnek veri seti oluştur.
4. Model önerilerini `candidate` olarak sakla.
5. Model çıktısını görsel kanıt ve koordinatla birlikte incele.
6. Reviewer/insan kontrolü geçmeyen kapasiteyi `verified` yapma.
7. Yanlış pozitif ve yanlış negatif örneklerini kaydet.
8. Yavaş PostGIS sorgularını ve tekrarlanan/spagetti kod bölümlerini belirle.
9. Aynı örnek veri üzerinde sertleştirme öncesi/sonrası ölçüm yap.
10. Kalan sınırlamaları ve model hata örneklerini dokümante et.

### Çıktılar

- `cv_dogrulama_modeli.py`
- `guncellenmis_kesin_kapasiteler.sql`
- Optimize edilmiş Stage 1 kod yapısı.
- Model/görsel doğrulama raporu.
- Önce/sonra sorgu veya çalışma ölçümü.

### Kabul kontrolleri

- Her `verified` kapasitenin görsel veya kontrollü doğrulama kanıtı var.
- Model güveni ile gerçek doğruluk birbirinden ayrı raporlanıyor.
- Örnek veri üzerinde mevcut testler sertleştirme sonrasında da geçiyor.
- Optimizasyon iddiası ölçümle destekleniyor.
- Model veya script hatası durumunda önceki geçerli veri ezilmiyor.
- Reviewer örnek bir tahmini, candidate kaydını ve verified kaydını uçtan uca izleyebiliyor.

---

## Stage 1 Kapanış Kriterleri

Stage 1 yalnızca aşağıdaki koşulların tamamı sağlandığında kapanır:

- [ ] E1-S1–E1-S5 Story’lerinin tamamı `Bitti`.
- [ ] Beş Story’nin reviewer onayı mevcut.
- [ ] Pilot envanterden OSM/geometri hesabına, JSON’a ve kapasite doğrulamasına uzanan bütünleşik demo kanıtı var.
- [ ] Aynı örnek veriyle temel scriptlerin yeniden çalıştırılması belgelenmiş.
- [ ] `estimated`, `observed`, `candidate` ve `verified` ayrımı çıktılarda görülebiliyor.
- [ ] Goal’u bozan açık hata veya çözülmemiş blokaj yok.
- [ ] Bütün çıktılar repository veya tanımlı artifact konumunda erişilebilir.
- [ ] Stage 1 kapanış özeti yazılmış ve iki kişi tarafından asenkron onaylanmış.
- [ ] Goal dışı iyileştirmeler Aday Havuzu’na alınmış; açık Story Stage 2’ye taşınmamış.

---

# 10. Epic 2 / Stage 2 — Olasılıksal Yönlendirme ve MVP Kapanışı

## Stage Goal

Stage 1’in doğrulanabilir veri temelini kullanarak; park olasılığına dayalı rota, sürücü geri bildirimi, konum/pil iyileştirmeleri, zaman bazlı tahmin ve kontrollü keşif yeteneklerini çalışan bir Android MVP’de birleştirmek.

## Efor özeti

| Story | İş | Efor aralığı | Ortalama |
|---|---|---:|---:|
| E2-S1 | POS v1 ve olasılıksal rota | 18–28 kişi-saat | 23 |
| E2-S2 | Karanlık tema, hızlı yönlendirme ve hata bildirimi | 16–24 kişi-saat | 20 |
| E2-S3 | Map Matching ve Geofencing | 14–22 kişi-saat | 18 |
| E2-S4 | POS v2, zaman filtresi ve DBSCAN keşfi | 24–36 kişi-saat | 30 |
| E2-S5 | Güven skoru, niş filtreler ve MVP kapanışı | 20–30 kişi-saat | 25 |
| **Toplam** |  | **92–140 kişi-saat** | **116 kişi-saat** |

**İki Stage toplamı:** 160–242 kişi-saat; yaklaşık ortalama **201 kişi-saat**.

---

## E2-S1 — POS v1 ve Olasılıksal Rota

**Amaç:** En kısa rota yerine park bulunabilirliğini de dikkate alan ilk yönlendirme sürümünü üretmek.

**Ana araçlar:** Python, FastAPI, PostgreSQL/PostGIS, pytest, Jupyter.

### Yapılacaklar

1. Trafik verisinin kaynağını, zamanını ve kullanım koşullarını kaydet.
2. POS v1 için girdi, katsayı ve çıktı alanlarını tanımla.
3. Park olasılığı ile tahmini zaman kaybı arasındaki ilişkiyi ilk sürüm olarak modelle.
4. Rota değerlendirmesinde şu yaklaşımı uygula:

   `Zaman + (1 / Park Olasılığı)`

5. Olasılığın sıfır, negatif, birden büyük veya eksik olduğu durumları kontrol et.
6. Formülü çıplak bırakmak yerine API sözleşmesinde birim ve alan açıklamalarını yaz.
7. Örnek başlangıç/hedef noktalarıyla alternatif rotaları karşılaştır.
8. Kalibrasyon parametrelerini ve sonuçlarını sürümle.
9. API hata durumlarını ve fallback davranışını test et.

### Çıktılar

- `pos_v1_skor_hesaplayici.py`
- `probabilistic_routing_api.json`
- `kalibre_edilmis_algoritma_v1`
- API örnek istek/yanıtları ve testleri.

### Kabul kontrolleri

- Aynı girdi ve parametrelerle tekrarlanabilir skor/rota üretiliyor.
- Olasılık kaynaklı sıfıra bölme veya kontrolsüz sonsuz değer oluşmuyor.
- Rota çıktısında zaman ve park olasılığının etkisi izlenebiliyor.
- Veri yoksa sistem davranışı tanımlı.
- Reviewer örnek bir istek gönderip yanıtı doğrulayabiliyor.

---

## E2-S2 — Karanlık Tema, Hızlı Yönlendirme ve Hata Bildirimi

**Amaç:** Sürücünün bilişsel yükünü azaltan ilk kullanılabilir mobil akışı oluşturmak.

**Ana araçlar:** Figma, Android Studio, Kotlin, emulator/fiziksel Android cihaz, GitHub.

### Yapılacaklar

1. Binaları geri plana alan, yollara odaklanan karanlık tema wireframe’lerini hazırla.
2. Ana ekran, rota sonucu, yükleniyor, boş sonuç ve hata durumlarını tasarla.
3. “Beni En Yakına Götür” butonunu ekle.
4. Butonu en yüksek olasılıklı uygun sokağa yönlendirme akışına bağla.
5. “Burası dolu değil boş” geri bildirim butonunu ekle.
6. Geri bildirime konum, zaman, kaynak ve doğrulama durumu ekle.
7. Geri bildirimi doğrudan verified kapasiteye dönüştürme.
8. GPS izni kapalı, API hatası ve çevrimdışı durumlarını ele al.
9. Test APK’sı üret.

### Çıktılar

- `dark_theme_wireframes_v1.fig`
- `quick_wins_ui_guncellemesi.apk`
- Geri bildirim veri kaydı ve örnek API/çıktı.
- Mobil test kanıtları.

### Kabul kontrolleri

- Reviewer APK’yı kurup örnek senaryoyu çalıştırabiliyor.
- “Beni En Yakına Götür” akışında seçilen sokağın gerekçesi izlenebiliyor.
- Geri bildirim kaydı oluşuyor ve `observed` olarak ayrılıyor.
- Hata ve boş sonuç ekranları çökme yaratmıyor.
- Kullanıcıya tahmini veri kesin gerçekmiş gibi sunuluyor.

---

## E2-S3 — Map Matching ve Geofencing

**Amaç:** GPS sapmasını azaltmak ve konum takibini hedefe yaklaşma davranışıyla sınırlayan ilk yapıyı kurmak.

**Ana araçlar:** Python, GeoPandas/Shapely veya uygun harita kütüphaneleri, Android konum servisleri, QGIS.

### Yapılacaklar

1. Örnek GPS izlerini ve beklenen yol eşleşmelerini hazırla.
2. GPS noktasını en yakın uygun yola oturtan Map Matching akışını geliştir.
3. Yalnızca geometrik yakınlığa güvenmek yerine yol bağlantısı ve iz sürekliliğini değerlendir.
4. Hatalı veya düşük doğruluklu GPS noktalarının davranışını tanımla.
5. Hedefe yaklaşınca uyanma için Geofence akışını kur.
6. İzinler, konum servisinin kapalı olması ve hedefin dışından başlama durumlarını test et.
7. Aynı test senaryosunda konum güncelleme ve pil davranışını karşılaştırmalı ölç.

### Çıktılar

- `map_matching_ve_geofence.py`
- Örnek GPS izi ve eşleştirilmiş çıktı.
- Geofence test senaryoları.
- Pil/konum ölçüm notu.

### Kabul kontrolleri

- Örnek GPS izi beklenen yola oturuyor.
- Sapmalı veya geçersiz nokta kontrollü biçimde ele alınıyor.
- Geofence hedefe yaklaşma olayını test ortamında tetikliyor.
- Pil/konum iddiası aynı senaryodaki ölçümle destekleniyor.
- Ham kişisel GPS verisi public repository’de bulunmuyor.

---

## E2-S4 — POS v2, Zaman Filtresi ve DBSCAN Keşfi

**Amaç:** Geçmiş doluluk örüntülerini gelecekteki varış zamanına taşımak ve kullanıcı GPS izlerinden doğrulama bekleyen park adayları üretmek.

**Ana araçlar:** Python, scikit-learn, Jupyter, PostgreSQL/PostGIS, QGIS, pytest.

> Bu Story büyük olduğu için Goal değiştirmeden alt işlere bölünebilir. Alt işler ayrı Story sahipliği ve WIP kurallarına tabi olur.

### Yapılacaklar

1. Geçmiş verinin kaynak, zaman aralığı ve eksiklerini raporla.
2. Tipik haftalık doluluk profilleri oluştur.
3. Eğitim ve değerlendirme verisini birbirinden ayır.
4. POS v2 modelini eğit ve `pos_v2_ml_model.pkl` olarak sürümle.
5. Arayüze “Şu an değil, daha sonra orada olacağım” zaman filtresi ekle.
6. Kullanıcının seçtiği zamanı model girdisine dönüştür.
7. GPS izinde 15 dakikadan uzun sabit kalmayı park eylemi adayı olarak işaretle.
8. DBSCAN parametrelerini ve sonuçlarını kaydet.
9. Hotspot ve yeni park alanı sonuçlarını `candidate` olarak üret.
10. Candidate kayıtlara reviewer/insan kontrolü olmadan `verified` statüsü verme.
11. Veri azlığı, GPS sapması ve seyrek hotspot durumlarını test et.

### Çıktılar

- `pos_v2_ml_model.pkl`
- `dbscan_clustering_modeli.py`
- Zaman filtreli tahmin çıktısı.
- Model değerlendirme ve veri sınırlamaları notu.
- Candidate hotspot/aday park alanı kayıtları.

### Kabul kontrolleri

- Reviewer seçtiği ileri bir zaman için tahmin alabiliyor.
- Modelin eğitim verisi, parametreleri ve değerlendirme sonucu izlenebiliyor.
- 15 dakikalık dwell-time kuralı örnek GPS iziyle test ediliyor.
- DBSCAN sonucu doğrudan doğrulanmış park alanına dönüşmüyor.
- Yetersiz veri durumunda model veya hotspot sonucu üretmeme davranışı tanımlı.
- Candidate kayıtların kaynak ve model sürümü saklanıyor.

---

## E2-S5 — Güven Skoru, Niş Filtreler ve MVP Kapanışı

**Amaç:** Kullanıcı geri bildirimlerinin güvenilirliğini yönetmek, son sürücü filtrelerini eklemek ve MVP’yi bütünleşik kabul testinden geçirmek.

**Ana araçlar:** Android Studio, Kotlin, FastAPI, PostgreSQL/PostGIS, pytest, GitHub Actions/GitHub Releases.

### Yapılacaklar

1. Güven skoru için girdi ve hesaplama yöntemini dokümante et.
2. Doğru/yanlış geri bildirimlerin skoru nasıl değiştireceğini tanımla.
3. Yeni kullanıcının başlangıç güven durumunu ve aşırı etkiyi sınırlayan kuralları belirle.
4. Gölge alan filtresini ekle.
5. Elektrikli araç şarj istasyonu filtresini ekle.
6. Filtrelerin rota ve park sonucu üzerindeki etkisini test et.
7. Bilinen arayüz hatalarını Story kapsamındaki kabul akışlarına göre kapat.
8. POS, Map Matching, Geofence, geri bildirim ve zaman filtresi arasında uçtan uca regresyon kontrolü yap.
9. Release notes, bilinen sınırlamalar ve geri alma adımlarını yaz.
10. Final APK’yı üret ve reviewer testinden geçir.

### Çıktılar

- `zenpark_mvp_v1.0.apk`
- Güven skoru veri modeli ve hesaplama notu.
- Gölge alan/şarj filtresi testleri.
- MVP release notes ve bilinen sınırlamalar.
- Uçtan uca kapanış kanıtı.

### Kabul kontrolleri

- Reviewer APK’yı kurup temel sürücü akışını çalıştırabiliyor.
- Rota, en yakına yönlendirme, geri bildirim ve zaman filtreli tahmin birlikte çalışıyor.
- Güven skoru geri bildirimden sonra izlenebilir biçimde güncelleniyor.
- Niş filtreler sonucu anlaşılır biçimde değiştiriyor; sonuç yoksa boş durum gösteriliyor.
- Goal’u bozan bilinen hata bulunmuyor.
- APK sürümü, kaynak kod referansı ve yayın/geri alma notu eşleşiyor.

---

## Stage 2 Kapanış Kriterleri

Stage 2 yalnızca aşağıdaki koşulların tamamı sağlandığında kapanır:

- [ ] E2-S1–E2-S5 Story’lerinin tamamı `Bitti`.
- [ ] Beş Story’nin reviewer onayı mevcut.
- [ ] Final APK reviewer tarafından kurulmuş ve temel akışlar test edilmiş.
- [ ] Rota üretimi, en yakına yönlendirme, geri bildirim ve zaman filtreli tahmin bütünleşik biçimde çalışıyor.
- [ ] Model/GPS kaynaklı candidate verilerin verified’a dönüşme kuralı ihlal edilmemiş.
- [ ] Goal’u bozan açık hata, çözülmemiş blokaj veya eksik kapanış kanıtı yok.
- [ ] Bilinen sınırlamalar ve Goal dışı iyileştirmeler Aday Havuzu’na kaydedilmiş.
- [ ] Stage 2 kapanış özeti iki kişi tarafından asenkron onaylanmış.

---

# 11. Asenkron Ritüeller ve İletişim Kuralları

Toplantı zorunlu değildir. Süreç dört yazılı temasla yürütülür.

## 11.1 Stage açılışı

- Goal, beş Story, sahipler, reviewer’lar ve kapanış kanıtı sohbete yazılır.
- Diğer kişi `ONAY` veya somut değişiklik önerisi verir.
- İki onay olmadan Stage aktif olmaz.

## 11.2 Check-in

Check-in şu durumlarda yazılır:

- Anlamlı bir çıktı veya kanıt oluştuğunda.
- Çalışma bırakıldığında.
- Blokaj ortaya çıktığında.
- Review veya karar gerektiğinde.
- `mode:low-load` değiştiğinde.
- Stage kapanışına geçildiğinde.

## 11.3 Review

- Review isteyen kişi Story, çıktı ve kanıtı belirtir.
- Reviewer yeni iş çekmeden önce kabul ettiği review’u sonuçlandırır.
- Review sonucu iki biçimden biridir:

```text
ONAY: [Kontrol edilen çıktı ve kısa gerekçe]
```

```text
DEĞİŞİKLİK: [Yapılması gereken somut düzeltme]
```

- Reviewer low-load ise review taahhüdü vermez; kart İncelemede’de bekler ve Stage kapanmaz.

## 11.4 Stage kapanışı

- Story’lerin review ve kanıt durumu kontrol edilir.
- Bütünleşik Goal kanıtı incelenir.
- Açık işlerin Stage’ler arasında taşınmayacağı doğrulanır.
- Kapanış özeti yazılır.
- En fazla bir süreç iyileştirmesi seçilir; aksiyon gerekmiyorsa yeni kural üretilmez.

---

# 12. Üç Satırlık Bırakma Notu

Bir kişi çalışmayı bıraktığında, özellikle iş yarım veya devir adayıysa şu notu bırakır:

```text
Yapılan: [Tamamlanan somut kısım ve kanıt bağlantısı]
Kalan / sıradaki tek adım: [Yarım kalan iş ve ilk yapılacak hareket]
Kanıt / engel / devir: [Çalıştırma bilgisi, engel ve devir isteği]
```

Notun amacı, diğer kişinin “nerede kalmıştık?” araştırması yapmadan durumu anlayabilmesidir.

---

# 13. Sınav / Düşük Kapasite Protokolü

## Modlar

| Mod | Kural |
|---|---|
| **normal** | Board, WIP ve review kuralları normal işler. |
| **mode:low-load** | Kişi yeni Story çekmez ve yeni review taahhüdü vermez. Mevcut işini tamamlar veya bırakma notuyla bırakır. |
| **mode:mola** | Kişiden yanıt veya review beklenmez; Stage açık kalır ancak ilgili işler ilerlemez. |

## Düşük kapasite kuralları

1. Mod değişikliği sohbette açıkça yazılır; ayrıntılı ders veya sınav programı paylaşmak zorunlu değildir.
2. Low-load olan kişi isterse devam eden küçük bir işi tamamlayabilir; yeni iş çekmez.
3. Yarım Story otomatik olarak Bitti yapılmaz veya Aday Havuzu’na atılmaz.
4. Devir için bırakan kişi `DEVİR İSTEĞİ` yazar.
5. Diğer kişi ancak kendi WIP’si uygunsa ve açıkça `DEVRALDIM` yazarsa sahiplik değişir.
6. `DEVRALDIM` yoksa Story mevcut sahibinde kalır.
7. İki kişi de low-load/mola ise Stage fiilen donar; Goal veya çıkış kriterleri değiştirilmez.
8. Geri dönen kişi önce son bırakma notunu okur, sonra kabul ettiği review’a ve kendi aktif Story’sine döner.

---

# 14. Carry-over ve Stage Geçiş Kuralları

- Carry-over yalnızca **aynı Stage içinde** mümkündür.
- Yarım Story aynı Stage’de sahibinde kalabilir veya açık devirle diğer kişiye geçebilir.
- Story tamamlanmadan Stage kapanmaz; bu nedenle açık Story Stage 1’den Stage 2’ye otomatik taşınmaz.
- Goal hâlâ geçerliyse Stage açık kalır ve düşük kapasite sonrasında devam edilir.
- Goal geçersizleşmişse iki kişi Stage’i `DURDURULDU` yapar.
- Durdurulan Stage’deki açık işler Aday Havuzu’na döner.
- Yeni Stage Goal’u, kapsamı ve kapanış kanıtı yeniden yazılır.
- “Biraz kaldı” bilgisi tek başına Story’nin tamamlandığı anlamına gelmez.

---

# 15. Blokaj Yönetimi

Blokaj kartı şu formatla işaretlenir:

```text
BLOCKED: [Engel]
GEREKEN: [Karar, veri, review veya teknik katkı]
SORUMLU: [Engeli kaldıracak kişi veya dış bağımlılık]
```

Kurallar:

1. Blokajlı kart bulunduğu kolonda kalır ve WIP’de sayılır.
2. Kart sahibi, engel çözülmeden yeni Story çekmez.
3. Diğer kişi önce mevcut review ve blokaj katkısını değerlendirir.
4. Dış veri veya servis engeli varsa tahmin/gerçek ayrımı korunarak mock veya örnek veri kullanılabilir; bu veri gerçek doğrulama kanıtı sayılmaz.
5. Goal’u etkileyen blokajda kapsam sessizce küçültülmez.
6. Stage Goal artık ulaşılabilir veya anlamlı değilse Stage iki onayla durdurulup yeniden planlanır.

---

# 16. Sohbet Güncelleme Şablonu

Her check-in dört satırı geçmez:

```text
Stage / Mod: [Stage 1 | Stage 2] / [normal | mode:low-load | mode:mola]
Story / Durum: [Story ID ve kısa ad] / [Ready | Yapılıyor | İncelemede | Blocked | Bitti]
Kanıt / Sıradaki adım: [Bağlantı veya somut sonuç] / [Tek sonraki hareket]
Senden gereken: [Yok | Review | Karar | Devir | Blokaj yardımı]
```

---

# 17. Stage Kapanış Şablonu

```text
STAGE KAPANIŞI
Stage / Goal:
Sonuç: [Kapandı | Durduruldu]
Story ve review durumu:
Bütünleşik Goal kanıtı:
Veri/model doğrulama kontrolü:
Açık iş veya Goal dışı iyileştirmeler:
Sonraki Stage için iki kişinin onayı:
```

---

# 18. Hafif Süreç Ölçümleri

Takvim veya velocity baskısı olmadan yalnızca şu sinyaller izlenir:

| Sinyal | Ne gösterir? |
|---|---|
| **Bitti Story sayısı / 5** | Stage Goal’una kalan kapsamı gösterir. |
| **WIP ihlali sayısı** | İki kişilik ekibin aynı anda fazla işe dağılıp dağılmadığını gösterir. |
| **Review’dan dönen Story sayısı** | Kabul kontrollerinin veya çıktıların yeterliliğini gösterir. |
| **Blokaj nedenleri** | Veri, karar, ortam veya dış bağımlılık kaynaklı tekrarları görünür kılar. |
| **Reviewer’ın tekrar çalıştırabildiği çıktı oranı** | “Dosya var” ile “gerçekten çalışıyor” arasındaki farkı ölçer. |
| **Tahmini ve gerçekleşen efor farkı** | Sonraki Story tahminlerini iyileştirmek için kullanılır; kapasite cezası üretmez. |

---

# 19. Hafif Otomasyonlar

Otomasyonlar süreci başlatmak için ön koşul değildir; ilk testler oluştuktan sonra eklenir.

- Story branch adı: `story/E1-S1-kisa-aciklama`.
- PR başlığında Story ID bulunur.
- PR açıklamasında çıktı, test, kanıt ve bilinen sınırlama yazılır.
- GitHub’da en az bir reviewer onayı olmadan merge yapılmaz.
- `pytest` testleri oluştukça GitHub Actions’a eklenir.
- SQL/JSON/Python örnek doğrulamaları mümkün olduğunda otomatik çalıştırılır.
- Stage kapanışında ilgili commit veya sürüm etiketi oluşturulur.
- APK, model ve büyük veri artifact’lerinin konumu kapanış özetinde belirtilir.

---

# 20. Açık Kararlar

Pilot bölge ve A/B Story eşleşmeleri; resmî araç seçimleri; trafik ve uydu/hava görüntüsü kaynakları ile kullanım izinleri; POS/güven skoru formülleri ve kabul eşikleri; büyük veri/model saklama yöntemi; MVP dağıtım ve geri alma tercihi.

---
