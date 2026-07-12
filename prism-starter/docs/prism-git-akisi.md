# Prism — Git Akışı, Branch Stratejisi & PR Politikası

> Tüm geliştiriciler, Kod Kalitesi ve DevOps bu akışı izler. Amaç: her işi izole
> tutmak, bir commit'i sürümden çıkarabilmek/ekleyebilmek ve kaliteli/güvenli kod
> ile ilerlemek.

---

## 🌳 Ana (kalıcı) Branch'ler

Kod, ortamlara karşılık gelen şu kalıcı branch'ler üzerinden ilerler:

`development` → `test` → `test-2` → `uat` → `preprod` → `master`

- **development** — geliştirmelerin entegre olduğu ana hat.
- **test / test-2** — test ortamları (paralel/ikincil test hattı).
- **uat** — kullanıcı kabul testi.
- **preprod** — canlı öncesi son doğrulama.
- **master** — canlı (production).

> Ana branch'lere **doğrudan push kapalıdır**; yalnızca PR ile ilerlenir
> (branch koruma kuralları — Kod Kalitesi + DevOps kurar).

## 🌿 Çalışma (geçici) Branch'leri — Jira Task ID ile

Her iş, Jira Task ID'siyle adlandırılan kendi branch'inde yapılır:

- `feature/TASK-ID` — yeni özellik
- `bugfix/TASK-ID` — hata düzeltme
- `security/TASK-ID` — güvenlik düzeltmesi

Çalışma branch'i `development`'tan açılır, iş bitince PR ile geri birleşir.
**Her iş = bir branch = bir PR**; bu izolasyon, bir işi sürümden çıkarmayı/eklemeyi
mümkün kılar.

## 🔀 Sürüm Promosyonu & Commit Yönetimi

- Bir özellik, ortam branch'leri arasında **PR ile terfi eder**
  (development → test → … → master).
- Her iş kendi branch'inde izole olduğu için, bir sürüm hazırlanırken istenmeyen
  bir iş **terfi ettirilmez** (dışarıda bırakılır); acil bir iş **eklenebilir**.
- Yanlışlıkla giren bir commit'i çıkarmak için `revert` (tercih) veya kontrollü
  `cherry-pick` ile seçilmiş commit terfisi kullanılır.
- Sprint sonunda hangi işlerin hangi ortama terfi edeceğine PM + ilgili lead karar
  verir (DoD'yi karşılayanlar ilerler).

## ✅ PR (Pull Request) Politikası

Bir PR ancak şu koşullarla birleşir:

- [ ] **En az 2 onay** — biri Kod Kalitesi Mühendisi, diğeri akran geliştirici
      (veya ikinci kalite incelecisi).
- [ ] **SonarQube kalite kapısı yeşil** — kritik/blocker bulgu yok, yeni-kod kapsam
      eşiği karşılanıyor.
- [ ] **Güvenlik taraması geçti** — SAST (Semgrep/CodeQL) + bağımlılık
      (Dependency-Check/Trivy) + secret (Gitleaks); yüksek/kritik bulgu yok.
- [ ] **Testler yeşil** — geliştiricinin unit test'leri + regresyon paketi.
- [ ] **Açıklama** — ne yapıldı, ilgili Task ID, test/dokümantasyon bağlantısı.

> Kalite veya güvenlik kapısı kırmızıysa PR **birleşmez**; düzeltme Kod Kalitesi
> Mühendisi tarafından takip edilir.

## 📝 Commit Konvansiyonu (öneri)

`<tip>(TASK-ID): kısa açıklama` — örn. `feat(PRZ-142): kullanıcı giriş akışı`.
Tipler: `feat, fix, security, refactor, test, docs, chore`.

## 🔗 İlgili Dosyalar
`prism-kod-kalitesi.md` (kapılar), `prism-test-regresyon.md` (regresyon),
`prism-devops.md` (CI & branch koruma), `prism-dor-dod.md` (DoD),
`prism-guvenlik-gizlilik-kontrol.md` (güvenlik taraması ölçütleri).
