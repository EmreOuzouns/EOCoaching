[English](README.md) | [Türkçe](README.tr.md)

# EOCoaching

![CI](https://github.com/EmreOuzouns/EOCoaching/actions/workflows/ci.yml/badge.svg)

Google Gemini API kullanan kişisel antrenman, beslenme ve günlük rutin takip uygulaması. Antrenman kayıtlarını (RIR tabanlı yük artışı), kalori/makro takibini, yemek fotoğrafı analizini, uyku/toparlanma kontrollerini ve sohbet yardımcısını tek yerde toplar.

Yerel Python + SQLite web uygulaması, kurulabilir PWA veya tek dosya çevrimdışı sürüm olarak çalışır.

## API anahtarı kullanımı

Kullanıcılar kurulum sırasında kendi Google Gemini API anahtarlarını girer.

- Yerel Python sunucusunda anahtar yalnızca bilgisayarınızdaki `data/aicoaching.db` dosyasında saklanır.
- Tek başına çalışan `.exe` veya taşınabilir `.html` sürümünde tarayıcı `localStorage` alanında kalır.
- Gemini istekleri doğrudan istemciden `generativelanguage.googleapis.com` adresine gider; arada geliştiriciye ait bir sunucu yoktur.

## Ekran görüntüleri

### Genel bakış
Günlük kalori halkası, su tüketimi, antrenman tamamlama, uyku süresi, kilo grafiği ve makro dağılımı.

![Genel bakış](screenshots/dashboard.png)

### Günlük rutin
Saatlik görev listesi. Görevler elle eklenebilir, varsayılandan yüklenebilir veya düz metin açıklamasından oluşturulabilir.

![Günlük rutin](screenshots/routine.png)

### Antrenman ve yük artışı
Hareket, set, tekrar, ağırlık ve RIR kayıtlarını tutar; önceki seanslara bakarak hedef önerir ve canlı antrenman sayacı sunar.

![Antrenman takibi](screenshots/workout.png)

### Beslenme ve su
Yemekleri düz metin ("100g yulaf, 3 yumurta"), Gemini Vision ile fotoğraf analizi veya elle giriş yoluyla kaydeder. Favoriler ve önceki günden tek tıkla kopyalama desteklenir.

![Beslenme takibi](screenshots/nutrition.png)

### Toparlanma ve DOMS
Uyku süresi, dinlenme kalitesi, odak ve kas grubuna göre ağrı düzeyini kaydeder.

![Toparlanma](screenshots/recovery.png)

### Koç sohbeti
Mevcut profil, hedef, kalori, uyku ve antrenman verilerini kullanarak yanıt verir; 7 günlük özet üretir.

![Koç sohbeti](screenshots/ai-coach.png)

## Proje yapısı

- `server.py`: `ThreadingHTTPServer` yedekli FastAPI/Uvicorn sunucusu ve SQLite katmanı.
- `app.js`: İstemci mantığı, Gemini API çağrıları, grafikler ve çevrimdışı `localStorage` desteği.
- `index.html`, `style.css`: Tek sayfa arayüz.
- `download.html`: `/indir` sayfası.
- `sw.js`, `manifest.json`: PWA dosyaları.

Kurulum dosyaları (`EOcoachingWindows.exe`, platform `.zip` arşivleri ve `EOcoachingPortable.html`) git reposu yerine [GitHub Releases](https://github.com/EmreOuzouns/EOCoaching/releases/latest) altında tutulur.

## Yerel çalıştırma

```bash
git clone https://github.com/EmreOuzouns/EOCoaching.git
cd EOCoaching
python server.py
```

Tarayıcıda `http://localhost:8090` (indirmeler için `http://localhost:8090/indir`) adresini açın. İsteğe bağlı bağımlılıklar `requirements.txt` dosyasındadır.

## Lisans

MIT Lisansı. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakabilirsiniz.
