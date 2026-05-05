# 🎭 Sentio: Akıllı Duygu ve Görüntü Analiz Platformu

**Sentio**, yapay zeka ve bilgisayarlı görü (Computer Vision) teknolojilerini kullanarak görüntülerdeki, videolardaki ve canlı kamera akışındaki duyguları anlık olarak analiz eden gelişmiş bir Python platformudur.

## 🌟 Öne Çıkan Özellikler

* 📸 **Canlı Kamera Analizi:** Web kamerası üzerinden anlık duygu tespiti ve görsel geri bildirim.
* 🎥 **Video Dosyası İşleme:** Yüklenen videolar üzerinde kare kare analiz yaparak duygu değişimlerini takip etme.
* 🖼️ **Statik Görüntü Analizi:** Resimler üzerinden yüksek doğruluklu nesne ve duygu tespiti.
* 🧠 **Derin Öğrenme Modelleri:** Keras ve TensorFlow ile eğitilmiş özel `.keras` ve `.h5` modelleriyle entegre çalışma.
* 💻 **Web Tabanlı Arayüz:** Flask kullanılarak geliştirilmiş, kullanıcı dostu ve dinamik kontrol paneli.

## 🛠️ Teknolojik Altyapı (Tech Stack)

* **Dil:** Python
* **Yapay Zeka:** TensorFlow, Keras, OpenCV
* **Web Framework:** Flask (Python tabanlı mikro web framework)
* **Frontend:** HTML5, CSS3, JavaScript (Dinamik şablon yönetimi)
* **Veri Yönetimi:** JSON tabanlı yapılandırma dosyaları

## 📂 Proje Yapısı

* `app.py`: Uygulamanın ana giriş noktası ve web sunucusu.
* `model.py`: Yapay zeka modellerinin yüklenmesi ve tahmin mekanizması.
* `templates/`: Kamera, video ve görüntü tespiti için özel tasarlanmış HTML sayfaları.
* `model/`: Eğitilmiş derin öğrenme ağırlıklarını içeren dosya dizini.
* `static/`: Proje içerisinde kullanılan CSS, JS ve medya varlıkları.

## 🚀 Hızlı Başlangıç

1.  Repoyu yerel makinenize indirin: 
    ```bash
    git clone [https://github.com/serkanbuyruk/sentio.git](https://github.com/serkanbuyruk/sentio.git)
    ```
2.  Proje dizinine gidin:
    ```bash
    cd sentio
    ```
3.  Uygulamayı çalıştırın:
    ```bash
    python app.py
    ```
4.  Tarayıcınızda `http://localhost:5000` adresine giderek Sentio'yu kullanmaya başlayın!

## 🛡️ Güvenlik Notu
Bu repo, geliştirme ortamının (`.venv`) korunması ve model dosyalarının bütünlüğünün sağlanması adına tüm bağımlılıkları ve yapılandırmalarıyla birlikte paylaşılmıştır.

---
*Bu proje **Serkan Buyruk** tarafından geliştirilmektedir.*
