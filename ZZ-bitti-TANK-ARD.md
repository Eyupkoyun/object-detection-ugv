Kullanılan malzemeler
- Mega 2560 pro mini (muhtemelen arduino uno ile de yapılabilir)
- oyun kolu(bendeki logitech f310)
- laptop veya bluetotth özelliği olan bir bilgisayar-console uygulamasını çalıştırıp joysticki tanka bağlamak için gerekli
- l298n motor sürücü
- 2 tane 130 rpm 4kg/cm torklu dc motor( tank daha agır yapacaksanız daha güçlü, hafif yapacaksanız daha uygun bir motot kullanabilirsiniz)
- 1 tane buck converter(lm2596)-isterseniz 7805 regülatör de kullanılabilir ama ısınır muhtemelen
- iletişim için hc06 bluetooth modulu(LoRa kullanılabilir kendim deneyimledim onunla da gayet güzel oluyor)
- 2 adet servo motor(1 tanesi kesin 360-continious servo olsun ki kule 360+ derece dönebilsin. namlu çin ister açılı servo isterseniz yine continious servo kullanın. ben ikisi için de continious kullandım)
- engel algılama için mz80 
- batarya-ben sarjlı matkap bataryası kullandım 12v li-ion
- 1 adet pasif buzzer(isteğe baglı)
- 1 adet lazer modulu-namlu nereye bakıyor anlamak için (isteğe baglı)
- 4 adet led (isteğe baglı)
- şase için gerekli metal-dişli-yay-cıvata-kapil
- civata-pul-somun
- breadbord
- jumper kablolar
- direnc-diyot vb 

eklenebilecek özellikler
- irfz44n veya 46n ile ateşleme sistemi yapılabilir, ufoların içindne cıkan teller vey nikrom teller veya herhangi bir resistans içerisindeki tellerden elde edipufak bir düzenek ile ateşleme sistemi yapılabilir.
- engel algılama tek taraflı, yani engel algılayınca kaçıyor isterseniz labirent çözen bir tank yapmak da mümkün, ben kendimce hazırladıgım kodu verecegim ama kontrol etme fırsatım olmadı siz üstüne gidebilirsiniz, ayrıca 2 tane daha mz80 alırsanız 3 yönlü engel algılama yapabilirsiniz.
- mpu6050 ile titreşimleri algılayıp ufak bir model üreterek tankın nasıl bir yüzeyde gittiğini algılatarak ona göre işlem yaptırılabilir, mesela taş bir zemindeki titreşimleri algıladıgında hızı düşürme gibi işlemler yaptırılabilir.


neler gerekebilir
- taş motoru-eğer metal kesecekseniz
- kaynak makinesi-kaynak gerekecekse
- ince metal plakalar-kaplama yapacaksanız(bence gereksiz)
- havya-lehim-pasta v.b-eger baglantıların daha kaliteli olmasını istiyorsanız.
- matkap
- 

https://www.robotistan.com/12v-25mm-130-rpm-reduktorlu-dc-motor 
https://www.robocombo.com/SG90-RC-Servo-Motor,PR-141.html
https://www.robocombo.com/7805-5V-Voltaj-Regulatoru,PR-786.html 7805 kullanacaksanız.
https://www.robocombo.com/L298N-DCStep-Motor-Surucu-Karti,PR-170.html
https://www.robocombo.com/HC06-Bluetooth-Modulu-Pin-Cikisli
https://www.robocombo.com/MZ80-Dijital-Mesafe-Sensoru,PR-1096.html
https://www.robocombo.com/%C4%B1rfz44n-mosfet1 ateşleme sistemi yapacaksanız. buna mutlaka sogutucu da gerekir haberiniz olsun
10k 1k 330ohm direncler de lazım. motor sürücüyü korumak isterseniz  schottky diyotlar ile köprü yapablirsiniz.
bunlar linklerini bulduklarım bazı malzemeleri dükkanlardan aldım, siz kendinize alışveriş listesi oluşturun ne olur ne olmaz.
