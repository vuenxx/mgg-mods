# MGG Mod Mağazası

MGG Launcher'daki **Mod Ekle/Kaldır → Mod Mağazası** sekmesi modları bu depodan çeker.

- Launcher listeyi şuradan okur: `https://raw.githubusercontent.com/vuenxx/mgg-mods/main/mgg_mods.json`
- Mod paketleri (`.mggmod`) 100 MB'tan küçükse bu deponun `paketler/` klasöründe, büyükse
  **Releases** bölümünde durur (Releases'te tek dosya en fazla 2 GB).
- Depo **public** kalmalı; launcher oturum açmadan indirir.

## Yeni mod yayınlama

1. Mod klasörünü hazırla: `mod.json` + `files\` (oyun klasörüne göre dosyalar). Ayrıntı: `MOD_PAKETLE.py`'nin içindeki açıklama.
2. MGLauncher klasöründe paketle (çıktıyı doğrudan bu depoya yazdır):
   ```
   build_runtime_nuitka_py38\python.exe MOD_PAKETLE.py <mod_klasörü> ..\mgg-mods --depo vuenxx/mgg-mods --depoya
   ```
   Bu komut `paketler\<id>-<sürüm>.mggmod` dosyasını oluşturur ve `mgg_mods.json`'a kaydı (boyut ve SHA-256 dahil) ekler.
3. `paketler\` ve `mgg_mods.json` değişikliklerini commit + push et. Launcher'da "Listeyi Yenile" deyince mod görünür
   (GitHub raw önbelleği yüzünden birkaç dakika sürebilir).

100 MB'tan büyük paket: `--depoya` olmadan paketle, GitHub'da **Releases → Draft a new release** → etiket
`<id>-<sürüm>` (ör. `real-coach-2.3`) → `.mggmod` dosyasını ek olarak yükle → Publish; sonra `mgg_mods.json`'u push et.

Bir modu yayından kaldırmak için `mgg_mods.json`'dan kaydını sil. Kuranlarda mod kalır, "Kurulu (yayından kalktı)" görünür.

## mgg_mods.json alanları

| Alan | Zorunlu | Açıklama |
|---|---|---|
| `id` | evet | Küçük harf, rakam, `-` `_` `.` (2-64 karakter). Değişmez; güncellemeler aynı id ile yayınlanır. |
| `name` | evet | Launcher'da görünen ad. |
| `version` | evet | Sürüm (ör. `1.0`, `2.3.1`). Büyük sürüm gelince launcher "Güncelleme var" der. |
| `url` | evet | İndirme linki (Releases'teki `.mggmod` dosyası). |
| `desc` | hayır | Açıklama (launcher'da sağda görünür). |
| `author` | hayır | Yapımcı. |
| `size` | hayır | Bayt cinsinden boyut. Varsa indirme yarıda kalınca kaldığı yerden devam eder. |
| `sha256` | hayır | Paketin parmak izi. Varsa bozuk indirme kurulmaz. **MOD_PAKETLE.py ikisini de kendisi doldurur.** |
| `updated` | hayır | Yayın tarihi. |

Örnek kayıt:

```json
{
  "schema": "MGG_MODS_V1",
  "mods": [
    {
      "id": "real-coach",
      "name": "Real Coach",
      "version": "2.3",
      "author": "heazebell666, Ali Redaa & vrtēx",
      "desc": "Gerçekçi teknik direktör modu.",
      "url": "https://github.com/vuenxx/mgg-mods/releases/download/real-coach-2.3/real-coach-2.3.mggmod",
      "size": 12345678,
      "sha256": "…",
      "updated": "2026-12-08"
    }
  ]
}
```
