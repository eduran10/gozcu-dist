# Gözcü

Okullardaki etkileşimli tahta (ETAP/Pardus) ve BTS bilgisayarlarını yönetmek için özgür yazılım.
İki parçadan oluşur:

- **Gözcü - Sunucu**: öğretmen bilgisayarında çalışır, istemcileri listeler ve yönetir.
- **Gözcü - İstemci**: yönetilen bilgisayarlarda arka plan servisi olarak çalışır.

Debian tabanlı sistemler (ETAP, Pardus) için, eski donanım da düşünülerek geliştirilmiştir.

## Durum: BETA

Gözcü geliştirme aşamasındadır ve kararlı sürüm değildir.

- Okulda kullanmadan önce kendi ortamınızda test edin.
- Sürümler arasında ayar veya protokol uyumsuzlukları olabilir. Sunucu ve istemci sürümlerinin uyumlu olması gerekir.
- Program, lisansı gereği **hiçbir garanti verilmeden** dağıtılır.
- Hata ve önerileriniz için <https://github.com/eduran10/gozcu-dist/issues> adresini kullanabilir veya <duran.erkan@gmail.com> üzerinden iletişime geçebilirsiniz.

## İndirme ve kurulum

Hazır `.deb` paketleri: <https://github.com/eduran10/gozcu-dist/releases>
(Resmî sürümler yalnızca bu adresteki release'lerdir.)

1. Öğretmen bilgisayarına `gozcu-sunucu_*.deb` paketini kurun (çift tıklayın ya da `sudo apt install ./gozcu-sunucu_*.deb`).
2. Sunucuda **Configure** bölümünden PSK oluşturun. PSK yoksa sunucu ve istemci başlamaz.
3. **Settings** bölümünden etkileşimli tahtalar ve öğrenci bilgisayarları için gerekli ayarları ve profilleri belirleyin.
4. **Authenticator** bölümünden öğretmenlere ait doğrulama kodlarını oluşturun ve öğretmenlerin telefonlarına tanımlayın.
5. **Flash Memories** bölümünden öğretmenlere ait USB Bellek tanımlamalarını yapın.
6. Yine **Configure** bölümünden **kendi okulunuzun** PSK'sını içeren hazır istemci deb paketini oluşturun.
7. Etkileşimli tahtalara ve öğrenci bilgisayarlarına bu hazır paketi kurun. Başka okulun paketi kurulursa istemci sunucuya bağlanamaz.

PSK dosyasını (`/etc/gozcu.psk`) ve hazır paketleri başkalarıyla paylaşmayın.


## Güvenlik modeli

- Sunucu ve tüm istemciler aynı ön paylaşımlı anahtarı (`/etc/gozcu.psk`) kullanır.
- Öğretmen doğrulama kodlarını (TOTP) ve USB seri numaralarını içeren `flash_db`, çevrimdışı kilit açma yapılabilmesi için istemcilere gönderilir.
- Bu nedenle istemci bilgisayarlarda **root/yönetici erişimi olan** biri `/etc/gozcu.psk` dosyasını okuyup `flash_db` içindeki kayıtları çözebilir veya sunucuyu taklit edebilir.
- Güvenlik için: öğrenci hesaplarına `sudo`/root yetkisi vermeyin, PSK olarak en az 12 karakterli güçlü bir ifade seçin ve hazır paketleri okul dışıyla paylaşmayın.

## Kaynak kod ve kaynaktan çalıştırma

Her sürümün tam kaynak kodu, <https://github.com/eduran10/gozcu-dist/releases> sayfasında
paketle birlikte `gozcu-sunucu-<sürüm>-src.tar.gz` ve `gozcu-istemci-<sürüm>-src.tar.gz` dosyaları olarak indirilebilir.
Geliştirme deposu şimdilik özeldir.
Aşağıdaki çalıştırma ve derleme adımları bu arşivle yapılır.

Gereksinimler: Python 3 ve `requirements.txt` içindeki paketler (PyQt5 dahil).

```
pip install -r requirements.txt
python3 deb.py INITDB        # settings_db ve flash_db yoksa şablondan oluşturur
python3 gozcu_sunucu.py
python3 gozcu_istemci.py
```

- `settings_db` ve `flash_db` **depoda bulunmaz**; kullanıcı verisi, şifreler ve PSK içerebilecekleri için
  `.gitignore` ile dışarıda tutulur. `INITDB` bunları `templates/*.sql` şemalarından üretir:
  `settings_db` varsayılan ET/PC kayıtlarıyla, `flash_db` boş gelir. Var olan dosyalara dokunulmaz.
- PSK de depoda yoktur. Sunucuda **Configure** bölümünden kendi PSK'nızı oluşturun.
- Docker ile geliştirme için Dockerfile dosyasını ve Makefile kurallarını inceleyin.

## Derleme (isteğe bağlı)

```
pyinstaller --onedir --windowed --clean --name gozcu-sunucu gozcu_sunucu.py
pyinstaller --onedir --windowed --clean --name gozcu-istemci \
  --hidden-import="pynput.keyboard._xorg" --hidden-import="pynput.mouse._xorg" \
  --hidden-import="evdev" gozcu_istemci.py
python3 deb.py SERVER
python3 deb.py CLIENT
```

Şablon veritabanları `templates/*.sql` dosyalarındaki şemadan üretilir; derleme sırasında canlı 
`settings_db`/`flash_db` paketlere **kopyalanmaz**. Elinizde canlı bir veritabanı varsa şema ondan okunur ve 
`templates/` güncellenir (`python3 deb.py TEMPLATES` ile elle de üretilebilir). 
Paket içine varsayılan ET/PC ayarları ve boş `flash_db` girer.

`deb.py` ayrıca `gozcu-logo.png` dosyasını bekler. Logo GPL kapsamı dışındadır. 
Resmi yayınlarda bu belgede belirtilen `gozcu-logo.png` dosyası kullanılır.


## Lisans

Gözcü, **GNU Genel Kamu Lisansı sürüm 3 ya da (tercihinize göre) sonraki bir sürüm** (GPL-3.0-or-later)
ile lisanslanmıştır. Tam metin için [LICENSE](LICENSE) dosyasına bakın.

Copyright (C) 2026 Erkan DURAN

Gözcü **ücretsizdir**: resmî sürümler özgür yazılım olarak ücretsiz dağıtılır.

Bu uygulama yararlı olması umuduyla dağıtılmaktadır, ancak **hiçbir garanti verilmez**.

Gözcü, Python3 ve PyQt5 alt yapısını kullanmaktadır.

## Ad ve logo

Kaynak kod GPL ile lisanslıdır, ancak **"Gözcü" adı ve Gözcü logosu bu lisansın kapsamı dışındadır**.

- Resmî sürümler yalnızca <https://github.com/eduran10/gozcu-dist/releases> adresindedir ve bu logo ile bu uygulama adını kullanmaktadır. 

## Katkı

Hata bildirimleri ve öneriler memnuniyetle karşılanır.
Katkılar, projenin lisansı olan GPL-3.0-or-later altında kabul edilir.