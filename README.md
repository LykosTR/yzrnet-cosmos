# YZR Net Cosmos

[yzrnet.com/cosmos](https://yzrnet.com/cosmos) için işlenmiş veri paketleri. Cosmos bu dosyaları jsDelivr üzerinden okur; tarayıcıda açılan sayfa başka bir sunucuya istek atmaz.

| Klasör | İçerik |
|---|---|
| `packs/` | Veri paketleri (`.pack`) ve her birinin SHA-256 özeti (`.sha256`) |

## Paketler

| Dosya | Boyut | Ne işe yarar |
|---|---|---|
| `packs/test-0001.pack` | 4 MiB | Barındırma testi: `numpy.random.default_rng(1)` ile üretilmiş sabit baytlar |
| `packs/a1-test/` | 60 MiB (32 paket) | Akış testi: 1.024 sentetik öğe (64 KiB, sinüs + gürültü, CRC32), motorun indirme, önbellek ve yedek sunucu yolunu sınar |

Her veri ürünü eklendikçe kaynağı, sürümü ve lisansı bu dosyada listelenir.
