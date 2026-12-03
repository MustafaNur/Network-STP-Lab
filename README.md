# 🌐 Cisco Packet Tracer: PVST+ (Per-VLAN Spanning Tree Plus) ve VLAN Uygulaması

Bu proje, **BTK Akademi - Ağ Teknolojileri ve Cihaz Yönetimi** eğitimi kapsamında; Katman 2 (Layer 2) ağlarda yedeklilik (redundancy) sağlanırken ortaya çıkan yayın döngülerini (Broadcast Storm / Loop) **PVST+** protokolü ile önlemeyi ve VLAN bazlı yük dağılımı (Root Bridge seçimi) yapmayı uygulamalı olarak göstermektedir.

---

## 🎯 Projenin Amacı

* Üçgen (Full-Mesh) topolojiye sahip üç adet Layer 2 Switch arasında **802.1Q Trunk** bağlantılar kurmak.
* Ağ trafiğini **VLAN 10** ve **VLAN 20** olmak üzere mantıksal olarak ikiye ayırmak.
* Her VLAN için farklı bir Root Bridge belirleyerek (**VLAN 10 için S1**, **VLAN 20 için S3**) yedek hatlar üzerinde yük dengelemesi sağlamak.
* Farklı VLAN'lar için farklı bağlantıların STP tarafından mantıksal olarak bloklandığını (`Blocking / Altn`) gözlemlemek ve link kesintisi durumunda yedek hattın devreye girmesini test etmek.

---

## 🏗️ Ağ Topolojisi ve Mimari

Topolojide **3 adet Cisco 2960-24TT Switch** (`S1`, `S2`, `S3`) ve **12 adet uç cihaz** (6 Laptop, 6 Masaüstü PC) yer almaktadır.

* **S1:** VLAN 10 için Primary Root Bridge
* **S3:** VLAN 20 için Primary Root Bridge
* **S2:** Erişim ve dağıtım katmanı yedek anahtarı

### Beklenen STP Bloklama Davranışı
* **VLAN 10 trafiği için:** Root Bridge `S1` olduğu için döngüyü kırmak amacıyla **S2 ile S3 arasındaki** hat bloklanır (`Altn / BLK`).
* **VLAN 20 trafiği için:** Root Bridge `S3` olduğu için döngüyü kırmak amacıyla **S1 ile S2 arasındaki** hat bloklanır (`Altn / BLK`).

---

## 🔌 Port ve Bağlantı Planı

Tüm bağlantılar **Copper Straight-Through (Düz Kablo)** kullanılarak aşağıdaki port eşleşmesine göre yapılandırılmıştır:

| Kaynak Cihaz | Kaynak Port | Hedef Cihaz | Hedef Port | Bağlantı Modu / VLAN |
| :--- | :--- | :--- | :--- | :--- |
| **S1** | `Fa0/1` | **S2** | `Fa0/1` | Trunk (802.1Q) |
| **S2** | `Fa0/2` | **S3** | `Fa0/2` | Trunk (802.1Q) |
| **S3** | `Fa0/1` | **S1** | `Fa0/2` | Trunk (802.1Q) |
| **S1** | `Fa0/3 - Fa0/4` | `Laptop0`, `Laptop1` | `Fa0` | Access - **VLAN 10** |
| **S1** | `Fa0/5 - Fa0/6` | `PC0`, `PC1` | `Fa0` | Access - **VLAN 20** |
| **S2** | `Fa0/3 - Fa0/4` | `Laptop4`, `Laptop5` | `Fa0` | Access - **VLAN 10** |
| **S2** | `Fa0/5 - Fa0/6` | `PC4`, `PC5` | `Fa0` | Access - **VLAN 20** |
| **S3** | `Fa0/3 - Fa0/4` | `Laptop2`, `Laptop3` | `Fa0` | Access - **VLAN 10** |
| **S3** | `Fa0/5 - Fa0/6` | `PC2`, `PC3` | `Fa0` | Access - **VLAN 20** |

---

## 📋 IP Adresleme Planı

Ağda IP çakışmasını (Duplicate IP) önlemek ve alt ağları izole etmek için tüm cihazlarda `/24` (`255.255.255.0`) alt ağ maskesi kullanılmıştır.

### VLAN 10 (`192.168.10.0/24` - Yeşil Bölge)
| Cihaz Adı | Bağlı Switch | IP Adresi | Subnet Mask |
| :--- | :--- | :--- | :--- |
| **Laptop0** | S1 (`Fa0/3`) | `192.168.10.101` | `255.255.255.0` |
| **Laptop1** | S1 (`Fa0/4`) | `192.168.10.102` | `255.255.255.0` |
| **Laptop4** | S2 (`Fa0/3`) | `192.168.10.103` | `255.255.255.0` |
| **Laptop5** | S2 (`Fa0/4`) | `192.168.10.104` | `255.255.255.0` |
| **Laptop2** | S3 (`Fa0/3`) | `192.168.10.105` | `255.255.255.0` |
| **Laptop3** | S3 (`Fa0/4`) | `192.168.10.106` | `255.255.255.0` |

### VLAN 20 (`192.168.20.0/24` - Mavi Bölge)
| Cihaz Adı | Bağlı Switch | IP Adresi | Subnet Mask |
| :--- | :--- | :--- | :--- |
| **PC0** | S1 (`Fa0/5`) | `192.168.20.101` | `255.255.255.0` |
| **PC1** | S1 (`Fa0/6`) | `192.168.20.102` | `255.255.255.0` |
| **PC4** | S2 (`Fa0/5`) | `192.168.20.103` | `255.255.255.0` |
| **PC5** | S2 (`Fa0/6`) | `192.168.20.104` | `255.255.255.0` |
| **PC2** | S3 (`Fa0/5`) | `192.168.20.105` | `255.255.255.0` |
| **PC3** | S3 (`Fa0/6`) | `192.168.20.106` | `255.255.255.0` |

---

## ⚙️ Switch CLI Yapılandırma Komutları

[**Konfigürasyon Klasörü**](./Config/)

---

## 🔍 Doğrulama ve Test Adımları

1. **VLAN ve Port Kontrolü:**
   Her switch üzerinde `show vlan brief` ve `show interfaces trunk` komutlarını çalıştırarak portların doğru VLAN'lara atandığını ve `Fa0/1 - Fa0/2` hatlarının `trunking` modunda olduğunu doğrulayın.
2. **PVST+ Durum Kontrolü:**
   * `show spanning-tree vlan 10` komutuyla **S1**'in Root Bridge olduğunu ve **S2-S3** hattındaki bir portun `Altn / BLK` durumunda olduğunu gözlemleyin.
   * `show spanning-tree vlan 20` komutuyla **S3**'ün Root Bridge olduğunu ve **S1-S2** hattındaki bir portun `Altn / BLK` durumunda olduğunu gözlemleyin.
3. **Erişilebilirlik (Ping) ve Simülasyon Testi:**
   * Simulation modunda filtrelerden **ICMP** ve **ARP** protokollerini seçin.
   * Aynı VLAN içindeki cihazların (`Laptop0` $\rightarrow$ `Laptop3` veya `PC0` $\rightarrow$ `PC3`) birbirine başarıyla `ping` atabildiğini, farklı VLAN'lar arasındaki trafiğin ise Layer 2 seviyesinde izole edildiğini doğrulayın.
4. **Yedeklilik (Failover) Testi:**
   * Aktif yollardan birinin kablosunu kopararak STP yakınsama (convergence) süreci sonrasında `BLK` durumundaki yedek portun otomatik olarak `FWD` (Forwarding) durumuna geçtiğini ve iletişimin kesintisiz devam ettiğini test edin.