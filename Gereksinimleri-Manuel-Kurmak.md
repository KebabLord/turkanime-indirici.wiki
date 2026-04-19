Eğer windows'taysanız scripti başlattığınız anda script gereksinimleri kendisi kurmaya çalışacaktır.
Fakat herhangi bir sebepten dolayı script gereksinimleri kendi indirmeyi başaramaz veya siz kendiniz manuel olarak yapmak isterseniz diye gereksinimleri ve manuel kurulumlarını burada kabaca açıklayalım.

## Gereksinimler
```md
* mpv            Videoların oynatılabilmesi için.
* yt-dlp         (v8) Mpv'nin videoları oynatabilmesi ve videoları indirebilmemiz için.
* youtube-dl     (v7) yt-dlp ile aynı işlevi görüyor, v8 kullanıyorsanız gereksizdir.
* aria2c         İndirme işlemini aynı IDM gibi hızlandırabilmek için 
```

## Windows'ta gereksinimleri manuel kurmak.
* yt-dlp.exe: https://github.com/yt-dlp/yt-dlp/releases
* Windows'ta MPV'yi sourceforge'dan indirebilirsiniz: https://sourceforge.net/projects/mpv-player-windows/files/
* Aria2c.exe: https://github.com/aria2/aria2/releases/latest

Gereksinimleri indirdikten sonra exe veya pip sürümünü kullanıyorsanız C:\Users\Kullanıcı Adın\TurkAnimu\ klasörüne veya sistem PATH'ında olan bir klasöre, source kodu versiyonunu kullanıyorsanız da repo'nun içine taşımalısınız ki script bu yazılımlara erişebilsin.

## Linux'ta kurulum.
Pip ile turkanime-cli paketini kurabilirsiniz:
```sh
pip install turkanime-cli --break-system-packages
sudo apt install mpv aria2c python3-tk

Sonra da script'i `turkanime` komutunu çalıştırarak başlatabilirsiniz.