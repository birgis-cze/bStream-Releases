<!-- BSTREAM-WEB-START -->
[Web b:Stream](https://birgis-cze.github.io/bStream-Releases/cs/)
<!-- BSTREAM-WEB-END -->

<!-- BSTREAM-PUB-START -->
![b:Stream](assets/bstream/banner-cs.png)

[English](README.md) | [Cesky](README.cs.md) | [Slovensky](README.sk.md)

[![Latest release](https://img.shields.io/github/v/release/birgis-cze/bStream-Releases)](https://github.com/birgis-cze/bStream-Releases/releases/latest) [![Downloads](https://img.shields.io/github/downloads/birgis-cze/bStream-Releases/total)](https://github.com/birgis-cze/bStream-Releases/releases) [![Download APK](https://img.shields.io/badge/Download-APK-168C83?style=for-the-badge)](https://github.com/birgis-cze/bStream-Releases/releases/latest/download/bStream.apk)
<!-- BSTREAM-PUB-END -->
# b:Stream — Internetové rádio pro Android

**Tvoje rádio. Tvoje pravidla. Tvoje hudba.**

[English](README.md) · [Dokumentace API](docs/bStream_API_v1.md) · [**Stáhnout APK**](https://github.com/birgis-cze/bStream-Releases/releases/latest)

![Android](https://img.shields.io/badge/Android-13%2B-3DDC84) ![Widgety](https://img.shields.io/badge/Widgety-6-168C83) ![API](https://img.shields.io/badge/Lokální_API-v1-168C83)

b:Stream přináší osobní kontrolu nad živým internetovým rádiem. Spojuje přehledný přehrávač, vlastní seznamy stanic, flexibilní widgety a inteligentní filtrování nežádoucí hudby. Je navržen pro telefony, tablety i automobilové multimediální systémy s Androidem.

## Snímky obrazovky

### Přehrávač a stanice

| Přehrávač | Oblíbené stanice | Rychlé volby |
| :---: | :---: | :---: |
| <img src="screenshots/04-player.png" alt="Přehrávač" width="250"> | <img src="screenshots/05-favorites.png" alt="Oblíbené stanice" width="250"> | <img src="screenshots/06-presets.png" alt="Rychlé volby" width="250"> |

| Katalog stanic | Historie poslechu | Oblíbené skladby |
| :---: | :---: | :---: |
| <img src="screenshots/07-catalog.png" alt="Katalog stanic" width="250"> | <img src="screenshots/08-history.png" alt="Historie poslechu" width="250"> | <img src="screenshots/09-liked-tracks.png" alt="Oblíbené skladby" width="250"> |

### Widgety

| Čtyři menší widgety | XL · Displeje s vysokým rozlišením |
| :---: | :---: |
| <img src="screenshots/01-widgets.png" alt="Čtyři menší widgety" width="250"> | <img src="screenshots/02-widget-xl.png" alt="XL · Displeje s vysokým rozlišením" width="250"> |

<img src="screenshots/03-widget-max.png" alt="MAX" width="760">

### Ukázka z TBoxu

<img src="screenshots/13-max_widget.png" alt="TBox dashboard" width="760">

*Zobrazené hodiny nejsou součástí přehrávače b:Stream, ale připravované aplikace b:CarHome, která je aktuálně ve vývoji.*

### Nastavení a personalizace

| Pravidla blokování | Nastavení | Synchronizace |
| :---: | :---: | :---: |
| <img src="screenshots/10-blocking.png" alt="Pravidla blokování" width="250"> | <img src="screenshots/11-settings.png" alt="Nastavení" width="250"> | <img src="screenshots/12-synchronization.png" alt="Synchronizace" width="250"> |

## Poslouchej po svém

Živé vysílání není playlist na vyžádání. b:Stream proto nabízí tři způsoby reakce na nežádoucí obsah: ztlumení zvuku, přeladění na jinou oblíbenou stanici nebo přeladění v rámci rychlých voleb. Volitelné sledování původní stanice umožňuje návrat, jakmile je rozpoznán neblokovaný obsah.

Blokovat můžeš skladbu, interpreta nebo textový výraz. Porovnávání dostupných metadat nerozlišuje velikost písmen ani diakritiku. Úspěšnost závisí na včasném a správném rozpoznání obsahu; nelze zaručit zachycení každé skladby před jejím začátkem. Pomáhají alternativní zdroje metadat a záložní akustické rozpoznávání.

## Rádio pro každý displej — i do auta

Šest widgetů nabízí minimalistické ovládání, čtyři nebo osm předvoleb, velké rozložení pro vysoké rozlišení a MAX pro širokoúhlé displeje. MAX kombinuje výrazné logo, čitelné informace o skladbě a velké ovládací prvky. Rozložení nastav před jízdou a používej jej pouze bezpečným způsobem.

## Přizpůsob si rádio

- Seřaď oblíbené stanice a přiřaď osm individuálních rychlých voleb.
- Uprav názvy, loga, barvy, alternativní streamy a zdroje metadat.
- Poslouchej dočasnou stanici bez přidávání mezi oblíbené.
- Nastav akcentní barvu, velikost písma a průhlednost widgetů.
- Prohlížej informace o skladbách, obrázky, oblíbené skladby a místní historii.
- Sleduj indikátor příjmu založený na zásobě zvukových dat, nikoli na rychlosti internetu.

## Poslech napříč zařízeními

Přehrávání na pozadí, systémové multimediální ovládání a automatické obnovení po výpadku připojení usnadňují každodenní poslech. Volitelné obnovení přes Bluetooth je určeno pro stejné dříve používané zařízení. Chování se může lišit podle firmwaru a správy energie.

Google účet umožňuje společnou synchronizaci nebo samostatné zálohování zařízení. Oblíbené stanice, jejich konfigurace a blokování mohou být společné; rychlé volby a vzhled mohou zůstat individuální. Historie poslechu zůstává místní. Automatická synchronizace je plánována denně, ruční je dostupná podle potřeby.

## Otevřené integrační rozhraní

Standardní Android MediaSession poskytuje stav přehrávání a metadata. Lokální b:Stream API v1 přidává identifikátory stanic, loga, seznamy oblíbených, osm předvoleb a ovládací příkazy. Vlastní spouštěč nebo palubní rozhraní může rádio integrovat bez čtení textu notifikací a bez HTTP serveru. API nevyžaduje klíč; přístup místních aplikací popisuje [technická dokumentace](docs/bStream_API_v1.md).

## Instalace a aktualizace

Stáhni APK z GitHub Releases. Vyžaduje Android 13 nebo novější. Android může vyžadovat povolení instalace z daného zdroje. Aktualizace jsou dostupné také přímo v aplikaci.

[**Nejnovější verze**](https://github.com/birgis-cze/bStream-Releases/releases/latest)

---

**Jirka Birgis Zeman** · b:Stream
