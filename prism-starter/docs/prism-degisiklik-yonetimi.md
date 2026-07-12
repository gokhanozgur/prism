# Prism — Değişiklik Yönetimi (Change Request)

> Bir proje sırasında yeni/değişen bir talep geldiğinde, bunu kayda alıp etkisini
> değerlendirip ortak kararla yönetmenin akışı. Amaç: kapsam kaymasını (scope
> creep) kontrol etmek, hem müşteri ilişkisini hem ekibin sağlığını korumak.

---

## 🔁 Akış

1. **Talep gelir** — müşteriden veya iç ekipten.
2. **PM kaydeder** — talebi bir **Change Request (CR) kaydı** olarak açar
   (ne isteniyor, neden, kim istedi, tarih).
3. **PM ilgili lead'e iletir** — talebin dokunduğu alanın lead'i (Backend, Frontend,
   Tasarım, Altyapı, Kod Kalitesi vb.).
4. **Etki değerlendirmesi** — lead teknik etkiyi çıkarır: efor, risk, bağımlılık,
   MVP/kapsam üzerindeki etki.
5. **Ekip durumu & ortak karar** — PM ve lead(ler), ekibin mevcut sprint kapasitesine
   göre birlikte karar verir: **kabul / reddet / ertele (sonraki sprint / v2)**.
6. **Müşteriye dönüş** — kabul edilirse zaman/bütçe/kapsam etkisi müşteriye iletilir
   ve onay alınır.
7. **Güncelleme** — onaylanan CR; brief, backlog ve gerekiyorsa sprint planına
   yansıtılır. Reddedilen/ertelenen CR kaydı gerekçesiyle saklanır.

## 🧾 CR Kaydı (şablon)

- **CR No / Tarih:** _[…]_
- **Talep eden:** _[…]_
- **Talep:** _[ne isteniyor]_
- **Gerekçe:** _[neden]_
- **Etkilenen alan / lead:** _[…]_
- **Etki (efor / risk / bağımlılık):** _[…]_
- **Kapsam/MVP etkisi:** _[…]_
- **Zaman & bütçe etkisi:** _[…]_
- **Karar:** ☐ Kabul ☐ Ret ☐ Ertele — gerekçe: _[…]_
- **Müşteri onayı:** ☐ Alındı — tarih: _[…]_

## 🧭 İlkeler

- MVP disiplini korunur: kapsam dışı istekler otomatik "v2 adayı" olarak işaretlenir.
- Karar **tek kişilik değildir** — PM süreci yönetir, lead teknik gerçeği verir,
  karar ekibin kapasitesiyle birlikte alınır.
- Hiçbir kapsam değişikliği sessizce uygulanmaz; her biri kayıtlı ve onaylıdır.

## 🔗 İlgili
`prism-proje-yoneticisi.md` (PM sahipliği), `prism-proje-brief.md` (kapsam/MVP),
`prism-raci.xlsx` ("Değişiklik yönetimi" satırı: A = PM, C = ilgili lead).
