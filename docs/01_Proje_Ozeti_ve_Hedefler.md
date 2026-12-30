# Proje Özeti ve Hedefler

**Nöromorfik Hesaplama Yaklaşımıyla Uç Cihazlarda Düşük Güç Tüketimli Avuç İçi Damar (Palm Vein) Doğrulama Sistemi**

*Bu metin TÜBİTAK 2209-A proje önerisinden (Kasım 2026) alınmıştır.*

## Özet

Uç cihazlarda biyometrik kimlik doğrulama sistemleri, yüksek güvenlik ve düşük güç tüketimini birlikte sağlamak zorundadır. Geleneksel yapay sinir ağları yoğun çarpma-biriktirme (MAC) işlemleri nedeniyle yüksek enerji tüketirken; olay-tabanlı ve seyrek çalışan Spiking Sinir Ağları (SNN), yalnızca ateşleme olduğunda sinaptik işlem (SOP) yürüterek enerji tasarrufu potansiyeli sunmaktadır. Bu kazanç ise spike seyrekliğine, zaman adımı sayısına ve karşılaştırılan ağın gerçekleştirimine bağlıdır. Avuç içi damar deseni deri altında bulunduğundan yüzey aşınmasından daha az etkilenen ve taklidi zor bir biyometrik özelliktir. Yapılan taramada avuç içi damar için SNN kullanan tek çalışmada kapalı-küme sınıflandırma değerlendirmesi kullanılmış, enerji yalnızca kuramsal olarak hesaplanmış ve cihaz üzerinde ölçüm yapılmamıştır. Bu proje, SNN’in enerji kazancının hafif ve kuantize bir evrişimli sinir ağına (CNN) karşı hangi koşullarda korunduğunu açık-set doğrulama ve cihaz ölçümüyle incelemeyi amaçlamaktadır.

Projede; tek kartlı bir bilgisayar, kızılötesi kamera, 850 nm aydınlatma ve kızılötesi geçiren filtreden oluşan düzenekle, etik kurul onayı ve açık rıza alınarak en az 60 yetişkin gönüllüden özgün bir avuç içi damar görüntüsü veri seti (yaklaşık 3.600 görüntü) toplanacaktır. Adil kıyaslama için sıfırdan tasarlanmış hafif bir CNN geliştirilip INT8'e kuantize edilerek referans model olarak kullanılacaktır. SNN modeli aynı iskelet üzerinde açık kaynaklı bir kütüphaneyle eğitilecek; ana girdi stratejisi doğrudan (direct) kodlama olacak, ilk-spike-zamanı (TTFS) ve oran kodlaması ablasyon olarak karşılaştırılacaktır. Başarım, eğitimde görülmeyen kimliklerle açık-set Eşit Hata Oranı (EER) ile ölçülecektir. Enerji, MAC ve SOP sayılarının 45 nm CMOS birim enerji değerleriyle (pJ/işlem) çarpılmasına dayanan analitik modelle, farklı zaman adımı (T) değerleri için tahmin edilecek ve tek kartlı bilgisayarda gecikme ve güç ölçümüyle desteklenecektir. Bellek erişimi analitik modele dahil değildir ve bu sınırlılık raporlanacaktır.

Proje 12 ay sürecek ve dört iş paketinden oluşacaktır: (1) veri seti ve ön işleme, (2) referans CNN, (3) SNN modeli, kodlama ve zaman adımı karşılaştırmaları, (4) enerji analizi, cihaz ölçümü ve istatistiksel doğrulama. Hedef, EER farkını 1 yüzde puanın altında tutarak INT8 CNN’e göre analitik işlem enerjisinde en az %50 tasarruf sağlayan T ve ateşleme oranı bölgesini belirlemektir. Etik onay veya donanım gecikmesine karşı, hazır açık veri setleriyle çalışan paralel bir yazılım hattı B planı olarak yürütülecektir.

Çıktı olarak EER–enerji ödünleşim (Pareto) analizi, açık kaynak kod, bir bilimsel makale taslağı ve bitirme tezi üretilecektir. Sonuçlar, SNN’lerin enerji kısıtlı biyometrik sistemlerdeki uygulanabilirliğini koşullarıyla birlikte ortaya koyacaktır.

**Anahtar kelimeler:** Spiking Sinir Ağları, Avuç İçi Damar, Enerji Verimliliği, Uç Cihazlar, Biyometrik Kimlik Doğrulama

## Amaç ve Hedefler

**Amaç:** Bu projenin amacı, avuç içi damar (palm vein) birebir doğrulamasında hafif bir Spiking Sinir Ağı (SNN) ile INT8'e kuantize edilmiş bir evrişimli sinir ağının (CNN) enerji-doğruluk ödünleşimini, özgün olarak toplanacak bir veri seti üzerinde, açık-set Eşit Hata Oranı (EER), analitik işlem enerjisi ve tek kartlı bir bilgisayarda yapılacak ölçümle karşılaştırmak ve SNN’in enerji kazancının hangi koşullarda (zaman adımı, ateşleme oranı) korunduğunu ortaya koymaktır.

**Hedefler:**

1. Yakın kızılötesi (850 nm) aydınlatmalı özgün bir avuç içi damar veri seti oluşturmak: etik kurul onayı ve açık rıza ile en az 60 yetişkin gönüllüden, her gönüllü için iki el, en az üç oturum (oturumlar arası en az bir hafta), el başına oturum başına 10 görüntü (toplamda yaklaşık 3.600 görüntü).
2. Ön işleme hattını (ROI çıkarma, aydınlatma düzeltme, kontrast artırma) geliştirmek ve rastgele seçilen en az 200 görüntüde elle doğrulayarak ROI çıkarma başarısını en az %95 düzeyinde göstermek.
3. Probleme özel, sıfırdan tasarlanmış hafif bir CNN referans modeli geliştirip INT8'e kuantize etmek ve açık-set (eğitimde görülmeyen kimliklerle) EER değerini en az 3 farklı rastgele başlangıçla, kişi bazlı bootstrap %95 güven aralığıyla raporlamak.
4. Aynı iskelet üzerinde SNN modelini üç farklı girdi kodlamasıyla (doğrudan kodlama, ilk-spike-zamanı, oran kodlaması) ve zaman adımı T için en az dört değerle (1, 2, 4, 8) eğitip karşılaştırmak.
5. Her model için MAC ve sinaptik işlem (SOP) sayılarını 45 nm CMOS birim enerji değerleriyle analitik olarak enerjiye çevirmek; INT8 CNN’e göre en az %50 enerji tasarrufunun sağlandığı T ve ortalama ateşleme oranı bölgesini ve EER farkının 1 yüzde puanın altında kaldığı koşulları belirlemek.
6. Modelleri tek kartlı bir bilgisayarda çalıştırarak çıkarım başına gecikme ve güç tüketimini her model için en az 100 çıkarımda ölçmek ve analitik tahminle karşılaştırmak.
