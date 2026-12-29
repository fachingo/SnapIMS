# Current pinned state — 2026-12-29

| Authority | Exact pin | Scope |
|---|---|---|
| SnapIMS main | `5c790dce8cedc45e6495a36a0778cef46632e6cf` | legacy desktop v0.15.0; historical Shopify workflow, not launch approval |
| Desktop rescue checkpoint | `6e4b250f4fe7a16068c3f25b5c96192aed49fb8f` | unmerged v0.16.0, one commit ahead; partial synthetic verification, not 1.0 |
| APK main | `706bc76a93bed228f876c3ccf1b67dbd6f8a204c` | native Android baseline |
| Platform main at snapshot | `e6c751fc55db4999c50730a52014e56aa84ce1fd` | integration baseline, not latest working candidate |
| Cash Crop tested candidate | `ed27a591dd4eee2efcb89e8fae0bf0e09438b3ce` | private independently reviewed local capture/ZIP gate, not production |

[APK cassette-role build receipt](https://github.com/fachingo/CanadaVHS-Platform/issues/85#issuecomment-8116196256): exact pinned native source + approved overlay assembled signed debug APK on MACMINT; no installed runtime. Later Android reviewed entry and export recovery overlays remain separate. [Cash Crop independent receipt](https://github.com/fachingo/CanadaVHS-Platform/issues/85#issuecomment-8172963626): 29/30 targeted tests, age unavailable skip, actual Chromium/SQLite/CLI and extracted Debian package. Production eBay, carrier, physical Android capture and owner deployment are not certified. Follow current #85 assignments; these pins are historical evidence, not standing directions.
