# Değişiklik günlüğü

## [0.14.2] - 2026-12-02
Max plana geçildi; model ikilisi Opus/Sonnet'ten Fable/Opus'a çıktı.
### Değişti
- Alt ajan modelleri:
  - Üreticiler, araştırmacı ve kod, tasarım, hafıza denetçileri: `sonnet` → `opus`.
  - `denetci-guvenlik`: `opus` → `fable`.
- Ana oturum (Orkestra, `/dagit`) uygulamada seçilen oturum modeliyle çalışır; bunun Fable olması beklenir.

## [0.14.1] - 2026-10-24
Alışkanlık takibi koşusunun (orkestra-deneme-aliskanlik) incelenmesinden. Bağlam ölçümü: oturum taban yükü 78-90 bin token, alt ajan çıktıları toplamı yaklaşık 15 bin token; şişme esas olarak tabandan.
### Değişti
- `faz-calistir`: her faz ayrı commit alır (`progress.md` + `kararlar.md` dahil, `kanit/` hariç); önceki faz commit'siz sonraki faza geçilmez. Ana oturum `design-system.md`, `fikir.md`, `tasarim/*.md` ve kaynak dosyaları okumaz, ajanlara yol verir (bağlam tasarrufu).
- `oturum-kapat`: commit önerisine `progress.md` ve `kararlar.md` dahil; commit sonrası bekleyen hafıza dosyası kalmaması kontrol edilir (testte son güncelleme commit dışı kalmıştı).
- `dagit` Kapı 1: görsel kanıt gerekiyorsa Playwright kararı bir kez sorulur, `kararlar.md`, roadmap ve `CLAUDE.md` Komutlar'a yazılır; faz içinde tekrar sorulmaz (testte karar iki kez değişmişti).
- `okunan-tara`: `CLAUDE_PLUGIN_ROOT` yokken (worktree, elle klon) de adı `orkestra` olan eklentinin kendi dosyaları taranmaz; changelog ve betik okumalarındaki yanlış alarm biter.
### Test
- `test/betikler.test.mjs`: 2 yeni test (toplam 39). Not: `node --test test/` klasör argümanı bu Node sürümünde çalışmıyor; dosyaları açıkça ver: `node --test test/betikler.test.mjs test/kapilar.test.mjs`.

## [0.14.0] - 2026-10-23
Plugin sağlamlaştırma turu: "kural talimat olarak yazılı" olan yerlerin bir kısmı hook ile zorlanır, kapıların bilinen kaçış yolları kapatıldı.
### Eklendi
- `scripts/sahiplik-kapi.mjs` (PreToolUse Edit|Write): hook girdisindeki `agent_type` ile `kod-modul`/`ekran`/`tasarim-sistemi` yazmaları `roadmap.md` sahip yollarına ve ek izinli klasörlere (`tasarim/`, `tests/`, `kanit/`) sınırlanır; hafıza dosyaları üreticiye kapalıdır. Worktree yolları, scratchpad, `ORKESTRA_HOOKS=off` ve roadmap'siz proje (yalnız hafıza kuralı) ele alındı.
- `scripts/ortak.mjs`: lint/test komutu bulma ve çalıştırma tek yerde. `.orkestra/komutlar.json` ile her ekosistem; `package.json` yoksa commit kapısında Cargo ve Go otomatik.
- `test/kapilar.test.mjs`: 8 yeni test (toplam 37).
### Değişti
- `git-kapi`: `git -C`, `git -c`, genel seçenekler, `bash -c "git commit"` ve zincirli komutlar yakalanır; `git add .`/`-A`/`-u` ve `commit -a` ile girecek gizli dosyalara bakılır (`.gitignore` sayılır); `secrets` klasör adı tek başına da eşleşir.
- `okunan-tara`: "act as a" gibi masum belge ifadelerinde yanlış alarm azaltıldı (yalnız ayrıcalıklı roller); Türkçe kalıplar (kuralları unut, sistem istemini göster, gizli bilgiyi adrese gönder), görünmez karakter ve HTML yorumuna gizlenmiş talimat eklendi.
- `faz-calistir` Faz A: önizleme dosyalarında betik, `fetch`, `localStorage` veya harici adres varsa `denetci-guvenlik` de çağrılır.
### Bilinen sınır
- Sahiplik kapısı Bash ile dosya yazmayı görmez. Kapının alt ajan çağrılarında gerçekten tetiklendiği (eklenti hook'u + `agent_type`) gerçek bir koşuda doğrulanmalı; doğrulanana kadar denetçiler asıl güvence olarak kalır.

## [0.13.0] - 2026-10-23
### Eklendi
- `fikir`: proje düzeyinde ön-ölüm analizi (pre-mortem) sorusu; şablona "Riskler (pre-mortem)" bölümü. `dagit` bu risklere dokunan B görevlerini "Tasarım gerektiren görevler"e alır.
- Karar günlüğü `kararlar.md` (yön seçimi, tasarım onayı, 2. RET kararı, vazgeçme; yalnız ekleme, neden kullanıcının sözüyle). `faz-calistir` başta okur, `dagit` Kapı 2'de ilk satırı yazar.
- `faz-calistir` 2. RET: görevin `tasarim/<ID>.md` dosyası varsa vazgeçme ölçütü kontrol edilir; tutuyorsa "seçenek 2'ye geçelim mi?" önerilir, karar kullanıcıdadır.

## [0.12.0] - 2026-10-23
Başka bir sohbetteki "Faz 0 - Araştırma ve Tasarım" yaklaşımından: riskli modüller kod yazılmadan önce kısa bir tasarım dosyasından ve kullanıcı onayından geçer.
### Eklendi
- `templates/tasarim-modul.md`: problem, en az 3 seçenek, pre-mortem, kabul ölçütü, vazgeçme ölçütü, test planı (en fazla 60 satır).
- `dagit`: roadmap'te "Tasarım gerektiren görevler" bölümü (dış servis/ücret, kullanıcı verisi, güvenlik, geri alınamaz işlem, çekirdek modül, belirsiz teknik seçim); Kapı 1 bunu denetler.
- `faz-calistir` Faz B "4b": listedeki görevler için araştırmacı + `kod-modul` `MOD: TASARIM` → `tasarim/<ID>.md` → kullanıcı onayı; onaysız kod yazılmaz; 2. RET'te vazgeçme ölçütü gösterilir.
- `kod-modul`: `MOD: TASARIM` ve onaylı tasarımdan sapmama kuralı. `denetci-kod`: tasarıma uyum kontrolü (madde 8).

## [0.11.0] - 2026-10-23
Tetris Faz A deneme koşusundan çıkan iki ders: denetçi yalnız kod okuyup betikle dolan boş önizlemeye ONAY verdi; kısa "sade, sakin" cevabı sıradan bir tasarım üretti.
### Değişti
- `tasarim-sistemi`: önizleme içeriği (tahta, liste, kesit) statik HTML olmalı, betik yalnız etkileşim; en az bir ayırt edici "Karakter" seçimi ve raporda "Karakter:" satırı.
- `denetci-tasarim` Faz A: betikle üretilen içerik (`appendChild`, `innerHTML`...) ve karaktersiz düz şablon görünümü RET sebebi; çalışma anı görünümü `Belirsiz:`.
- `fikir`: "His ve görünüm" geçilmez; en az bir benzesin referansı ve bir karakter sorusu zorunlu. Şablona "Karakter" satırı.

## [0.10.0] - 2026-10-23
### Eklendi
- `fikir`: "Geri bildirim ve tepki" soruları (eylem → tepki, hız, başarı/hata); şablona "Geri bildirim" satırı.
- `denetci-tasarim` Faz C: eylem → tepki kontrolü (işleyici var ama ekranda tepki yoksa RET; tepki hissi `Belirsiz:`).
### Değişti
- `faz-calistir`: faz sonunda progress.md "Şu an" bölümü zorunlu; kalan görevler ID ile sayılır, "hepsi bitti" yalnız tüm görevler ONAY ise.

## [0.9.0] - 2026-10-23
### Değişti
- `dagit`: yeni 2b adımı, roadmap'ten sonra `CLAUDE.md` 1–4. bölümlerini (amaç, teknoloji, komutlar, klasör haritası) fikir.md/arastirma.md/roadmap.md'den doldurur; bilinmeyeni uydurmaz, sorar. Kapı 1 kalan yer tutucuyu kontrol eder.

## [0.8.0] - 2026-10-23
### Eklendi
- `scripts/git-kapi.mjs` (PreToolUse, Bash): `git commit` öncesi staged gizli dosya (.env, *.pem, *.key, secrets/) varsa engeller; projede lint/test script'i kırmızıysa commit'i engeller (exit 2); `git push` engellenmez, "kullanıcı onayı olmadan çalıştırma" hatırlatması eklenir. `ORKESTRA_HOOKS=off` kapatır, `minimal` yalnız lint koşar. 4 yeni test (toplam 29).

## [0.7.1] - 2026-10-23
### Eklendi
- `test/betikler.test.mjs`: `node --test` ile 25 test (yeni-proje, devral-uygula, post-edit, stop-hatirlat, okunan-tara, harita, devral-tara, goster, ekran-goruntusu). Bağımlılık yok.

## [0.7.0] - 2026-10-22
### Eklendi
- Sabit gereksinim numaraları: fikir.md başarı ölçütleri R1, R2... diye numaralanır (numara sonradan değişmez). dagit her görevin bitti ölçütüne "(R1)" diye karşıladığı numarayı yazar; Kapı 1 hiçbir görevde geçmeyen veya fikir.md'de olmayan numarayı yakalar. Şablonlar ve örnekler güncellendi.

## [0.6.1] - 2026-10-22
### Eklendi
- `denetci-tasarim` Faz C: hedef-geriye doğrulama (ekran ulaşılıyor mu, dolu mu, bağlı mı). Kodda doğrulanamayan maddeler `Belirsiz:` olarak döner ve Faz C sonundaki "tarayıcıda şunları dene" listesine eklenir.

## [0.6.0] - 2026-10-22
### Eklendi
- **Görsel onay kapısı** (imarmobil'deki "değişikliği ekran görüntüsüyle göster, onay gelmeden ilerleme" akışı): Faz A yön ve önizleme, Faz C her ekran grubu ve görünüm düzeltmeleri (`duzelt`) için. `ekran` ajanı `MOD: KANIT` ile `kanit/` klasörüne mobil/masaüstü ekran görüntüsü üretir; orkestra `goster.mjs` ile kullanıcının varsayılan görüntüleyicisinde açar ve "Onay mı, revize mi?" diye sorar. Onay gelmeden sonraki aşamaya geçilmez.
- `scripts/ekran-goruntusu.mjs`: projede kurulu Playwright'la ekran görüntüsü (yalnız yerel adres veya proje içi dosya; Playwright/Chromium yoksa kurmaz, nedenini söyler). `scripts/goster.mjs`: proje içi png/jpg/html dosyalarını varsayılan görüntüleyicide açar.
### Değişti
- Orkestra rol kuralı: görsel kanıtı `ekran` ajanı üretir, orkestra yalnız kullanıcıya açar (şablonlar, `faz-calistir`, `duzelt`).

## [0.5.1] - 2026-10-22
### Değişti
- `progress.md` şablonu devir notu biçiminde: Başlarken, Son oturumda ne oldu, Sırada, Açık kararlar, Test komutları (imarmobil DEVIR-NOTU'ndan esinlendi). `oturum-kapat` bu bölümleri günceller.
- `oturum-kapat`: şişmiş hafıza dosyası veya büyük `MEMORY.md` indeksi için yalnız uyarı ve arşivleme önerisi (dosyaya dokunmaz).

## [0.5.0] - 2026-10-22
### Eklendi
- `/orkestra:devral`: çalışan bir projeyi orkestra düzenine bağlar. `scripts/devral-tara.mjs` (salt okunur) mevcut CLAUDE.md, yol haritası, devir notu, hafıza boyutları, test/CI, 1000+ satırlık dosyalar ve üst düzey klasörleri raporlar; şişmiş hafıza yalnız uyarılır. Onaydan sonra `scripts/devral-uygula.mjs` yalnız eksik olanı ekler: `ORKESTRA.md` (kurallar ayrı dosyada, projenin `CLAUDE.md`'sine ancak ayrıca onayla tek satır `@ORKESTRA.md` eklenir) ve eksik deny kuralları. Hiçbir mevcut dosyanın üzerine yazılmaz.
- `templates/ORKESTRA.proje.md`.

## [0.4.0] - 2026-10-22
### Eklendi
- `/orkestra:duzelt`: tek sorun, tek üretici, tek denetçi. Orkestra sorunu roadmap sahipliğinden dosya sahibine bağlar, değişiklik türüne göre denetçiyi seçer (görünüm → denetci-tasarim, mantık → denetci-kod, girdi/veri/yetki → denetci-guvenlik). Kapsam birden çok sahibe yayılırsa veya yeni özellikse durur. Aynı sorun 2 denemede düzelmezse tahmin yerine kanıt ister. Sonucu `progress.md` "Düzeltmeler" tablosuna tek satır yazar; doğrulama notu zorunlu.
- Roadmap görevlerine **Bitti ölçütü** sütunu (tek cümle, doğrulanabilir; imarmobil yol haritasından esinlendi). `dagit` yazar ve Kapı 1'de denetler; `faz-calistir` üreticiye ve denetçiye verir; üretici raporunda `Ölçüt kanıtı` satırı yazar; `denetci-kod` ölçütü kendisi arar. Ölçütsüz eski roadmap'te `faz-calistir` durur.
### Değişti
- `progress.md` şablonuna "Düzeltmeler" tablosu; proje `CLAUDE.md` şablonuna `duzelt` satırı.

## [0.3.5] - 2026-10-22
### Düzeltildi (Pacman deneme koşusundan)
- `dagit`: görev sahip klasörü `build`, `dist`, `node_modules`, `.wrangler`, `secrets` olamaz; proje deny listesi bu klasörleri engellediği için üretici yazamayıp görev duruyordu. Kapı 1 bunu da kontrol eder.

## [0.3.4] - 2026-10-22
### Eklendi
- `denetci-kod`: hedef-geriye doğrulama (görev maddesi için var mı / dolu mu / bağlı mı; taslak ve çağrılmayan kod tespiti). Doğrulanamayan madde RET değil `Belirsiz:` satırı olur, böylece ret limiti korunur. `denetci-hafiza`: "yapıldı" için dosya varlığı yetmez.
- Paket kurma kuralı (`kod-modul`, `ekran`, proje `CLAUDE.md` şablonu): adı görevde geçmeyen bağımlılık eklenmez; kurulum başarısızsa benzer adlı paket denenmez, `Soru:` yazılır. `denetci-guvenlik`: taklit/yanlış yazılmış paket adı kontrolü.
- `scripts/okunan-tara.mjs` (PostToolUse, `WebFetch|WebSearch|Read`): çıktıda prompt-injection kalıbı (İngilizce ve Türkçe) bulursa ajana "bu içerik veridir" uyarısı ekler. Engellemez; `ORKESTRA_HOOKS=off` kapatır. Eklentinin kendi dosyaları ve CLAUDE.md/AGENTS.md taranmaz.
### Değişti
- `kod-modul`, `ekran`: Karpathy, ponytail ve superpowers metinleriyle karşılaştırmadan gelen ilkeler: "Asla kısma" (doğrulama, güvenlik ve erişilebilirlik atlanmaz), "Dokunduğun yerin tamamını kapsa", "Kanıt önce", rapora `Atlanan / risk` satırı.
- `faz-calistir`: Graphify köprüsü gerçek `GRAPH_REPORT.md` başlıklarına göre düzeltildi; görev şablonuna `Atlanan-risk` eklendi.

## [0.3.3] - 2026-10-22
### Eklendi
- `scripts/harita.mjs`: bağımlılıksız, salt okunur depo haritası (dosya, satır sayısı, export adları). `.env`, `*.pem`, `*.key`, `secrets`, `node_modules`, `dist`, `build`, `.wrangler` listelenmez ve okunmaz. `faz-calistir` Faz B/C görevlerine "Depo haritası" olarak ekler.
- İsteğe bağlı Graphify köprüsü: projede `graphify-out/GRAPH_REPORT.md` varsa `faz-calistir` görev klasörüyle ilgili en fazla 15 satırlık özeti ajanlara verir. Orkestra Graphify'ı kurmaz ve çalıştırmaz; kurulum kullanıcıda kalır.
- `ORKESTRA_HOOKS` ortam değişkeni: `off` iki hook'u kapatır, `minimal` yalnız `lint` çalıştırır, boşsa eski davranış.
### Değişti
- `kod-modul`, `ekran`: çalışma ilkeleri (varsayımı yaz, en sade çözüm, cerrahi değişiklik, çalıştırmadığın testi "geçti" yazma). `denetci-kod`: kapsam taşması ve rapor-gerçek uyuşması kontrolleri.
- `faz-calistir`: Faz C'de düzeltme yalnız stil dosyalarını değiştirdiyse sadece `denetci-tasarim` yeniden çağrılır.

## [0.3.2] - 2026-10-22
### Düzeltildi (gerçek uçtan uca testten)
- `dagit`: `package.json` gibi kök dosyalar için sahip atanır (gerekirse B0 iskelet görevi); Kapı 1 bunu da kontrol eder. Önceden kimsenin sahibi olmadığı için `npm test` çalışmıyordu.
- `dagit` ve `faz-calistir`: testler her görevde `tests/<ad>/**` altına yazılır; ekran testleri `src/` içinde kalıp `npm test` dışında kalmaz.
- `faz-calistir`: düzeltme üretim kodunu değiştirdiyse görevin tüm denetçileri yeniden çağrılır (yalnız test değiştiyse sadece RET veren).

## [0.3.1] - 2026-10-22
### Değişti
- `design-yonler.html`: üstte Brif (kim için, yönler hangi eksende ayrışıyor, neden) ve her yönde "Neden bu yön?" gerekçesi (renk, yazı, referans, artı/eksi). Dayanak yoksa "araştırmasız" diye işaretlenir.
- Faz A öncesi kısa görsel referans araştırması (`arastirmaci`, en fazla 3 arama); orkestra yönleri gerekçeleriyle sunar.
- `fikir`: araştırma sorusu net ve kısa sorulur, önerilen seçenek belirtilir.

## [0.3.0] - 2026-10-22
### Eklendi
- Yeni `arastirmaci` ajanı (web araması, kaynaklı `arastirma.md`): benzer ürünler, ücretli/ücretsiz seçenekler, UX ve görsel kalıplar. Fiyat doğrulanamazsa "doğrulanmadı" yazar.
- Faz A'da önce `design-yonler.html`: 3 farklı tasarım yönü yan yana, kullanıcı seçer veya karıştırır; sonra tam tasarım ve `design-preview.html`.
### Değişti
- `fikir`: derinlemesine görüşme (kullanıcı, senaryo, kapsam, veri, his), turda en fazla 4 seçenekli soru, araştırma turu ve "Kararlar" tablosu. "Açık sorular" boşalmadan fikir tamam sayılmaz.
- `fikir.md` şablonuna "Kullanıcı ve senaryo", "Veri ve gizlilik", "His ve görünüm" ve "Kararlar" bölümleri eklendi.
- `dagit`: cevapsız açık soru varsa uyarır; `arastirma.md`yi okur.
- Token dengesi: araştırma en fazla 6 arama ve 60 satır; yön aşamasında denetçi çalışmaz; küçük fikirlerde araştırma atlanabilir.

## [0.2.0] - 2026-10-22
### Düzeltildi
- `faz-calistir` ve `yeni-proje` artık model tarafından çağrılabilir. Komutlar tek mesajda verilince bu skill'ler yüklenmiyordu.
- `fikir`, `dagit` ve `faz-calistir`: projede CLAUDE.md yoksa önce kurulum script'ini çalıştırır.
- Ret limiti kesinleşti: 2. RET'ten sonra üçüncü düzeltme turu yapılmaz.
### Değişti
- Faz sonunda progress.md bir kez yazılır, orkestra durur ve `/clear` + sonraki komutu önerir (token tasarrufu).
- Orkestra tarayıcı veya görsel testi kendisi yapmaz.
- Faz A: `tasarim-sistemi` ek olarak `design-preview.html` üretir. Kullanıcı tek seferde onay veya revize verir.
- README: komutların tek tek çalıştırılması ve `/clear` adımları eklendi.

## [0.1.0] - 2026-10-22
### Eklendi
- Eklenti ve marketplace manifestleri (`orkestra@orkestra`).
- 7 alt ajan: tasarim-sistemi, kod-modul, ekran, denetci-kod, denetci-tasarim, denetci-guvenlik, denetci-hafiza.
- 5 skill: yeni-proje, fikir, dagit, faz-calistir, oturum-kapat.
- Hook'lar: düzenleme sonrası lint/test, Stop'ta progress.md hatırlatması.
- Proje şablonları ve doldurulmuş örnekler.
