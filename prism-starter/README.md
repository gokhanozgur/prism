# Prism Starter Kit · v1.0.0

Prism dijital deneyim ajansının **projeden bağımsız çalışma sistemidir**:
felsefe, roller, süreçler ve kalite/güvenlik kapıları. Bunu her yeni proje
reposuna taşır, projeye özel **brief**'i doldurup çalışmaya başlarsın.

> **Zihinsel model:** Bu paket bir *işletim sistemidir*. Brief ise o sisteme
> takılan *projeye özel yakıttır*. Sistem sabit kalır; her projede değişen brief,
> DoR/DoD kartları ve proje-özel uyum yükümlülükleridir.

---

## 📁 Klasör Yapısı

```
CLAUDE.md      ← merkez (kök). Coder bunu otomatik okur.
README.md      ← bu dosya
VERSION        ← sistem sürümü
docs/          ← roller, süreçler, brief, DoR/DoD, RACI
```

## 🚀 Yeni Bir Projeye Kurulum

1. **Kopyala/türet:** Bu paketi yeni projenin köküne koy. Tercihen bir
   **template repo / starter** olarak tut ve yeni projeleri bundan üret
   (düz kopyalama yerine — bkz. "Drift" notu).
2. **Brief'i doldur:** `docs/prism-proje-brief.md`'nin bir kopyasını doldur.
   Kapsam, MVP, kullanıcılar, kısıtlar ve varsa proje-özel uyum yükümlülükleri
   buraya girer. Bu, tüm rollerin ortak bağlamıdır.
3. **Araç/erişimleri kur:** Jira, GitHub org + branch koruma, SonarQube,
   güvenlik tarayıcıları, Keycloak (gerekiyorsa), hosting. dev/staging/prod
   anahtarlarını ayır.
4. **Çalışmaya başla:** Aşağıdaki bağlam yükleme disiplinini izle.

## 🧠 Bağlam Yükleme Disiplini (coder)

Her oturumda:
- Kök **`CLAUDE.md`** her zaman okunur (hub).
- Doldurulmuş **`prism-proje-brief.md`** her zaman okunur.
- **Yalnızca o an çalıştığın rolün** dosyası yüklenir — 13 rolü birden yükleme,
  bağlamı gürültüye boğar.

> Her rol dosyasının başında "önce hub + brief oku" hatırlatması vardır.

## 🔄 Sürümleme & "Drift" Uyarısı

En büyük risk **drift**: sistemi 10 repoya kopyalar, sonra bir kuralı iyileştirirsen
eski projeler geride kalır. Önlemek için:
- Sistemi **template/starter** olarak tek yerde tut; yeni projeler türer.
- Ya da submodule/paket olarak bağla.
- `VERSION`'ı güncel tut; hangi projenin hangi sürümü kullandığı bilinsin.

Bu paket **v1.0.0**. Kuralları değiştirdikçe sürümü yükselt (ör. yeni bir rol =
minor, kural değişikliği = patch/minor).

## 🗺️ Ne Sabit, Ne Projeye Özel

| Sabit (her projede aynı) | Projeye özel (doldurulur/değişir) |
|--------------------------|-----------------------------------|
| CLAUDE.md, rol dosyaları | prism-proje-brief.md |
| Git akışı, kod kalitesi, olay müdahale | DoR/DoD kartları (iş bazında) |
| RACI, güvenlik-uyum listesi (çerçeve) | Uyum listesindeki proje yükümlülükleri |
| DoR/DoD ölçütleri | Değişiklik (CR) kayıtları |

## 📌 Bilinen Açık Uçlar (v1.0.0 sonrası)

- Bakım/destek modeli (garanti, SLA, destek seviyeleri) — henüz tanımsız.
- Yayın sonrası başarı ölçümü (KPI geri dönüş döngüsü) — ertelendi.
