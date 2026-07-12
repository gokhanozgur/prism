# Prism — DoR & DoD (Definition of Ready / Definition of Done)

> Bu doküman, bir işin sprint'e **girmeye hazır** (DoR) ve **tamamlanmış** (DoD)
> sayılması için gereken ölçütleri tanımlar. Sahibi **Proje Yöneticisi (PM)**'dir;
> ekip birlikte günceller. Sprint planlama ve review'da referans alınır.
>
> **Kısaca:** DoR "bu işe başlayabilir miyiz?" sorusunu, DoD "bu iş gerçekten
> bitti mi?" sorusunu yanıtlar.

---

## 🟢 Definition of Ready (DoR) — İşe Başlamaya Hazır

Bir backlog maddesi (user story) ancak aşağıdakileri karşılıyorsa sprint'e alınır:

- [ ] **Net değer:** "Bir [kullanıcı] olarak, [hedef] için [ihtiyaç] istiyorum"
      formatında; neden yapıldığı açık.
- [ ] **Kabul kriterleri** yazılı, ölçülebilir ve test edilebilir.
- [ ] **Kapsam & MVP hizası:** brief'teki kapsam/MVP ile uyumlu; kapsam DIŞI olan
      kısımlar işaretli.
- [ ] **Bağımlılıklar belirlenmiş:** başka iş, rol veya 3. parti bağımlılığı netleşmiş.
- [ ] **Girdiler hazır (role göre):** UX bulguları / mockup / API sözleşmesi taslağı /
      içerik hazır ya da erişilebilir.
- [ ] **Kısıtlar belirtilmiş:** erişilebilirlik (WCAG), güvenlik/KVKK, performans
      beklentileri not edilmiş.
- [ ] **Kimlik/erişim ihtiyacı** netleşmiş (giriş/yetki gerekiyorsa Keycloak kararı dahil).
- [ ] **Kestirim yapılmış:** story point verilmiş; tek sprinte sığacak boyutta
      (değilse bölünmüş).
- [ ] **Ekip anladı:** sprint planlamada gözden geçirilip onaylanmış.

> Bir madde DoR'u karşılamıyorsa sprint'e alınmaz; PM eksikleri tamamlatır.

---

## ✅ Definition of Done (DoD) — İş Seviyesi

Bir iş, aşağıdakiler tamamlanmadan "done" kolonuna geçmez:

- [ ] **Kabul kriterlerinin tümü** karşılandı.
- [ ] **Geliştirici unit test'lerini yazdı**; testler geçti — birim/entegrasyon;
      kritik akışta e2e.
- [ ] **Özellik regresyon paketine eklendi** ve paket yeşil.
- [ ] **Kod gözden geçirildi:** PR ≥2 onay (Task-ID branch), **SonarQube kalite
      kapısı** + **güvenlik taraması** (SAST/bağımlılık/secret) geçti, merge edildi.
- [ ] **Erişilebilirlik denetimi** (WCAG 2.2 AA) geçti — arayüz işleri için.
- [ ] **Güvenlik & KVKK/GDPR** kontrolleri yapıldı (girdi doğrulama, yetki, veri işleme).
- [ ] **Dokümantasyon üretildi/güncellendi** — repo (`/docs`, `README`, ADR) ve
      Notion; geliştirmenin ne olduğu, nasıl çalıştırıldığı ve kararları yazıldı.
- [ ] **Staging'de doğrulandı**; dağıtım ve **rollback** hazır.
- [ ] **İzleme/loglama** gerekliyse eklendi.
- [ ] **QA onayı** alındı ve **PM/ürün sahibi kabul etti**.

---

## 🚀 Definition of Done — Sürüm (Release) Seviyesi

Bir sürüm canlıya alınmadan önce, iş seviyesi DoD'ye ek olarak:

- [ ] Sürümdeki tüm işler iş-seviyesi DoD'yi karşılıyor.
- [ ] **Sürüm notu / değişiklik özeti** hazır (ne değişti, müşteriye etkisi).
- [ ] Tüm **dokümanlar ve runbook'lar** güncel (DevOps/Altyapı dahil).
- [ ] **İzleme & uyarılar** aktif; hata bütçesi/SLO gözetiliyor.
- [ ] **Yedekleme & DR** doğrulandı (veri etkileyen sürümlerde).
- [ ] Erişilebilirlik ve temel **SEO** kontrolleri geçti.
- [ ] **Müşteri onayı** (Sprint Review veya UAT) alındı.

---

## 🧭 Kullanım Notları

- DoR **sprint planlamada**, DoD **iş bitişinde ve review'da** kontrol edilir.
- Bu listeler asgari çıtadır; proje brief'i ek ölçüt getirebilir.
- Ölçütler zamanla ekip retrospektiflerinde iyileştirilir; PM sürümü günceller.
- İlgili dosyalar: `CLAUDE.md` (merkez), `prism-proje-brief.md` (kapsam/MVP),
  `prism-raci.xlsx` (sahiplik), rollerin geliştirme-dokümantasyonu bölümleri.
- **Her iş için** bu ölçütleri uygulamalı doldurmak üzere kopyalanan kart:
  `prism-dor-dod-sablon.md`.
