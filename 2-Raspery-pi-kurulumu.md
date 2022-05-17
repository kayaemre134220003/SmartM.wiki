2	Raspery pi kurulumu
 
2.1	1-Sd Formatter
En az 8 GB hafızalı SD kart seçilmelidir. Ve bu karta aşağıdaki program aracılığıyla format atılmalıdır.
https://www.sdcard.org/downloads/formatter_4/

2.2	 Raspbian İşletim Sistemi
İşletim sisteminin yükleneceği SD kart, uygulamanın çalıştırıldığı bilgisayar donanımına takılır. 
Raspberry Pi Imager’de ilgili SD kart seçilerek uygulamanın önerdiği son sürüm işletim sistemi SD karta yüklenir.
https://www.raspberrypi.com/software/
 

2.3	VNC Server Kurulumu
Akıllı ayna donanımını VNC Server kullanarak uzaktan erişebilir hale getirmeliyiz. Bu uygulama, proje geliştirilmesinde çok faydalı olacaktır.
Raspberry Pi OS işletim sistemine uygulamayı indirmek için Terminal ekranı açılır.
Sırasıyla;
sudo apt-get update //İşletim sistemini güncellemek için.
sudo apt-get install realvnc-vnc-server //Uygulamayı indirmek için.

Ayrıca, işletim sisteminde VNC arayüzünü etkinleştirmek gerekmektedir.
Sırasıyla; Menu > Preferences > Raspberry Pi Configuration > Interfaces penceresinden VNC ve SSH ikonunu aktif etmek gerekmektedir.




























asdasdsa
asdasd
