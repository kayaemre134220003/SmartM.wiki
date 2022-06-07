# PROJE ÖZETİ
Projede kullanılan malzemeler ve projenin blok diyagramı aşağıdadır.
İnsanlık için bilgi ve bilginin kontrolü çok önemlidir. Güne başlamadan önce gündelik bilgileri elde edip günü bu bilgilere göre planlamak faydalı olacaktır. Ayrıca önemli notları/toplantıları hatırlamak işlerin aksatılmasının önüne geçecektir.
Çoğu insan güne elini yüzünü yıkayıp aynaya bakarak başlar. Bu, güne dinç başlamak için önemlidir. 
Bu proje kapsamında; önemli bilgileri bize hatırlatacak Akıllı Ayna teknolojisi geliştirilmesi hedeflenmektedir. Bu proje; güne zinde başlamanın yanı sıra planlı başlamamızı ve gündelik bilgileri elde ederek devam etmemizi sağlayacaktır. Akıllı Ayna projesi; Konum Bilgisi, Hava Durumu Bilgisi, Haberler, Saat, Tarih, Mailler, Günlük Faaliyetler, Önemli Notlar vb. gündelik bilgileri sunacaktır.
Ayrıca Google Assistant kullanılarak ses komutlarıyla cihaz ses kontrollü bir sistem haline gelmiştir.

![image](https://user-images.githubusercontent.com/105670080/170833565-ee420371-d2a4-44bf-9cc8-e98c0d6ea4c0.png)


![image](https://user-images.githubusercontent.com/105670080/170833578-73bff6e1-9e37-4ed6-835c-ec3849a18088.png)


## Sistemin Kurulumu

* Projede gündelik bilgilerin internet aracılığıyla alınması gerekmektedir. İnternetten alınan veriyi anlamlandırabilmek ve kullanıcıya erişimini sağlamak için mikroişlemcili kartlar kullanılacaktır. Projede Birleşik Krallık’ta bulunan Raspberry Pi vakfı tarafından geliştirilen Raspberry Pi2 modeli kullanılacaktır. Raspberry Pi cihazı [single-board computer] (SBC)'dir. Birçok özelliği konnektörler vasıtasıyla kullanıcıya sunulmuştur. (HDMI, USB, SD Kart, Display Bağlantısı vs). 
* Raspberry Pi cihazındaki bilgileri kullanıcıya eriştirebilmek için Display Bağlantısı aracılığıyla Raspberry Pi firmasının orijinal ekranı olan “7” inch Dokunmatik Ekran” kullanılmıştır. Kullanılan ekranın firmanın orjinal ekranı olması görüntünün kalitesi açısından önem arz etmektedir.
* Bilgileri göstermesi için kullanılacak ekrana ayna özelliğini kazandırmak için 15x20 Cm'lik reflekte cam kullanılacaktır. Bu cam, Raspberry pi cihazının bilgilerini sunduğu Display ekranının hemen önüne yerleştirilir. Reflekte camlar, arka planlarının siyah olduğu durumlarda ayna özelliği taşırken beyaz renkli ışıkların olduğu yerlerde ise ayna özelliğini yitirecektir. Reflakte camın arkasına yerleştirilen ekranın arka planı siyah olacak, bilgiler ise beyaz renkte olacaktır. Bu sayede bilgilerin olduğu kısımlar aynada net bir şekilde görünürken, bilgilerin olmadığı kısımlarda ayna özelliği maksimum seviyede olacaktır.
* Akıllı ayna sistemine ses komutu ile kontrol etmek için mikrofon kullanılacaktır. Raspberry pi cihazının mikrofon girişi olmadığı için USB özelliğiyle çalışan Mikrofon kullanılmıştır.
* Verilen ses komutuna karşılık verilen sesi duymak için ses çıkışına Hoparlör bağlanmalıdır.
* 8 Gb'lik hafıza kartını Raspberry pi cihazının SD Kart girişine takılmalıdır.
* Raspberry pi 2 modelinde Wi-Fi özelliği olmadığı için cihazı internete bağlamak için 2 mt uzunluğunda ethernet kablosu ile internet erişimi sağlanmalıdır. 
    
Gerekli bağlantıları ve entegrasyonu sağladıktan sonra projenin yazılım aşaması için bir sonraki aşamaya geçilmesi gerekmektedir.

# RASPBERRY Pİ İŞLETİM SİSTEMİ KURULUMU

## 1. SdFormatter## 

En az 8 GB hafızalı SD kart seçilmelidir. Ve bu karta aşağıdaki program aracılığıyla format atılmalıdır.

https://www.sdcard.org/downloads/formatter_4/

## 2. Raspbian İşletim Sistemi

İşletim sisteminin yükleneceği SD kart, uygulamanın çalıştırıldığı bilgisayar donanımına takılır. 
Raspberry Pi Imager’de ilgili SD kart seçilerek uygulamanın önerdiği son sürüm işletim sistemi SD karta yüklenir.

https://www.raspberrypi.com/software/

![image](https://user-images.githubusercontent.com/105670080/170833865-6ce409d6-9ab7-46e3-91bf-2a064a3e4b6a.png)

## 3. VNC Server Kurulumu

Akıllı ayna donanımını VNC Server kullanarak uzaktan erişebilir hale getirmeliyiz. Bu uygulama, proje geliştirilmesinde çok faydalı olacaktır.
Raspberry Pi OS işletim sistemine uygulamayı indirmek için Terminal ekranı açılır.
Sırasıyla;

`sudo apt-get update //İşletim sistemini güncellemek için.`

`sudo apt-get install realvnc-vnc-server //Uygulamayı indirmek için.`

Ayrıca, işletim sisteminde VNC arayüzünü etkinleştirmek gerekmektedir.
Sırasıyla; `Menu > Preferences > Raspberry Pi Configuration > Interfaces` penceresinden VNC ve SSH ikonunu aktif etmek gerekmektedir.

# AKILLI AYNA PROJESİNİN İNDİRİLMESİ VE KURULUM AYARLARI

## 1. Akıllı Ayna Uygulamasının İndirilmesi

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

## 2. Kurulum Ayarları

Terminalde kullanacağımız 2 komut satırı olacak.

MagicMirror dosyasının içerisine girmek için: `cd MagicMirror`

MagicMirror uygulamasını çalıştırmak için: `npm run start`

Uygulamadn çıkmak için **_CTRL Q_**

Yakınlaştırmak için **_CTRL  -_**

Default ayar için **_CTRL 0_**

### 3. Uygulama Dilinin TR Ayarı

Raspbian işletim sisteminde _“Raspberry Pi Configuration”_ penceresinde _“Localisation”_ başlığındaki _“Locale”_ ve _“Keyboard”_ ayarları Türkçe yapılır. 
Daha sonra,  **MagicMirror** uygulamasının içerisinde yer alan **Config.js** dosyasının içerisinde _“Language”_ modülünde _“en” _yerine _“tr”_ yazılır.

### 4. Takvim Bağlantısı 
Bu ayarda kişisel takvim ayarları yapılmaktadır. Bu çalışmada google takvimde yayınlanan Türkiye'deki Resmi Tatiller ve Özel Günleri gösteren takvim kullanılmıştır.

_https://calendar.google.com/calendar/ical/tr.turkish%23holiday%40group.v.calendar.google.com/public/basic.ics_

Projeye bu takvimi eklemek için; yukarıdaki _"ics"_ uzantılı _url_ , **Config.js** dosyasının içerisinde _“Calendar”_ modülünde _"url:"_ kısmına yapıştırılır.


Not!:"Bu link google takvimden alınmıştır.Resmi tatil ve özel günleri göstermektedir.
Kişisel takvim ayarlarınızı eklemek için google hesabınızla giriş yaptıktan sonra takvim-ayarlar kısmından _"ics"_ uzantılı adresi kopyalayarak aynı yere yapıştırınız.

### 5. Ekran Merkezine Yazı Yazdırılması

_/home/pi/MagicMirror/modules/default/Helloworld_ dosyasının içerisinde **helloworld.js** text editör ile açılır.

_"Defaults:"_ bağlığında bulunan _"text:"_ registerine Ekran merkezine yazılması gereken yazı yazdırılır. _Örneğin: ( text: “SmartM” )_

Daha sonra,  _/home/pi/MagicMirror/config_ dosyasının içerisindeki **config.js** text editör ile açılır.

_“Modules:”_ başlığındaki _"modüle:"_ registerine _“helloworld”_ registeri yazılır ve dosya çağırılır.

_"Position:" _registerine _“bottom_bar”_ yazılarak ilgili yazının alt merkeze yazdırılması sağlanır. 

Örneğin: ( modüle: “helloworld”, position: “bottom_bar”)

### 6. Zamana Göre Çıkan Yazıların Ayarı

_/home/pi/MagicMirror/modules/default/compliments_ dosyasının içerisinde **compliment.js** text editör ile açılır. 

_“Compliments:”_ registerindeki _“anytime:”_, _“morning:”_, _“afternoon:”_, _“evening:”_ registerlerine, sabah öğle ve akşamları ekranda görüntülenmesi istenilen yazılar girilir.

### 7. Haberler Bağlantısı

Haberler bilgisinin projeye eklenmesi içi,  _xml_ uzantılı _url_ kodunun elde edilmesi gerekmektedir.
Burada istediğimiz kaynaktan _xml_ uzantılı haber başlıklarını alabiliriz.
Projede Habertürk sitesinin yayınladığı manşetler _xml_ uzantılı _url_'si kullanılmıştır.

url: "http://www.haberturk.com/rss/manset.xml"

Projeye bu takvimi eklemek için; yukarıdaki _"xml"_ uzantılı _url_, **Config.js** dosyasının içerisinde _“Newsfeed”_ modülünde _"url:"_ kısmına yapıştırılır.

### 8. Hava Durumu Ayarları 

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

### 9. Otomatik Başlatma Komutları

Temel olarak hazırlanan ve konfigürasyonu yapılan uygulamayı sistem her açıldığında otomatik olarak çalıştırmak gerekmektedir.

Bu işlemi yapabilmek için PM2 eklentisi kullanılacaktır.

PM2, Node.js uygulamalarını çalıştırmak ve yönetmek için kullanılan Process Management Module'ün kısaltmasıdır. 

PM2 eklentisini kurmak için aşağıdaki adımlar uygulanır.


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


### 10. Ekran Koruyucuyu Kapatma

Kullanılan işletim sistemi kendini otomatik olarak uyku moduna almaktadır. Projenin uygunluğu için uyku modunun kapatılması gerekmektedir.

Uyku modunu kapatmak için aşağıdaki kod satırları kullanılmalıdır.

**Terminal kısmına;**

İşletim sisteminin konfigürasyonlarının tutulduğu dosyayı açmak için `sudo nano /etc/lightdm/lightdm.conf ` kod satırı yazılır.

Terminal ekranına gelen dosyanın _Default _kısmına  `” xserver-command=X -s 0 dpms ” ` kod satırı eklenir.

Ardından CTRL+X ile sistemden çıkılır E+Enter ile sistem kaydedilir

Cihaz yeniden başlatılır ve uyku modunun kapandığı gözlenir.


# Akıllı Ayna Uygulamasına Google Assistant API ekleme

SmartM Akıllı Ayna projesine Google Assistant API eklemek için aşağıda verilen sitedeki bilgiler kullanılacaktır.
Bu sitede detaylı olarak anlatım verilmiştir.
Ben bu kısımda sadece dikkat edilmesi gereken hususları belirteceğim.

https://wiki.bugsounet.fr/en/MMM-GoogleAssistant

Sitede Guide başlığı altındaki adımları uygulayarak projeye Google Assistant API eklenir.

[Installation](https://wiki.bugsounet.fr/en/MMM-GoogleAssistantv4/Installation)

[Credentials Setup](https://wiki.bugsounet.fr/en/MMM-GoogleAssistantv4/SetupCredentials)

[Configuration](https://wiki.bugsounet.fr/en/MMM-GoogleAssistantv4/Configuration)

[Extented plugins](https://wiki.bugsounet.fr/en/MMM-GoogleAssistantv4/ExtentedPlugins)

[Before the first start](https://wiki.bugsounet.fr/en/MMM-GoogleAssistantv4/Beforethefirststart)

[Magical Tools and Updating](https://wiki.bugsounet.fr/en/MMM-GoogleAssistantv4/Tools) 

**Dikkat Edilmesi Gerekenler**
* Öncelikle Guide başlığı altındaki maddeler sırasıyla yapılmalı.

* İçerikteki bilgiler girilirken, kendinize ait olması gerekenler ve geliştiriciye ait olan bilgileri birbirine karıştırmamaya dikkat edilmeli.
Örneğin  [Credentials Setup](https://wiki.bugsounet.fr/en/MMM-GoogleAssistantv4/SetupCredentials) başlığında  **Authorized redirect URIs** kısmında geliştiricinin mail adresi girilmeli. Ben burada kendi mail adresimi girdiğim için bu [Before the first start](https://wiki.bugsounet.fr/en/MMM-GoogleAssistantv4/Beforethefirststart) aşamasını yapamamıştım.

* GoogleAssistant eklentisini çalıştırmak için ekstra eklentiler gerekli. [Extented plugins](https://wiki.bugsounet.fr/en/MMM-GoogleAssistantv4/ExtentedPlugins) başlığında en altta yazılan notu dikkatli okumak gerekli. GoogleAssistant kullanmak için Gateway, EXT-Detector ve EXT-Alert eklentilerinin de indirilmesi gerektiği yazıyor. Ben buradaki açıklamayı dikkat etmemiştim ve bu yüzden uygulamayı çalıştıramamıştım.

Genel olarak Rehber yazıyı dikkatlice okuyup dikkatlice uygulamak gerekiyor. Başka bir sorunla karlılaşmadan uygulamayı doğru bir şekilde çalıştırdım.

Umarım faydalı bir yazı olmuştur. Projeyi yapacaklara şimdiden kolaylıklar diliyorum.



















