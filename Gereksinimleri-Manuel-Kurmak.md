Eğer windows'taysanız scripti başlattığınız anda script gereksinimleri kendisi kurmaya çalışacaktır.
Fakat herhangi bir sebepten dolayı script gereksinimleri kendi indirmeyi başaramaz veya siz kendiniz manuel olarak yapmak isterseniz diye gereksinimleri ve manuel kurulumlarını burada kabaca açıklayalım.

## Gereksinimler
```md
* geckodriver    Selenium'un firefox ile iletişim kurabilmesi için.
* mpv            Videoların oynatılabilmesi için.
* yt-dlp         (v8) Mpv'nin videoları oynatabilmesi ve videoları indirebilmemiz için.
* youtube-dl     (v7) yt-dlp ile aynı işlevi görüyor, v8 kullanıyorsanız gereksizdir.
* aria2c         İndirme işlemini aynı IDM gibi hızlandırabilmek için 
```

## Windows'ta gereksinimleri manuel kurmak.
* geckodriver.exe: https://github.com/mozilla/geckodriver/releases
* sürüm 8'i kullanıyorsanız yt-dlp.exe: https://github.com/yt-dlp/yt-dlp/releases
* Windows'ta MPV'yi sourceforge'dan indirebilirsiniz: https://sourceforge.net/projects/mpv-player-windows/files/
* Aria2c.exe: https://github.com/aria2/aria2/releases/latest
* sürüm 7'yi kullanıyorsanız youtube-dl: https://github.com/ytdl-org/youtube-dl/releases
  * youtube-dl kullanacaksanız [vcredist_x86](https://www.microsoft.com/en-us/download/details.aspx?id=40784)'yı da kurmalısınız.

Gereksinimleri indirdikten sonra exe veya pip sürümünü kullanıyorsanız C:\Users\Kullanıcı Adın\TurkAnimu\ klasörüne veya sistem PATH'ında olan bir klasöre, source kodu versiyonunu kullanıyorsanız da repo'nun içine taşımalısınız ki script bu yazılımlara erişebilsin.

## Linux'ta kurulum.
Pip ile turkanime-cli paketini kuralım
```sh
pip install turkanime-cli
```

Gereksinimleri kuralım
```sh
sudo apt install mpv aria2c
pip install yt_dlp
# Sonra da uygun geckodriver binary'sini github'dan indirdikten sonra $PATH içindeki klasörlerden birine taşıyabilirsiniz
```
Geckodriverı nasıl kuracağınızı bilmiyorsanız:
- https://askubuntu.com/a/871077
- https://www.baeldung.com/linux/geckodriver-installation#github-repository

Sonra da script'i `turkanime` komutunu çalıştırarak başlatabilirsiniz.