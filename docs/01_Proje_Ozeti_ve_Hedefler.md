# 🎓 Akademik Makale ve Proje Başlığı
**Spiking Sinir Ağları (SNN) Kullanarak Düşük Güç Tüketimli ve Zaman-Güdümlü Avuç İçi Biyometrik Tanıma Sistemi**
*(Energy-Efficient and Event-Driven Palmprint Recognition System using Spiking Neural Networks)*

## 🎯 Makalenin Ana İddiası (Hipotez)
Biyometrik güvenlik sistemleri (hastane, otel veya şirket girişleri vb.) 7/24 çalışmak zorundadır ve sürekli görüntü işlemek çok yüksek enerji maliyeti yaratır. Bu makale; avuç içi damar/çizgi izlerinin klasik CNN (Evrişimli Sinir Ağları) yerine SNN ile işlendiğinde, doğruluğundan (accuracy) ödün vermeden enerji tüketiminin ve işlem yükünün donanım seviyesinde ne kadar düşürülebileceğini kanıtlayacaktır.

## 🏗️ Projenin 3 Temel Sütunu

### 1. Kodlama (Rate Coding) Zorluğu
SNN'ler zamana yayılan atımlar (spikes) ile çalışır. Hareketsiz, sabit bir 2D avuç içi fotoğrafını (statik veri), SNN'in anlayabileceği "zaman içindeki elektrik sinyallerine" nasıl çevireceksin? Makalenin en yenilikçi ve havalı teknik kısmı buradaki veri dönüşüm mühendisliği olacak.

### 2. Kıyaslama (Benchmark)
Avuç içi veri setini önce klasik yöntemlerle (PyTorch ile standart bir model) eğiteceğiz. Sonra aynı veriyi `snnTorch` ile SNN olarak eğiteceğiz. Makalede bu iki modelin grafiklerini yan yana koyup "Performanslar aynı ama SNN versiyonu donanım seviyesinde teorik olarak çok daha az enerji hesaplaması yapıyor" diyeceğiz.

### 3. Ürüne Dönüşüm (Yazılım Mimarisi)
Proje sadece terminalde çalışan bir koddan ibaret kalmayacak. Sistem **FastAPI** ile mikroservis haline getirilip, **C# (Avalonia UI)** ile tasarlanan masaüstü arayüzüne entegre edilecek. Böylece sadece bir algoritma değil, kameradan el okuyan tam teşekküllü bir yazılım ürünü ortaya çıkacak.
