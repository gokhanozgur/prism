# Prism — Olay Müdahale (Incident Response) & Postmortem

> Bir üretim olayı (kesinti, ciddi hata, güvenlik/veri olayı) olduğunda **kim, ne
> zaman, nasıl** hareket eder ve iletişim kurar? Bu doküman onu tanımlar. Runbook
> "nasıl düzeltilir"i verir; bu doküman "süreci" yönetir.

---

## 🚦 Önem Seviyeleri (Severity)

| Seviye | Tanım | Örnek | Hedef müdahale |
|--------|-------|-------|----------------|
| **SEV1** | Kritik — tam kesinti veya veri ihlali | Site tamamen erişilemez; veri sızıntısı | Derhal, tüm ekip |
| **SEV2** | Ciddi — ana işlev bozuk | Ödeme/giriş çalışmıyor | Aynı gün, öncelikli |
| **SEV3** | Sınırlı — küçük/geçici sorun | İkincil sayfa hatası | Planlı, normal akış |

> Güvenlik/veri olayı **her zaman en az SEV2**; kişisel veri etkilendiyse SEV1 ve
> KVKK/GDPR bildirim yükümlülüğü değerlendirilir.

## 👥 Olay Rolleri (kişi değil, görev)

- **Olay Komutanı (IC):** olayı yönetir, kararları verir — genelde DevOps veya
  Altyapı lead.
- **Teknik müdahale:** DevOps, Altyapı, Backend (soruna göre).
- **İletişim:** PM — iç ekip ve müşteriyle iletişimi tek elden yürütür.
- **Kayıtçı (Scribe):** zaman çizelgesini ve kararları not eder.

## 🔁 Müdahale Akışı

1. **Tespit & bildirim** — izleme/uyarı ya da kullanıcı bildirimi.
2. **Triyaj** — severity belirle, IC ata, müdahale kanalını (savaş odası) aç.
3. **Azaltma (mitigate)** — önce etkiyi durdur (rollback, feature flag, ölçekleme).
   Kök nedeni sonra çöz.
4. **İletişim** — PM iç/müşteri güncellemelerini düzenli aralıkla verir.
5. **Çözüm & doğrulama** — kalıcı düzeltme, izlemeyle teyit.
6. **Kapanış** — olay kapatılır, postmortem planlanır.

## 🧾 Postmortem (Suçlamasız / Blameless)

Her SEV1 ve SEV2 sonrası **48 saat içinde** yazılır. Amaç kişi suçlamak değil,
sistemi güçlendirmek.

**Şablon:**
- **Özet:** ne oldu, ne kadar sürdü.
- **Etki:** kim/ne etkilendi (kullanıcı, veri, süre).
- **Zaman çizelgesi:** tespit → müdahale → çözüm (saat saat).
- **Kök neden:** teknik ve süreçsel nedenler (5 Neden).
- **Ne iyi gitti / ne kötü gitti.**
- **Aksiyon maddeleri:** sahibi ve son tarihiyle — retrospektif aksiyon listesine eklenir.

## 🔗 İlgili
`prism-devops.md` & `prism-altyapi-platform.md` (runbook'lar),
`prism-guvenlik-gizlilik-kontrol.md` (veri/güvenlik olayı & bildirim),
`prism-proje-yoneticisi.md` (iletişim). PM aksiyon maddelerinin takibini yapar.
