# Wordly 3.0 — iPhone uyumlu PWA

## Bu pakette neler var?
- Premium koyu zümrüt / altın arayüz
- Günün kelimesi, seviye etiketi ve örnek kullanım
- Kelime arşivi: İngilizce/Türkçe arama, CEFR filtresi
- Favoriler, öğrenilenler ve tekrar zamanı filtreleri
- 29 gramer konusu için Grammar Academy
- Çoktan seçmeli aktif hatırlama testi
- Aralıklı tekrar: 1, 3, 7, 14, 30 ve 60 günlük aralıklar
- Günlük seri, öğrenilen kelime, başarı oranı ve seviye istatistikleri
- JSON yedek alma / geri yükleme
- Service Worker ile çevrimdışı önbellek ve iPhone ana ekrana ekleme desteği

## Önemli içerik doğruluğu notu
Bu paket, önceki Wordly 2.0 dosyalarındaki 78 düzenlenmiş kelimeyi ve 29 gramer dersini temel alır. **10.000 kelimelik A1–C2 sözlük bu pakette henüz tamamlanmış değildir.** Yanlış çeviriler veya otomatik doldurulmuş anlamsız örneklerle sayı şişirilmemiştir. Kelime veritabanı 10.000'e tamamlandığında aynı uygulama yapısına yeni veri paketi eklenebilir. CEFR dağılımı da mevcut 78 kelimenin gerçek dağılımını yansıtır; hedef dağılım değildir.

## iPhone'da yayınlama
1. ZIP'i iPhone Dosyalar uygulamasında aç.
2. İçindeki dosyaları GitHub deposunun kök dizinine yükle (klasörün kendisini değil).
3. GitHub → Repository → Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.
4. Yayınlanan adresi Safari'de aç.
5. Paylaş → Ana Ekrana Ekle.
6. İlk açılışta çevrimdışı dosyaların önbelleğe alınması için internet bağlantısı açık olsun.

## Kullanım verisi
Öğrenme ilerlemesi cihazın yerel depolamasında tutulur. Safari site verilerini silmeden önce İlerleme bölümünden yedek al. Bu bir PWA'dır; App Store uygulaması veya gerçek iOS kilit ekranı widget'ı değildir.

## Kaynak
Wordly 2.0 başlangıç dosyaları kullanılarak yeniden düzenlenmiştir. Kelime/gramer içerikleri uygulama içindeki JSON dosyalarındadır.


## Wordly 3.1 – Daily vocabulary update

This package adds 1,000 distinct everyday English headwords with Turkish equivalents to the existing 78 entries (1,078 total). New entries are grouped by practical everyday topics in the data source notes. Example sentences, IPA and detailed sense distinctions are not yet populated for these 1,000 additions; they are intentionally left blank rather than fabricated. CEFR labels for the additions are approximate starter-level labels.


## Wordly 3.2 – A2 Expansion

This release preserves the previous app and vocabulary data and adds 1,000 new A2-level entries. New entries include Turkish meanings, part of speech, example sentences with Turkish translations, pronunciation where available in the local pronunciation dictionary, usage guidance, and grammar notes.


### A2 package details

The 1,000 additions consist of 922 single-word entries and 78 common everyday expressions. Pronunciation is supplied when the local pronunciation dictionary has a matching entry; entries without a verified IPA transcription leave that field blank. All previous app assets and 1,078 existing vocabulary records are retained.


## Wordly 3.3 – B1 vocabulary expansion
- 500 new B1 vocabulary entries added.
- Each entry includes a Turkish meaning, part of speech, example sentence and Turkish translation, grammar label, usage note, and IPA where available.
- Total vocabulary: 2,578 entries (including previous A1/A2/B1/B2 content).
- CEFR levels are editorial estimates for learning support, not an official certification.


### B1 örnek cümle iyileştirmesi
B1 paketindeki örnekler kelime türüne göre yeniden düzenlendi; fiil, isim, sıfat ve kalıp ifadeler için ayrı örnek/kullanım açıklamaları eklendi.


## Wordly 3.4 – Grammar & Tenses Update
- Preserves the original 2,578 vocabulary entries and the existing app structure.
- Adds grammar title, explanation, usage pattern, and grammar example metadata to every vocabulary entry.
- Expands the word detail view with grammar explanation and usage pattern.
- Adds selectable practice modes: vocabulary, grammar & tenses, and mixed exam.
- Includes A2/B1/B2 grammar questions with Turkish explanations for the correct answer.
- Adds a standalone `grammar-questions.json` question bank.


## Wordly 3.5 – Expanded Practice & Answer Validation
- Expanded the grammar/time question bank with a broader A2/B1/B2 mix.
- Correct answers are stored and checked as exact option text (not numeric option indexes).
- Answer comparison trims accidental surrounding whitespace.
- Grammar, tense, vocabulary and mixed practice modes remain available.


## Wordly 3.6 – İleri Gramer Meydan Okuma
- Soru havuzu 138 sorudan 257 soruya çıkarıldı.
- Yeni sorular özellikle B2 düzeyinde; inversion, mixed conditionals, perfect modals, passive infinitives, gerund/infinitive, relative clauses, advanced connectors ve collocations konularını kapsar.
- Her soruda doğru cevap ve Türkçe açıklama bulunur.
- Önceki kelime hazinesi ve mevcut özellikler korunmuştur.
- Güncelleme sonrası PWA önbelleği için sürüm anahtarı yenilenmiştir.
