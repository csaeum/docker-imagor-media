<!-- Projekt.md - Imagor - START -->
# Docker Stack: imagor (KI-Bildkennzeichnung Bildauslieferung)

Liefert per `WSC_SWPlugin_AiSeoTools` (Shopware-6-Plugin) angeforderte Produktbilder aus und
versieht KI-generierte/-veränderte Bilder dabei mit einem sichtbaren Text-Wasserzeichen
(Art. 50 Abs. 4 KI-VO). Ersetzt Shopwares lokale PHP-Thumbnail-Generierung
(`shopware.media.remote_thumbnails`) für diesen Shop.

Holt Quellbilder per HTTP direkt von der öffentlichen Shop-Domain (kein Shared-Volume mit
`projekt-sw6` nötig) und cached die fertigen (u. a. wasserzeichenversehenen) Varianten lokal
(File Result Storage).

## Projektseite auf GitHub
<https://github.com/cshum/imagor>

## Doku
<https://docs.imagor.net/>

## Docker Hub
<https://hub.docker.com/r/shumc/imagor>

## Zugehöriges Plugin
`SW-Plugins/wsc_swplugin_aiseotools` — Custom Fields `ai_status`/`ai_type` am Medium,
`ImagorUrlBuilder` baut die hier ausgelieferten URLs.
<!-- Projekt.md - Imagor - ENDE -->
