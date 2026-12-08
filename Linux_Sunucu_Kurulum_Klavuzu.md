# Linux Sunucu Kurulumu

**Proje Konusu:** Sanal makinede temel Linux kurulumu, kaynak ve ağ ayarlarının belgelenmesi  
**Kullanılan Araçlar:** Oracle VirtualBox 7.2.2, Ubuntu 26.04.1 LTS (64-bit)  
**Ana Bilgisayar (Host):** Windows 11 Pro (AMD Ryzen 7 7735HS, 15,24 GB RAM)  
**Sanal Makine Adı:** `bilMuhGiris`  

---

## 1. Amaç

Bu çalışmada kendi bilgisayarıma zarar vermeden, VirtualBox kullanarak bir sanal makine üzerine Ubuntu kurulumu yaptım. Kurulum sırasında sanal makineye verdiğim işlemci, RAM, disk ve ağ ayarlarını belgeledim, kurulum bittikten sonra da sistemin internete çıkıp çıkmadığını ve kaynakların doğru tanımlanıp tanımlanmadığını terminal komutlarıyla kontrol ettim.

---

## 2. Sanal Makine Kaynak ve Ağ Ayarları

VirtualBox üzerinde `bilMuhGiris` adıyla oluşturduğum sanal makinenin donanım ve ağ ayarları şu şekildedir:

| Ayar | Seçilen Değer | Açıklama |
| :--- | :--- | :--- |
| **İşletim Sistemi** | Ubuntu (64-bit) | 64-bit x86 mimarisi |
| **RAM (Bellek)** | 6449 MB (~6,3 GB) | Ana bilgisayarın 15,24 GB RAM'inin yaklaşık %41'i |
| **İşlemci (CPU)** | 6 Çekirdek | AMD-V donanım sanallaştırma açık |
| **Ekran Belleği** | 128 MB (VMSVGA) | 3D hızlandırma kapalı |
| **Disk** | `bilMuhGiris.vdi` (~30,7 GB) | Dinamik olarak ayrılmış VDI disk |
| **Ağ Modu** | **NAT** | Intel PRO/1000 MT Desktop (`82540EM`), MAC: `08:00:27:A9:B3:BF` |

**Neden NAT modunu seçtim?**  
NAT modu sayesinde sanal makine ekstra bir ağ ayarı yapmadan doğrudan bilgisayarımın internetini kullanabiliyor. Dışarıdan doğrudan erişim gerekirse VirtualBox'tan port yönlendirme yapılabilir ya da ağ modu *Bridged (Köprü Bağdaştırıcısı)* olarak değiştirilebilir.

---

## 3. Kurulum Adımları (Kurulum Kılavuzu)

1. Ubuntu 26.04.1 LTS (`ubuntu-26.04.1-desktop-amd64.iso`) kurulum dosyasını indirdim.
2. VirtualBox'ta **Yeni** diyerek `bilMuhGiris` adında bir sanal makine oluşturdum ve klasör olarak `D:\BilMuhUbuntu\bilMuhGiris` yolunu seçtim.
3. VirtualBox'ın katılımsız kurulum (*Unattended Install*) ekranında kullanıcı adını `vboxuser`, makine adını `bilMuhGiris`, klavye ve dili `us / en_US` olarak ayarladım.
4. Donanım ayarlarından 6 çekirdek CPU, 6449 MB RAM ve ~30,7 GB dinamik disk verdim; ağ ayarını NAT olarak bıraktım.
5. Sanal makineyi başlattım, kurulum tamamlandıktan sonra sistem yeniden açıldı.
6. Açılışta giriş ekranında fare imleci görünmediği için `Sağ Ctrl + F3` ile terminal ekranına (TTY3) geçip `vboxuser` kullanıcısıyla giriş yaptım.
7. Kurulum sonrası sistem güncellemesi ve SSH kurulumu için şu komutlar kullanılabilir:
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install -y openssh-server
   ```

---

## 4. Kurulum Sonrası Testler ve Bulgular

Sistemin sorunsuz çalıştığını doğrulamak için terminalde aşağıdaki komutları çalıştırdım:

* **`lsb_release -a`**: Sistemin **Ubuntu 26.04.1 LTS** (`resolute`) olarak kurulduğu görüldü.
* **`nproc && free -h`**: **6** işlemci çekirdeği ve **5,6 GiB** toplam RAM tanımlandığı (758 MiB kullanımda, 4,8 GiB kullanılabilir) doğrulandı.
* **`df -h`**: `/dev/sda2` kök (`/`) bölümünün **30 GB** olduğu, **6,6 GB (%23)** kullanıldığı ve **22 GB** boş alan kaldığı görüldü.
* **`ip a`**: `enp0s3` ağ arayüzünün `UP` durumda olduğu ve NAT üzerinden **`10.0.2.15/24`** IP adresini aldığı görüldü.
* **`ping -c 4 8.8.8.8`**: Google DNS adresine paketlerin ~23–24 ms gecikmeyle sorunsuz ulaştığı ve internet erişiminin çalıştığı doğrulandı.

![Doğrulama Komutları Ekran Görüntüsü](VirtualBox_bilMuhGiris_08_12_2026_19_10_29.png)

---

## 5. Sonuç ve Değerlendirme

### Beklenen Davranışla Karşılaştırma
Kurulumun sonunda sanal makinenin verdiğim donanım kaynaklarıyla açılması, otomatik IP alıp internete bağlanması bekleniyordu. Terminalde çalıştırdığım `nproc`, `free -h`, `df -h`, `ip a` ve `ping` testlerinde tüm değerlerin beklediğim gibi çalıştığını gördüm.

Farklı olarak, proje önerisinde *Ubuntu Server* yazmasına rağmen kurulumda *Ubuntu Desktop* ISO dosyasını kullandım. Temel Linux komutları ve paket yönetimi aynı olsa da masaüstü arayüzü (GNOME) olduğu için RAM ve disk kullanımı saf sunucu sürümüne göre biraz daha fazla oldu. Ayrıca giriş ekranında fare imlecinin kaybolması üzerine `Sağ Ctrl + F3` ile TTY3 terminaline geçerek doğrulamayı tamamladım.

### Sınırlılıklar
* Sanal makine kendi bilgisayarımın işlemci ve RAM'ini paylaştığı için ana bilgisayar kapatıldığında sanal sunucu da kapanıyor.
* VirtualBox masaüstü sanallaştırma (Type-2) aracı olduğu için öğrenme ve ödev amaçlı çok kullanışlı olsa da gerçek sunucu ortamlarında kullanılmaz.
* Ağ modu NAT olduğu için evdeki/okuldaki diğer bilgisayarlardan bu sanal makineye doğrudan bağlanılamaz; bunun için port yönlendirme veya Bridged mod gerekir.

### Çıkarımlar
1. **Ubuntu Server ve Desktop farkı:** Sunucu olarak kullanılacak sistemlerde grafik arayüzüne gerek olmadığı için Ubuntu Server kurmak hem RAM hem de disk alanından ciddi tasarruf sağlar.
2. **Ağ ayarının önemi:** NAT modu internet erişimi için en kolay seçenek olsa da sunucuya dışarıdan (örneğin SSH ile) bağlanmak istendiğinde ağ modunun (Bridged veya Port Forwarding) doğru seçilmesi gerekir.
3. **Sanallaştırmanın kolaylığı:** Gerçek bilgisayarı bozma riski olmadan farklı işletim sistemleri kurup terminal komutlarını denemek için sanal makine çok pratik bir ortam sunuyor.
