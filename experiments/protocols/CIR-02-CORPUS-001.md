# CIR-02-CORPUS-001 — Előzetes korpusz- és szemantikaitétel-protokoll

**Verzió:** 0.3-draft  
**Állapot:** Review-tervezet, nem befagyasztva  
**Claim:** CIR-02-C001 marad `proposed`  
**Empirikus munka:** leképezés és mérés nem történt

## 1. Kérdés és állítási határ

Vizsgálati kérdés: a rögzített compositional primitive modell képes-e a külső infrastruktúra-forrásokból előre rögzített szemantikai különbségeket megőrizni, és ezt a rögzített compiler/validator/runtime milyen mértékben tudja ténylegesen kezelni?

Három kimenetet külön kell jelenteni:

1. **Modellszintű reprezentálhatóság** — a modell kifejezheti-e a forrásbeli különbséget?
2. **Implementációs megvalósíthatóság** — a rögzített toolchain kezeli-e azt?
3. **Szemantikai megőrzés** — a leképezés megőrzi-e a forrás által leírt következményt?

Sémaelfogadás, compiler-siker vagy conformance PASS önmagában nem bizonyít szemantikai megfelelőséget.

## 2. Egység és nevező

**Korpuszegység:** önállóan címezhető, pontos verzióra és forráshelyre rögzített infrastruktúra-objektum, konfigurációs/policy-objektum vagy műveletdefiníció. Minden egységhez rögzítendő forrás-URI, commit/release, fájl-/sémaútvonal, digest, stabil forrásazonosító és szükséges hivatkozott definíciók.

**Szemantikai különbség:** egy forrásalapú állítás, amely két forrás szerint eltérő állapot, konfiguráció vagy művelet eltérő következményét írja le. Rekordonként kell rögzíteni:

- `distinction_id`, korpuszegység-azonosító;
- pontos forráshely és megőrzött forrásszöveg;
- semleges állítás, feltétel/context;
- minimális állapotpár vagy műveletpár;
- a forrás által előírt következménykülönbség;
- forrásalapú kritikalitás és indoklás, a mapping előtt;
- függési kapcsolat más különbségekkel.

A leltározás nem használhat CIC-primitív neveket, mapping példákat, compiler-kimenetet vagy a toolchain jelenlegi támogatását. Egy kódolásba csak olyan különbség vehető fel, amelyhez a forrásból két eset és megkülönböztethető következmény vezethető le. A mapping nehézsége vagy támogatatlansága nem kizárási ok.

Legyen `O` a befagyasztott korpuszegységek, `D(o)` az `o` egység előzetesen rögzített különbségei, `D = ⋃D(o)`, `N = |D|`. Minden `d ∈ D` mindhárom, egymástól elkülönített dimenzióban kap státuszt; egyetlen elsődleges címkébe kényszeríteni tilos. A dimenziók saját, lent meghatározott nevezővel rendelkeznek. Objektumonkénti és rétegenkénti eredményeket is közölni kell; az egy objektumhoz tartozó különbségeket nem szabad független objektumként kezelni.

## 3. Forráskeret és mintavétel

Lehetséges elsődleges forráscsaládok: Kubernetes API-sémák/referencia; verziózott IETF/YANG modulok; verziózott Terraform-provider-sémák vagy más elsődleges provider API-k. Ezek eltérő célú források, nem csereszabatos benchmarkok. Eredmény csak a befagyasztott keretre általánosítható, nem az összes infrastruktúra-objektumra.

Funkcionális rétegek:

1. számítás és workload;
2. hálózat és kapcsolat;
3. tárolás és adat;
4. identitás és jogosultság;
5. konfiguráció és policy;
6. műveletek, életciklus és események.

Egy objektum egy elsődleges rétegben számít, további címkéket kaphat.

Mintavételi sorrend:

1. Rögzítsük az összes forrás release-ét/commitját, artefaktját, digestjét és útvonalát.
2. Állítsuk össze a teljes jelöltkeretet, minden későbbi kizárással és indokkal.
3. Az alkalmasságot mapping nélkül döntsük el.
4. A mintanagyságot és az elosztást a jelöltkeret és előre rögzített elemzési erőforráskeret alapján, minden mapping eredmény előtt válasszuk ki. Mindkettő indoklását rögzítsük.
5. Ha sorsolási/hash-rangsorolási szabályt használunk, a kanonikus jelöltrekordot és bájt-kódolást is fagyasszuk be. Például: `SHA-256("CIR-02-CORPUS-001:v0.1\\0" || canonical_candidate_record)`.
6. Üres vagy elégtelen forrás×réteg cella rövidfallként jelentendő; eredményismeret után másik cellával helyettesíteni tilos.

A hash-rangsorolás reprodukálható rendezés, nem önmagában véletlen vagy reprezentatív mintavétel. A korábbi 48 objektum/12 kontroll javaslat nem volt mintavételi vagy erőforrás-indoklással alátámasztva, ezért ez a tervezet nem fagyasztja be ezeket a számokat.

## 4. Beválasztás és kizárás

**Beválasztható:** verziózott elsődleges forrás; önállóan azonosítható objektum/művelet; legalább egy forrásból kifejthető különbség és következmény; szükséges hivatkozások rögzíthetők; a forrás másolata és digestje megőrizhető.

**Előzetesen kizárható:** nem elsődleges vagy nem verziózható forrás; nem azonosítható objektum; hiányzó függő definíció miatt értelmezhetetlen szemantika; azonos verziójú duplikátum külön indok nélkül; nem infrastruktúra-tartalom; forrásalapú különbség nem állapítható meg. Minden kizárás kapjon stabil ID-t, okkódot, forráshelyet és időpontot.

Deprecated, feltételes, bővítményes vagy mapping szempontból nehéz objektum önmagában nem kizárható.

## 5. Forrásleltár és adjudikáció

Két leltározó egymástól függetlenül, CIC mapping nélkül rögzíti a jelöltek szemantikai különbségeit. Mindkét nyers leltár megmarad. Granularitási vagy tartalmi eltéréseket előre rögzített szabállyal kell adjudikálni; az eredeti kódolás és az indoklás nem írható felül. A bírálói egyezés nem bizonyít teljességet.

A nevezőzárás csomagja: teljes jelöltkeret, kizárási napló, kiválasztott egységek, két nyers leltár, adjudikációk, végleges `D` lista, kritikalitás szabálya, mindezek commitja és digestje.

## 6. Mapping és eredménydimenziók

A nevező befagyasztása után két leképező dolgozik az azonos forrásegységeken és modellverzión. Rekordonként rögzítik a forrás→modell mappinget, transzformációt, megőrzési indokot/ellenpéldát, toolchain-revíziót és futási kimenetet. A leképezők nem módosíthatják a korpuszt vagy a nevezőt.

Minden `d ∈ D` rekordhoz három külön státuszt kell megadni:

1. **Modellszintű reprezentálhatóság**
   - `REPRESENTABLE`: a rögzített modell kifejezi a különbséget és annak feltételeit.
   - `NOT_REPRESENTABLE`: a modell nem tudja kifejezni.
   - `UNVERIFIABLE`: a forrás vagy a modell nem ad elég evidenciát az eldöntéshez.

2. **Implementációs megvalósítottság**
   - `IMPLEMENTED`: a pinned toolchain a reprezentált különbséget kezeli.
   - `NOT_IMPLEMENTED`: a modell kifejezheti, de a pinned compiler/validator/runtime nem kezeli.
   - `NOT_ASSESSED`: nincs végrehajtási evidencia, vagy a modellstátusz `NOT_REPRESENTABLE`/`UNVERIFIABLE`. Ezt nem szabad sem PASS-nak, sem implementációs hibának átminősíteni.

3. **Szemantikai megőrzés a mappingben**
   - `PRESERVED`: a forrás által leírt különbség és következmény megmarad.
   - `LOSS`: a különbség vagy következménye elveszik/megváltozik.
   - `UNVERIFIABLE`: nincs elegendő evidencia az ekvivalencia eldöntéséhez.
   - `NOT_ASSESSABLE`: nincs értékelhető mapping. Ez külön számlálandó, nem veszteségként és nem megőrzésként.

A dokumentált ekvivalens transzformáció a `PRESERVED` bizonyítékának típusa, nem külön, egymást kizáró kimeneti dimenzió. Egy különbség lehet `REPRESENTABLE`, miközben `NOT_IMPLEMENTED`; ez nem csökkentheti a modell reprezentálhatósági eredményét. A `PRESERVED` modellreprezentáció pedig önmagában nem állítja, hogy a futó toolchain megvalósítja.

### Előre rögzített nevezők és aggregáció

- Reprezentálhatóság: `REPRESENTABLE / N`; külön közlendő a `NOT_REPRESENTABLE` és `UNVERIFIABLE` száma is.
- Implementációs arány: `IMPLEMENTED / N_rep`, ahol `N_rep` a `REPRESENTABLE` rekordok száma. A `NOT_ASSESSED` és a teljes `N` is szerepeljen, hogy a feltételes nevező ne rejtsen el hiányzó vizsgálatot.
- Szemantikai megőrzés: `PRESERVED / N_map`, ahol `N_map` az értékelhető mappinggel rendelkező rekordok száma. A `LOSS`, `UNVERIFIABLE` és `NOT_ASSESSABLE` külön jelenjen meg; utóbbi nem kerül a nevezőbe.
- End-to-end operatív lefedettség: azok a rekordok / `N`, amelyeknél egyszerre `REPRESENTABLE`, `IMPLEMENTED` és `PRESERVED`. Ez a mutató nem helyettesíti a három dimenzió külön közlését.

Minden számláló és nevező szerepeljen összesen, forráscsalád, réteg és objektum szerint. Objektumszintű megfelelőség: minden előre kritikus különbségnél a három dimenzióban teljesítő objektumok / összes befagyasztott alkalmas objektum. A kritikalitást a mapping előtt kell rögzíteni. Nulla nevező esetén `N/A` szerepeljen, soha ne nulla arány.


### 6.1 A rögzített primitívkészlet működési határa

A „rögzített” készletet a nevezőzárás előtt konkrét, verzióhoz kötött szerződésként kell leírni: megengedett primitívtípusok és paraméterek; slotgrammatika és korlátozások; kompozíciós műveletek; bővítési szabályok; valamint a modell fölött engedélyezett validációs, lekérdezési és értelmezési műveletek. A leképezés nem hivatkozhat olyan esetspecifikus külső értelmezőre vagy rejtett szabályra, amely nincs a rögzített készletben.

Az átlátszatlan `Contract`/`Behavior` vagy általános payload slotban tárolt forrásszöveg a forrás megőrzését igazolhatja, de önmagában nem számít működésileg reprezentáltnak. A különbség csak akkor `REPRESENTABLE`, ha a rögzített modell nyelvtana kifejezi a feltételeket, a kompozíciót és a releváns következményt, és az előre rögzített értelmező ezeket esetspecifikus kód nélkül ellenőrizni tudja. E szabály nem állítja, hogy a jelenlegi CIC-slotok tetszőlegesek lennének; ezt a mapping előtti szerződésvizsgálat dönti el.

A leképezési költség jellemzésére külön, leíró másodlagos kimenetként rögzítsük: primitívpéldányok/deklarációk száma, kompozíciós élek, maximális mélység, átlátszatlan/külső értelmezésű payload, esetspecifikus kód és kézi lépések. Ezek nem változtatják meg a szemantikai nevezőt, és nem kapnak eredmények után választott küszöböt.

## 7. Kontrollok

Két kontrollcsalád kell, külön a korpusz nevezőjétől:

- **Szemantikai változás:** forrásalapú különbség szándékos törlése/gyengítése; elvárt eredmény `LOSS` vagy előre meghatározott hibajelzés.
- **Invariáns változás:** forrás által megengedett formázás/alias/sorrendváltozás, amely nem módosít szemantikát; elvárt eredmény nincs veszteségjelzés.

Lehetséges kontrollok: desired/observed felcserélés; feltételes korlát eltávolítása; identity/reference gyengítése; jogosultsági vagy műveleti szemantika törlése; megengedett mezősorrend vagy alias. Minden előre rögzített rétegben mindkét típusból legyen kontroll, ha a forrás ezt lehetővé teszi. Ha nem, indoklás a nevezőzárás előtt. A kontrollok pontos száma a forrásleltárból következzen, ne önkényes konstansból. A kontrollkészlet hibája megállítja a mappinget; a kontrollok utólagos cseréje tilos.

## 8. Freeze kapu és korlátok

Mapping csak a következő csomag review-ja után indulhat: forráskeret/digestek; teljes jelöltlista és kizárások; kiválasztási szabály, mintanagyság és erőforrás-indoklás; végleges forrásalapú különbséglista; két nyers leltár és adjudikáció; kritikalitás; kontrollok/orákulumok; kódolási szabály és nevezők; modell- és toolchain-pinek; parancsok, szerepkiosztás, csomagcommit és digest.

Freeze után minden nevező-, mintavétel-, kódolás- vagy aggregációmódosítás új verziót igényel; eredményeket nem lehet változatlan protokollként összevonni.

Korlátok: célzott korpusz nem becsül populációs prevalenciát; kettős leltár nem szünteti meg a szakértői értelmezést; kontrollok nem fednek le minden veszteséget; `PRESERVED` nem bizonyít végrehajtási viselkedést, ha a forrás nem ad viselkedési orákulumot; eredmény nem bizonyít újdonságot vagy fölényt YANG/CUE/Kubernetes rendszerekkel szemben.

**Státusz:** review-tervezet; nincs befagyasztott korpusz, mapping vagy mérés. A 0.2 változat rögzíti a primitívkészlet működési határát és a mapping-komplexitás leíró mérését; a forráskeret, a független leltár és az adjudikáció továbbra is blokkoló freeze-kapu. CIR-02-C001 marad `proposed`.
