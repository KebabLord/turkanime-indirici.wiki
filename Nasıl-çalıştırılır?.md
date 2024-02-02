Script'i çalıştırmak için 3 yol mevcut:

# Hazır exe ile çalıştırmak
Windows'taysanız önceden derlenmiş hazır EXE sürümlerinden birini [buradan](https://github.com/KebabLord/turkanime-indirici/releases) indirip çalıştırabilirsiniz.

# Pip ile kurmak
Bilgisayarınızda python yüklüyse pip paket yöneticisi ile kurabilirsiniz:
`python3 -m pip install -U turkanime-cli`

kullanmak için de tek yapmanız gereken terminalde: `turkanime` komutunu çalıştırmak.

# Source kod ile çalıştırmak
Önce git reposunu indirin, ister zip olarak ana sayfadan indirin, ister git clone yapın.
```sh
# Repo'yu indirmek
git clone https://github.com/Kebablord/turkanime-indirici
cd turkanime-indirici
# Gerekli modülleri kurmak
py -m pip install -r requirements.txt
# Script'i çalıştırmak
py -m turkanime_api.cli
```

Script sisteminizde yt-dlp, aria2c, mpv ve firefox'a ihtiyaç duyuyor.
Manuel olarak kurmak isterseniz [bu sayfayı](https://github.com/KebabLord/turkanime-indirici/wiki/Gereksinimleri-Manuel-Kurmak) inceleyebilirsiniz.