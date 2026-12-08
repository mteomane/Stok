# STOK-PRO — Excel'den Akıllı, Onaylı Top Bazında Stok Girişi

Tarih: 2026-12-08
Repo: mteomane/Stok

Bu belge Gemini Studio'ya verilecek uygulama talimatıdır. Amaç, yüklenen Excel dosyalarını okuyup her fiziksel topu ayrı ayrı çıkarmak, mevcut ürün kataloğuyla karşılaştırmak ve yalnızca kullanıcının açık onayından sonra stoğa eklemektir.

## GEMINI'YE UYGULAMA TALİMATI

Sen Stok-Pro uygulamasının mevcut kod tabanında çalışan kıdemli geliştiricisin. Aşağıdaki özelliği mevcut mimariye uyumlu, basit ve kullanıcı dostu biçimde geliştir. Önce mevcut ekranları, IndexedDB veri modelini, ürün/top yapısını, dinamik alanları ve Excel içe aktarma kodunu incele. Var olan çalışan özellikleri bozma. Büyük mimari dönüşüm yapma.

### 1. Kullanıcının görmek istediği akış

1. Stok giriş ekranında belirgin bir “Excel'den Toplu Stok Girişi” seçeneği olsun.
2. Kullanıcı XLS veya XLSX dosyasını seçsin.
3. Sistem dosyanın bütün sayfalarını tarasın; hangi sayfaların detay, hangilerinin özet/kontrol sayfası olduğunu belirlesin.
4. Her fiziksel top/bale için ayrı bir satır/kayıt oluştursun. Farklı metrajlı topları tek satırda birleştirme. Aynı ürünün topları ürün/renk başlığı altında gruplanabilir ama her top ayrı ayrı görünür olsun.
5. Çıkarılan kayıtları mevcut ürün kataloğuyla karşılaştırsın.
6. Kullanıcıya ürün eşleştirme kararlarını anlaşılır Türkçe ile sunsun.
7. Kullanıcı top/satır bazında düzeltme yapabilsin; ürün adı verebilsin; mevcut ürüne bağlayabilsin; yeni ürün açabilsin veya satırı atlayabilsin.
8. En son bütün aktarımın özeti gösterilsin. Kullanıcı açıkça “Stok girişini onayla” demeden hiçbir ürün, top veya stok hareketi kaydedilmesin.

### 2. Ürün eşleştirme kuralları — çok önemli

Her çıkarılan satır için şu kontrolleri ayrı ayrı yap:

**A. Tam ürün kodu eşleşmesi**
- Belgedeki ürün kodu sistemdeki ürün koduyla karakter karakter aynıysa “Mevcut ürün bulundu” de.
- “Bu topu mevcut [ürün adı] ürününe ekleyeyim mi?” diye sor.
- Kullanıcı onaylarsa yeni top kaydını mevcut ana ürünün altına ekle.
- Ürünün mevcut adını, kodunu veya diğer kayıtlarını sessizce değiştirme.

**B. Kod yok / kod farklı ama isim benzer**
- Ürün adı benzerliği, yazım farkı veya yakın kod eşleşmesi varsa yalnızca öneri göster.
- Örnek metin: “Bu kayıt sistemdeki ‘PRADA FİLE’ ürününe benziyor. Bu ürünle eşleştireyim mi?”
- Kullanıcı “Evet” demeden eşleştirme yapma.
- Kod benzerliği tam eşleşme değildir. Özellikle 6X0102 ile 6J0102 gibi karakterleri farklı kodları aynı ürün sayma.
- Benzerlik önerisinin nedenini göster: isim benzerliği, kod benzerliği veya renk/özellik benzerliği.

**C. Yeni ürün**
- Güvenilir eşleşme yoksa “Sistemde eşleşen ürün bulamadım. Yeni ürün olarak mı ekleyelim?” de.
- Kullanıcıya ürünün adını yazma/düzeltme imkânı ver.
- Belgedeki orijinal ürün adı ve kullanıcının verdiği sistem ürün adı ayrı alanlarda korunsun.
- Ürün kodu, renk, en, desen, kalite gibi bilgiler dinamik alanlara uyuyorsa uygun alanlara yerleştir; alan eşleşmesi belirsizse sor.

**D. Renk ve diğer özellikler**
- COL NO / COLOR # gibi alanları renk kodu olarak sakla.
- Belge açıkça renk adını vermiyorsa renk adını tahmin etme. Örneğin COL NO=1 değerini kendiliğinden “Beyaz” olarak yorumlama.
- Kullanıcıya “COL NO 1 sistemde hangi renge karşılık geliyor?” diye sorabilir; verdiği eşlemeyi bu importta ve isterse gelecekteki dosyalar için kaydetme seçeneği sun.
- Lot/parti, kalite, desen, en, menşei, tedarikçi ve benzeri alanları kaybetme.

### 3. Top bazında veri gösterimi

Önizleme tablosunda mümkün olan şu sütunları göster:
- İşlem seçimi: mevcut ürüne ekle / yeni ürün oluştur / atla
- Belgedeki ürün kodu
- Belgedeki ürün adı
- Eşleşen sistem ürünü ve sistem ürün kodu
- Renk kodu ve renk adı (varsa)
- Lot/parti numarası
- Bale/top numarası
- Her topun metrajı veya adet miktarı
- Birim (Metre, Adet vb.)
- Ağırlık (kg), varsa
- Kaynak dosya, sayfa ve satır numarası
- Uyarı / eşleşme nedeni

Toplamlar ayrı gösterilsin:
- Bulunan fiziksel top/bale adedi
- Toplam metre (yalnızca metre birimli ürünler)
- Toplam adet (yalnızca adet birimli ürünler)
- Toplam kg (varsa)
- Yeni ürün sayısı
- Mevcut ürüne eklenecek top sayısı
- Atlanacak satır sayısı
- Hatalı veya kullanıcı kararı bekleyen satır sayısı

Metre, adet/parça, koli ve kg birbirine dönüştürülmesin. Birim bazında ayrı toplamlar tutulmalı.

### 4. Pasa dosyası için özel format

Örnek dosya: pasa kopya.xls

Sayfalar:
- DETAIL PACKING LIST
- PACKING LIST

Detay sayfasındaki başlıklar:
- BALE#
- ITEM
- COLOR #
- PIECE LENGTH(M)
- TOTAL

Kurallar:
- DETAIL PACKING LIST ana detay kaynağıdır.
- Her BALE# fiziksel bir top/bale kaydıdır.
- Aynı satırda birden fazla PIECE LENGTH(M) değeri bulunabilir. Bunları o bale için topla ve bale toplam metrajını oluştur.
- Mümkünse tekil parça uzunluklarını da ayrıntı olarak koru.
- ITEM ürün kodudur.
- COLOR # renk kodudur; renk adı olduğu varsayılmamalıdır.
- TOTAL değeri, satırdaki parça uzunluklarının toplamıyla karşılaştırılarak kontrol edilmelidir.
- PACKING LIST sayfası ürün/bale özetidir. Bu sayfayı ikinci kez stok olarak içe aktarma; yalnızca detay sayfasındaki sayım ve metrajları uzlaştırmak için kullan.
- Önceki incelemede 306 bale/top ve 88.295,2 metre bulunmuştu. Ürün bazında önceki kontrol toplamları:
  - K-25041: 36.384,8m
  - K-25041-1: 14.971,2m
  - K-25109: 11.634,3m
  - K-25072: 10.456,4m
  - K-25084: 9.594,3m
  - K-25083: 5.186,2m
  - K-41602-1: 49m
  - K-41602: 19m
- Bu sayılar testte kontrol noktasıdır; farklı sonuç çıkarsa sessizce düzeltme yapma, kaynak satırları göstererek farkı açıkla.

### 5. Zhenxu dosyası için özel format

Örnek dosya: zhenxu yolda kopya.xls

Sayfalar:
- 装箱单
- 6X0102
- 5X0654
- 5X0607
- 6J0013

Detay sayfalarında görülen alanlar:
- ITEM NO
- LOT NO
- COL NO
- BALES
- MTS
- KGS

Kurallar:
- Ürün kodu ilgili detay sayfası/ITEM NO alanından okunmalı.
- LOT NO, COL NO, BALES, MTS ve KGS alanları mevcutsa korunmalı.
- Ürün bazında önceki kontrol toplamları:
  - 6X0102: 158 bale, 11.535,1m, 2.778,1kg
  - 5X0654: 140 bale, 12.211,4m, 2.729kg
  - 5X0607: 51 bale, 2.601 adet/parça, 1.794,69kg
  - 6J0013: 6 bale, 558 adet/parça, 167,4kg
- 5X0607 ve 6J0013 adet/parça birimindedir; MTS başlığını veya başka bir sütunu görmeden metreye çevrilmemeli.
- 装箱单 genel packing list sayfası kontrol/uzlaştırma sayfasıdır; detay sayfalarıyla birlikte ikinci kez stok oluşturma.
- 6X0102 ile 6J0102 farklı kodlardır. Harf/rakam benzerliği nedeniyle eşleştirme yapma.

### 6. Teknik doğruluk ve güvenlik

- XLS ve XLSX dosyalarını destekle.
- Dosya adından bağımsız olarak başlıklar, sayfa adları ve sütun yapısıyla format tanı.
- Ondalık virgül/nokta biçimlerini doğru oku; 25,90 ile 25.90 aynı sayısal değerdir.
- Ürün kodlarındaki tireleri, harfleri ve baştaki sıfırları koru.
- Özet sayfaları ile detay sayfalarını çift sayma.
- Aynı dosyanın yeniden yüklenmesinde veya aynı satırın tekrar işlenmesinde mükerrer stok oluşmasını engelle. Dosya özeti + sayfa + satır + bale/lot gibi kaynak anahtarlarını kullan.
- Belirsiz, eksik veya tutarsız satırları kullanıcı kararı olmadan aktarma.
- Kullanıcı aktarımı iptal edebilsin.
- Onaylanan içe aktarma mümkünse tek import grubu/işlem kimliğiyle kaydedilsin ve geri alınabilsin.
- Mevcut IndexedDB/local-first yapısını kullan. Yeni sunucu, bulut, ücretli API, abonelik veya ücretli servis ekleme.
- OCR/AI API bu görevin parçası değildir. Bu aşama Excel okuma ve deterministik eşleştirme olmalıdır.
- Kullanıcının mevcut dinamik alanlarını koru ve uygun olduğunda kullan.
- Uygulamanın mevcut top/bale veri modelini incele. Fiziksel top başına ayrı kayıt üretmek için gerekiyorsa en küçük uyumlu değişikliği yap.

### 7. Test ve tamamlanma raporu

Her iki örnek dosyayı gerçek dosyalarla test et. Şunları raporla:
- Dosya/sayfa tanıma sonucu
- Bulunan detay satırı ve fiziksel top/bale sayısı
- Ürün kodu bazında top/bale sayısı
- Metre/adet ve kg toplamları
- Özet sayfa ile detay sayfa uzlaştırma sonucu
- Tam kod eşleşmesi, benzer isim önerisi ve yeni ürün kararları
- Hatalı/karar bekleyen satırlar
- Çift kayıt kontrolü sonucu

Testler başarısızsa nedenini ve örnek satırı göster. Sadece build başarılı diye özellik tamamlandı deme. Preview'da dosya yükleme, önizleme, satır düzenleme ve onay akışını gerçekten dene.

### 8. Kesin sınır

Bu görevde canlı yayına deploy yapma, PR merge etme, mevcut stok verilerini değiştirme veya silme. Önce Preview'da tamamla ve bana göster. Ben onay vermeden canlıya taşıma.

İlk hedef: Kullanıcının iki örnek Excel dosyasını yükleyebilmesi, her topu tek tek görebilmesi, mevcut/yeni ürün eşleştirmelerini yönetebilmesi ve onaydan önce hiçbir stok kaydı yazılmadığını güvenle görebilmesidir.


---

# BAĞLAYICI DÜZELTME — GERÇEK EXCEL DOSYALARININ YENİDEN İNCELENEN YAPISI (2026-12-08)

Bu bölüm, yukarıdaki Pasa ve Zhenxu açıklamalarındaki çelişen kuralların yerine geçer. Özellikle eski Pasa “aynı BALE# satırındaki metrajları topla” kuralı GEÇERSİZDİR.

## 1. Pasa — her metraj hücresi ayrı top
Gerçek `pasa kopya-GEMINI.xls` dosyasında `DETAIL PACKING LIST` sayfasında 306 BALE# satırı vardır. D, E ve bazen F sütunlarındaki her dolu sayısal hücre ayrı fiziksel toptur. Aynı satırdaki metrajları toplama. Gerçek sonuç **752 ayrı top / 88.295,2m**. Örnek: BALE# 1#, K-25109, WHITE satırındaki 145,4m ve 120,8m iki ayrı top olmalıdır; 266,2m tek top olmamalıdır. BALE# yalnızca kaynak ambalaj referansıdır. Kaynak satır ve D/E/F sütunu korunmalıdır. `PACKING LIST` yalnızca kontrol sayfasıdır.

## 2. Zhenxu — metre ve adet bazlı fiziksel kolileri ayır
Gerçek `zhenxu yolda kopya-GEMINI.xls` dosyasında dört sayfa vardır: `6X0102`, `5X0654`, `5X0607`, `6J0013`. Bu yüklemede `装箱单` sayfası ve KGS alanı/değeri yoktur.

| Sayfa / ürün kodu | Ayrı fiziksel kayıt | Birim | Toplam |
|---|---:|---|---:|
| 6X0102 | 158 | Metre | 11.535,1m |
| 5X0654 | 140 | Metre | 12.211,4m |
| 5X0607 | 51 | Adet | 2.601 adet |
| 6J0013 | 6 | Adet | 558 adet |
| **Genel** | **355** | **Ayrı birimlerde** | **23.746,5m + 3.159 adet** |

- 6X0102 ve 5X0654 sayfalarında her BALES/MTS satırı bir fiziksel metre bazlı bale/top kaydıdır.
- 5X0607 ve 6J0013 sayfalarında her BALES/PIECE satırı bir fiziksel koli/bale kaydıdır. PIECE, o kolinin içindeki adet miktarıdır. Her koli ayrı satır olarak saklanmalı; ürün toplamı tek koli yapılmamalıdır.
- Örnek: 5X0607'de BALES 37 = 42 adet ve BALES 38 = 50 adet; bunlar iki ayrı kolidir. 6J0013'te BALES 1–6'nın her birinde 93 adet vardır; altı ayrı koli kaydı olmalıdır.
- MTS ve PIECE birimleri kesinlikle karıştırılmamalı, birbirine çevrilmemeli ve tek toplamda birleştirilmemelidir. Satış/çıkışta da ürünün birimi korunmalıdır.
- 6X0102'de COL 1, COL 2, COL 3 vb. değerler renk kodudur; gerçek renk adı uydurma. COL 3, LOT 1'de 11 bale/708m ve LOT 2'de 5 bale/358m olarak bölünür.
- BALES numarası bazı renk/lot bloklarında tekrar başlayabilir; tek başına benzersiz anahtar olamaz. Ürün + lot + COL + BALES + kaynak sayfa/satır ile kimliklendir.
- 5X0654 detay renkleri WHITE, GOLD, BLACK, MINT, BROWN, BLUE, PINK. Her renk bloğundaki her BALES/MTS satırı ayrı top.
- 5X0654 üst renk özetindeki renk/metraj eşleşmeleri detaydan hesaplanan renk toplamlarıyla uyuşmuyor; genel 12.211,4m toplamı uyuşuyor. Detay renk toplamları: BLACK 26 bale/2.129,6m; BLUE 19/1.557m; BROWN 24/1.623,9m; GOLD 14/1.519m; MINT 21/1.671,1m; PINK 17/1.569m; WHITE 19/2.141,8m. Detay renklerini aynen koru, üst özete göre otomatik düzeltme yapma; önizlemede uzlaştırma uyarısı göster.
- 5X0607 renk/kod değerlerini COL 2/3/4/8/11/16/18/20, NEW BROWN, NEW BORDEAUX olarak aynen sakla.
- 6J0013 rengi IVORY'dir; 6 ayrı koli, her birinde 93 adet.
- Bu dosyada KGS yok. Kg alanı uydurma veya başka eski dosyadan doldurma.
- TOTAL/SUB TOTAL satırları fiziksel kayıt değildir; yalnızca kontrol toplamı için kullanılır.

## 3. Ortak uygulama davranışı
- Ürün ana kartı altında fiziksel top/koli kayıtları ayrı ayrı listelenmeli. Gruplama fiziksel kayıtları birleştirmemeli.
- Metre bazlı topun metresi ve adet bazlı kolinin adedi kendi kaydında tutulmalı.
- Ürün toplamı alt fiziksel kayıtların kendi birimlerindeki toplamıdır.
- Önizlemede her fiziksel kayıt ayrı satır; metre, adet ve varsa kg toplamları ayrı gösterilmeli.
- Stok/Ürünler ekranında her top/koli görülebilmeli. Satış ekranı da bu kayıtları doğru birimle kullanabilmeli ve satışta doğru fiziksel kayıttan miktar düşmeli.
- Herhangi bir satır, ürün kodu, renk veya birim belirsizse otomatik varsayım yapma; kullanıcıya sor.
- Bu gerçek dosyalarla 752 Pasa topu ve Zhenxu 355 bale/koli kaydı doğrulanmadan özellik tamamlandı deme. Önizleme ve testler bitene kadar hiçbir stok verisi yazma.
