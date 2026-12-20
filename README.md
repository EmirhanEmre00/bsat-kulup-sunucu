# Bilişim Kulübü Sunucusu

**Ad Soyad:** Emirhan Emre  
**Port:** 8060

## Adım 0 – Depoyu alma

İlk olarak GitHub hesabımda `bsat-kulup-sunucu` adında public bir repo oluşturdum ve Ubuntu’da oluşturduğum SSH anahtarının açık kısmını GitHub hesabıma ekledim. Bağlantıyı kontrol ettikten sonra `git clone` ile repoyu ev dizinime `kulup-sunucu` adıyla klonlayıp komut çıktılarını saklamak için `kanitlar` klasörünü oluşturdum.

## Adım 1 – Makineyi tanıma

Sunucu kurulumuna geçmeden önce `free -h`, `df -h /`, `nproc` ve `ip -br addr` komutlarıyla Ubuntu ortamımın kaynaklarını ve IP adreslerini kontrol ettim. Ubuntu’nun 15 GiB RAM ve 16 işlem birimi kullanabildiğini, kök diskin de %1’inin dolu olduğunu gördüm ve çıktıları sırasıyla `1-makine.txt` dosyasına kaydettim.

## Adım 2 – Kulüp klasörü

İlk olarak `kulup` adında bir grup oluşturup kendi kullanıcımı bu gruba ekledim ve `/srv/kulup` klasörünün sahibini `emir`, grubunu da `kulup` olarak ayarladım. `chmod 775` ile kendime ve gruptakilere okuma, yazma ve klasöre girme izni verirken diğer kullanıcılara sadece okuma ve klasöre girme izni verdim.

## Adım 3 – Web sunucusu

Nginx’i kurduktan sonra IPv4 ve IPv6 için dinlenen portu 8060, duyuruların yayınlanacağı klasörü de `/srv/kulup` olarak ayarladım. `nginx -t` ile ayarları kontrol edip servisi yeniden başlattım ve Ubuntu açıldığında otomatik çalışmasını sağladım.

## Adım 4 – Duyuru betiği

`duyuru.sh` ile `duyurular.txt` dosyasındaki satırları sayıp duyuruları güncelleme saatiyle beraber `index.html` dosyasına yazdırdım. Betiği cron ile beş dakikada bir çalışacak şekilde ayarladıktan sonra LoL turnuvasını da listeye ekledim ve betiği tekrar elle çalıştırmadan sayfadaki duyuru sayısının üçten dörde çıktığını gördüm.

## Adım 5 – Ağdan kontrol

`ss` ve `grep` ile 8060 portunun dinlendiğini, `curl -I` ile de sunucunun `200 OK` yanıtı verdiğini kontrol ettim. Ardından Windows’ta tarayıcıdan [duyuru sayfasını](http://localhost:8060/) açıp dört duyurunun da göründüğünü kontrol ettim.

## Adım 6 – Günlüklerin incelenmesi

Nginx’in son beş servis ve erişim kaydını incelediğimde 20 Aralık 2026 saat 20.35.25’te kendi bilgisayarımdan (`::1`) ana sayfaya (`/`) yapılan GET isteğine sunucunun `200 OK` yanıtı verdiğini gördüm. Aynı sayfa için logda `curl` ile 1265 bayt, tarayıcıyla 799 bayt yazması dikkatimi çektiği için bu kez `curl` ile gzip sıkıştırması isteyerek tekrar denedim ve logda yine 799 bayt gördüm.

## Adım 7 – Yedekleme

`/srv/kulup` klasörünü `tar` ile sıkıştırıp ev dizinimdeki `yedek` klasörüne `kulup-2026-12-20.tar.gz` adıyla kaydettim. Arşivin içeriğini listeledikten sonra yedekteki `index.html` dosyasının o an yayınlanan dosyayla birebir aynı olduğunu kontrol ettim.

## Adım 8 – README ve GitHub

Her adımda aldığım çıktıları `kanitlar` klasöründe topladım ve yaptığım işlemleri Git’te ayrı ayrı kaydettim. Kurulum sırasında hangi komutları kullandığımı ve sonuçlarını nasıl kontrol ettiğimi bu dosyada özetledim.

## Yapay zekâ kullanımı

Bazı kodların sözdizimini hatırlamak ve karşılaştığım bazı hataların çözümünde destek almak amacıyla yapay zekâdan yararlandım.
