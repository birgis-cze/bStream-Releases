# b:Stream API v1 (balíček 133)
Lokální rozhraní Android Media3 1.8.0. Bez HTTP serveru, bez dalšího přehrávače.

## Přístup
API je veřejné pro lokální aplikace Android bez omezení podpisu, oprávnění či API klíče. V manifestu klienta přidejte `<queries><package android:name="cz.b_stream"/></queries>`. Každá aplikace může číst data a ovládat rádio. Android Auto zůstává podporováno.

## Připojení
`MediaBrowser.Builder(context, SessionToken(context, ComponentName("cz.b_stream", "cz.b_stream.RadioService"))).buildAsync()`; výsledek zpracovat asynchronně na hlavním vlákně. Po skončení uvolnit browser (release).

## Data a ovládání
- `getLibraryRoot(null)`, `getChildren("bstream:favorites",0,100,null)` a `getChildren("bstream:quick",0,100,null)`; stránkovat dle potřeby.
- `subscribe` na obě složky; `MediaBrowser.Listener.onChildrenChanged` signalizuje změnu seznamu.
- `setMediaItem` s položkou získanou z knihovny, `prepare`, `play`; `pause`, `stop`, `seekToNext`, `seekToPrevious` dle dostupných příkazů. Nezadávat vlastní URL.
- `Player.Listener.onEvents` a `onMediaMetadataChanged` signalizují změny přehrávání/metadat. Obrázek skladby je v `mediaMetadata.artworkData`, pokud je dostupný.
- `sendCustomCommand(SessionCommand("cz.b_stream.api.v1.snapshot", Bundle.EMPTY), Bundle.EMPTY)` vrací `SessionResult.extras`. Ověřit resultCode a apiVersion.

Snapshot: apiVersion (int 1), stationId, stationName, artist, title, artworkUrl (nullable), stationLogoUrl (katalogová URL, nullable/prázdná), state (stav dlaždice), playWhenReady, isPlaying, favoriteNumber (0 mimo oblíbené), favoriteCount, quickSlots (ArrayList<String>, přesně osm položek v pořadí UI, prázdný řetězec znamená volný slot). Identifikátory používat jako neprůhledné řetězce. Nové volitelné pole stationLogoUri obsahuje content URI vlastního uloženého loga. Má přednost před stationLogoUrl; čtěte přes ContentResolver.openInputStream(Uri.parse(uri)). Položky knihovny mají artworkUri s vlastním logem nebo katalogovou URL. URI je platné pouze dokud je logo přiřazeno oblíbené stanici. Provider je pouze pro čtení a nepřijímá libovolné cesty k souborům. Stav a metadata lze obnovit při událostech, není nutné pravidelné dotazování. Změny samotného obrázku či názvu se řídí publikováním MediaSession.

## Ověření
Po instalaci ověřit přehrávání, Android Auto, připojení klienta s odlišným podpisem bez oprávnění, načtení vlastního loga a odmítnutí zápisu, všech osm slotů, změnu skladby a ovládání. Android kompilace a test klienta nebyly v prostředí tvorby balíčku provedeny.
