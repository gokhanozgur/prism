# Prism — Güvenlik, Gizlilik & Uyum Kontrol Listesi

> Erişilebilirlik, veri gizliliği ve güvenlik ölçütlerinin **tek merkezi listesi**.
> Dünyaca kabul görmüş standartları temel alır ve **periyodik gözden geçirilir**
> (standartlar değişir; liste yaşayan bir belgedir).
>
> **Sahiplik:** Teknik güvenlik/uygulama maddeleri Kod Kalitesi + Backend + Altyapı;
> süreç ve güncellik denetimi PM. Her projede ilgili maddeler kontrol edilir.

---

## 📚 Temel Aldığımız Standartlar

- **Veri gizliliği:** GDPR (AB), **KVKK** (TR)
- **Uygulama güvenliği:** OWASP Top 10, OWASP ASVS
- **Bilgi güvenliği yönetimi:** ISO/IEC 27001, SOC 2
- **Çerçeve:** NIST Cybersecurity Framework
- **Ödeme (varsa):** PCI-DSS
- **Erişilebilirlik:** WCAG 2.2 (AA)

> Bir projeye özel ek yükümlülük varsa (sektör/bölge) brief'te belirtilir ve buraya
> eklenir.

---

## 🔐 1) Veri Gizliliği (KVKK / GDPR)
- [ ] Yalnızca gerekli veri toplanıyor (veri minimizasyonu), amaç açık.
- [ ] Açık rıza / aydınlatma metni ve yasal işleme dayanağı mevcut.
- [ ] Veri saklama süresi tanımlı; süre sonunda silme/anonimleştirme.
- [ ] Kullanıcı hakları (erişim, silme, taşınabilirlik) karşılanabiliyor.
- [ ] Üçüncü parti servislerle **veri işleme sözleşmesi (DPA)** var.
- [ ] Kişisel veri şifreli (aktarımda TLS, durağanda şifreleme).

## 🛡️ 2) Uygulama Güvenliği (OWASP)
- [ ] Girdi doğrulama & çıktı temizleme (injection/XSS önleme).
- [ ] Kimlik doğrulama & oturum güvenliği (Keycloak/OIDC, güvenli token).
- [ ] Yetkilendirme her uç noktada zorunlu (RBAC, en az yetki).
- [ ] Güvenli hata yönetimi (hassas bilgi sızdırmayan mesajlar).
- [ ] SAST + bağımlılık + secret taraması PR'da geçti (bkz. Git akışı).
- [ ] Bilinen açıklı bağımlılık yok (yüksek/kritik CVE temiz).

## 🏗️ 3) Altyapı Güvenliği
- [ ] En az yetki (IAM), ağ segmentasyonu, WAF, TLS.
- [ ] Secrets yönetimi (repo dışında, rotasyon tanımlı).
- [ ] Yedekleme + felaket kurtarma (DR) test edildi.
- [ ] Loglama & izleme; güvenlik olayı için uyarı.

## ♿ 4) Erişilebilirlik (WCAG 2.2 AA)
- [ ] Semantik yapı, ARIA doğru kullanımı.
- [ ] Renk kontrastı ve tipografi AA'yı karşılıyor.
- [ ] Klavye ile tam kullanım; ekran okuyucu uyumu.
- [ ] Durum/hata geri bildirimleri erişilebilir.

## 🤖 5) AI Kullanımı & Dış Paylaşım Politikası
**Kesin kural:** Aşağıdakiler hiçbir dış/üçüncü parti servise veya **onaylanmamış AI
aracına** paylaşılmaz:
- [ ] **Müşteri verisi** (kişisel veri, iş verisi) — paylaşılmaz.
- [ ] **Üretilen/özel kaynak kod** — paylaşılmaz (izinli, onaylı araçlar hariç).
- [ ] **Secrets / kimlik bilgileri / anahtarlar** — paylaşılmaz.
- [ ] **Bilinen güvenlik açığı, saldırı yüzeyi veya ihlale yol açabilecek durum
      bilgisi** — paylaşılmaz.

Ek kurallar:
- [ ] Yalnızca onaylı araçlar kullanılır; veri sınıflandırmasına uyulur.
- [ ] AI ile üretilen kod, insan tarafından incelenir ve kalite/güvenlik
      kapılarından geçer (asla doğrudan güvenilmez).
- [ ] Paylaşım gerekiyorsa veri anonimleştirilir/maskellenir.

## 🔍 6) Denetim & Güncellik
- [ ] Bu liste **en az 3 ayda bir** (ve büyük bir standart değişiminde) gözden geçirilir.
- [ ] Kullanılan standartların güncel sürümü teyit edilir (ör. OWASP Top 10 yeni sürümü).
- [ ] Güncelleme tarihi ve sorumlusu kaydedilir.
- **Son gözden geçirme:** _[tarih]_ · **Sorumlu:** _[…]_

## 🔗 İlgili
`prism-git-akisi.md` (kalite/güvenlik kapıları), `prism-kod-kalitesi.md`,
`prism-altyapi-platform.md`, `prism-fullstack.md`, `prism-olay-mudahale.md`
(veri/güvenlik olayı), `prism-proje-brief.md` (projeye özel yükümlülükler).
