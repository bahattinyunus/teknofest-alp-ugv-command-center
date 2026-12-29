<div align="center">

<img src="assets/teknofest_gokboru_banner.png" width="100%" alt="Teknofest IKA Banner">

[![AUV System CI/CD Pipeline](https://github.com/bahattinyunus/teknofest_insansiz_kara_araci/actions/workflows/ci.yml/badge.svg)](https://github.com/bahattinyunus/teknofest_insansiz_kara_araci/actions/workflows/ci.yml)


<br>
<img src="assets/ika_logo.svg" width="150" alt="IKA Logo">

# 🦾 İKA COMMAND CENTER v9.0 🦾
### *「 SUPREME AUTONOMOUS TACTICAL COMMAND & CONTROL 」*

[![Teknofest 2025](https://img.shields.io/badge/MISSION-TEKNOFEST%202025-red?style=for-the-badge&logo=rocket)](https://www.teknofest.org/)
[![System Status](https://img.shields.io/badge/SYSTEM-OPERATIONAL-green?style=for-the-badge&logo=cpu)](https://github.com/bahattinyunus/teknofest_insansiz_kara_araci)
[![Security Grade](https://img.shields.io/badge/GRADE-ULTIMATE%20SHIELD-gold?style=for-the-badge&logo=shield)](LICENSE)
[![Global Compatibility](https://img.shields.io/badge/COMPAT-GLOBAL%20STANDARD-blue?style=for-the-badge&logo=github)](docs/GLOBAL_RESEARCH_ROADMAP.md)
[![AI Readiness](https://img.shields.io/badge/AI-READY%20v9.0-orange?style=for-the-badge&logo=nvidia)](scripts/advanced_ai_fusion.py)

---

*"İnsansız sistemler sadece birer makine değil, insan iradesinin dijital ve mekanik birer yansımasıdır. Biz burada sadece bir robot değil, bir gelecek inşa ediyoruz."*

---

[🛰️ OPERASYONEL PROTOKOLLER](docs/OPERATIONAL_PROTOCOLS.md) | [📡 İSTİHBARAT ÖZETİ](docs/INTELLIGENCE_BRIEF.md) | [⚙️ SİSTEM MİMARİSİ](docs/ktr_hazirlik_rehberi.md) | [🛒 DONANIM MATRİSİ](docs/donanim_secimi.md)
[🗺️ SLAM STRATEJİSİ](docs/SLAM_STRATEGY.md) | [🧠 AI EĞİTİM HATTI](docs/AI_TRAINING_PIPELINE.md) | [⚡ ELEKTRONİK REÇETESİ](docs/ELECTRONICS_WIRING.md) | [🤝 KATKI](docs/CONTRIBUTING.md)

</div>


> _"Savaş alanı artık barut ve çelikten ibaret değil; silikon, algoritmalar ve görünmez frekansların saltanatı başladı."_
> 
> **— [Gökbörü Manifesto / Protocol Zero](docs/LORE.md)**


---

## 📖 Stratejik İçerik Matrisi (Genişletilmiş)

| Bölüm | Kapsam | Derinlik Seviyesi |
| :--- | :--- | :---: |
| **[0. Vizyoner Giriş](#-0-vizyoner-giriş)** | Milli Teknoloji Hamlesi & Felsefe | 🟢 Strategic |
| **[🚀 2026 Vision](#-🚀-2026-vizyonu-global-standartlar-entegrasyonu)** | Global Standartlar & Yol Haritası | 🔴 High |
| **[🎯 Mission Control](#-i-bilişsel-mimari)** | [Mission Manager](scripts/mission_manager.py) & [Teknofest Görevleri](#-vii-teknofest-operasyon-kodlari) | 🔴 High |
| **[🔗 Sistem Entegrasyonu](#-viii-ros2-sistem-entegrasyonu-ve-master-launch)** | ROS2 Bridge & Tactical Launch | 🔴 High |
| **[🔌 Donanım & EKF](#-ix-donanim-mimarisi-ve-ekf-sensor-fuzyonu)** | BMS, CAN-Bus & Kalman Filtresi | 🔴 High |
| **[💻 Ground Station](#-x-yer-kontrol-istasyonu-gcs)** | Cyberpunk Telemetri Arayüzü | 🟡 Medium |
| **[📊 Teknik Skor](#-teknik-mükemmeliyet-özeti)** | Global Uyumluluk ve Metrikler | 🟢 Strategic |
| **[🌍 Benzer Yarışmalar](#-🌍-benzer-yarişmalar--açik-kaynak-kaynaklar)** | Global Ekosistem & Referans Projeler | 🟡 Medium |
| **[I. Bilişsel Mimari](#-i-bilişsel-mimari)** | Karar Mekanizmaları & ROS2 Akışı | 🔴 High |
| **[I. Bilişsel Mimari](#-i-bilişsel-mimari)** | Karar Mekanizmaları & ROS2 Akışı | 🔴 High |
| **[II. Taktiksel Algı](#-ii-taktiksel-algi)** | YOLOv8 & Sensör Füzyonu Derinliği | 🔴 High |
| **[III. Kontrol Sistemleri](#-iii-kontrol-sistemleri)** | Pure Pursuit, Teleop & PID | 🟢 Strategic |
| **[IV. Siber Savunma](#-siber-savunma--anomaly-detection)** | Scikit-Learn IsolationForest | 🔴 High |
| **[V. Donanım Bilimi](#-v-donanim-bilimi)** | Sensör Fiziği & Elektronik Lore | 🔴 High |
| **[VI. Simülasyon & Navigasyon](#-vi-simülasyon--navigasyon-nav2)** | Gazebo URDF & DWB Local Planner | 🔴 High |

| **[📖 PROTOCOL ZERO (GÖKBÖRÜ LORE)](docs/LORE.md)** |
| **[IV. 2025 Operasyon Kodları](#-iv-2025-operasyon-kodlari)** | Yarışma Senaryo Analizi v2 | 🟢 Strategic |

---

## 🏛️ 0. Vizyoner Giriş: Milli Teknoloji Hamlesi'nin Dijital İkizi

**"İstikbal Göklerdedir"** sözünü rehber edinerek, yerdeki otonom sistemlerin bu vizyonu nasıl desteklediğini anlamak zorundayız. Teknofest İnsansız Kara Aracı yarışması, sadece bir university projesi değil, Türkiye'nin savunma derinliğini ve yapay zeka kapasitesini test eden bir simülasyondur.

Bu depo, bir "rehber" olmanın ötesinde, mühendislerin liyakatle (merit) yoğrulduğu, algoritmaların ise her türlü kaotik ortamda ayakta kalacak şekilde tasarlandığı bir dijital kütüğüdür. Biz burada sadece kod yazmıyoruz; bir makinenin çevresini, dostunu ve düşmanını nasıl ayıracağına dair ahlaki ve teknik bir çerçeve çiziyoruz.

> [!NOTE]
> *Liyakat,* mühendisliğin temel taşıdır. Bu repodaki her satır kod, engebeli bir arazide robotun "yere sağlam basması" için yazılmıştır.

---

## 🚀 2026 Vizyonu: Global Standartlar Entegrasyonu

Gökbörü İKA projesi, sadece yerel bir yarışma projesi değil; **URC, ERC ve IGVC** gibi dünya çapındaki otonomi standartlarını hedefleyen bir teknoloji platformudur. 2026 vizyonumuz, bu global devlerin (RoboJackets, Team Interplanetar vb.) mimari derinliğini projemize aşılamaktır.

### 🏛️ Gelecek Nesil Modüler Mimari (Global Standart Inspire)

```mermaid
graph LR
    subgraph "Global Research Foundation"
    A[URC/ERC Best Practices] --> B[Modular Architecture]
    C[IGVC Standards] --> B
    end

    subgraph "Gökbörü 2026 Core"
    B --> D{Managed Nodes}
    D --> E[Perception TensorRT]
    D --> F[Navigation Nav2/BT]
    D --> G[MPC Control]
    end

    subgraph "System Reliability"
    E -- "QoS: Best Effort" --> H[Safety Matrix]
    F -- "QoS: Reliable" --> H
    G -- "Real-time" --> H
    H --> I[Fault-Tolerant Execution]
    end
```

### 🗺️ Stratejik Yol Haritası
Global rakiplerimizle teknik aramızı kapatmak ve öne geçmek için hazırlanan derinlemesine yol haritasına buradan ulaşabilirsiniz:
> [👉 **[DETAYLI KÜRESEL ARAŞTIRMA YOL HARİTASI](docs/GLOBAL_RESEARCH_ROADMAP.md)**]

---

## 📊 Teknik Mükemmeliyet Özeti

Projemiz, global otonom araç ekosistemiyle uyumluluğunu aşağıdaki metrikler üzerinden takip etmektedir:

| Metrik | Durum | Global Referans (URC/ERC) |
| :--- | :---: | :--- |
| **Containerization** | ✅ Multi-Stage | Docker-based Development |
| **AI Optimization** | ⚡ TensorRT | Advanced NVIDIA Jetson Ops |
| **Sensor Fusion** | 🧠 UKF-Ready | Multi-Spectral Calibration |
| **Software Architecture** | 🏗️ Modular | Managed Lifecycle Nodes |
| **Documentation Depth** | 📚 High | Academy/Research Level |

---

## 🌍 Benzer Yarışmalar & Açık Kaynak Kaynaklar

Milli projemizi geliştirirken dünya genelindeki benzer otonom sistem yarışmalarını ve bu yarışmalarda kullanılan açık kaynaklı çözümleri incelemek, vizyonumuzu genişletmek açısından kritiktir. Aşağıda, İnsansız Kara Aracı (İKA) ekosistemindeki en prestijli uluslararası yarışmalar ve ilgili GitHub kaynakları listelenmiştir:

| Yarışma | Kapsam & Detay | Referans Kaynaklar (GitHub) |
| :--- | :--- | :--- |
| **University Rover Challenge (URC)** | Mars keşif robotu odaklı en büyük üniversite yarışması. | [RoboJackets/urc-software](https://github.com/RoboJackets/urc-software) <br> [sundevilrobotics/urc-code](https://github.com/sundevilrobotics/urc-code) |
| **European Rover Challenge (ERC)** | Avrupa tabanlı, otonom seyir ve bakım odaklı rover yarışı. | [ERC-Remote-Navigation-Sim](https://github.com/EuropeanRoverChallenge/ERC-Remote-Navigation-Sim) <br> [ERC-Remote-Maintenance-Sim](https://github.com/EuropeanRoverChallenge/ERC-Remote-Maintenance-Sim) |
| **Intelligent Ground Vehicle (IGVC)** | Otonom dış mekan navigasyonu ve engel kaçınma. | [RoboJackets/igvc-software](https://github.com/RoboJackets/igvc-software) <br> [UKyKORA/IGV](https://github.com/UKyKORA/IGV) |
| **FIRST Robotics (FRC)** | Karmaşık mekanizma tasarımı ve otonom kontrol süreçleri. | [RobotPy/robotpy-wpilib](https://github.com/robotpy/robotpy-wpilib) <br> [FRC Examples](https://github.com/robotpy/examples) |
| **RoboCup (Rescue UGV)** | Arama-kurtarma senaryolarında otonom manipülasyon. | [RoboticsProjects](https://github.com/DennisRotondi/RoboticsProjects) <br> [ros_ugv_ultron](https://github.com/FAAMT/ros_ugv_ultron) |

---

## 🧠 I. Bilişsel Mimari: Makinedeki Hayalet (Ghost in the Machine)

Robotun karar verme süreci, insanın biyolojik sinir sistemiyle paralel çalışır. Ham sensör verileri, robotun "paralel işlem birimlerinde" (Jetson Orin) işlenerek, çevre algısından yüksek seviyeli stratejik kararlara dönüştürülür.

### 1. Reaktif Katman (Bilinçaltı)
Bu katman, robotun hayatta kalma içgüdüsüdür. Lidar verisindeki bir kaç santimetrelik sapma, robotun durmasını veya anlık manevra yapmasını sağlar. Bu süreçte ROS2'nin `fast-rtps` (DDS) protokolü sayesinde mikro-saniye bazında haberleşme gerçekleşir. Bkz: [Advanced Fusion](scripts/advanced_ai_fusion.py).

### 2. Deliberatif Katman (Yüksek Bilinç)
`Nav2` planlayıcıları, robotun "nereye gitmek istediğini" ve "en etik/güvenli yolun" hangisi olduğunu belirler. Costmap katmanları, dünyayı bir olasılıklar matrisi olarak görür. Bkz: [Pure Pursuit](scripts/control/pure_pursuit.py).

Geliştirme ve saha testleri sırasında manuel kontrol için **Dead Man's Switch** güvenlik protokolüne sahip [Advanced Teleop](scripts/control/teleop_advanced.py) modülü kullanılır.

---

## 📊 II. Taktiksel Algı & Sensör Füzyonu (Gelişmiş)

Sistem, çevresini sadece ham veri olarak değil, anlamlandırılmış bir taktiksel saha olarak görür:

- **Nesne Tanıma:** [YOLOv8 Inference](scripts/perception/yolo_inference.py) ile engel tespiti.
- **Trafik Tabelaları:** [Sign Detection](scripts/perception/sign_detection.py) ile kural takibi.
- **Derin Araştırma:** [SLAM Stratejisi](docs/SLAM_STRATEGY.md) & [AI Eğitim Hattı](docs/AI_TRAINING_PIPELINE.md).

```mermaid
graph TD
    subgraph "Sensing Matrix"
    L[Lidar A1/A2] -- "Fiziksel Mesafe (ToF)" --> F[EKF Fusion]
    C[Stereo Depth Cam] -- "Spatial Intelligence" --> F
    I[IMU / Odom] -- "Kinematic Update" --> F
    end

    subgraph "AI Cognition & Neural Engine"
    C -- "RGB/RAW Stream" --> Y[YOLOv8 TensorRT]
    Y -- "Semantic Labeling" --> D[Target Intelligence]
    end

    subgraph "Navigation Matrix"
    F -- "Global/Local Costmap" --> N[Nav2 Core]
    D -- "Priority Objectives" --> N
    N -- "Twist Messages" --> M[Motion Control]
    end
```

<div align="center">
  <img src="assets/tactical_blueprint.svg" width="700" alt="Tactical Blueprint">
  <br>
  <i>İKA-Platform Teknik Blueprint v2.1</i>
</div>

---

## 🛡️ Siber Savunma & Anomaly Detection

Araç, dış dünyadan gelebilecek siber saldırılara (sinyal karıştırma, Man-in-the-Middle) ve donanımsal arızalara karşı **Scikit-Learn IsolationForest** algoritmasını içeren merkezi bir güvenlik düğümü barındırır:
- İlgili Düğüm: [Cyber Defense Node](scripts/core/cyber_defense_node.py)
- **Monitoring:** Motor sıcaklıkları, voltaj düşüşleri, lidar gürültüsü ve DDS iletişim gecikmesi (latency) milisaniye seviyesinde takip edilir.
- **Protocol Zero:** Kritik bir anormallik tespit edildiğinde araç tüm motorları durdurur ve network iletişimini şifreler.

---

## 🌐 VI. Simülasyon & Navigasyon (Nav2)

Fiziksel testlerden önce aracın kinetik ve algoritmik doğrulaması Gazebo simülasyon ortamında yapılır. Uluslararası standartlarda (URC/ERC) olduğu gibi otonomi yazılımımız donanımdan bağımsız test edilebilir:
- **Fiziksel Modelleme:** [ika_base.urdf](sim/ika_base.urdf) ile aracın atalet (inertia), kütle merkezi ve sensör yerleşimleri (Lidar, Kamera vb.) modellenmiştir.
- **Nav2 Planlayıcı:** [nav2_params.yaml](sim/nav2_params.yaml) detaylıca konfigüre edilmiş, `DWBLocalPlanner` ile dış mekan engellerinden kaçınma (ObstacleFootprint) kinetiği ayarlanmıştır.

---

## 🎯 VII. Teknofest Operasyon Kodları

Gökbörü, Teknofest yarışma parkurundaki zorunlu manevralar için özel ve "skor odaklı" algoritmalarla donatılmıştır. Görev yöneticisi (`mission_manager.py`), aşağıdaki atomik senaryoları state-machine üzerinden tetikler:
- **Otonom Park:** [autonomous_parking.py](scripts/tasks/autonomous_parking.py) Lidar dökümlerini analiz ederek dikey/paralel park boşluklarını tespit eder.
- **Dinamik Engelden Kaçma:** [obstacle_avoidance.py](scripts/tasks/obstacle_avoidance.py) VFH (Vector Field Histogram) algoritmasını kullanarak karşıdan gelen veya aniden beliren objelerin etrafından yeni bir yörünge çizer.

---

## 🔗 VIII. ROS2 Sistem Entegrasyonu ve Master Launch

Bağımsız Python algoritmalarını profesyonel bir robotik sistemine dönüştürmek için ROS2 ekosistemi kullanılmıştır. Araç, tüm alt sistemlerini (Yapay Zeka, Simülasyon, Siber Savunma ve Görev Yöneticisi) tek bir komutla senkronize ayağa kaldırır.

- **Master Launch:** [tactical_operation.launch.py](launch/tactical_operation.launch.py) düğümler arası gecikmeleri yöneterek sistemleri sırasıyla başlatır.
- **Node Mimarisi:** [ros2_bridge.py](scripts/core/ros2_bridge.py) şablonu, bağımsız saf Python kodlarımızı ROS2 konu (topic) yayınlayıcı ve abonelerine dönüştürerek modülerliği güvence altına alır.

---

## 🔌 IX. Donanım Mimarisi ve EKF Sensör Füzyonu

Robotik otonomi, "kirli" fiziksel dünyayla kusursuz bir yüzleşme gerektirir. 
- **Elektronik & Kablolama:** Aracın güç dağıtımı (BMS), veri yolu (CAN-Bus) ve kritik güvenlik altyapısı (Donanımsal E-Stop) dünya standartlarında [ELECTRONICS_WIRING.md](docs/ELECTRONICS_WIRING.md) belgesi ile kayıt altına alınmıştır.
- **Matematiksel Filtre (EKF):** [sensor_fusion_ekf.py](scripts/core/sensor_fusion_ekf.py) modülü, asenkron ve gürültülü çalışan IMU, Enkoder ve GPS verilerini `filterpy` Genişletilmiş Kalman Filtresi (Extended Kalman Filter) kullanarak tek, pürüzsüz bir konum vektörüne (odometri) sentezler.

---

## 💻 X. Yer Kontrol İstasyonu (GCS)

Araç operasyon halindeyken, sahadaki takımın telemetriyi izlemesi ve müdahale edebilmesi için siberpunk temalı, web tabanlı bir Yer Kontrol İstasyonu geliştirilmiştir:
- **Arayüz:** [gcs_dashboard.html](assets/gcs_dashboard.html) (Tarayıcıda açarak inceleyebilirsiniz).
- Kameralardan gelen YOLO verilerini, Lidar haritalarını ve canlı EKF telemetrisini yansıtabilecek altyapıdadır. Sistem üzerindeki "Protocol Zero" e-stop butonuna doğrudan entegredir.

---

## ⚙️ V. Donanım Bilimi & Sensör Entegrasyonu Doğası

Her sensörün bir karakteri ve zaafı vardır. Başarılı bir ekip, donanımı sadece tak-çalıştır bir birim olarak değil, bir fizik problemi olarak görür.

- **LiDAR (Light Detection and Ranging):** Lazer ışınlarının nesneye çarpıp geri dönme süresini (ToF) ölçer. Cam veya ayna yüzeylerde "yanılabilir". Bu yüzden dökümantasyonumuzda "Cam Engeli" protokolü eklenmiştir.
- **Stereo Kamera (Intel RealSense):** İnsan gözü gibi çalışır. İki kamera arasındaki açı farkından derinlik haritası çıkarır. Işığın olmadığı yerlerde LiDAR'ın desteğine ihtiyaç duyar.
- **IMU (Inertial Measurement Unit):** Robotun ivmesini ve yönelimini ölçer. Tekerlek kaymaları (slippage) durumunda robotun haritadaki yerini korumasını sağlayan son kaledir.

---

## ⚔️ IV. 2025 Operasyon Kodları (Taktiksel Derinlik)

2025 parkuru, bir mühendislik sınavından ziyade bir **Dayanıklılık ve Zeka** testidir.

| Kod | Operasyon | Odak Teknolojisi | Strateji |
| :--- | :--- | :---: | :--- |
| **OP-01** | *Digital Recon (Sızma)* | Cartographer SLAM | Çevreyi hızlıca haritalandır ve kör noktaları belirle. |
| **OP-02** | *Combat Recognition* | YOLOv8 Inference | Dinamik hedefleri milisaniyeler içinde teşhis et ve işaretle. |
| **OP-03** | *Strategic Return* | DWA Controller | Parkur değişse bile en güvenli rotayı anlık olarak yeniden planla. |

---

## 🚀 V. Gelecek Vizyonu (2026 - 2030)

Bizim vizyonumuz sadece Teknofest ile sınırlı değildir. Bu repoda geliştirilen çekirdek, gelecekte şu teknolojilere temel oluşturacaktır:
- **Sürü Zekası (Swarm):** Birden fazla İKA'nın birbiriyle haberleşerek alanı taraması.
- **6G Entegrasyonu:** Ultra düşük gecikme ile uzak mesafeden bulut tabanlı AI desteği.
- **Hibrid Tahrik:** Elektrik ve hidrojen pilli, haftalarca görev yapabilen kara platformları.

---

## 🏁 Operasyona Başla: Kurulum ve İcrâ

```bash
# Elite dökümantasyonu yerelinde çalıştır
./setup_elite_env.sh
# Taktiksel birim testi icra et
ros2 run ika_testing system_check.py
# Simülasyonu elite modda aç
ros2 launch ika_sim tactical_operation.launch.py mode:=extreme
```

> [!IMPORTANT]
> Mühendislik bir sanattır. Ve siz, bu sanatın en karmaşık eserini inşa ediyorsunuz. Yolunuz açık olsun!

---

<div align="center">
  <img src="https://img.shields.io/badge/ORCHESTRATED_BY-ANTIGRAVITY_AI-black?style=for-the-badge" alt="Antigravity">
  <br>
  <i>"Zeka liyakatle, gelecek otonomla, başarı azimle gelir."</i>
</div>

---

##  Proje Mimarı

**Bahattin Yunus Çetin**  
*IT Architect*  
*Yazılım Geliştiricisi*

Bu proje, otonom sistemler ve insansız kara araçları üzerine yapılan ileri düzey çalışmaların bir ürünüdür. Profesyonel geçmişim, diğer projelerim ve iletişim için:

-  **GitHub:** [bahattinyunus](https://github.com/bahattinyunus)
-  **LinkedIn:** [Bahattin Yunus Çetin](https://www.linkedin.com/in/bahattinyunus/)
