# Kavga Analizi

Kayıtlı güvenlik kamerası videolarını tarayan, olası kavga anlarını bulan ve her an için kısa klip çıkaran masaüstü uygulaması. Son kararı her zaman kullanıcı verir.

- Yalnızca yerel bilgisayarda çalışır. Video dışarı gönderilmez, analiz için internet gerekmez.
- Kimlik, yüz, suçluluk veya sorumluluk hakkında sonuç üretmez.
- Araştırma aşamasındadır, **saha kullanımına hazır değildir**.

![Klip inceleme ekranı](docs/images/3_inceleme.jpg)

*Ekran görüntülerindeki film: Charlie Chaplin, The Champion (1915), kamu malı.*

**İçindekiler:** [Kurulum](#kurulum) · [Kullanım](#kullanım) · [Nasıl çalışır](#nasıl-çalışır) · [Başarı](#başarı) · [Sınırlar](#sınırlar) · [Canlı kamera uygulaması](#canlı-kamera-uygulaması) · [Klasör yapısı](#klasör-yapısı) · [Gizlilik ve sorumluluk](#gizlilik-ve-sorumluluk)

## Kurulum

Windows ve Python 3.12 ile denendi. NVIDIA ekran kartı önerilir.

1. Depoyu indirin ve paketleri kurun:

   ```powershell
   git clone https://github.com/atillamrcmk/FIGHT-DETECTION_MONiTORiNG.git
   cd FIGHT-DETECTION_MONiTORiNG
   py -3.12 -m venv .venv-research
   .venv-research\Scripts\python.exe -m pip install -r research\long_video\requirements.txt
   ```

2. İki model dosyasını indirin:
   - [SLOWFAST_8x8_R50.pyth](https://dl.fbaipublicfiles.com/pytorchvideo/model_zoo/kinetics/SLOWFAST_8x8_R50.pyth): `%USERPROFILE%\.cache\torch\hub\checkpoints` klasörüne koyun.
   - [vit_b_k710_dl_from_giant.pth](https://huggingface.co/OpenGVLab/VideoMAE2/resolve/main/distill/vit_b_k710_dl_from_giant.pth): `research\long_video\weights` klasörüne `videomae_b_k710.pth` adıyla koyun.
3. `Kavga Analizi.cmd` dosyasına çift tıklayın.

Komut satırı kullanımı ve çıktı dosyaları: [kullanım kılavuzu](research/long_video/README_TR.md).

## Kullanım

**1. Video seçin.** "Dengeli" veya "Hassas" taramayı belirleyip **Analizi başlat** düğmesine basın.

![Video seçme ekranı](docs/images/1_video_sec.jpg)

**2. Taramayı izleyin.** Görüntü ve şüphe grafiği canlı ilerler. Taramayı durdurup sonra kaldığı yerden sürdürebilirsiniz.

![Tarama ekranı](docs/images/2_tarama.jpg)

**3. Klipleri inceleyin.** Her klip için **Kavga var**, **Kavga yok** veya **Emin değilim** seçin. Kararlar kaydedilir.

**4. Kararın nedenini görün.** **Analizi adım adım izle**, modelin baktığı bölgeyi ve verdiği skoru gösterir.

![Adım adım analiz ekranı](docs/images/4_adim_adim.jpg)

## Nasıl çalışır

1. Video 2 saniyelik parçalara bölünür. Her parçada görüntünün bütününe ve en hareketli iki bölgeye bakılır.
2. SlowFast R50 ve VideoMAE V2 birlikte kavgaya benzerlik skoru verir. Kameranın olağan skoru düşülür.
3. Skor eşiği geçince şüpheli an başlar, düşünce biter.
4. Her şüpheli an için klip hazırlanır ve kullanıcının kararına sunulur.

Analiz Python ve PyTorch, ekranlar React ve TypeScript ile yazılmıştır. Ayrıntı: [mimari](research/long_video/MIMARI.md).

## Başarı

Uygulamadaki model (ikinci sürüm) dondurulduktan sonra, eğitimde hiç kullanılmayan kameralarda bir kez ölçüldü. Testte 13 canlandırma kavgası, 1,01 saat hareketli kampüs videosu ve 1,33 saat olağan güvenlik kamerası kaydı var.

| Ölçüm | İlk sürüm "Dengeli" | **Yeni "Dengeli"** | İlk sürüm "Hassas" | **Yeni "Hassas"** |
| --- | --- | --- | --- | --- |
| Yakalanan kavga | 7 / 13 | **9 / 13** | 9 / 13 | **13 / 13** |
| Yanlış alarm, olağan kayıt (1,33 saat) | 8 | **0** | 24 | **5** |
| Yanlış alarm, hareketli sahneler (1,01 saat) | 20 | **8** | 41 | **60** |
| Temporal mAP | 0,160 | **0,433** | 0,160 | **0,433** |

RTX 3060 Laptop ile 29 dakikalık bir film 6,5 dakikada tarandı, yani gerçek zamanın yaklaşık 4,5 katı hızda.

"Yakalanan", kavganın en az bir kısmının işaretlenmesidir. 13 kavga az olduğu için sonuç genel bir başarı oranı değildir: 13'te 13'ün yüzde 95 güven aralığı 0,77 ile 1,00, 13'te 9'unki 0,42 ile 0,87 arasıdır. Kavga etiketlerini, model skorlarını görmeden bir yapay zekâ verdi; insan onayı yoktur.

Kısa kliplerde ölçülen dengeli doğruluk aşağıdadır. Her satır farklı bir modeldir ve uzun video başarısını göstermez.

| Veri | Model | Sonuç | Not |
| --- | --- | --- | --- |
| Bus Violence (otobüs içi kamera) | SlowFast R50 | yüzde 90,2 | Geliştirme sonucu, bağımsız test değil |
| AIRTLab (laboratuvar, 70 video) | İskelet özellikleri + HGB | yüzde 74,6 | Kilitli test. Kural tabanlı sürüm: yüzde 59,5 |
| Surveillance Camera Fight | ResNet18 | yüzde 71,7 | Bu veriyle eğitilmeden, denenenlerin en iyisi |

Ayrıntı: [sonuç raporu](research/long_video/RAPOR_TR.md) ve [model karşılaştırması](research/long_video/MODEL_KARSILASTIRMA.md).

## Sınırlar

- "Dengeli" ayar kavga kaçırabilir. "Hassas" ayar daha çok yakalar, ama koşma, düşme ve oyun gibi hareketli sahnelerde çok yanlış alarm verir.
- Klip çıkmaması, kavga olmadığının kanıtı değildir.
- Gerçek olay, gece, kızılötesi ve yoğun kalabalık görüntülerinde ölçüm yapılmadı.
- Skor, doğruluk yüzdesi değildir ve kameradan kameraya değişir.

## Canlı kamera uygulaması

`project/` klasöründe ayrı bir uygulama vardır. Kamera, video dosyası veya RTSP yayınında kişileri ve vücut duruşlarını YOLO Pose ile izler, risk skoru üretir ve NORMAL, UYARI veya ALARM gösterir.

| Bölüm | İşi |
| --- | --- |
| FIGHT | Ani hareket, yakınlaşma ve gruplaşmayı değerlendirir |
| MONITORING | Uzun hareketsizlik, çökme ve duruş değişikliğini değerlendirir |
| Olay inceleme | Bir olayın birden fazla videosunu birlikte inceler, JSON, CSV ve PDF rapor yazar |

```powershell
cd project
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m app.main
```

Yalnızca olay incelemeyi açmak için son satırda `app.main` yerine `app.incident_analysis` yazın. Ayrıntı: [olay inceleme kılavuzu](USER_GUIDE_TR.md).

## Klasör yapısı

| Klasör | İçerik |
| --- | --- |
| `research/long_video/` | Kavga Analizi uygulaması |
| `research/` | Deneyler, veri bildirimleri, ayarlar ve sonuçlar |
| `project/` | Canlı kamera ve olay inceleme uygulaması |
| `docs/` | [Araştırma özeti](docs/restructuring/EXECUTIVE_SUMMARY_TR.md), [test kuralları](docs/restructuring/CCTV_BENCHMARK_PROTOCOL.md) ve [yol haritası](docs/restructuring/RESEARCH_ROADMAP.md) |
| `archive/` | Kullanılmayan eski deneyler |

Videolar ve büyük model dosyaları depoda yoktur. Kavga Analizi testleri:

```powershell
.venv-research\Scripts\python.exe -m pytest research\tests\test_long_video.py research\tests\test_web_app.py -q
```

## Gizlilik ve sorumluluk

Bu depo bağımsız bir yazılım ve araştırma çalışmasıdır. Hiçbir kamu kurumunun resmî ürünü değildir ve bir kurumun kamera sistemini, güvenlik düzenini veya prosedürlerini anlatmaz.

Çıktılar yalnızca yetkili personelin inceleyeceği önerilerdir. Kesin olay tespiti, hukuki değerlendirme veya otomatik karar olarak kullanılamaz. Gerçek kurum kullanımı için kurumsal izin, hukuki değerlendirme ve saha doğrulaması gerekir.

## Geliştirici

**Atilla Mercimek**, Yazılım Mühendisi
