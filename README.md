## 6. LiDAR: Örnek Veri Bulma

* **Veri Kaynağı:** Münih Teknik Üniversitesi (TUMFTM) - `PointCloudCrafter` GitHub Projesi (EDGAR otonom test aracı verisi)
* **Bağlantı:** github.com/TUMFTM/PointCloudCrafter
* **Kullanılan Sensörler:** Innovusion (ön ve arka orta) ve Ouster (ön sağ ve sol) 3B LiDAR sensörleri
* **Veri İçeriği:** 4 farklı LiDAR sensöründen kaydedilmiş `sensor_msgs/msg/PointCloud2` formatında 3B nokta bulutu ve `/tf_static` dönüşüm verilerini içeren ROS 2 bag (`rosbag_0.mcap`) dosyası
