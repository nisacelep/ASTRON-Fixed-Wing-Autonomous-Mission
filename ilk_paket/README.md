# ilk_paket - PX4 Sabit Kanat Kontrolü (ROS 2 + uXRCE-DDS)

PX4 SITL ve Gazebo üzerinde çalışan sabit kanatlı bir İHA'yı ROS 2 (Python) ile kontrol eden ve telemetri okuyan paket.
İletişim MAVSDK/MAVLink üzerinden değil, PX4'ün uXRCE-DDS köprüsü üzerinden yapılır.

## Node'lar

| Node | Görev | Topic |
|---|---|---|
| ilk_dinleyici | Telemetri okur (arming, nav_state, irtifa, yer hızı, konum) | Subscribe: /fmu/out/vehicle_status_v5, /fmu/out/vehicle_local_position_v1 |
| arm_gonderici | 3 kez ARM, ardından TAKEOFF komutu gönderir | Publish: /fmu/in/vehicle_command_v1 |
| rtl_gonderici | 3 kez RTL (kalkış noktasına dönüş) komutu gönderir | Publish: /fmu/in/vehicle_command_v1 |

Mesaj tipleri px4_msgs paketinden gelir (VehicleCommand, VehicleStatus, VehicleLocalPosition).
QoS: BEST_EFFORT + TRANSIENT_LOCAL, KEEP_LAST, depth=1 (PX4 topic'leriyle uyumlu).

## Sistem mimarisi

mimari_diyagrami.drawio dosyasına bakın.

Gazebo (rc_cessna) <-> PX4 SITL <-> uXRCE-DDS Client --UDP 8888--> Micro XRCE-DDS Agent <-> ROS 2 node'ları

## Teknik rapor

MAVSDK ve ROS 2 (uXRCE-DDS) farkını açıklayan rapor: [MAVSDK_vs_ROS2_rapor.docx](MAVSDK_vs_ROS2_rapor.docx)

## Gereksinimler

- Ubuntu + ROS 2 (sürüm: echo $ROS_DISTRO ile kontrol edin)
- PX4-Autopilot (SITL + Gazebo)
- Micro XRCE-DDS Agent
- px4_msgs paketi (aynı ROS 2 workspace içinde, PX4 sürümüyle uyumlu dal)

## Kurulum

1. Micro XRCE-DDS Agent:

    git clone https://github.com/eProsima/Micro-XRCE-DDS-Agent.git
    cd Micro-XRCE-DDS-Agent
    mkdir build && cd build
    cmake ..
    make
    sudo make install
    sudo ldconfig /usr/local/lib/

2. px4_msgs ve bu paket:

    mkdir -p ~/ros2_ws/src && cd ~/ros2_ws/src
    git clone https://github.com/PX4/px4_msgs.git
    (ilk_paket klasörünü buraya kopyalayın)
    cd ~/ros2_ws
    colcon build
    source install/setup.bash

px4_msgs dalı PX4 sürümünüzle eşleşmelidir. Topic adlarındaki _v1 / _v5 ekleri PX4 sürümüne göre
değişebilir; ros2 topic list çıktısıyla kontrol edin.

## Çalıştırma (her biri ayrı terminalde)

Terminal 1 - PX4 SITL + Gazebo (sabit kanat):

    cd ~/PX4-Autopilot
    make px4_sitl gz_rc_cessna

Terminal 2 - Micro XRCE-DDS Agent:

    MicroXRCEAgent udp4 -p 8888

Terminal 3 - Topic kontrolü ve telemetri:

    source ~/ros2_ws/install/setup.bash
    ros2 topic list | grep fmu
    ros2 run ilk_paket ilk_dinleyici
    
Topic listesi ve örnek telemetri çıktısı:

![Topic listesi](topic_list.png)

![Topic içeriği](topic_echo.png)

Terminal 4 - ARM + kalkış:

    source ~/ros2_ws/install/setup.bash
    ros2 run ilk_paket arm_gonderici

Terminal 5 - Kalkış noktasına dönüş (uçak havadayken):

    ros2 run ilk_paket rtl_gonderici
## ROS 2 Kurulumu

Bu proje Ubuntu 22.04 ve ROS 2 Humble üzerinde geliştirilmiştir.

1. ROS 2 Humble kurulumu (resmi rehber: https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html):

    sudo apt update && sudo apt install -y software-properties-common curl
    sudo add-apt-repository universe
    sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
    sudo apt update
    sudo apt install -y ros-humble-desktop ros-dev-tools

2. Ortamı her terminalde yüklemek için:

    echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
    source ~/.bashrc

3. Kurulumu doğrulama:

    ros2 --help
    echo $ROS_DISTRO    # humble yazmalı
Uçak kalkış noktasına döner ve çevresinde daire çizerek alçalır.

## Sınırlamalar

- Ayrı bir iniş komutu yazılmamıştır. RTL sonrasında uçak alçalmış ve PX4 tarafından otomatik indirilmiştir (denemelerde gözlenen davranış). Sabit kanat iniş yaklaşma yolunu (landing pattern) kontrol eden bir modül kapsam dışıdır.
- Komutlar açık çevrimdir; vehicle_command_ack topic'i henüz dinlenmiyor (olası geliştirme).

## Lisans

Apache-2.0

## Simülasyon videosu
https://youtu.be/Hkh60zyHzSw
Videodaki önemli anlar:

- 0:00 - PX4 SITL, Gazebo ve Micro XRCE-DDS Agent çalışır durumda
- 1:15 - ilk_dinleyici node'u ile telemetri okuma (arming, nav_state, irtifa, hız)
- 2:27 - arm_gonderici: ARM komutu
- 2:30 - arm_gonderici: TAKEOFF komutu, uçak havalanıyor
- 3:22 - rtl_gonderici: RTL komutu, uçak kalkış noktasına dönüyor
