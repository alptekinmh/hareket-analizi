# Bu kod senin için otomatik README.md dosyası oluşturur.
# Çalıştırınca dosya dosyalar kısmına gelecek veya inecek.

icerik = """# PoseGen Dynamics: Derin Öğrenme ile Biyomekanik Hareket Sentezi

Bu proje, kısıtlı optik hareket yakalama (Mocap) verilerini kullanarak, derin öğrenme yöntemleriyle (VAE ve GAN) biyomekanik olarak tutarlı sentetik zıplama hareketleri üretmeyi ve analiz etmeyi amaçlamaktadır.

Proje kapsamında **Variational Autoencoder (VAE)** kullanılarak hareketin gizli uzay (latent space) temsili öğrenilmiş ve "ortalama" zıplama dinamiği çıkarılmıştır.

## 🚀 Özellikler

* **Veri Ön İşleme:** Ham Excel verilerinin (`HamVeri.xlsx`) temizlenmesi, normalizasyonu ve zaman serisi tensörlerine dönüştürülmesi.
* **VAE Mimarisi:** ~11 milyon parametreli, kodlayıcı-kod çözücü (Encoder-Decoder) yapılı derin sinir ağı.
* **İnteraktif Analiz:** Jupyter Notebook üzerinde çalışan, sporcuların performansını yapay zeka ortalamasıyla kıyaslayan görsel arayüz.
* **Biyomekanik Doğrulama:** Üretilen verilerin fiziksel tutarlılığının (parabolik hareket vb.) görselleştirilmesi.

## 🛠 Gereksinimler

Projenin çalıştırılabilmesi için aşağıdaki Python kütüphanelerinin yüklü olması gerekmektedir:

* Python 3.8+
* Jupyter Notebook / Lab
* PyTorch
* Pandas & NumPy
* Matplotlib
* Scikit-learn
* Ipywidgets (Arayüz için gereklidir)
* Openpyxl (Excel okuma motoru)

## 📦 Kurulum ve Çalıştırma

Projeyi kendi bilgisayarınızda çalıştırmak için aşağıdaki adımları izleyebilirsiniz:

### 1. Gerekli Kütüphanelerin Yüklenmesi
Terminal veya komut satırında aşağıdaki komutu çalıştırarak tüm bağımlılıkları yükleyebilirsiniz:

```bash
pip install -r requirements.txt