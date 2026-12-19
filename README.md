# Staj ve İş İlanı Panosu

- **Geliştirici:** Emre Güzel
- **Canlı Site (GitHub Pages):** https://emreeguzell.github.io/webtek-ilan-panosu/

ISE-201 Web Teknolojileri dönem ödevi kapsamında yalnızca HTML, CSS ve JavaScript kullanılarak hazırlanmış staj ve iş ilanı panosu.

## Adım Adım Yapılanlar

- **Adım 0 — Depo ve yayın:** `webtek-ilan-panosu` adlı herkese açık GitHub deposu oluşturuldu, ilk `index.html` gönderildi ve GitHub Pages (`main` dalı, kök dizin) yayına alındı.
- **Adım 1 — Anlamsal iskelet:** Sayfa `<header>`, `<nav>`, `<main>` (ilanlar ve başvuru için iki `<section>`) ve `<footer>` anlamsal HTML5 öğeleriyle kuruldu; ilanlar bölümüne `#durum` ve `#ilanlar` eklendi.
- **Adım 2 — Başvuru formu:** `#basvuru` formu HTML5 doğrulama öznitelikleri (`required`, `type="email"`, `pattern`, `type="url"`, onay kutusu) ve bağlı `<label>` etiketleriyle oluşturuldu. `form.js` içinde form gönderiminde sayfa yenilenmesi engellenip `#basvuru-ileti` güncellenerek form sıfırlandı.
- **Adım 3 — Tema:** `stil.css` dosyası `index.html`'e göreli yolla bağlandı ve `:root` üzerinde kişisel renk tonundan (`--ton`) türetilen `--ana` ve yardımcı CSS özel değişkenleriyle sayfa teması oluşturuldu.
- **Adım 4 — Duyarlı ilan ızgarası:** `#ilanlar` listesi `repeat(auto-fit, minmax(min(100%, 280px), 1fr))` CSS Grid kuralıyla telefon genişliğinde tek sütun, geniş ekranda çok sütunlu olacak şekilde düzenlendi.
- **Adım 5 — İlanları veriden üretme:** Başlangıç dosyaları (`ilanlar.json` ve `app.js`) depoya eklendi, `ilanlar.json` içine 9 ve 10 numaralı iki hayali ilan daha yazıldı. `app.js` içinde HTTP durum kodu kontrolü ve `await yanit.json()` tamamlanarak kartların dinamik üretilmesi sağlandı.
- **Adım 6 — Süzgeç ve arama:** İlanlar bölümüne `#alan` seçim kutusu ve `#arama` kutusu eklendi; pozisyon/firma adında büyük-küçük harf duyarsız arama ve alan filtresi birlikte çalışacak biçimde `suz()` fonksiyonu yazıldı.
- **Adım 7 — Başvuracaklarım:** Her ilana `.basvur` düğmesi, başlık yanına `#liste-sayisi` sayacı eklendi. `#ilanlar` üzerinde olay delegasyonu kullanılarak seçilen ilan kimlikleri sayıya çevrilip (`Number(...)`) `localStorage`'daki `basvuracaklarim` anahtarında saklandı.
- **Adım 8 — Modüllere bölmek:** `fetch` ve JSON okuma mantığı `veri.js` dosyasına (`export async function ilanlariGetir`) taşındı, `app.js` içinde `import { ilanlariGetir } from "./veri.js";` ile çağrıldı ve `index.html` betik satırı `type="module"` olarak güncellendi.

## Yapay Zekâ Kullanımı

Ödevin kurulum aşamasında ödev yönergesindeki adımları düzenlemek, CSS erişilebilirlik/duyarlı ızgara stil kurallarını yazmak, JavaScript sözdizimi ve kural kontrollerini doğrulamak ile terminal üzerinden Git commit/push akışını yürütmek için yapay zekâ asistanından destek alındı. Eklenen tüm dosyalar ve adımlar incelenerek depoya aktarıldı.
