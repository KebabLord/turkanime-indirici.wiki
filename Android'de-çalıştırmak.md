Biraz meşakatli olsa da script'i android'de çalıştırmak mümkün.<br>
<img  height="400" alt="image" src="https://github.com/user-attachments/assets/bde6147a-f8e4-4b00-b52d-ca511b468b26" />

# Kurulum
İlk olarak termux terminal emülatörünü kurmanız gerekiyor. İster [play store](https://play.google.com/store/apps/details?id=com.termux&hl=tr&pli=1)'dan, ister [fdroid](https://f-droid.org/packages/com.termux/)'den kurabilirsiniz.

Ardından termux'u açıp gerekli paketleri kurmamız gerekiyor:
```
pkg update
pkg upgrade
pkg install mpv python3 python-tkinter aria2 python-yt-dlp -y
```

Ardından gereksinimleri android desteği için manuel kurmalıyız:
```
pip install curl_cffi --upgrade --pre
pip install pycryptodome appdirs "rich>=13.0.0" easygui questionary yt-dlp requests
```

Artık scripti kurabiliriz:
```
pip install --no-deps turkanime-cli
```

Script'i başlatmadan önce, yt-dlp'nin termux'ta çalışması için şu patch'i uygulamamız gerekiyor, çünkü paket yöneticileri dandik bir iş çıkarmış:
```
sed -i "1s|^#\!.*|#\!$(which python)|" "$(which yt-dlp)"
```

Artık script'i çalıştırabiliriz, lakin indirilen animeler termux dizinine indirilecektir, bu dizine telefonunuzdan erişmek zor.
O yüzden sdcard'a indirme yapmak üzere ayarlamalıyız.
* Adım 1: Uygulama ayarlarından termux'a gelmeli, izinler'e gelmeli, ve "dosyalara" erişim izni vermeliyiz.
* Adım 2: Konfigürasyonun oluşması için script'i açıp kapatmalıyız:
```
# Bu komutla script'i başlatabilirsiniz:
turkanime
# Script'i açtıktan sonra kapatmalı ve termux'u yeniden başlatmalısınız ki dosya ayarlarınız geçerli olsun.
```
* Adım 3: İndirme dizinini değişmek için şu komutu çalıştırmalısınız:
```
mkdir /sdcard/TurkAnime
sed -i 's;".";"/sdcard/TurkAnime";g' TurkAnimu/ayarlar.json
```

Bu kadardı artık tamamen hazırız. İndirilen videoları dosya yöneticinizde "TurkAnime" klasöründe bulabilirsiniz.

# Kullanım
Script'i her kullanmak istediğinizde termux'u açmalı ve `turkanime` komutunu çalıştırmalısınız.
Termux'taki yukarı aşağı ok tuşlarıyla navigasyon sağlayabilir, enter tuşuyla seçim yapabilirsiniz, indireceğiniz bölümleri indirilmek üzere işaretlemek için boşluk tuşuna basmalısınız.

Termux'un arkaplanda batarya tasarrufu cart curt için öldürülmemesi için "Acquire wakelock" tuşuyla arkaplanda çalışmayı aktive edebilirsiniz.
<br><img  height="400" alt="image" src="https://github.com/user-attachments/assets/d8ddca63-042a-47bf-8bf0-f504e6e5a657" />


# Video İzleme
Yukarıdaki tüm adımları tamamladığınızda video indirebilir hale geliyor olsanızda script içinden videoyu indirmeden izle özelliğini kullanmaya çalıştığınızda script hata verip kendini kapatacaktır. Bu sorunu çözmek için termux'a bir görsel desktop arayüzü kurmanız ardından bu görsel arayüze VNC ile falan bağlanmanız gerekiyor, extra meşakatli bir iş ama buraya başlangıç noktası olsun diye referansı bırakıyorum:<br>
https://wiki.termux.com/wiki/Graphical_Environment




