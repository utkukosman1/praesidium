# Türkçe Rehber: Bu Sistem Nasıl Çalışır?

> Bu klasör, praesidium'un nasıl kullanılacağını basitçe ve Türkçe anlatır. Kuralların
> kendisi İngilizce dokümanlardadır (standartlar, checklistler, playbook'lar); burası
> hızlı başvuru rehberidir. Bir çelişki olursa İngilizce dokümanlar esastır.

## 1. Bu repo nedir?

Bu repo bir uygulama değil, senin **güvenlik beynin**. İçinde kod yok; kural, prosedür
ve eğitim var. Mantık şu: güvenlik bilgisini her projede sıfırdan düşünmek yerine bir
kere burada doğru yazarsın, bütün projelerin buradan okur. Projeler bu repo'yu
**kopyalamaz**, sadece **işaret eder**. Böylece bir kuralı güncellediğinde bütün
projeler otomatik faydalanır.

| Klasör | Ne işe yarar |
|---|---|
| [AGENTS.md](../AGENTS.md) | Anayasa: 12 pazarlıksız kural + "hangi konu için hangi standardı oku" tablosu |
| [standards/](../standards/) | Kural kitapları: auth, yetki, kripto, secret, API, veritabanı, AI... 13 konu |
| [learning/](../learning/) | Senin okulun: kuralların NEDEN öyle olduğunu sıfırdan anlatır, 9 modül + sözlük |
| [templates/](../templates/) | Yeni projeye giren şablonlar (aşağıda anlatılıyor) |
| [checklists/](../checklists/) | Aşama kapıları: kickoff, geliştirme, review, launch, canlı, AI |
| [incident-response/](../incident-response/) | Bir şey patladığında açacağın dosyalar |
| [methodology/](../methodology/) | Tehdit modelleme ve karar kaydetme yöntemleri |

Ezber cümle: **standartlar "ne yapacağını" söyler, learning "neden"ini anlatır.**

## 2. Büyük resim (diyagram)

```mermaid
flowchart TD
    T["Agent'a bir görev verirsin"] --> PA
    subgraph PROJ["Senin projen (örn. invoicely)"]
        PA["Projenin AGENTS.md'si<br>projenin kendi dosyası: build, test, kod stili<br>+ praesidium'dan yapıştırılan Security bölümü"]
        PC["Projenin güvenlik bağlamı<br>SECURITY.md / THREAT-MODEL.md / security-decisions/"]
    end
    subgraph CENT["Merkez repo (praesidium)"]
        CA["AGENTS.md<br>12 kural + yönlendirme tablosu"]
        ST["İlgili TEK standart<br>standards/*.md"]
    end
    PA -->|"güvenlikle ilgili iş mi?<br>merkez AGENTS.md'yi oku"| CA
    CA -->|"tablo doğru standardı seçer"| ST
    PA -->|"önce projenin kararlarını oku"| PC
    ST --> OUT["Standarda uygun kod<br>+ güvenlik testleri"]
    PC -->|"projenin kayıtlı kararları<br>merkez varsayılanı ezer"| OUT
    OUT -->|"kural çakışıyor ve karar kaydı yoksa:<br>sessizce düzeltme, bana sor"| T
```

## 3. Yeni proje kurulumu (adım adım)

Yeni bir proje açtığında yapılacaklar. Toplam 10-15 dakika, tehdit modelleme hariç.

**Adım 1: İki dosyayı kopyala, bir klasör aç** (proje kökünde):

```powershell
Copy-Item "C:\Users\Utku\Desktop\security for apps\templates\PROJECT-SECURITY.md" SECURITY.md
Copy-Item "C:\Users\Utku\Desktop\security for apps\templates\PROJECT-THREAT-MODEL.md" THREAT-MODEL.md
New-Item -ItemType Directory security-decisions
```

**Adım 2: Security bölümünü yapıştır.**
[templates/PROJECT-AGENTS.md](../templates/PROJECT-AGENTS.md) dosyasını aç. Bu dosya
komple bir AGENTS.md **değildir**; projenin kendi AGENTS.md'sine eklenecek bir
"## Security" bölümüdür. Üstteki talimat yorumunun altındaki her şeyi kopyala,
projenin AGENTS.md'sine yapıştır. Projenin AGENTS.md'si yoksa oluştur; genel proje
talimatların (build, test, kod stili) üstte, bu bölüm altta durur:

```markdown
# AGENTS.md - invoicely

## Build ve test
npm run dev ile çalışır, npm test ile test edilir.

## Kod kuralları
TypeScript strict mode...

## Security (read this before any security-sensitive change)
   <- praesidium'dan yapıştırılan bölüm burası ->
```

**Adım 3: Boşlukları doldur.**
Şablondaki `<...>` yerlerini kendi projenin bilgileriyle doldur (auth nasıl, secret'lar
nerede gibi), `<!-- -->` talimat yorumlarını sil. En kritik alan: merkez repo'nun yolu.

**Adım 4: Kickoff checklist + tehdit modelleme.**
[checklists/project-kickoff.md](../checklists/project-kickoff.md)'yi baştan sona işle
(gitignore, secret scanning, MFA, yedekler... 2-3 saat). Sonra
[methodology/threat-modeling.md](../methodology/threat-modeling.md) yöntemiyle 2-4
saatlik bir oturum yap, sonucu `THREAT-MODEL.md`'ye yaz.

**Kestirme:** Bütün bunları yeni projede agent'a da yaptırabilirsin:
"praesidium'u bu projeye bağla, yolu şu: `C:\Users\Utku\Desktop\security for apps`".

## 4. Agent zinciri nasıl işliyor?

Diyelim agent'a "fatura indirme endpoint'i ekle" dedin:

1. Agent, projenin `AGENTS.md`'sini otomatik okur (her araç bunu yapar: Claude,
   opencode...). İçindeki Security bölümü der ki: "güvenlikle ilgili işe dokunmadan
   önce merkez repo'daki AGENTS.md'yi oku."
2. Agent merkezdeki [AGENTS.md](../AGENTS.md)'yi okur: 12 kural + yönlendirme tablosu.
   Tablo "endpoint + kimin verisi = authorization standardı" der.
3. Agent o standardı okur ve uygular: sorguya sahiplik kontrolü koyar, "yanlış
   kullanıcı 404 alıyor mu" testini yazar.
4. Ama önce projenin `SECURITY.md` ve `THREAT-MODEL.md`'sine bakmıştır; çünkü proje
   bazı kararları bilinçli olarak farklı vermiş olabilir. Kayıtlı bir karar varsa ona
   uyar; kural çakışıyor ve kayıt yoksa **sessizce düzeltmez, sana sorar**.

Önemli ayrıntı: merkezdeki AGENTS.md **isim benzerliğiyle değil, adresle** bulunur.
Projendeki Security bölümünde yol yazılıdır; agent oraya o yüzden gider. İki dosyanın
aynı adı taşıması çakışma yaratmaz.

Kullandığın araç proje klasörünün dışını okuyamıyorsa (bazı araçlar sandbox'lıdır,
bulut agent'lar yerel yolu hiç göremez) çözüm basit: merkez repo'yu projenin içine
klonlarsın. Detaylar ve on saniyelik doğrulama testi:
[AGENT-ACCESS.md](../AGENT-ACCESS.md) (İngilizce).

## 5. Kim neyi yazar ve günceller?

| Dosya | Kim günceller | Ne zaman |
|---|---|---|
| Merkez standartlar | Sen (nadiren) | Bir olay/ders sonrası veya yıllık taramada |
| Projenin `AGENTS.md` Security bölümü | Sen | Kurulumda bir kere, sonra neredeyse hiç |
| `SECURITY.md` | Sen (agent yardım eder) | Kickoff'ta ilk hali; önemli karar aldıkça |
| `THREAT-MODEL.md` | Sen | Kickoff oturumunda; sonra tetikleyici olunca (yeni entegrasyon, yeni veri tipi, yeni AI özelliği, ilk ödeme) |
| `security-decisions/` | Sen karar verirsin, agent taslak yazabilir | Merkez kuraldan sapmak gerektiğinde |

Agent bu dosyaları **okur ve uyar**; karar vermek ve onaylamak hep sende.

## 6. Altın kurallar

- **Proje merkezden daha sıkı olabilir, serbest. Daha gevşek olamaz;** gevşemek için
  yazılı bir karar kaydı (SDR) gerekir ve her kararın "şu olunca tekrar bak" koşulu
  vardır. Bütün yönetişim bundan ibaret.
- **AI özelliklerinde:** model önerir, sistem onaylar. Model asla güvenlik kararı
  veren taraf değildir.
- **Checklist'lerdeki [MUST] olmadan yayına çıkılmaz.** [SHOULD] ertelenebilir ama
  tarihli bir iş olarak; [NICE] gerçekten opsiyoneldir.
- **Hiçbir şey "tamamen güvenli" değildir.** Amaç riski yönetmek, sıfırlamak değil.

## 7. Bir şey ters giderse

Panik anında tek yapman gereken:
[incident-response/EMERGENCY.md](../incident-response/EMERGENCY.md)'yi aç ve yukarıdan
aşağı uygula. O seni doğru playbook'a yönlendirir (sızan API anahtarı, ele geçirilen
hesap, açıkta kalan veritabanı, kötücül bağımlılık, AI suistimali...). Kritik refleks:
**önce iptal et/döndür, sonra araştır.** Sızdığından şüphelendiğin anahtar sızmıştır;
rotasyon tek gerçek çözümdür.

## 8. Sistem kendini nasıl geliştirir?

Her olaydan ve ramak kala olaydan sonra kısa bir değerlendirme yapılır ve zorunlu
çıktısı şudur: **bu repo'da bir şey değişir.** Bir standart sıkılaşır, bir checklist
maddesi eklenir, bir playbook düzelir. Birkaç yıl sonra repo, senin gerçek hata
kalıplarına göre şekillenmiş olur.

## 9. Nereden başlamalı?

Okuma sırası [learning/README.md](../learning/README.md)'de. İlk durak:
[learning/01-security-mindset.md](../learning/01-security-mindset.md). İlk projende de
sadece kickoff checklist'i takip et; sistem seni gerisine kendisi yönlendiriyor.
