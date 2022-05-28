## AKILLI AYNA PROJESİNİN İNDİRİLMESİ

Aşağıdaki siteden orjinal magicmirror eklentisini kurmamız gerekiyor. Buradaki paylaşımda basit bir Akıllı Ayna uygulaması var. Biz bu uygulamayı kendi isteğimize göre konfigüre edeceğiz.

https://docs.magicmirror.builders/getting-started/installation.html

* Node.js versiyonunun son sürümü indirilir ve kurulur
`curl -sL https://deb.nodesource.com/setup_16.x | sudo -E bash -` ve
`sudo apt install -y nodejs`

* AkıllıAyna yazılımının indirilmesi
`git clone https://github.com/MichMich/MagicMirror`

* Yazılımın içine girme
`cd MagicMirror/`

* Uygulama indirilir
`npm install --only=prod --omit=dev`

* Temel konfigürasyon sayfası kopyalanır
`cp config/config.js.sample config/config.js`

* Uygulama Başlatılır
`npm run start`

## AKILLI AYNA KURULUM AYARLARI

Terminalde kullanacağımız 2 komut satırı olacak.

MagicMirror dosyasının içerisine girmek için: `cd MagicMirror`

MagicMirror uygulamasını çalıştırmak için: `npm run start`

Uygulamadn çıkmak için **_CTRL Q_**

Yakınlaştırmak için **_CTRL  -_**

Default ayar için **_CTRL 0_**

### 1. Uygulama Dilinin TR Ayarı

Raspbian işletim sisteminde _“Raspberry Pi Configuration”_ penceresinde _“Localisation”_ başlığındaki _“Locale”_ ve _“Keyboard”_ ayarları Türkçe yapılır. 
Daha sonra,  **MagicMirror** uygulamasının içerisinde yer alan **Config.js** dosyasının içerisinde _“Language”_ modülünde _“en” _yerine _“tr”_ yazılır.

### 2. Takvim Bağlantısı 
Bu ayarda kişisel takvim ayarları yapılmaktadır. Bu çalışmada google takvimde yayınlanan Türkiye'deki Resmi Tatiller ve Özel Günleri gösteren takvim kullanılmıştır.

_https://calendar.google.com/calendar/ical/tr.turkish%23holiday%40group.v.calendar.google.com/public/basic.ics_

Projeye bu takvimi eklemek için; yukarıdaki _"ics"_ uzantılı _url_ , **Config.js** dosyasının içerisinde _“Calendar”_ modülünde _"url:"_ kısmına yapıştırılır.


Not!:"Bu link google takvimden alınmıştır.Resmi tatil ve özel günleri göstermektedir.
Kişisel takvim ayarlarınızı eklemek için google hesabınızla giriş yaptıktan sonra takvim-ayarlar kısmından _"ics"_ uzantılı adresi kopyalayarak aynı yere yapıştırınız.

### 3. Ekran Merkezine Yazı Yazdırılması

_/home/pi/MagicMirror/modules/default/Helloworld_ dosyasının içerisinde **helloworld.js** text editör ile açılır.

_"Defaults:"_ bağlığında bulunan _"text:"_ registerine Ekran merkezine yazılması gereken yazı yazdırılır. _Örneğin: ( text: “SmartM” )_

Daha sonra,  _/home/pi/MagicMirror/config_ dosyasının içerisindeki **config.js** text editör ile açılır.

_“Modules:”_ başlığındaki _"modüle:"_ registerine _“helloworld”_ registeri yazılır ve dosya çağırılır.

_"Position:" _registerine _“bottom_bar”_ yazılarak ilgili yazının alt merkeze yazdırılması sağlanır. 

Örneğin: ( modüle: “helloworld”, position: “bottom_bar”)

### 4. Zamana Göre Çıkan Yazıların Ayarı

_/home/pi/MagicMirror/modules/default/compliments_ dosyasının içerisinde **compliment.js** text editör ile açılır. 

_“Compliments:”_ registerindeki _“anytime:”_, _“morning:”_, _“afternoon:”_, _“evening:”_ registerlerine, sabah öğle ve akşamları ekranda görüntülenmesi istenilen yazılar girilir.

### 5. Haberler Bağlantısı

Haberler bilgisinin projeye eklenmesi içi,  _xml_ uzantılı _url_ kodunun elde edilmesi gerekmektedir.
Burada istediğimiz kaynaktan _xml_ uzantılı haber başlıklarını alabiliriz.
Projede Habertürk sitesinin yayınladığı manşetler _xml_ uzantılı _url_'si kullanılmıştır.

url: "http://www.haberturk.com/rss/manset.xml"

Projeye bu takvimi eklemek için; yukarıdaki _"xml"_ uzantılı _url_, **Config.js** dosyasının içerisinde _“Newsfeed”_ modülünde _"url:"_ kısmına yapıştırılır.

### 6. Hava Durumu Ayarları 

Havadurumu bilgisinin projeye eklenmesi bulunduğumuz şehrin http://www.openweathermap.org/ sitesindeki ID ve APK keylerini öğrenmemiz gerekmektedir.

**ID öğrenmek için;**

* http://www.openweathermap.org/ sitesine girilir.

* Burada bulunduğumuz şehir araması yapılır.

* İlgili şehire giriş yapıldığında arama çubuğundaki son 6 kod şehrin ID bilgisidir. Örneğin: https://openweathermap.org/city/745042

** APK key için**

Bu key, projelerde veya herhangi bir yerde kullanılması için kullanıcıya özel olarak üretilen açık kaynaklı kodlardır.
Bu kodu almak için;

* http://www.openweathermap.org/ sitesine girilir.

* Siteye kayıt olunur ve giriş yapılır.

* Sitede profil kısmında _MY API keys_ sayfasına girilir.

* Bu sayfada _Create Key_ başlığında bulunan Generate butonuna basılır ve _API KEY_ oluşturulur. Örneğin: b2a809c4376ca5e46c936483368ef0e3


Projeye Havadurumu bilgisini eklemek için; yukarıdaki _"xml"_ uzantılı _url_, **Config.js** dosyasının içerisinde _“Newsfeed”_ modülünde _"url:"_ kısmına yapıştırılır.

Projeye Havadurumu bilgisini eklemek için yukarıda elde ettiğimiz şehir ID ve APK KEY bilgilerini, **Config.js** dosyasının içerisinde _“Weather”_ modüllerinin içinde _locationID_ ve _apiKey _kısımlarına yapıştırılır. 

Örneğin: locationID: "745042", apiKey: "b2a809c4376ca5e46c936483368ef0e3"

### 7. Otomatik Başlatma Komutları /Bu kısmı net olarak açıklamak gerekiyor.i

Temel olarak hazırlanan ve konfigürasyonu yapılan uygulamayı sistem her açıldığında otomatik olarak çalıştırmak gerekmektedir.

Bu işlemi yapabilmek için aşağıdaki kod satırları kullanılmalıdır.

**Terminal kısmına;**

`sudo npm install -g pm2` ve `pm2 startup` kodları yazılır.

Ardından terminalde `sudo env..............` ile başlayan kod satırı kopyalanır ve terminale yapıştırılır.

`cd nano mm.sh` ile uygulamanın dosyasına girilir.

**Dosya içerisine;**

`cd MagicMirror` ve `npm start` kod satırları eklenir. 

Ardından CTRL+X ile sistemden çıkılır E+Enter ile sistem kaydedilir
 
`chmod +x mm.sh`
`pm2 start mm.sh`
`pm2 save`
`reboot`


### 8. Ekran Koruyucuyu Kapatma

Kullanılan işletim sistemi kendini otomatik olarak uyku moduna almaktadır. Projenin uygunluğu için uyku modunun kapatılması gerekmektedir.

Uyku modunu kapatmak için aşağıdaki kod satırları kullanılmalıdır.

**Terminal kısmına;**

İşletim sisteminin konfigürasyonlarının tutulduğu dosyayı açmak için `sudo nano /etc/lightdm/lightdm.conf ` kod satırı yazılır.

Terminal ekranına gelen dosyanın _Default _kısmına  `” xserver-command=X -s 0 dpms ” ` kod satırı eklenir.

Ardından CTRL+X ile sistemden çıkılır E+Enter ile sistem kaydedilir

Cihaz yeniden başlatılır ve uyku modunun kapandığı gözlenir.


















