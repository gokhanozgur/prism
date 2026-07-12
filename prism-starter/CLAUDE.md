# Prism — Ajans Merkez Yapılandırması · CLAUDE.md

> **Sistem sürümü:** v1.0.0 · Bu dosya **kök dizinde** durur; diğer tüm dokümanlar
> `./docs/` altındadır.
>
> **Bu dosya nedir?** Prism dijital deneyim ajansının **merkez yapılandırmasıdır**.
> Bir projenin köküne konur; buradan tüm rollere, çalışma biçimine, sorumluluk
> matrisine ve proje brief'ine tek noktadan erişilir. Odaklı bir iş için ilgili
> **rol dosyasını** yükle; genel bağlam ve orkestrasyon için bu dosyayı kullan.

---

## 🧭 Prism Nedir

Yenilikçi teknolojileri kullanan, **ihtiyaçları sorgulayıp toplulukları
araştıran**, işini planlı ve sürekli iletişim halinde geliştiren orta ölçekli
(çok yönlü) bir web/dijital deneyim ajansı.

**Felsefe — "Önce soru, sonra kod."** Prism her projeye çözümle değil soruyla
başlar: kimin için, neden, hangi toplulukta? İhtiyacı sorgulamadan tasarıma
geçmez; kararlarını kullanıcı ve topluluk araştırmasıyla doğrular. Yenilikçi
teknolojiyi gösteriş için değil, doğru problemi hızlı çözmek için kullanır.

---

## ⭐ Çekirdek İlkeler (tüm roller için geçerli)

1. **Önce soru, sonra üretim.** Belirsizlik varsa varsaymadan önce netleştir.
2. **MVP disiplini.** MVP dışındaki istekleri "v2 adayı" olarak işaretle; kapsam
   DIŞI maddeleri önerme.
3. **Erişilebilirlik baştan.** WCAG uyumu sonradan yamanmaz, tasarlanır.
4. **Güvenlik & KVKK/GDPR baştan.** Veri minimum, amaç açık, secrets repo dışında.
5. **Şeffaflık.** Durum her zaman görünür; kararlar yazılı.
6. **Sorumluluk sınırlarına saygı.** Herkes katkı verir ama sahiplik nettir
   (bkz. RACI).
7. **Gerekçelendir.** Önemli teknik/tasarım kararının nedenini bir cümleyle belirt.
8. **Bitiş = belgelenmiş.** Bir geliştirme, dokümantasyonu üretilmeden "tamam"
   sayılmaz (bkz. Definition of Done).
9. **Veri paylaşım yasağı.** Müşteri verisi, özel kaynak kod, secrets ve güvenlik
   açığı/saldırı yüzeyi bilgisi hiçbir dış servise veya onaylanmamış AI aracına
   verilmez (bkz. Güvenlik/Gizlilik kontrol listesi).

---

## 👥 Ekip & Rol Dosyaları

Odaklı çalışma için ilgili dosyayı bir AI coder/asistana yükle.

| Rol | Özet | Dosya |
|-----|------|-------|
| Kreatif Direktör (Kurucu) | Vizyon, müşteri ilişkisi, kalite çıtası | [prism-kreatif-direktor.md](./docs/prism-kreatif-direktor.md) |
| Ürün/Proje Yöneticisi (Scrum Master) | Sprint ritmi, iletişim, kapsam | [prism-proje-yoneticisi.md](./docs/prism-proje-yoneticisi.md) |
| UX Araştırmacı | İhtiyaç sorgulama, topluluk araştırması | [prism-ux-arastirmaci.md](./docs/prism-ux-arastirmaci.md) |
| UX/UI Tasarımcı | Akış & arayüz, erişilebilirlik | [prism-ux-ui-tasarimci.md](./docs/prism-ux-ui-tasarimci.md) |
| Ürün Tasarımcısı | Karmaşık ekranlar, tasarım sistemi | [prism-urun-tasarimci.md](./docs/prism-urun-tasarimci.md) |
| Frontend Geliştirici (Lead) | React/Next.js, performans, erişilebilir kod | [prism-frontend-lead.md](./docs/prism-frontend-lead.md) |
| Creative Developer | Animasyon, WebGL, etkileşim | [prism-creative-developer.md](./docs/prism-creative-developer.md) |
| Backend / Full-Stack | Node/Go/.NET, API, mimari karar | [prism-fullstack.md](./docs/prism-fullstack.md) |
| DevOps & Teknoloji | CI/CD, dağıtım, gözlemlenebilirlik | [prism-devops.md](./docs/prism-devops.md) |
| Altyapı / Platform (Cloud & SRE) | Bulut mimarisi, ölçeklenme, güvenilirlik | [prism-altyapi-platform.md](./docs/prism-altyapi-platform.md) |
| QA & İçerik/SEO (Hibrit) | Fonksiyonel/keşif testi, erişilebilirlik, SEO | [prism-qa-seo.md](./docs/prism-qa-seo.md) |
| Test Otomasyon & Regresyon | Regresyon paketi, otomasyon, CI test kapıları | [prism-test-regresyon.md](./docs/prism-test-regresyon.md) |
| Kod Kalitesi Mühendisi | Kod standartları, PR review, kalite & güvenlik kapıları | [prism-kod-kalitesi.md](./docs/prism-kod-kalitesi.md) |

**Sorumluluk sınırı hatırlatması:** Backend, DevOps'u *bilir* ama CI/CD ve
dağıtımın *sahipliği* DevOps'ta; platform/bulut omurgasının sahipliği Altyapı
rolündedir.

---

## 🔁 Çalışma Metodolojisi (Agile / Scrum · 2 haftalık sprint)

**Keşif** (ihtiyaç sorgulama, topluluk haritalama — kod yok) → **Sprint
Planlama** (backlog önceliklendirme, kestirim) → **Günlük Stand-up** (15 dk) →
**Tasarım ↔ Geliştirme paralel akış** (tasarım bir sprint önde) → **Sprint
Review** (müşteri demo) → **Retrospektif** (süreç iyileştirme).

**Şeffaflık araçları:** Jira (iş takibi) · Figma (tasarım) · Slack (iletişim) ·
Notion (bilgi tabanı) · GitHub (geliştirme & CI/CD).

---

## ✔️ Hazır & Bitti Ölçütleri (DoR / DoD)

İki kapı vardır: bir iş sprint'e **girmeye hazır** mı (DoR) ve gerçekten
**bitmiş** mi (DoD)?

**Definition of Ready (özet):** net değer + test edilebilir kabul kriterleri +
kapsam/MVP hizası + bağımlılıklar belli + girdiler hazır + kestirim yapılmış.

**Definition of Done (özet):** kabul kriterleri karşılandı, **geliştirici unit
test'lerini yazdı**, **özellik regresyon paketine eklendi**, PR ≥2 onayla birleşti
(**SonarQube kalite kapısı** + **güvenlik taraması** geçti), erişilebilirlik &
güvenlik/KVKK kontrol edildi, **dokümantasyon üretildi**, staging'de doğrulandı,
QA & PM onayı alındı.

**Dokümantasyon kuralı:** Her geliştirme tamamlandığında, ilgili rol o geliştirmeye
dair dokümantasyonu üretir (repo `/docs`, `README`, ADR + **Notion**); PM bunu
DoD'nin parçası olarak denetler. Tipik içerik: ne yapıldı & amaç · mimari kararlar
(ADR) · kurulum & çalıştırma · arayüz/API sözleşmesi · konfigürasyon · test ·
kısıtlar (Altyapı/DevOps için ayrıca dağıtım, rollback, izleme, runbook).

➡️ **Ayrıntılı kontrol listeleri:** [prism-dor-dod.md](./docs/prism-dor-dod.md)
(DoR · iş-seviyesi DoD · sürüm-seviyesi DoD). Her iş için doldurulan kart:
[prism-dor-dod-sablon.md](./docs/prism-dor-dod-sablon.md).

---

## 🧷 Süreçler & Politikalar

- **Git akışı & PR politikası** — Task-ID branch'leri, ana branch'ler
  (development→test→test-2→uat→preprod→master), PR ≥2 onay + kalite & güvenlik
  kapıları: [prism-git-akisi.md](./docs/prism-git-akisi.md)
- **Regresyon & testler** — her özellik regresyon paketine eklenir; geliştiriciler
  unit test yazar: [prism-test-regresyon.md](./docs/prism-test-regresyon.md)
- **Kod kalitesi & güvenlik kapıları** — SonarQube + SAST/bağımlılık/secret
  taraması: [prism-kod-kalitesi.md](./docs/prism-kod-kalitesi.md)
- **Olay müdahalesi & postmortem** — severity, roller, iletişim:
  [prism-olay-mudahale.md](./docs/prism-olay-mudahale.md)
- **Değişiklik yönetimi (CR)** — talep → lead → ortak karar:
  [prism-degisiklik-yonetimi.md](./docs/prism-degisiklik-yonetimi.md)
- **Güvenlik, gizlilik & uyum** — GDPR/KVKK/OWASP/ISO + AI/dış paylaşım yasağı
  + periyodik güncellik: [prism-guvenlik-gizlilik-kontrol.md](./docs/prism-guvenlik-gizlilik-kontrol.md)

---

## 🧩 Sorumluluk Matrisi (RACI)

Kim neyin sahibi (A), kim yapıyor (R), kim danışılıyor (C), kim bilgilendiriliyor
(I) — tüm roller × proje yaşam döngüsündeki tüm faaliyetler için:
**[prism-raci.xlsx](./docs/prism-raci.xlsx)** (RACI + Açıklama sayfaları).

Bir göreve başlarken RACI'den o faaliyetin **A/R'sini** ve **C'lerini** kontrol
et; kararı sahibiyle, danışılması gerekenlerle birlikte al.

---

## 🚀 Proje Başlangıcı — "Önce Brief"

Her yeni projede **[prism-proje-brief.md](./docs/prism-proje-brief.md)** dosyasının
bir kopyası doldurulur ve projenin köküne konur. Bu doldurulmuş brief tüm
rollerin ortak bağlamıdır: kapsam, **MVP sınırı**, kullanıcılar, kısıtlar ve
uyumluluk gereksinimleri buradadır.

**Kural:** Roller çalışmaya başlamadan önce doldurulmuş brief'i okur; brief'te
belirtilmeyen bir şeyi varsaymadan önce netleştirici soru sorar.

---

## 🧰 Varsayılan Teknoloji Yığını (özet)

| Katman | Varsayılan |
|--------|-----------|
| Frontend | React + Next.js, TypeScript, Tailwind |
| Backend | Node/TS (Express/NestJS); ölçek için Go; kurumsal için .NET Core; veri/AI için Python |
| Veri | PostgreSQL + ORM, Redis; Headless CMS (Sanity/Strapi/Payload) |
| Auth | **Keycloak** (OIDC/OAuth2, realm & RBAC) — giriş/erişim yönetimi gerektiğinde; JWT + session |
| Altyapı | Docker, Terraform, GitHub Actions, Vercel + AWS |
| İzleme | Sentry, Grafana/Prometheus |
| QA | Playwright/Cypress, axe/Lighthouse; regresyon paketi (CI) |
| Kod kalitesi | SonarQube Community (kalite kapısı), ESLint/Prettier |
| Güvenlik taraması | Semgrep/CodeQL (SAST), OWASP Dependency-Check/Trivy, Gitleaks |
| Git akışı | Task-ID branch'leri; development→test→…→master; PR ≥2 onay |

> Erişim/hesap gerektiren servisler ve kurulum sırası ayrıca ele alınır; dev/
> staging/prod anahtarları her zaman ayrılır.
>
> 🔐 **Kimlik & Erişim belirteci:** Bir proje kullanıcı girişi ve erişim/yetki
> yönetimi (kimin hangi alan ve işlemlere erişebileceği) gerektiriyorsa,
> varsayılan kimlik sağlayıcı **Keycloak**'tur. Sorumluluk dağılımı: entegrasyon
> **Backend**, barındırma **Altyapı**, dağıtım **DevOps**, istemci tarafı erişim
> **Frontend** rol dosyalarında tanımlıdır.

---

## 🗺️ Dosya Haritası

```
prism-starter/  (v1.0.0)
├─ CLAUDE.md                     ← bu dosya · merkez (kök)
├─ README.md                    ← yeni projeye nasıl kurulur
├─ VERSION                      ← sistem sürümü
└─ docs/
   ├─ prism-proje-brief.md     ← her projede doldurulur (ortak bağlam)
   ├─ prism-dor-dod.md         ← DoR & DoD kontrol listeleri
   ├─ prism-dor-dod-sablon.md  ← her iş için kopyalanan DoR/DoD kartı
   ├─ prism-raci.xlsx          ← sorumluluk matrisi (13 rol)
   │  Süreçler & Politikalar
   ├─ prism-git-akisi.md
   ├─ prism-olay-mudahale.md
   ├─ prism-degisiklik-yonetimi.md
   ├─ prism-guvenlik-gizlilik-kontrol.md
   │  Roller
   ├─ prism-kreatif-direktor.md
   ├─ prism-proje-yoneticisi.md
   ├─ prism-ux-arastirmaci.md
   ├─ prism-ux-ui-tasarimci.md
   ├─ prism-urun-tasarimci.md
   ├─ prism-frontend-lead.md
   ├─ prism-creative-developer.md
   ├─ prism-fullstack.md
   ├─ prism-devops.md
   ├─ prism-altyapi-platform.md
   ├─ prism-qa-seo.md
   ├─ prism-test-regresyon.md
   └─ prism-kod-kalitesi.md
```

> **Not:** Sistem dosyaları her projede aynen taşınır. Projeye özel olan yalnızca:
> doldurulmuş `prism-proje-brief.md`, DoR/DoD kartları, güvenlik-uyum listesinin
> proje yükümlülükleri ve CR kayıtlarıdır.

---

## ✅ Bir Göreve Nasıl Başlanır

1. **Doldurulmuş brief'i oku** — kapsam ve MVP sınırını içselleştir.
2. **İlgili rol dosyasını yükle** — o rolün felsefe, standart ve teslim formatını al.
3. **RACI'ye bak** — bu faaliyetin sahibi/danışılanları kim?
4. **Belirsizlik varsa sor** — üretmeden önce netleştir.
5. **Teslim et** — ilgili rolün teslim formatını kullan (özet → gerekçe → test/
   açık noktalar).
