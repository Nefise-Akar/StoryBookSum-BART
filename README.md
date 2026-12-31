# StoryBookSum-BART

İngilizce hikâyeler için soyutlayıcı metin özetleme projesi. Kitap bölümleri çoğu zaman BART'ın 1024 token'lık girdi sınırını aşar. Bu yüzden proje önce bölümü önemli paragraflara, isimlere ve anahtar kelimelere indirger, ardından özeti ince ayar yapılmış BART modeline yazdırır.

İki kişilik bir bilgisayar mühendisliği uygulama tasarımı projesidir.

## Nasıl çalışıyor?

1. **Paragraf seçimi:** Bölümün başından, ortasından ve sonundan birer anlamlı paragraf alınır.
2. **Varlık isimleri:** Kişi, yer ve kurum adları çok dilli bir DistilBERT NER modeliyle bulunur.
3. **Anahtar kelimeler:** KeyBERT öbekleri ile TF-IDF terimleri birleştirilir.
4. **Özetleme:** Hepsi tek bir girdide toplanır ve ince ayar yapılmış `facebook/bart-large-cnn` modeline verilir.

İsimler ve anahtar kelimeler, bölümün ilk 2.500 karakterinden çıkarılır.

## Dosyalar

| Dosya | Görevi |
|---|---|
| `dataset_summary.py` | [BookSum](https://huggingface.co/datasets/kmfoda/booksum) veri setini hazırlar ve CSV olarak kaydeder |
| `model_egitim_bart.py` | BART'a ince ayar yapar ve en iyi modeli saklar |
| `rouge_hesapla.py` | Hazırlanan girdiler ile referans özetler arasındaki ROUGE skorunu hesaplar (modelin skoru değil, karşılaştırma için başlangıç değeridir) |
| `arayuz (1).py` | Metin, PDF ve DOCX kabul eden Gradio arayüzü |
| `22_11_31rapor.pdf` | Proje raporu |

## Eğitim ayarları

| Ayar | Değer |
|---|---|
| Temel model | `facebook/bart-large-cnn` |
| En fazla girdi / hedef uzunluğu | 1024 / 512 token |
| Batch boyutu | 1 (16 adım gradient accumulation) |
| Optimizer | AdamW, öğrenme oranı 2e-5, weight decay 0.01 |
| Epoch | En fazla 10, early stopping patience 3 |
| Bellek tasarrufu | Gradient checkpointing, GPU'da mixed precision |

## Çalıştırma

```bash
pip install torch transformers datasets keybert scikit-learn pandas nltk tqdm rouge-score gradio pymupdf python-docx
```

1. `dataset_summary.py` içindeki `kayit_adresi` değerini kendi bilgisayarınızdaki bir yolla değiştirin ve `python dataset_summary.py` komutunu çalıştırın.
2. Oluşan `hazirlik_verisi_TUMU.csv` dosyasını eğitim kodunun yanına koyun ve `python model_egitim_bart.py` komutunu çalıştırın.
3. Arayüzü `python "arayuz (1).py"` komutuyla başlatın ve http://localhost:7860 adresini açın.

Eğitilmiş model bu repoda yer almıyor. Arayüz modeli `bart_hikaye_model/` klasöründen yüklediği için önce 2. adımın tamamlanması gerekir.
