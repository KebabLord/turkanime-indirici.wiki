Eğer windows'taysanız scripti başlattığınız anda script gereksinimleri kendisi kurmaya çalışacaktır.
Fakat herhangi bir sebepten dolayı script gereksinimleri kendi indirmeyi başaramaz veya siz kendiniz manuel olarak yapmak isterseniz diye gereksinimleri ve manuel kurulumlarını burada kabaca açıklayalım.

## Gereksinimler
```md
* mpv            Videoların oynatılabilmesi için.
* yt-dlp         Mpv'nin videoları oynatabilmesi ve videoları indirebilmemiz için.
* aria2c         İndirme işlemini aynı IDM gibi hızlandırabilmek için
```

## Windows'ta gereksinimleri manuel kurmak.
* yt-dlp: https://github.com/yt-dlp/yt-dlp/releases
* Windows'ta MPV'yi sourceforge'dan indirebilirsiniz: https://sourceforge.net/projects/mpv-player-windows/files/
* Aria2c: https://github.com/aria2/aria2/releases/latest

Gereksinimleri indirdikten sonra exe veya pip sürümünü kullanıyorsanız C:\Users\Kullanıcı Adın\TurkAnimu\ klasörüne veya sistem PATH'ında olan bir klasöre, source kodu versiyonunu kullanıyorsanız da repo'nun içine taşımalısınız ki script bu yazılımlara erişebilsin.

## Linux'ta kurulum.
Pip ile turkanime-cli paketini kurabilirsiniz:
```sh
$ sudo apt install mpv aria2c python3-tk
$ pip install turkanime-cli --break-system-packages
# Ardından script'i turkanime komutuyla başlatabilirsiniz:
$ turkanime
```

Veya source koddan çalıştırmak isterseniz:
```sh
$ sudo apt install mpv aria2c python3-tk
$ git clone https://github.com/Kebablord/turkanime-indirici
$ cd turkanime-indirici
$ pip install -r requirements.txt --break-system-packages
$ python3 -m turkanime_api.cli # Bu şekilde scripti başlatabilirsiniz.
```