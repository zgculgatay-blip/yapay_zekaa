# Makine Nasıl Öğrenir?

Öğretmenler ve öğrenciler için hazırlanmış, kurulum gerektirmeyen etkileşimli **makine öğrenmesi ders sayfası**.

Sayfa; geleneksel programlama ile makine öğrenmesi arasındaki farkı, temel makine öğrenmesi problem türlerini, anlık geri bildirimli kısa bir mini testi ve doğrudan tarayıcıda çalışan **Teachable Machine** canlı parmak sayma (1–5) modelini tek bir statik web uygulamasında bir araya getirir.

## Özellikler

1. **Kural mı, örnek mi?** — Geleneksel (kural temelli) programlama ile örneklerden öğrenen makine öğrenmesinin atık ayrıştırma örneği üzerinden karşılaştırılması.
2. **Dört soru, dört problem türü** — Sınıflandırma (*Hangisi?*), Regresyon (*Kaç?*), Kümeleme (*Kimler benzer?*) ve Boyut Azaltma (*Nasıl sadeleşir?*) kavramlarının günlük hayat örnekleriyle özeti.
3. **Mini Test** — Anlık açıklamalı geri bildirim, puan takibi ve sıfırlama özelliği bulunan 3 soruluk pekiştirme testi.
4. **Modelim (Canlı Görüntü Sınıflandırma)** — TensorFlow.js ve Teachable Machine kullanılarak kameraya gösterilen açık parmak sayısını (`1–5`) anlık olasılık çubuklarıyla tahmin eden etkileşimli uygulama.

## Dosya Yapısı

```text
.
├── index.html          # Ders içeriği, stiller, mini test ve model arayüzü
├── model/
│   ├── metadata.json   # Model sınıf etiketleri (1–5) ve sürüm bilgileri
│   ├── model.json      # TensorFlow.js model mimarisi
│   └── weights.bin     # Eğitilmiş model ağırlıkları
├── .gitignore          # Git tarafından yoksayılacak sistem/editör dosyaları
├── .nojekyll           # GitHub Pages üzerinde doğrudan statik yayınlama
├── LICENSE             # MIT Lisansı
└── README.md           # Proje dokümantasyonu
```

## GitHub Pages ile Yayınlama

Bu proje yalnızca statik dosyalardan oluştuğu için **GitHub Pages** üzerinde ücretsiz olarak HTTPS ile yayınlanabilir (kamera erişimi için HTTPS gereklidir):

1. GitHub'da yeni bir depo (ör. `makine-nasil-ogrenir`) oluşturun ve bu klasördeki tüm dosyaları (`.nojekyll`, `index.html`, `model/` klasörü dahil) depoya yükleyin.
2. Deponuzda **Settings → Pages** bölümüne gidin.
3. **Source** altında **Deploy from a branch** seçeneğini belirleyin.
4. Branch olarak `main`, klasör olarak `/ (root)` seçip **Save** düğmesine tıklayın.
5. Birkaç dakika içinde sayfanız `https://<kullanici-adiniz>.github.io/<depo-adiniz>/` adresinde yayına alınacaktır.

## Yerel Bilgisayarda Çalıştırma

Tarayıcı güvenlik kuralları gereği `index.html` dosyasını doğrudan çift tıklayarak (`file://`) açtığınızda model dosyaları ve kamera yüklenmez. Yerel bir sunucu ile çalıştırmak için:

### Python ile

```bash
python -m http.server 8000
```

Ardından tarayıcıda [http://localhost:8000](http://localhost:8000) adresini açın.

### VS Code ile

[Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) eklentisini kullanarak `index.html` dosyasına sağ tıklayıp **Open with Live Server** seçeneğini kullanabilirsiniz.

## Kendi Teachable Machine Modelinizi Kullanma

Sayfa, `./model/` klasöründeki `metadata.json` dosyasını otomatik olarak okur ve sınıf çubuklarını modelinizin etiketlerine göre dinamik olarak oluşturur:

1. [Teachable Machine](https://teachablemachine.withgoogle.com/) üzerinde bir **Image Project** (veya **Pose Project**) eğitin.
2. **Export Model → TensorFlow.js → Download my model** adımlarıyla modeli indirin.
3. İndirdiğiniz `model.json`, `metadata.json` ve `weights.bin` dosyalarını bu projedeki `model/` klasörünün içine kopyalayın.
4. *(İsteğe bağlı)* Modelinize `"Boş"` adında bir arka plan sınıfı eklerseniz, kamera boş olduğunda arayüz otomatik olarak *"Kameraya elinizi gösterin"* uyarısını gösterir.

## Gizlilik

Kamera görüntüsü ve yapay zekâ tahminleri tamamen kullanıcının kendi tarayıcısında (istemci tarafında) TensorFlow.js ile çalıştırılır. Hiçbir görüntü veya veri dış sunuculara gönderilmez ya da kaydedilmez.

## Kullanılan Teknolojiler

- HTML5, CSS3, Vanilla JavaScript (derleme/paketleme gerektirmez)
- [TensorFlow.js](https://www.tensorflow.org/js) (`1.7.4`)
- [Teachable Machine Image](https://github.com/googlecreativelab/teachablemachine-community) (`0.8.5`, Pose modelleri için isteğe bağlı dinamik yükleme destekli)

## Lisans

Bu proje [MIT Lisansı](LICENSE) altında paylaşılmaktadır. Eğitim amaçlı olarak özgürce kullanabilir, uyarlayabilir ve paylaşabilirsiniz.
