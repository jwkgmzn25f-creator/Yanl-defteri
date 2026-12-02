# Yanlış Defteri

Yanlış yaptığın soruları kaydeden, hatanın türünü teşhis eden, aynı kazanımı ölçen **ikiz sorularla** aralıklı tekrar yaptıran ve soruyu **tahtada sesli** anlatan tek dosyalık web uygulaması.

## Kullanım

1. `index.html`'i tarayıcıda aç (ya da GitHub Pages adresinden gir).
2. **Ayarlar ve yedek** bölümüne ücretsiz Gemini anahtarını yapıştır ([aistudio.google.com/apikey](https://aistudio.google.com/apikey)).
3. Yanlış yaptığın soruyu fotoğrafla ya da yaz, **Teşhis et**'e bas.

Anahtar olmadan da soruları **teşhissiz kart** olarak ekleyip tekrar edebilirsin.

## Özellikler

- **Teşhis:** çözüm adımları, hata türü (bilgi eksiği, kavram karıştırma, işlem hatası, dikkat hatası, soruyu yanlış okuma) ve tek cümlelik kural
- **İkiz sorular:** aynı zorlukta ve bir adım zor sorular; şekil, grafik ve tablo desteği
- **Aralıklı tekrar:** 1, 3, 7, 16 ve 35 gün; günlük hedef
- **Kök neden merdiveni:** ikiz soruda takılınca bir basamak daha temel beceriye iner
- **Tahtada anlatım:** adım adım yazıp çizen, Gemini doğal sesiyle konuşan anlatım (ses cihaza kaydedilir)
- **Hata haritası, kural kâğıdı ve haftalık koç notu**
- **Yedek al / yükle:** JSON dosyası, istersen fotoğraflarla birlikte

## Gizlilik

Defter, fotoğraflar ve Gemini anahtarı yalnızca bu cihazda (localStorage ve IndexedDB) saklanır. Sorular yalnızca teşhis için Gemini'ye gönderilir.

Uygulama Claude içinde açılırsa Claude'u, dışarıda ise Gemini anahtarını kullanır.
