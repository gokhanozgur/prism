<!--
PRISM · DoR/DoD KONTROL KARTI ŞABLONU
Her geliştirme / user story için bu dosyanın bir kopyasını oluştur, doldur ve
işin yanında (repo /docs veya Jira/Notion) tut.
Ölçüt tanımları: prism-dor-dod.md · Kapsam bağlamı: prism-proje-brief.md
-->

# [Geliştirme / İş Adı] — DoR/DoD Kontrol Kartı

## 🪪 Künye
- **İş / Geliştirme:** _[…]_
- **ID / Jira:** _[…]_
- **Sorumlu rol:** _[Backend / Frontend / DevOps / Altyapı / …]_
- **Sprint:** _[…]_
- **Başlangıç → Bitiş:** _[…] → […]_

## 🎯 User Story
> Bir **[kullanıcı]** olarak, **[hedef]** için **[ihtiyaç]** istiyorum.

## ✔️ Kabul Kriterleri
- [ ] _[…]_
- [ ] _[…]_

---

## 🟢 DoR — Başlamadan Önce
*(Tümü işaretli olmadan iş sprint'e alınmaz / başlanmaz.)*

- [ ] Net değer: neden yapıldığı açık
- [ ] Kabul kriterleri yazılı, test edilebilir
- [ ] Kapsam & MVP hizası; kapsam DIŞI işaretli (brief ile uyumlu)
- [ ] Bağımlılıklar belirlendi (iş / rol / 3. parti)
- [ ] Girdiler hazır (UX bulgusu / mockup / API sözleşmesi / içerik)
- [ ] Kısıtlar belirtildi (erişilebilirlik WCAG, güvenlik/KVKK, performans)
- [ ] Kimlik/erişim ihtiyacı netleşti — gerekiyorsa **Keycloak** kararı verildi
- [ ] Kestirim yapıldı; tek sprinte sığıyor (değilse bölündü)
- [ ] Ekip anladı ve onayladı

**DoR durumu:** ☐ Hazır ☐ Hazır değil — eksik: _[…]_

---

## ✅ DoD — Bitirmeden Önce (İş Seviyesi)
*(Tümü işaretli olmadan iş "done" sayılmaz.)*

- [ ] Kabul kriterlerinin tümü karşılandı
- [ ] Geliştirici **unit test'lerini yazdı**; testler geçti (birim/entegrasyon/e2e)
- [ ] **Özellik regresyon paketine eklendi** (paket yeşil)
- [ ] PR ≥2 onayla birleşti (Task-ID branch) — **SonarQube** + **güvenlik taraması** geçti
- [ ] Erişilebilirlik denetimi (WCAG 2.2 AA) — *arayüz işleri için*
- [ ] Güvenlik & KVKK/GDPR kontrolleri yapıldı
- [ ] **Dokümantasyon üretildi/güncellendi** → link: _[…]_
- [ ] Staging'de doğrulandı; **rollback** hazır
- [ ] İzleme/loglama eklendi *(gerekliyse)*
- [ ] QA onayı alındı
- [ ] PM / ürün sahibi kabul etti

**DoD durumu:** ☐ Done ☐ Değil — kalan: _[…]_

---

## 🚀 Sürüm DoD — *(yalnızca bu iş bir sürümle canlıya çıkıyorsa)*

- [ ] Sürümdeki tüm işler iş-seviyesi DoD'yi karşılıyor
- [ ] Sürüm notu / değişiklik özeti hazır
- [ ] Runbook'lar ve dokümanlar güncel (DevOps/Altyapı dahil)
- [ ] İzleme & uyarılar aktif; SLO gözetiliyor
- [ ] Yedekleme & DR doğrulandı *(veri etkileyen sürümlerde)*
- [ ] Erişilebilirlik + temel SEO kontrolleri geçti
- [ ] Müşteri onayı (Sprint Review / UAT) alındı

---

## 📚 Dokümantasyon Bağlantıları
- Repo (`/docs`, `README`, ADR): _[…]_
- Notion: _[…]_

## 📝 Notlar / Açık Noktalar
- _[…]_
