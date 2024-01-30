Script ile terminalden video izlemek / indirmek ilgini çekmiyorsa ve yalnızca kütüphaneyi kendi sistemine entegre etmek için buradaysan doğru yerdesin.

# 1. Selenium
Başlamadan önce, script'in neden selenium'a ihtiyaç duyduğunu belirtmekte fayda var.
TürkAnime yıllardır cloudflare ile korunuyor ve V2 koruma aktif edildiği için standart http talepleriyle siteye erişilemiyor, bu da bir webdriver kullanmayı zorunlu hale getiriyor. Ancak üzülme, selenium aracılığıyla site'ye ulaştıktan sonra script kalan işi ajax.get talepleri göndererek yerine getiriyor ve bu da bize yüksek bir hız sağlıyor. Tek tek bütün o butonlara tıklayacağımızı düşünmemiştin umarım.

Script'i kullanabilmek için ilk olarak webdriver'ı başlatmak gerekiyor.
Sayfanın hızlı yüklenmesi için default olarak CSS ve her türlü medya devre dışı.
```py
import turkanime_api as ta
driver = ta.create_webdriver()
```
Webdriver'ı başlatabileceğiniz opsiyonel parametreler:
```py
def create_webdriver(
    options=None,      # selenium.webdriver.firefox.options.Options
    headless=True,     # Webdriver'ın görünürlüğü
    firefox_path=None, # Firefox.exe dizin yolu
    preload_ta=True    # Webdriver yaratılır yaratılmaz türkanime'ye bağlan
):
```
# 2. Anime, Bolum ve Video objeleri
### Anime objesi
```py
class Anime:
    """
    Bir anime serisi hakkında her verinin bulunduğu obje.
    Obje'yi yaratmak için animenin kodu veya URL'si yeterlidir.

    Öznitelikler:
    - slug: Animenin kodu: "non-non-biyori".
    - title: Animenin okunaklı ismi, örneğin: Non Non Biyori
    - anime_id: Animenin türkanime id'si. Bölümleri ve anime resmini getirirken gerekli.
    - bolumler_data: Anime bölümlerinin [(slug:str,isim:str),] formatında listesi.
    - bolumler: Anime bölümlerinin [bolum1:Bolum,bolum2:Bolum,] formatında obje listesi.
    - info: Anime sayfasından parse'lanan özet,kategori,stüdyo gibi meta bilgileri içeren dict.
    - parse_fansubs: Bolum objesi yaratılırken fansubları da parse'lamasını belirt.
    """
```
Bir Anime serisinin açıklaması, oylaması, preview görseli gibi bileşenlerine "info" özniteliği ile erişebilirsin. 
```py
# Burada 2. parametre animenin "yakusoku-no-neverland" biçimindeki slug'ı yada urls'i olmaladır.
>>> naruto = ta.Anime(driver,"naruto")
>>> print(naruto.info)
{'Anime Türü': ['Dövüş Sanatları',
                'Aksiyon',
                'Shounen',
                'Macera',
                'Süper Güçler',
                'Komedi'],
 'Başlama Tarihi': '03 Ekim 2002, Perşembe',
 'Bitiş Tarihi': '08 Şubat 2007, Perşembe',
 'Bölüm Sayısı': '220 / 220',
 'Japonca': 'ナルト',
 'Kategori': 'TV',
 'Puanı': 8.79,
 'Resim': 'http://www.turkanime.co/imajlar/serilerb/75.jpg',
 'Stüdyo': 'Studio Pierrot',
 'Özet': 'Naruto, içine hapsedilmiş kyubii (9 kuyruklu efsanevi tilki) '
         'yüzünden Konoha halkı tarafından yaratık olarak görülüp kenara '
         "itilmiş bir çocuktur. Naruto'nun bütün hedefi Ninja akademisini "
         "bitirip, Hokage olmaktır.<br />Akademi'nin ilk bölümünü bitirip "
         'genin olarak mezun olan Naruto, arkadaşları Sakura ve Sasuke ile '
         'chunin olabilmek için yeni eğitimlerine başlarlar.<br />Yaramaz ve '
         'bir o kadar heyecanlı bir kişiliğe sahip olan Naruto, içindeki '
         'kyuubinin gücünü yavaş yavaş öğrenecektir. '}
```
Anime objesinden yola çıkarak `Bolum` objelerinden oluşan bölümler listesini yaratalım.
```py
>>> bolum3 = naruto.bolumler[2]
# 3. bölüme ait yüklenmiş toplam kaç video olduğunu öğrenelim.
>>> len(bolum3.videos)
62
```
### Bolum objesi
Bölüme dair yüklenmiş tüm videoların, playerların ve fansubların saklandığı obje.
Anime objesinden yola çıkılarak yaratılabilir veya direk bölüm'ün slug'ı aracılığıyla da oluşturulabilir.
```py
# Yani bunu yapmakla:
>>> bolum3 = ta.Anime(driver,"naruto").bolumler[2]
# Bunu yapmak aynı:
>>> bolum3 = ta.Bolum(driver,"naruto-3-bolum")
```
Tek farkı eğer 2. şekilde yaratırsanız bolum objesi bir ebeveyn tarafından yaratılmadığı için Anime objesine `bolum3.anime` şeklinde ulaşamazsınız.

Bolum objesi için işinize yarayabilecek metodlar:
```py
bolum3.anime        # Anime objesi tarafından yaratıldıysa ebeveyn objenin referansı.
bolum3.fansubs      # Bölüme ait video yüklemiş fansubların bir listesi
bolum3.videos       # Bölüm objesine ait yüklenmiş tüm videoların `Video` objesi biçiminde listesi.
bolum3.best_video() # Bölüme ait verilen kriterleri sağlayan en iyi video'yu döndüren metod.
```
best_video'nun referansı:
```py
    def best_video(self, by_res=True, by_fansub=None, default_res=600, callback=lambda x:None):
        """
        Parametrelerde belirtilmiş en ideal videoyu tespit edip döndürür.

        - by_res: 1080p'ye ulaşmaya çalış
        - by_fansub: belirtilen fansub'u öncelikli tut.
        - default_res: Çözünürlüğü bilinmeyen videoların varsayılan çözünürlüğü.
        - callback: function(hook_dict)
        """
```

### Video objesi
Yüklenmiş bir videoyu temsil eden, en kritik objemiz.
Tek başına yaratılamaz, bir `Bolum` objesi tarafından yaratılması zorunludur.
```py
class Video:
    """
    Bir bölüm adına yüklenmiş herhangi bir videoyu temsil eden obje.

    Öznitelikler:
    - path: Video'nun türkanime'deki hash'li dizin yolu.
    - bolum: Video'nun ait olduğu bölüm objesi.
    - fansub: eğer belirtilmişse, videoyu yükleyen fansub'un ismi.
    - url: Videonun decrypted gerçek url'si, örn: https://youtube.com/watch?v=XXXXXXXX
    """
```
Öznitelikler:
```py
>>> video7 = bolum3.videos[6]
>>> video7.fansub
'AniSekai'
>>> video7.is_supported
True
>>> video7.player
'MP4UPLOAD'
>>> video7.resolution # Yükseklik
960
>>> video7.url # Videonun embed'lenebilir gerçek url'si
'https://www.mp4upload.com/embed-gsv4th8u4sen.html'
>>> video7.oynat() # Mpv + ytdlp kullanarak videoyu oynat
>>> video7.indir() # ytdlp kullanarak videoyu indir
```

Burada daha belirtmediğim pek çok öznitelik ve fonksiyon var, daha fazlası için turkanime_api klasöründeki kodları inceleyin, cli koduna nazaran oldukça okunaklı olduğunu düşünüyorum.