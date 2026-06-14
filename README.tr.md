# Evet - Hayır - Alakasız | Dedektif Masası 🕵️‍♂️

"Evet - Hayır - Alakasız" (Lateral Düşünme Bulmacaları / Kara Hikayeler tarzı) dedektiflik oyunlarını yönetmek için tasarlanmış, duyarlı (responsive) tek sayfalık bir web uygulamasıdır.

Uygulama, oyuncuların ipuçlarını takip edebilmesi için bir **TV veya Projeksiyona yansıtılacak** şekilde optimize edilmiştir. Aynı zamanda oyun yöneticisine masaüstü klavye kısayolları veya mobil/tablet dokunmatik ekranları üzerinden tam kontrol imkanı sunar.

---

## 🛠️ Kullanılan Teknolojiler
* **HTML5** (Semantik yapı)
* **Tailwind CSS** (Noir temalı arayüz, cam efekti/glassmorphism, duyarlı ızgara yapısı)
* **Alpine.js** (Hafif reaktif DOM yönetimi ve LocalStorage entegrasyonu)
* **Web Audio API & Web Speech API** (Daktilo ses efektleri ve Türkçe sesli okuma motoru)

---

## 🌟 Öne Çıkan Özellikler

### 🖥️ Ekran Görünüm Modları
* **Masaüstü Görünümü**: **HAYIR**, **ALAKASIZ** ve **EVET** durumlarını gösteren 3 sütunlu yerleşim.
* **Mobil/Tablet Görünümü**: Bulguların dikey zaman tüneli (timeline) olarak alt alta listelendiği akış. Ekran karmaşasını önlemek için mobil cihazlarda dava dosyası başlığı ve klasör ikonları gizlenir.

### ⏱️ Gerçek Zamanlı Nixie Sayaç Kontrolü
* Klasik turuncu/kırmızı Nixie tüpü görünümünde oyun sayacı.
* Sayaca tıklandığında açılan **Sayaç Kontrol Paneli** modalı ile süreyi başlatabilir, duraklatabilir, dakika ekleyip çıkarabilir (`-5`, `-1`, `+1`, `+5 Dk`), sıfırlayabilir veya özel bir süre yazabilirsiniz.

### 📢 Bulgu Kartı ve Animasyonlu Sunum
* Yeni bir soru girildiğinde, ekranı kaplayan daktilo kağıdı tarzında devasa bir polaroid kart belirir.
* Yönetici yanıtı şu yollarla atayabilir:
  * **Klavye Kısayolları**: Hayır için `1`/`←`, Alakasız için `2`/`↓`, Evet için `3`/`→`. Geri almak için `↑` yön tuşu.
  * **Dokunmatik Ekran**: Kart üzerindeki dev dokunmatik butonlar.
* Seçim yapıldığında kart otomatik olarak ilgili yöne doğru kayarak (Hayır için sola, Alakasız için aşağıya, Evet için sağa) listeye katılır.
* Kararlara ses efektleri, ekran kenarı renk parlamaları ve **Türkçe sesli okuma** eşlik eder.

### 📱 Mobil Klavye ve Odaklanma Optimizasyonu
* Mobil cihazlarda form gönderildiği anda klavye otomatik ve eşzamanlı olarak kapanır (blur), böylece ekranı kaplayan kartı engellemez.
* Dokunmatik ekranlı cihazlarda klavyenin durup dururken açılmasını önlemek için otomatik odaklanma (auto-focus) devre dışı bırakılır.

---

## 📂 Proje Dizin Yapısı
```
.
├── docs/
│   ├── sorular.md      # Vaka soruları (Türkçe)
│   └── cevaplar.md     # Vakaların çözümleri (Türkçe)
├── index.html          # Ana uygulama dosyası
├── README.md           # Proje belgelendirmesi (İngilizce)
└── README.tr.md        # Proje belgelendirmesi (Türkçe)
```

---

## 🚀 Nasıl Çalıştırılır?
1. Depoyu klonlayın veya `index.html` dosyasını indirin.
2. `index.html` dosyasını herhangi bir modern web tarayıcısında doğrudan açın ya da **GitHub Pages** üzerinde yayınlayın.
3. Herhangi bir kuruluma veya derleme adımına gerek yoktur!
