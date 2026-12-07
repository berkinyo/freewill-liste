# freewill-liste

Freewill uygulamasının kullandığı Türkçe odaklı kumar / bahis alan adı engel listesi.
Her pazartesi otomatik yenilenir. Depo geçmişsizdir: her hafta yalnız son liste durur.

- Manifest: `https://raw.githubusercontent.com/berkinyo/freewill-liste/main/cikti/manifest.json`
- Liste: manifest'teki `dosya` (düz metin) ve `dosya_gz` (gzip). Bütünlük için `sha256` / `sha256_gz`.
- Biçim: `||alan^` = alan ve alt alanları, yalın satır = yalnız o alan, `!` = yorum.

## Kaynaklar ve lisans

Liste şu açık listelerin birleşimi ile Freewill'in kendi bulduğu ayna alanlardan oluşur:

- [hagezi/dns-blocklists](https://github.com/hagezi/dns-blocklists) — gambling (GPL-3.0)
- [blocklistproject/Lists](https://github.com/blocklistproject/Lists) — gambling
- [omerdduran/turk-adfilter](https://github.com/omerdduran/turk-adfilter) — bahis

Birleşik liste GPL-3.0 ile dağıtılır (`LICENSE`).

---

Turkish-focused gambling/betting domain blocklist used by the Freewill app. Rebuilt every Monday.
Merged from the lists above plus mirror domains found by Freewill. Licensed GPL-3.0.
