https://docs.magicmirror.builders/getting-started/installation.html


1)	Node.js versiyonunun son sürümü indirilir ve kurulur
curl -sL https://deb.nodesource.com/setup_16.x | sudo -E bash -
sudo apt install -y nodejs
2)	AkıllıAyna yazılımının indirilmesi
git clone https://github.com/MichMich/MagicMirror
3)	Yazılımın içine girme
cd MagicMirror/
4)	Uygulama indirilir
npm install --only=prod --omit=dev
5)	Temel konfigürasyon sayfası kopyalanır
cp config/config.js.sample config/config.js
6)	Uygulama Başlatılır
npm run start


3.1	Akıllı Ayna Kurulum-Ayarları
 **Terminalde kullanacağımız 2 komut satırı
cd MagicMirror // MagicMirror dosyasının içerisine girilir.
npm run start  //MagicMirror uygulaması çalıştırılır.
Uygulamadn çıkmak için CTRL Q
Yakınlaştırmak için CTRL  -
Default ayar için CTRL 0

3.1.1	Uygulama Dilinin TR Ayarı 
Raspbian işletim sisteminde “Raspberry Pi Configuration” penceresinde “Localisation” başlığındaki “Locale” ve “Keyboard” ayarları Türkçe yapılır. 
Daha sonra,  MagicMirror uygulamasının içerisinde yer alan Config.js dosyasının içerisinde “Language” başlığında “en” yerine “tr”.
 
3.1.2	Takvim Bağlantısı 
https://calendar.google.com/calendar/u/0/r/settings/calendar/dHIudHVya2lzaCNob2xpZGF5QGdyb3VwLnYuY2FsZW5kYXIuZ29vZ2xlLmNvbQ?pli=1

url: "https://calendar.google.com/calendar/ical/tr.turkish%23holiday%40group.v.calendar.google.com/public/basic.ics"
 
** "Bu link google takvimden alınmıştır.Resmi tatil ve özel günleri göstermektedir.
Kişisel takvim ayarlarınızı eklemek için google hesabınızla giriş yaptıktan sonra takvim-ayarlar kısmından "İCS" uzantılı adresi kopyalayarak aynı yere yapıştırınız.

3.1.3	Ekran Merkezine Yazı Yazdırılması
/home/pi/MagicMirror/modules/default/Helloworld dosyasının içerisinde helloworld.js text editör ile açılır. Defaults: bağlığında bulunan text: registerine Ekran merkezine yazılması gereken yazı yazdırılır ( text: “MagicM” )
Daha sonra,  /home/pi/MagicMirror/config dosyasının içerisindeki config.js text editör ile açılır.  “Modules:” başlığındaki modüle: registerine “helloworld” registeri yazılır ve dosya çağırılır.
Position: registerine “bottom_bar” yazılarak ilgili yazının alt merkeze yazdırılması sağlanır. 
( modüle: “helloworld”, position: “bottom_bar”)

3.1.4	Zamana Göre Çıkan Yazıların Ayarı
/home/pi/MagicMirror/modules/default/compliments dosyasının içerisinde compliment.js text editör ile açılır. “Compliments:” registerindeki “anytime:”, “morning:”, “afternoon:”, “evening:” registerlerine, sabah öğle ve akşamları ekranda görüntülenmesi istenilen yazılar girilir.

 
3.1.5	Haberler Bağlantısı
Haberlerini eklemek istediğiniz sitenin linkini bularak ilgili yere ekleyebilirsiniz.
https://www.haberturk.com/rss/anasayfa
Örnek haber sitesi: 
url: "http://www.haberturk.com/rss/manset.xml"
 
3.1.6	Hava Durumu Ayarları 
Bulunduğumuz şehrin lokasyon İD ve APKeyini öğrenmemiz gerekiyor. 

http://www.openweathermap.org
https://openweathermap.org/city/745042
 
İStanbul için ;
İD: 745042 https://openweathermap.org/city/745042
APK: b2a809c4376ca5e46c936483368ef0e3

 
 
 
3.1.7	7-Otomatik Başlatma Komutları /Bu kısmı net olarak açıklamak gerekiyor.
sudo npm install -g pm2
pm2 startup
sudo env.............. //Terminalde yazan satırını kopyala yapıştır enter
cd
nano mm.sh
 
Dosya içine;
cd MagicMirror
npm start
//CTRL+X ile sistemden çıkılır
//E+Enter ile sistem kaydedilir
 
chmod +x mm.sh
pm2 start mm.sh
pm2 save
reboot

3.1.8	Ekran Koruyucuyu Kapatma
Cihaz içerisinde terminale giriş yapın.
Adım 2 : sudo nano /etc/lightdm/lightdm.conf komutu dosyayı editör ile açalım.
Adım 3 : Ardından [Defaults]kısmının alt tarafına ” xserver-command=X -s 0 dpms ” ekleyelim ve ” ctrl + x ” ile çıkalım ” Y ” ile kaydedelim.
Cihazı yeniden başlatın ve işlem bu kadar.
