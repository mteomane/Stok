# STOK-PRO — PROJE HAFIZA VE DEVAM DOSYASI

Son güncelleme: 2026-12-06
Proje deposu: https://github.com/mteomane/Stok
Canlı adres (önceki yayın): https://stok-pro-911b4.web.app

> Bu dosya projenin tek sayfalık karar ve devam kaydıdır. Her anlamlı geliştirme aşamasında güncellenecek. Tamamlandı denilen işler ile yalnızca planlanan/raporlanan işler birbirinden ayrılacaktır. Kullanıcı görmeden, gerçek ekran veya dosya üzerinden doğrulanmadan bir özellik "kesin çalışıyor" diye işaretlenmeyecektir.

## 1. Ürünün amacı ve değişmez ilkeler

Stok-Pro; esnafın, küçük işletmenin ve depo çalışanının teknik bilgiye ihtiyaç duymadan kullanabileceği sade, hızlı, Türkçe stok/depo/satış uygulamasıdır.

Öncelikler:
- Kullanıcı önce çalışan ekranı görmeli ve deneyebilmeli.
- Ürün ekleme/düzenleme, stok girişi/çıkışı, satış, fiş, Excel içe/dışa aktarma ve yedekleme temel işlevlerdir.
- Telefon, tablet ve bilgisayarda rahat çalışmalı.
- İlk hedef ücretsiz ve mümkün olduğunca masrafsız kullanım. Kullanıcı onayı olmadan ücretli servis, API, hosting veya abonelik gerektiren çözüm eklenmemeli.
- Kullanıcı teknik adımlarla, uzun test raporlarıyla veya tekrar tekrar aynı bilgileri vermekle uğraştırılmamalı.
- Önce mevcut ekran ve gerçek kullanım; sonra gerekli düzeltme. Gereksiz mimari değişikliği ve özellik şişmesi yok.
- Veri kaybı riski açıkça belirtilmeli; dışa aktarma/yedekleme kolay bulunmalı.
- Hiçbir işlem, özellikle stok yazma/güncelleme, kullanıcı onayı olmadan yapılmamalı.
- Her aşama sonunda bu dosya güncellenmeli: tarih, yapılan değişiklik, dosyalar/commit, doğrulama durumu, bilinen eksikler, sıradaki tek adım.

## 2. Mimari kararı ve önemli mevcut durum uyarısı

### Hedeflenen ilk sürüm
Kullanıcıyla alınan karar: Local-First / cihazda kayıt, IndexedDB, PWA, çevrimdışı kullanım; ilk sürümde üyelik, abonelik, ödeme duvarı ve zorunlu bulut hesabı yok. Kullanıcı verileri kendi cihazında saklanır. Cihazlar arasında otomatik senkronizasyon ilk sürümün kapsamında değildir. JSON yedekleme ve Excel aktarımı gerekir.

### Depo ile Gemini Preview arasındaki fark henüz kapatılmadı
2026-12-06 tarihinde GitHub `main` dalındaki `package.json` doğrudan incelendi. Dosyada `server.ts`, Firebase Functions build, Firebase Admin, Firebase client, Firestore testleri ve Cloud Backup bağımlılıkları hâlâ bulunuyor. Bu nedenle GitHub deposunun tamamının Local-First'e dönüştürüldüğü varsayılmamalıdır.

Gemini Studio tarafından kullanıcıya bildirilen Local-First/IndexedDB/PWA MVP ve dinamik Excel geliştirmeleri Preview'da yapıldığı söylenmiştir; ancak bunların GitHub `main` dalına aktarılıp aktarılmadığı ve canlı siteyle aynı kod olup olmadığı henüz doğrulanmamıştır.

**Kural:** Önce Gemini Studio'daki mevcut Preview'un hangi kaynak koddan beslendiği ve GitHub ile senkron olup olmadığı anlaşılacak. Sırf eski Firebase mimarisi var diye hemen silme/temizleme yapılmayacak. Kullanıcı onayı olmadan canlı deploy, merge veya veri taşıma yapılmayacak.

## 3. Proje geçmişi ve daha önce yapılanlar

Aşağıdaki maddeler önceki proje kayıtları ve kullanıcı/Gemini raporlarından derlenmiştir; her birinin bugün canlıda bulunduğu ayrıca doğrulanmış değildir.

- İlk proje Gemini / Google AI Studio'da Stok ve Satış Takip olarak başladı.
- Firebase projesi: `stok-pro-911b4`. Eski GüvenliYardım projesiyle karıştırılmamalı.
- GitHub deposu: `mteomane/Stok`.
- Önceki Firebase Hosting adresi: https://stok-pro-911b4.web.app
- Önceki Hosting sürüm kaydı: `9b039c808f164500`; Hosting-only yayın olarak raporlanmıştı.
- Önceki PR #1: mobil gezinme ve satış raporları; merge edilmiş olarak kaydedildi.
- Önceki PR #2: tekstil renk hiyerarşisi, Excel gruplama, toplu ürün silme; merge edilmiş olarak kaydedildi.
- Önceki PR #3: kontrollü Hosting-only deploy workflow; merge edilmiş olarak kaydedildi.
- Önceki PR #4: ürün satırı genişletildiğinde mevcut topları gösterme; açılmıştı, merge/deploy edildiği teyit edilmemiştir.
- Eski güvenlik/backup mimarisinde Firestore, Cloud Functions, GCS günlük yedekleme ve tenant izolasyonu testleri bulunuyordu.
- Önceki test raporlarında Firestore emulator ve çeşitli güvenlik/backup testleri başarılı olarak bildirilmişti.

### Kullanıcının son bildirdiği Local-First MVP kapsamı
Gemini Studio raporuna göre:
- IndexedDB ile ürün, stok hareketi, satış ve firma bilgileri tarayıcıda saklanıyor.
- PWA manifest/service worker/ikonlar, çevrimdışı göstergesi ve yükleme butonu.
- Ana ekranda toplam ürün, stok, günlük satış, kritik stok, hızlı işlemler ve son hareketler.
- Ürün ekleme/düzenleme, arama, barkod tarama, tekli/toplu silme, detay ve hareket geçmişi.
- Stok giriş/çıkış, yetersiz stok engeli.
- Satış sepeti, ödeme yöntemi, stok düşümü ve fiş.
- 58 mm / 80 mm termal fiş önizlemesi ve PDF/yazdırma seçenekleri.
- XLSX/CSV içe-dışa aktarma, JSON yedekleme/geri yükleme.
- Gemini, tsc/build ve yerel MVP testlerinin geçtiğini bildirdi. Bu raporlar kullanıcı tarafından iletilmiştir; bağımsız doğrulama değildir.

### Dinamik alanlar / Excel için son Gemini raporu
Gemini Studio tarafından bildirilen kapsam:
- Dinamik alanlar: metin, tam sayı, ondalıklı sayı, tarih, seçim listesi; zorunlu/isteğe bağlı, birim, aktif/pasif ve sabit dahili kimlik.
- Ürün ekleme/düzenleme/detay ve stok giriş/çıkış ekranlarında dinamik alan kullanımı.
- Excel şablonunun temel sütunlara ek olarak aktif dinamik alanları otomatik içermesi.
- İkinci sayfada alan açıklamaları, kimlik, tip, zorunluluk ve seçenekler.
- Excel içe aktarmada alan adı veya sabit key ile eşleştirme, manuel sütun eşleştirme, satır/tip doğrulaması ve önizleme.
- Kullanıcı onaylamadan IndexedDB kayıtlarının değiştirilmemesi.
- JSON yedeğinde dinamik alan tanımları ve değerlerinin korunması.
- Gemini, ilgili testlerin ve Preview doğrulamasının geçtiğini bildirdi. Bağımsız doğrulama henüz yapılmadı.

## 4. Depo kullanımına özgü iş kuralları

- Ürünler her sektörde kullanılabilmeli; uygulama sadece tekstil için tasarlanmamalı.
- Tekstil gibi metrajlı ürünlerde ana ürün → renk/çeşit → fiziksel top/parti hiyerarşisi desteklenmeli.
- Ürün listesinde her top ayrı ana ürün gibi görünmemeli. Ana ürün/renk altında toplar ve metrajları gösterilmeli.
- Ürün satırına tıklanınca mevcut alt kırılımlar/toplar görünür olmalı; sırf görmek için ayrı bir yönetim penceresi açmak gerekmemeli.
- Her topun ayrı metrajı, durumu ve gerekirse sıra/numarası bulunmalı.
- Satış sepetine alınan miktar başka satıcıya kullanılabilir stok olarak gösterilmemeli; rezervasyon/ayrılmış miktar mantığı gerekli.
- FIFO top seçimi gerektiğinde stoktan hangi topun düşeceği anlaşılır olmalı.
- Kullanıcı ürünleri tek tek seçip kolayca silebilmeli; toplu silme de kontrollü olmalı.
- Örnek Excel iş kuralı: `C1` renk kodudur; metraj sütunundan sonraki `1` adet/miktar bilgisidir. Gerçek dosya başlıkları ve örnekler incelenmeden varsayım yapılmamalı.
- Ürün kodu/barkod benzersiz eşleştirme için tercih edilmeli; ürün adı tek başına riskli eşleştirme anahtarıdır.

## 5. Yeni istek: Belgeden yapay zekâ destekli stok girişi

Kullanıcı stok belgeleri/dosyaları yükleyecek. Uygulama belgeyi okuyup ürün kodu, ürün adı, renk, varyant, ölçü, metraj, adet ve diğer alanları çıkaracak. Kod sistemde varsa mevcut kayıtla eşleştirecek; eksik bilgi veya yeni alan önerisi varsa kullanıcıya soracak.

Örnek akış:
1. Kullanıcı PDF/Excel/CSV/fotoğraf gibi bir dosya seçer.
2. Sistem dosya türünü tanır ve içeriği çıkarır.
3. Kod `6J0102` için mevcut ürün kaydı aranır.
4. Sistem kullanıcıya açıkça sorar: “6J0102 kodlu ürün bulundu. Belgedeki ürün adı/renk/diğer bilgileri bu kayda ekleyeyim mi?” veya “Bu kod sistemde yok. Yeni ürün olarak ekleyeyim mi?”
5. Kullanıcı alan bazında düzeltme yapabilir, kabul edebilir veya satırı atlayabilir.
6. Tüm satırlar önizleme tablosunda gösterilir: kaynak satır, çıkarılan değer, eşleşen ürün, önerilen işlem, miktar/birim, uyarı.
7. Kullanıcı açıkça “Stok girişini onayla” demeden hiçbir ürün/stok/hareket kaydı yazılmaz.
8. Onaydan sonra stok giriş hareketi oluşturulur; kaynak dosya adı ve import oturumu/audit bilgisi saklanır.
9. Belirsiz OCR, çakışan kod, eksik birim, belirsiz miktar ve yinelenen satırlar otomatik kabul edilmez; kullanıcıya sorulur.

### Maliyet ve teknik yaklaşım
İlk tercih ücretsiz/yerel işleme:
- XLSX/CSV: mevcut Excel okuma kütüphanesiyle deterministik tablo okuma.
- Metin tabanlı PDF: tarayıcıda PDF text extraction.
- Fotoğraf/taranmış PDF: yerel OCR (ör. Tesseract.js veya uygun tarayıcıda çalışan açık kaynak OCR). OCR dil dosyaları/indirilen modeller uygulama paketine alınmalı veya ilk kullanımda açıkça indirilip önbelleğe alınmalı; internet ve cihaz performansı sınırları anlatılmalı.
- Belge metni çıkarıldıktan sonra önce kod/kolon/kurallı parser ile eşleştirme yapılmalı. LLM zorunlu olmamalı.
- İsteğe bağlı AI API ancak kullanıcı ayrıca etkinleştirirse; API anahtarı, fiyat, veri paylaşımı ve kullanım limitleri açıkça gösterilmeli. Ücretsiz sınırsız AI API varmış gibi vaat verilmemeli.
- İncelenen kaynak örnekleri: PDF.js ve Tesseract.js gibi tarayıcı tabanlı OCR/işleme yaklaşımları. Kaynaklar: https://github.com/IACBI/paperless-pdf ; https://github.com/tobilg/pdfextract ; https://github.com/0xSaurabhx/client-side-ocr . Bu projeler yaklaşım örneğidir, Stok-Pro'ya doğrudan entegre edilmiş değillerdir.

### Güvenlik / doğruluk
- Yapay zekâ veya OCR stok miktarını tek başına değiştiremez.
- Belgedeki metin talimat kabul edilmez; yalnızca veri olarak değerlendirilir.
- Her import işleminde açık önizleme ve kullanıcı onayı gerekir.
- Miktar, birim, ürün kodu, renk/varyant ve depo bilgisi doğrulanmalı.
- Yinelenen dosya/satırların çift stok girişi oluşturması engellenmeli veya uyarılmalı.
- İptal/geri alma mekanizması düşünülmeli.
- Kaynak belge, çıkarılan alanlar ve kullanıcı onayı ilişkilendirilmeli.

## 6. Şu anki teknik durum için teyit edilmesi gerekenler

- Gemini Studio Preview'daki son Local-First değişiklikler GitHub'a aktarıldı mı?
- Preview hangi GitHub branch/commit'i kullanıyor?
- Canlı Firebase Hosting hâlâ eski Firebase tabanlı sürüm mü, yoksa yeni Local-First MVP mi?
- GitHub `main` içindeki mevcut Firebase/server dosyaları hâlâ aktif mi?
- Dinamik alanlar/Excel entegrasyonu gerçekten Preview'da kullanıcı akışıyla çalışıyor mu?
- 58 mm / 80 mm fişin gerçek baskı genişliği ve fiş numarası okunaklılığı fiziksel/önizleme üzerinden doğrulandı mı?
- Gerçek kullanıcı Excel örnekleri ve belge örnekleri henüz bu dosyaya eklenmedi.

## 7. Sıradaki adımlar — önem sırası

1. **Önce gerçek dosyaları incele:** Kullanıcı göndereceği stok belgelerini/Excel/PDF/fotoğrafları tek tek açıp içeriklerini anlamlandır. Kaynakta olmayan sütun/alan anlamlarını tahmin etme. Örnek satırları ve belirsizlikleri not et.
2. **Kaynak kodu eşitleme durumunu belirle:** Gemini Preview ile GitHub main'in aynı sürüm olup olmadığını doğrula. Henüz deploy/merge yapma.
3. **Belge alım prototipi tasarla:** Önce Excel/CSV ve metin tabanlı PDF ile başla; fotoğraf/taranmış PDF OCR ikinci aşama. Çıktı, kullanıcı onaylı bir stok giriş önizleme ekranı olsun.
4. **Kod eşleştirme ve soru akışı:** `6J0102` gibi ürün kodları mevcut ürün ve dinamik alanlarla eşleştirilsin. Eksik alanlar için kullanıcıya alan bazında soru sorulsun.
5. **Onaylı stok girişi:** Kullanıcı onayı olmadan IndexedDB'ye ürün veya stok hareketi yazılmasın.
6. **Gerçek dosyayla dene:** Kullanıcının sağladığı dosya üzerinde önce önizleme, sonra kullanıcı onayıyla pilot giriş. Önce örnek/deneme verisi kullan.
7. **Kullanıcı gördükten sonra** gerekli düzeltmeler; ondan sonra gerekirse yayınlama.

## 8. Çalışma ve iletişim kuralları

- Kullanıcıya teknik iş yaptırma; mümkün olduğunca repo/Gemini dosyalarında işi asistan üstlensin.
- Tek seferde tek somut sonraki adım ver.
- “Yaptım”, “çalışıyor”, “test edildi”, “yayında” ifadelerini yalnızca ilgili işlem gerçekten yapılmış ve kanıtı görülmüşse kullan.
- Gemini'nin raporunu bağımsız doğrulama gibi sunma; “Gemini'nin bildirdiğine göre” diye belirt.
- Kullanıcı özellikle istemedikçe gereksiz test raporu ve mimari açıklama verme. Önce ekranı/çıktıyı göster.
- Kullanıcı onayı olmadan PR merge, canlı deploy, veri silme/taşıma, ücretli servis/API etkinleştirme yapma.
- Mevcut kullanıcı dosyalarını incelemeden genel şablon varsayımlarıyla import modeli belirleme.
- Kullanıcının tekrar tekrar verdiği iş kurallarını kaybetme; bu dosyayı her aşamada güncelle.


## 9. 2026-12-08 — Excel dosyasından top bazında akıllı mal kabul

### Kullanıcının kesin istediği kullanıcı deneyimi
Excel dosyası yüklendiğinde sistem:
- Dosyanın tamamını ve ilgili sayfalarını okuyacak; fiziksel stok birimlerini tek tek çıkaracak.
- Her kumaş topunu ayrı kayıt olarak gösterecek. Aynı ürün kodu/renk altında gruplanabilir; farklı metrajlı toplar tek toplam satırına ezilmeyecek.
- Mevcut ürün kataloğundaki kod ve isimlerle karşılaştıracak.
- Tam kod eşleşmesi varsa mevcut ürüne ekleme önerecek.
- Kod farklı ama isim benzerliği varsa otomatik eşleştirmeyecek; “Sistemdeki X ürününe benziyor. Bununla eşleştireyim mi?” diye soracak.
- Yeni ürün görünüyorsa kullanıcı yeni ürün adı verebilecek veya belge adını düzeltebilecek.
- Eksik/belirsiz alanları tahmin etmeyecek; kullanıcıya soracak.
- Tüm dosya için top bazında önizleme ve toplam kontrolü sunacak.
- Kullanıcı her top/satır için mevcut ürüne bağlama, yeni ürün oluşturma, düzeltme veya atlama yapabilecek.
- Son ve açık “Stok girişini onayla” eylemi olmadan hiçbir ürün veya stok hareketi kaydedilmeyecek.
- Dosya/sayfa/satır ve import kimliği saklanarak çift kayıt engellenecek; işlem iptal/geri alınabilir olacak.

### İki örnek dosyanın önceki inceleme notları
Aşağıdaki rakamlar önceki dosya incelemesinde çıkarılmıştır; uygulama kabul testinde aynı kaynak dosyalarla yeniden doğrulanmalıdır.

**Pasa dosyası (pasa kopya.xls)**
- Sayfalar: DETAIL PACKING LIST, PACKING LIST.
- Detay sütunları: BALE#, ITEM, COLOR #, PIECE LENGTH(M), TOTAL.
- 306 fiziksel bale/top satırı; toplam 88.295,2 metre.
- Bir bale satırında birden fazla parça metrajı olabilir. Uzunluklar o bale için toplanmalı; mümkünse tekil parça uzunlukları da korunmalı.
- PACKING LIST özet sayfası stok olarak ikinci kez içe aktarılmamalı; yalnızca kontrol/uzlaştırma için kullanılmalı.
- Önceki ürün toplamları: K-25041 36.384,8m; K-25041-1 14.971,2m; K-25109 11.634,3m; K-25072 10.456,4m; K-25084 9.594,3m; K-25083 5.186,2m; K-41602-1 49m; K-41602 19m.

**Zhenxu dosyası (zhenxu yolda kopya.xls)**
- Sayfalar: 装箱单, 6X0102, 5X0654, 5X0607, 6J0013.
- 6X0102: 158 bale, 11.535,1m, 2.778,1kg.
- 5X0654: 140 bale, 12.211,4m, 2.729kg.
- 5X0607: 51 bale, 2.601 adet/parça, 1.794,69kg.
- 6J0013: 6 bale, 558 adet/parça, 167,4kg.
- Detay sayfalarında ITEM NO, LOT NO, COL NO, BALES, MTS, KGS gibi alanlar bulunur.
- 装箱单 genel packing list sayfası yalnızca kontrol/uzlaştırma içindir; detay sayfalarıyla birlikte ikinci kez stok girişi oluşturulmamalıdır.
- Kritik fark: dosyada 6X0102 vardır; 6J0102 değildir. Benzer karakter nedeniyle otomatik eşleştirme yasaktır.
- Metre ve adet/parça birimleri asla birbirine çevrilmemelidir.

### Gemini geliştirme görevinin kabul kriterleri
1. Önce mevcut uygulama ve veri modelini incele; çalışan akışları bozmadan dar kapsamlı geliştir.
2. XLS ve XLSX kabul et; dosya adına değil sayfa adları, sütun başlıkları ve yapıya göre formatı tanı.
3. Pasa ve Zhenxu formatlarını ayrı parser profilleri olarak destekle; özet sayfalarını yalnızca doğrulamada kullan.
4. Her fiziksel top/bale ayrı alt stok kaydı olsun; farklı metrajlı toplar birleştirilmesin.
5. Tam kod eşleşmesi ve isim benzerliği ayrı gösterilsin. Benzerlik yalnızca öneridir, otomatik bağlama değildir.
6. Yeni ürün adını kullanıcı belirleyebilsin; mevcut ürün adı sessizce değiştirilmesin.
7. COL NO gibi kodların gerçek renk karşılığı dosyada açık değilse renk adı uydurulmasın; kullanıcıdan eşleme istenebilsin.
8. Her top için kaynak dosya/sayfa/satır, bale/lot, kod, renk, metraj/adet, kg ve uyarılar gösterilsin.
9. Sayfa ve ürün toplamları özetlerle karşılaştırılsın; tutarsızlık açıkça gösterilsin.
10. Yinelenen dosya/satır kontrolü ve import geri alma/iptal desteği olsun.
11. İlk aşama yerel ve deterministik olsun; ücretli AI API, bulut veya abonelik eklenmesin.
12. Gerçek dosyalarla beklenen/çıkan top sayısı, metre/adet, kg ve eşleşme sonuçları test edilsin. Test edilmemiş özellik tamamlandı diye raporlanmasın.

**Durum:** Gereksinim netleştirildi ve Gemini'ye uygulanacak görev tanımlandı. Kod değişikliği, Preview doğrulaması ve canlı yayın henüz yapılmış sayılmaz.


## 10. 2026-12-08 — Pasa Gemini Excel hatasının gerçek kök nedeni (yeniden incelenen dosya)

Kullanıcının bu sohbette yüklediği gerçek dosya: `pasa kopya-GEMINI.xls`. Dosya LibreOffice ile XLSX'e dönüştürülerek sayfa ve hücre düzeyinde incelendi.

**Gerçek dosya yapısı:**
- Sayfalar: `DETAIL PACKING LIST` ve `PACKING LIST`.
- Detay sayfasında başlıklar 6. satırda: A=`BALE#`, B=`ITEM`, C=`COLOR #`, D:F sütunları `PIECE LENGTH(M)` başlığı altında.
- 7–312. satırlar arasında 306 adet BALE# satırı bulunuyor.
- Her BALE# satırında D, E ve bazen F sütunlarında birden fazla ayrı metraj hücresi bulunuyor.
- Tüm detay satırlarının D:F aralığındaki sayısal hücreleri tek tek sayıldığında **752 ayrı metraj/top değeri** ve **88.295,2 metre** toplamı elde ediliyor.
- Bu 752 değerin toplamı, dosyanın özet toplamı olan 88.295,2 metreyle birebir eşleşiyor.
- Örnek: ilk detay satırında BALE#=`1#`, ITEM=`K-25109`, COLOR=`WHITE`; D=145,4m ve E=120,8m. Kullanıcının stok uygulamasında bunlar 145,4m ve 120,8m olan **iki ayrı top** olmalı; 266,2m olan tek top olmamalı.
- Son detay satırlarında 304#=25m, 305#=24m ve 306#=19m tek hücrelik top örnekleri de mevcut.
- `PACKING LIST` sayfası özet sayfasıdır; stok girişi için ikinci kez işlenmemeli.

**Önemli düzeltme / önceki promptta çelişen kural:**
Önceki proje notunda Pasa için “bir bale satırındaki PIECE LENGTH değerlerini toplayıp bir bale kaydı yap” şeklinde bir ifade yer alıyordu. Bu, kullanıcının gerçek stok ihtiyacını karşılamıyor ve Gemini'nin hatalı davranışına yol açmış olabilir. Bu kural artık Pasa dosyası için geçersizdir. Kullanıcının açık talimatı ve yeniden incelenen dosyanın kontrol toplamı esas alınmalıdır: **D, E ve F sütunlarındaki her dolu sayısal hücre ayrı fiziksel top kaydıdır. BALE# yalnızca kaynak ambalaj/satır referansıdır; aynı satırdaki metrajlar toplanıp tek top yapılmayacaktır.**

**Pasa parser kabul kriterleri (bu gerçek dosya için):**
1. `DETAIL PACKING LIST` sayfasında 7–312 satırlarının D:F hücrelerini tara.
2. Her dolu sayısal hücre için ayrı FabricRoll/top kaydı üret; aynı satırda iki veya üç dolu hücre varsa iki veya üç ayrı top oluştur.
3. Her top kaydında ITEM, COLOR #, kaynak BALE#, kaynak satır numarası, metraj, kaynak sütun (D/E/F) ve dosya/sayfa bilgisi korunmalı.
4. BALE# değeri top kimliği olarak kullanılmamalı; aynı BALE# altında birden fazla top olabilir.
5. 306 satır/BALE# sayısı ile 752 fiziksel top sayısı birbirine karıştırılmamalı.
6. Ayrı top metrajlarının toplamı tam olarak 88.295,2m olmalı. Fark varsa içe aktarma engellenmeli veya kullanıcıya açık hata gösterilmeli.
7. `PACKING LIST` yalnızca kontrol toplamları/uzlaştırma için kullanılmalı, tekrar stok kaydı oluşturmamalı.
8. İçe aktarma önizlemesinde 752 ayrı top satırı gösterilmeli; aynı ürün ve renk altında gruplanabilir ama fiziksel top satırları ayrı kalmalı.
9. Kullanıcı onayı olmadan IndexedDB'ye ürün veya top kaydı yazılmamalı.
10. Bu kabul kriterleri gerçek dosyayla test edilmeden “Pasa Excel import tamamlandı” denmemeli.

**Doğrulama durumu:** Kaynak Excel'in yapısı ve matematiksel kontrol toplamı bu sohbet içinde bağımsız olarak incelendi. Stok-Pro kodu, Gemini Preview ve canlı uygulama henüz bu kriterlere göre test edilmedi.

## 11. 2026-12-08 — Zhenxu dosyasının gerçek analizi (zhenxu yolda kopya-GEMINI.xls)

Kullanıcının bu sohbette yüklediği dosya LibreOffice ile açılıp sayfa/hücre düzeyinde incelendi. Bu yüklemede yalnızca dört sayfa var: `6X0102`, `5X0654`, `5X0607`, `6J0013`. Önceki dosya notlarında geçen `装箱单` bu yüklemede yok. KGS sütunu/değeri de bu dosyada bulunmuyor; kg sonucu çıkarılmamalı.

**Gerçek detay satırı sonuçları:**
- `6X0102`: 158 ayrı fiziksel bale/top, MTS toplamı 11.535,1m.
- `5X0654`: 140 ayrı fiziksel bale/top, MTS toplamı 12.211,4m.
- `5X0607`: 51 ayrı fiziksel koli/bale, PIECE toplamı 2.601 adet.
- `6J0013`: 6 ayrı fiziksel koli/bale, PIECE toplamı 558 adet.
- Genel: 355 fiziksel kayıt; 298 metre bazlı kayıt / 23.746,5m ve 57 adet bazlı koli / 3.159 adet. Metre ve adet asla birleştirilmemeli veya birbirine çevrilmemeli.
- Her detay satırındaki BALES numarası + MTS/PIECE değeri bir fiziksel kayıt oluşturur. TOTAL/SUB TOTAL satırları fiziksel kayıt değildir; kontrol içindir.

**Sayfa ayrıntıları:**
- 6X0102 başlık satırı 17: ITEM NO, LOT NO, COL NO, BALES, MTS. COL 1, COL 2, COL 3 vb. renk adı değil kod; isim uydurma. COL 3, LOT 1 altında 11 bale/708m ve LOT 2 altında 5 bale/358m olarak bölünür. BALES numarası renk/lot bloklarında tekrar başlayabildiğinden tek başına benzersiz değildir; kaynak sayfa/satır ile ürün+lot+COL+BALES saklanmalı.
- 5X0654 başlık satırı 14: ITEM NO, LOT NO, COL NO, BALES, MTS. Detay renkleri WHITE, GOLD, BLACK, MINT, BROWN, BLUE, PINK; her BALES/MTS satırı ayrı top. Üst renk özetindeki renk/metraj eşleşmeleri detaydan hesaplanan renk toplamlarıyla uyuşmuyor; genel 12.211,4m toplamı uyuşuyor. Detaydan renk bazlı sonuç: BLACK 26/2.129,6m; BLUE 19/1.557m; BROWN 24/1.623,9m; GOLD 14/1.519m; MINT 21/1.671,1m; PINK 17/1.569m; WHITE 19/2.141,8m. Renkleri özet tablosuna göre otomatik düzeltme; detay değerini koru ve uyarı göster.
- 5X0607 başlık satırı 17: ITEM NO, LOT NO, COL NO, BALES, PIECE. 51 ayrı koli, 2.601 adet. Örnek BALES 37 = 42 adet, BALES 38 = 50 adet; her biri ayrı koli kaydı. Renk/kodlar COL 2/3/4/8/11/16/18/20, NEW BROWN, NEW BORDEAUX aynen korunmalı.
- 6J0013 başlık satırı 8: ITEM NO, LOT NO, COL NO, BALES, PIECE. 6 ayrı koli, her birinde 93 adet, IVORY; toplam 558 adet.

**Zhenxu parser kabul kriterleri:** MTS varsa metre bazlı ayrı bale, PIECE varsa adet bazlı ayrı koli/bale oluştur. Ürün toplamını tek fiziksel kayıt yapma. Ürün/lot/renk/BALES ve kaynak sayfa/satır korunsun. Miktarlar ve satış/çıkış birimleri doğru olsun. 5X0654 özet-renk tutarsızlığı kullanıcıya bildirilsin. KGS olmadığı için kg üretme. Kullanıcı onayı olmadan IndexedDB'ye kayıt yazma.

**Doğrulama:** Kaynak dosya bağımsız incelendi ve sayımlar/toplamlar hesaplandı. Stok-Pro parser, IndexedDB, stok ekranı ve satış akışı henüz bu dosyaya göre test edilmedi.
