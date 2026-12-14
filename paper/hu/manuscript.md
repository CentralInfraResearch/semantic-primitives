# Kompozicionális szemantikai primitívek heterogén infrastruktúramodellekhez

**Munkakézirat v0.13 · 2026-12-14**  
**Kutatási állítás:** CIR-02-C001, proposed  
**Megerősítő eredmény:** nincs  
**Review-státusz:** draft; szakmai lektorálás még nem történt

## Absztrakt

A vizsgálat azt kérdezi, hogy egy rögzített, kompozicionális szemantikai primitívkészlet képes-e heterogén infrastruktúra-objektumokat úgy reprezentálni, hogy közben megőrizze a forrásrendszerek szempontjából fontos különbségeket. A tervezett értékelés három, gyakran összemosott eredményt választ szét: a modell képes-e kifejezni a különbséget; a rögzített implementáció fel tudja-e dolgozni; és a leképezés megőrzi-e a forrásban meghatározott következményeket. A meglévő CIC-artifactok igazolják, hogy van konkrét primitívmodell, sémaellenőrzési útvonal és aláírt kiadási folyamat. Reprezentatív külső korpusz lefedettségét vagy szemantikai megfelelőségét azonban nem igazolják.

A feltáró forrásaudit tizenkét jelölt sort azonosított a kiválasztott YANG-, CUE-, Kubernetes- és Terraform Plugin Framework-forrásszeletekben. Az audit a CIC-leképezéstől független volt, de egyetlen kódoló végezte, nem vak módon: az első hét jelöltet a második menet előtt már megismertük. Több jelölt átfed, köztük egy YANG-alapértelmezési eset és annak feltételes alapesete. A sorok ezért nem nevezők. A forráskeret és a korpusz nincs befagyasztva; CIC-leképezés, korpuszmérés, szemantikai veszteségbecslés vagy megerősítő eredmény nincs. A CIR-02-C001 státusza továbbra is proposed.

## 1. Bevezetés és kutatási kérdés

Az infrastruktúrarendszerek eltérő sémákkal és működési szerződésekkel írják le az objektumokat, korlátozásokat, állapotot, műveleteket, azonosságot és hozzáférést. A kompozicionális primitívmodell rögzített szókészlet újrafelhasználásával és elemeinek kombinálásával igyekszik leírni ezeket, nem pedig minden szolgáltatóhoz vagy tartományhoz új alapelemeket hozzáadni.

A kutatási kérdés:

> Képes-e egy rögzített kompozicionális primitívmodell heterogén infrastruktúra-objektumokat kifejezni a központi szókészlet megváltoztatása nélkül, miközben megőrzi a forrás által meghatározott szemantikai különbségeket?

A kérdés csak akkor falszifikálható, ha a reprezentálhatóságot és a megőrzést a CIC-leképezéstől függetlenül megállapított forrásszemantika alapján értékeljük. A fagyasztott leképezési szabály szerint a primitívbővítést igénylő, kihagyott vagy eltérő következményre leképezett különbség az állítás ellen szólhat. Ezzel szemben egy érvényes séma vagy egy kézzel kiválasztott példa sikeres leképezése nem bizonyít széles körű lefedettséget.

A CIR-02-C001 állításrekord továbbra is proposed, és a CIR-02-E001 kontextuális történeti evidenciára hivatkozik; review-hivatkozása nincs. A repository-integritás validátora a rekord szerkezetét és konzisztenciáját ellenőrzi; a kutatási állítás igazságát nem.

## 2. Kapcsolódó munkák

Ez a kézirat kezdeti műszaki összevetés, nem szisztematikus szakirodalmi áttekintés és nem újdonsági állítás. A YANG 1.1 (RFC 7950) konfigurációs és állapotadatokat, RPC-ket, értesítéseket, sorrendezést, alapértékeket és korlátozásokat határoz meg. A CUE olyan korlátozásalapú nyelv, amelyben az értékek unifikációval kombinálhatók, a defaultok, mezőkorlátozások és zárt struktúrák meghatározott viselkedése mellett. A Kubernetes Server-Side Apply deklaratív mezőtulajdonlást és konfliktuskezelést végez API-frissítéseknél. A Terraform Plugin Framework sémái attribútumszerepeket és tervezési viselkedést különítenek el, többek között a Sensitive, WriteOnly, null és unknown értékeket.

E rendszerek a séma, validáció, korlátozások és deklaratív konfiguráció terén kapcsolódnak a kutatási témához, de nem felcserélhető benchmarkok. A YANG adatmodellezési szabvány; a CUE korlátozások kompozícióját definiálja; a Server-Side Apply a frissítési tulajdonlással foglalkozik; a Terraform keretrendszere pedig a szolgáltatói sémát és tervezési viselkedést írja le. Az összevetéshez explicit, verzióhoz kötött korpusz és forrásalapú leképezési szabályok kellenek. A jelen forrásfelmérés nem mutatja, hogy a CIC kifejezőbb vagy újszerűbb lenne e rendszerek bármelyikénél. A NACM egyelőre csak szakirodalmi keresési irány, nem része az itt jelentett négycsaládos forrásauditnak.

### Meglévő tartományközi és formális konfigurációs modellek

A feltételezett újdonság nem általános infrastruktúramodell, nem IaC-fordítás, és nem a konfigurációs munkafolyamatok első formális elemzése. A DOML technológiától független, rétegzett DevOps-modellezési nyelvet és meglévő IaC-technológiák felé vezető leképezéseket ad (Chiari és mtsai, *Information Systems* 125, 2024, [DOI 10.1016/j.is.2024.102422](https://doi.org/10.1016/j.is.2024.102422); [kiadói teljes szöveg rekordja](https://repositum.tuwien.at/bitstream/20.500.12708/203669/1/Chiari-2024-Information%20Systems-vor.pdf)). Shambaugh, Weiss és Guha *Rehearsal* rendszere formális szemantikát rendel a Puppethez, majd determináltsági elemzést és SMT-alapú ellenőrzéseket használ konfigurációs hibák felderítésére (PLDI 2016, [tanulmány](https://arxiv.org/abs/1509.05100)). Ez közvetlen ellenpélda arra az általános állításra, hogy deklaratív infrastruktúra-konfigurációkat korábban nem elemeztek formálisan.

Khebbeb, Merle és Salaün TOSCA-munkafolyamatokat alakít BPMN-né, és valósághű alkalmazásokon automatikusan vizsgál funkcionális, architekturális és végrehajtásiidő-tulajdonságokat (2026, [DOI 10.1002/spe.70065](https://doi.org/10.1002/spe.70065)). A kiadói oldal absztraktját, bibliográfiai adatait, adat-hozzáférési nyilatkozatát és hivatkozásait ellenőriztem; a teljes cikk törzsszövegét önállóan nem sikerült visszanyerni. Az eredmény így is kizárja „az infrastruktúra-munkafolyamatok első automatizált formális verifikációja” típusú tág állítást. A cikk az adatokat kérésre teszi elérhetővé, ami a nyilvános reprodukciót korlátozza.

E rendszerek nyelve, cél-szemantikája és értékelési objektuma eltér. A CIC lehetséges kérdése szűkebb: CIC-től függetlenül meghatározott szemantikai különbségeket képes-e kifejezni egy rögzített kompozíciós alapkészlet, megvalósítja-e őket a jelenlegi eszközlánc, és megőrzi-e a forrásból levezetett következményeket, milyen szerkezeti költség mellett? Ezt még nem mértük. Egy tetszőleges tartalmat elfogadó, átlátszatlan behavior mező triviálissá tenné a reprezentálhatóságot; ezért a vizsgálatnak a kompozíciós korlátokat és a szemantikai ellenőrzést is mérnie kell, nem elég a sikeres parse vagy a deklarációszám.


### Gap-closure megállapítás: az automatizált munkafolyamat-verifikáció ismert előzmény

A célzott összevetés megerősíti, hogy a TOSCA-munkafolyamatok elemzése közeli ellenpélda a tág újdonsági állításokra. Khebbeb, Merle és Salaün BPMN-re alakít TOSCA-munkafolyamatokat, majd valósághű alkalmazásokon automatikusan vizsgál funkcionális, architekturális és végrehajtásiidő-tulajdonságokat (2026; az összevetés a kiadói absztraktra és bibliográfiai rekordra támaszkodik, a teljes szöveg nem volt hozzáférhető, [DOI 10.1002/spe.70065](https://doi.org/10.1002/spe.70065)). A Wiley rekordja az absztraktot, bibliográfiai adatokat, hivatkozásokat és az adat-hozzáférési nyilatkozatot tette elérhetővé; a teljes cikktörzset és az adatokat itt nem sikerült visszanyerni. A munka tehát kizárja „az infrastruktúra-munkafolyamatok első automatizált formális verifikációja” állítást, de nem válaszolja meg, hogy egy rögzített, kompozicionális primitívkészlet megőriz-e forrásból levezetett szemantikai különbségeket, egymástól függetlenül mintavett tartományokon át. Ez a kérdés továbbra is a független korpusztól és az explicit leképezési szabályoktól függ; a kézirat nem közöl mappingeredményt. Ezek hiányában a lehetséges hozzájárulás mérési keret, nem igazolt reprezentációs fölény. A TOSCA-vizsgálat „kérésre elérhető” adatstátusza azt is jelenti, hogy a közölt értékelés a nyilvános rekord alapján nem rekonstruálható függetlenül.

## 3. Módszer és vizsgálati terv

A tervezett vizsgálat minden, forrásból levezetett szemantikai különbséghez három, egymástól független eredménydimenziót rendel:

1. **Modellszintű reprezentálhatóság:** REPRESENTABLE, NOT_REPRESENTABLE vagy UNVERIFIABLE.
2. **Implementációs megvalósítás:** IMPLEMENTED, NOT_IMPLEMENTED vagy NOT_ASSESSED. Ez a dimenzió a rögzített fordítót, validátort vagy futtatókörnyezetet értékeli, és nem írhatja át a modellszintű reprezentálhatóságot.
3. **Szemantikai megőrzés:** PRESERVED, LOSS, UNVERIFIABLE vagy NOT_ASSESSABLE; azt méri, hogy a leképezés megtartja-e a forrásban meghatározott különbséget és következményt.

A különbséget a modell reprezentálhatja akkor is, ha a rögzített eszközlánc nem implementálja. Egy szintaktikailag érvényes leképezés ettől még elveszítheti a szemantikát. Ezért a három eredményt külön kell jelenteni; a végponttól végpontig tartó működési mutató csak kiegészítő lehet.

A javasolt szemantikai egység egy jogosult, verzióhoz kötött objektumhoz rendelt, forrással alátámasztott különbség: két olyan állapot vagy művelet, amelyeknek a forrásban meghatározott következménye eltér. Minden rekord tartalmazza a forráshelyet, kontextust, minimális párosított eseteket, elvárt következményt, függőségeket és a leképezéstől független kritikussági indoklást. A jelöltsor, forrásfájl, példapár vagy sikeres leképezés önmagában nem nevezőegység.

Az előzetes nevezőszabály az adjudikált, különálló szemantikai különbségeket számolja egy teljesen felsorolt és befagyasztott forráskeretben. A javasolt feltételes mutatók: a teljes befagyasztott készlethez viszonyított reprezentálható elemek; a reprezentálható elemek közül implementáltak, a feltételes nevezővel és minden nem értékelt tétellel együtt jelentve; valamint az értékelhető leképezések közül megőrzöttek, a veszteségeket és nem eldönthető eseteket külön feltüntetve. A végponttól végpontig tartó működési lefedettség a teljes készlet azon hányada, amely reprezentálható, implementált és megőrzött. A nulla nevező N/A, nem nulla. Jelenleg sem numerikus nevező, sem mintanagyság nem indokolt.

A leképezés előtt szükséges a teljes forráskeret határainak meghatározása, a beválasztási/kizárási napló, független forrásleltárak, az átfedések és szemcsézettség adjudikációja, a befagyasztott különbséglista, a leképezési szabályok, a kontrollok, valamint a modell és eszközlánc rögzített revíziója. A jelenlegi review-draft protokoll leírja ezeket a kapukat, de létezése nem bizonyítja, hogy teljesültek. A leképezés nehézsége vagy a jelenlegi implementáció támogatásának hiánya nem használható fel egy forrásalapú különbség kizárására.

## 4. Implementáció és forrásalap

A CIC Primitives 411ce8070445b8ed16c7e62dfd216d5e2ebf13ad commitjánál a forrásrepository nyolc atomi primitívet — Shape, Role, Behavior, Contract, Address, Identity, Event és Access — valamint öt aggregált primitívet definiál: ManagedEntity, ConfigSurface, StateSurface, OperationSurface és PolicySurface. Az aggregált mezők korlátozásai között szerepel a sealed, required és defaulted. Tartományi példák kombinálják ezeket a deklarációkat.

A dokumentált feldolgozási út:

**atomi/aggregált YAML-deklarációk → schemas/index.yaml → fordítóvalidáció → release-csomag → digest- és aláírás-ellenőrzés**

A release-csomag primitívspecifikációkat és build-/eredetdigesteket tartalmaz; ellenőrzése a csomag integritását és az aláírási láncot vizsgálja a megadott bizalmi gyökérhez képest. A [CIC Primitives verziózott regisztercsomagjának dokumentációja a bc8759637ca89f15dd69f60ce1a236ea6ea9bfe2 commiton](https://github.com/CentralInfraResearch/cic-schema-registry/tree/bc8759637ca89f15dd69f60ce1a236ea6ea9bfe2/general/primitives/cic-primitives) ismerteti a közösen verziózott grammatikát, valamint a helyőrző/fogalmi slotokat és a regiszterfeloldás korlátait. E mechanizmusok ellenőrizhető modell- és kiadási artifactokat adnak. Nem tartományi objektumgenerátorok; a séma/API/futásidejű kódgenerálás és a teljes szemantikai típusellenőrzés nincs implementálva.

A mérnöki út a sémaelfogadást, deklarált slotkorlátozásokat és kiadási integritást tudja vizsgálni. Önmagában nem bizonyít kompozicionális megfelelőséget. A Kubernetes Pod-példa implementációs fixture, nem bizonyíték az objektum reprezentativitására vagy szemantikai teljességére. A vizsgált anyag egy lokális CIC objektummodell-checkoutot elvetett irányként jelölt; ez történeti kontextus, nem bizonyíték arra, hogy a jelenlegi modellt elfogadták vagy benchmarkolták.

## 5. Eredmények és rendelkezésre álló evidencia

### 5.1 Forrásaudit-jelöltek

A forráskeret jelenleg négy család kiválasztott szeleteire terjed ki, nem teljes leltárakra. Az első leltár hét jelöltet tartalmazott; egy második, forrásvezérelt kör ötöt adott hozzá, és a rögzített forrásokkal összevetette az eredeti listát. A tizenkét sor jelölt rekord, nem tizenkét elfogadott vagy különálló nevezőelem.

| Jelölt | Forrásalapú különbség |
|---|---|
| SFD-01 | YANG: hiányzó leaf és az ancestor/case kontextusban „használatban lévő” default közötti különbség |
| SFD-02 | YANG: default hamis when vagy if-feature feltétel alatt; az SFD-01 lehetséges beágyazott alesete |
| SFD-03 | CUE: default diszjunkt és unifikációval megadott kompatibilis konkrét érték |
| SFD-04 | CUE: opcionális és kötelező mezőkorlátozás |
| SFD-05 | CUE: nyitott és zárt struktúra, ha nem deklarált mezőt adunk hozzá |
| SFD-06 | Kubernetes: kihagyott Deployment-replicas és explicit replicas; a rögzített defaultoló kód nil mező esetén egyet rendel hozzá |
| SFD-07 | Terraform: null és unknown tervértékek UseStateForUnknown mellett; a rögzített implementáció és táblázatos teszt megkülönbözteti az előző állapot, terv és konfiguráció eseteit |
| INV2-YANG-01 | YANG: felhasználó által meghatározott listák sorrendje és rendszer által meghatározott sorrend |
| INV2-YANG-02 | YANG: konfigurációs adat és állapotadat |
| INV2-YANG-03 | YANG: kontextusfüggő must-korlátozások az elérhető adatfára |
| INV2-K8S-01 | Kubernetes: StatefulSet MaxUnavailable viselkedése feature gate-től függően |
| INV2-TF-01 | Terraform: Sensitive CLI-redakció és WriteOnly kizárása a terv-/állapot-artifactokból |

A második kör átfedésvizsgálata közvetlen átfedést talált a két leltár között a felsorolt jelöltcsaládokban; az SFD-02-t kifejezetten az SFD-01 lehetséges beágyazott aleseteként kezelte. Az al-eset megmaradt, de előre rögzített hierarchiaszabály nélkül nem számítjuk önállónak. Ez forráskonzisztencia-ellenőrzés, nem vak egyetértés vagy független reprodukció.

Az alapul szolgáló rekordok a [forráskeret és első leltár](https://github.com/CentralInfraResearch/semantic-primitives/blob/170ee976c77122a89fd972ac63f03b43bddd4bac/experiments/evidence/CIR-02-SOURCE-FRAME-001.md), valamint a [második forrásleltár](https://github.com/CentralInfraResearch/semantic-primitives/blob/170ee976c77122a89fd972ac63f03b43bddd4bac/experiments/evidence/CIR-02-SOURCE-INVENTORY-002.md). Pontos forráshelyeket és verziókat rögzítenek. Az audit például az RFC 7950 7.5.3, 7.6.1, 7.7.7 és 7.21.1 szakaszaira támaszkodik; a CUE-specifikáció 757c35ec29317e5b38f6a78c9c497fecf45d4659 commitjára, 4cd9f65dcc2cee952d5cc4c7912af22b22669c7b blobbal; a Kubernetes v1.34.0 f28b4c9efbca5c5c0af716d9f2d5702667ee8a45 commitjára, többek között a defaults.go 2179d0238443b57d226c0f09510c749918e4e29e és a types.go 4cf54cc99b6097657fa23ad1d3846b7f58608a05 blobjaival; továbbá a Terraform Plugin Framework v1.19.0 c7ac25e86333d194946fb5e3fd1114e7d101fc23 commitjára, a leltárban hivatkozott attribútum-, tervmódosító- és tesztblobokkal.

E megfigyelések a hivatkozott szeleteken belüli, forrásszintű jelöltkülönbségeket támasztják alá. Azt nem mutatják meg, hogyan reprezentálja vagy implementálja ezeket a CIC. A Kubernetes feature gate viselkedését nem vizsgálták API-szerveren; a Terraform-viselkedést nem tesztelték végponttól végpontig. A forrásaudit során nem futtatták a CUE- és Kubernetes-teszteket, és a Terraform Framework tesztkészletét sem. A Git blobazonosítók Git objektumazonosítók (SHA-1), nem nyers fájlok SHA-256 digestjei; az audit nem számított nyersfájl-SHA-256 értékeket.

### 5.2 Meglévő mérnöki evidencia

A repository primitívdeklarációkat, index/fordító-validációs utat, release-csomagolást és aláírás-ellenőrzést, valamint Kubernetes Pod-fixture-t tartalmaz. Ezek a deklarált szókészlet, sémafeltételek és csomagintegritás elemzését támogatják. Nem biztosítanak befagyasztott külsőobjektum-korpuszt, függetlenül adjudikált szemantikai nevezőt, szemantikai veszteség-orákulumot vagy leképezők közötti egyezési eredményt.

A kezdeti forráskeret és a második audit ezért a vizsgálat bemenetei, nem megerősítő eredmények. CIC-leképezés nem történt, a modell reprezentálhatóságának, implementációs megvalósításának vagy szemantikai megőrzésének arányát nem mértük.

## Történeti evidencia integrálása

A történeti tartományi ágak és registry-változtatások egymást követő modellezési döntéseket, elvetett szolgáltatóspecifikus absztrakciókat, verzió- és útvonaljavításokat, valamint validátori vakfoltokat dokumentálnak. A #143 issue öt fájlban 109 grammar-findingot közöl, de a négy tételes kategória összege csak 85 (47 + 27 + 10 + 1). A hivatkozott, javítás előtti nyers checker-kimenet nincs megőrizve a vizsgált rekordokban, ezért a fennmaradó 24 tétel nem egyeztethető össze. A #146 PR később mind a 109 javításáról és a javítás utáni, nulla találatos futásról számol be; ez nem állítja helyre az eredeti kategóriabontást. Ezért a 109-et közölt összesített értékként, a 85-öt pedig ellenőrizhető részösszegként kezeljük, nem felcserélhető számokként. Egy külön mapping-applier tesztkészlet kiválasztott fixture-ökön 14 beültetett hibát észlelt. Ezek az eredmények egy korlátozott grammar-ellenőrzési epizódot és kiválasztott leképezési kontrollokat jellemeznek; nem igazolnak szemantikai megőrzést vagy a teljes korpuszra érvényes nevezőt. A számegyeztetés és rögzített forrásai a [kiegészítő evidenciajegyzetben](../../experiments/evidence/CIR-02-REGISTRY-109-85-RECONCILIATION-001.md) szerepelnek.

A tételenkénti eredet, hatókör, kapcsolat, forrásrevízió, deduplikációs család és korlát a [történeti evidencia-dossziéban](../../artifacts/CIR-02-E001-dossier.json) található. A dosszié evidenciaindex, nem helyettesíti a rögzített upstream forrásokat. Az ebben a körben nem ellenőrzött nyers upstream SHA-256 értékek UNKNOWN státuszban maradnak.

## 6. Diszkusszió

A fő módszertani kockázat a körkörösség: ha a szemantikai nevezőt abból vezetjük le, amit a jelenlegi CIC-szókészlet kifejez, akkor a modell saját maga határozza meg a tesztjét. A forrásaudit ezt a konkrét függést úgy kerüli, hogy a jelöltkülönbségeket külső forrásokból azonosítja, a leképezés előtt. A második leltár azonban nem vak és egyetlen kódoló készítette; az első hét sor már ismert volt. Ez nem teljesíti a protokoll két független leltárt előíró kapuját.

A forráskeret a kiválasztott fájlokra és specifikációs szakaszokra korlátozódik. Nem teljes YANG-, CUE-, Kubernetes- vagy Terraform Plugin Framework-leltár, és a négy család nem reprezentatív minta az infrastruktúraszemantikák egészéről. A tizenkét jelölt sorból nem számítható nevező, prevalenciabecslés, lefedettségi arány vagy szemantikai veszteségi ráta. Független forrásleltárra, forráskeret-határ felülvizsgálatára és explicit átfedés-adjudikációra továbbra is szükség van. A jelenlegi előzetes nevezőjavaslat review-ra váró tervdöntés, nem befagyasztott szabály.

A meglévő CIC-implementációt külön szinteken kell értékelni. A sémaelfogadás a rögzített sémának és fordítószabályoknak való megfelelést mutatja. A kompozicionális reprezentáció azt kérdezi, hogy a forrásmezők és kapcsolatok kifejezhetők-e a rögzített atomokkal és aggregált slotokkal. A szemantikai megfelelőség azt vizsgálja, hogy a leképezés megőrzi-e a viselkedést, korlátozásokat, defaultokat, sorrendezést, állapot/konfiguráció különbségeket és egyéb forráskövetkezményeket. Az aláírt release a modell-artifact integritását és eredetét ellenőrzi, nem a szemantikai megfelelőséget.

Egy Kubernetes workload jól szemlélteti a különbséget. Szerkezete, azonosítója és címe, kívánt konfigurációja, megfigyelt állapota, műveletei és hozzáférési feltételei hozzárendelhetők lehetnek primitív slotokhoz. Egy érvényes YAML-dokumentum csak szintaktikai elfogadást mutatna. A megalapozott leképezésnek a listaazonosságot, alapértékeket, rolloutot, ütemezést, tulajdonlást, jogosultságot és vezérlőspecifikus viselkedést is kezelnie kellene. Ebben a vizsgálatban Kubernetes-korpuszelem nem kapott adjudikációt.

## 7. Korlátok

Ez feltáró forrásaudit és implementációelemzés, nem befejezett empirikus értékelés vagy szisztematikus szakirodalmi áttekintés. A forráskeret hiányos és nincs befagyasztva; a jelöltlistát egyetlen kódoló készítette nem vak módon; az átfedéseket és szemcsézettséget nem adjudikálták teljesen; CIC-leképezés és korpuszmérés nem történt. Lefedettségre, kifejezőképességre, szemantikai veszteségre, prevalenciára vagy fölényre vonatkozó állítás nem alátámasztott. A második leltár sem vak vagy személyektől független: közös CIC-háttér mellett készült, ezért független forráskódolásnak nem tekinthető. A befagyasztás előtt rögzíteni kell a primitívkészlet és a megengedett kompozíció műveleti határait. Az átlátszatlan Contract/Behavior mező önmagában nem számít működő reprezentációnak; a forrásfeltételt a rögzített modellnek és értékelőnek külső, esetspecifikus értelmező nélkül kell tudnia vizsgálni vagy kikényszeríteni. A leképezés bonyolultságát külön, másodlagos mutatókkal kell jelenteni; ezek nem növelik a szemantikai nevezőt.

A külső forrásreview nem futtatta a CUE-, Kubernetes- vagy Terraform-tesztkészleteket, nem indított Kubernetes API-szervert és nem futtatott Terraform-szolgáltatót végponttól végpontig. A forráskommentek, normatív szövegek és rögzített kódok csak a megadott hatókörű jelöltazonosítást támogatják. A lokálisan elvetett objektummodell-irány kontextuális adat, nem rögzített összehasonlító eredmény. A repository integritásellenőrzései a rekordokat és artifactokat validálják, nem a kutatási állítást. Független forráskódolásra, korpuszfagyasztásra, ground-truth szabályokra és leképezési adjudikációra továbbra is szükség van.

A megengedett reprezentációk költségét leíró jelleggel is rögzíteni kell: primitívpéldányok és deklarációk száma, kompozíciós élek, maximális beágyazási mélység, átlátszatlan vagy külsőleg értelmezett tartalom, valamint esetspecifikus kézi lépések vagy kód. Ezek másodlagos komplexitási eredmények, nem új nevezőegységek; utólagos küszöb nem választható.

## 8. Következtetés

A CIC Primitives konkrét kompozicionális szókészletet, valamint ellenőrizhető séma-validációs és aláírtkiadási útvonalat biztosít. A feltáró audit olyan, forrásból levezetett szemantikai különbségeket azonosít, amelyeket egy jövőbeli vizsgálat tesztelhet; egyúttal megmutatja, miért nem kezelhetők a jelöltsorok nevezőként. A jelenlegi evidencia nem igazolja, hogy a modell lefedi a heterogén infrastruktúra-objektumokat vagy megőrzi forrásszemantikájukat. A CIR-02-C001 státusza proposed, megerősítő eredmény nincs. A következő érvényes empirikus lépés a forráskeret és a szemantikai leltár befejezése és független felülvizsgálata, még a korpusz rögzítése és a CIC-leképezés megkezdése előtt.

## Reprodukálhatóság

A történeti modell- és validációs megfigyelések a CIR-02 evidencia-dossziéban felsorolt forrásrevíziókhoz kötődnek. A jelenlegi rögzített primitívmodell nyolc atomot és öt aggregált formát tartalmaz. A történeti grammar-issue öt regiszterfájlban 109 findingot közöl, miközben négy tételes kategóriája összesen 85; a javítás előtti nyers checker-kimenet nem érhető el, a 24-es eltérés feloldatlan. A #146 PR a javítás utáni, nulla találatos futásról számol be, ez azonban nem egyezteti össze az eredeti összesítést. Egyik szám sem jelent független szemantikai kontrasztokat. A 14 beültetett leképezési hiba kilenc fixture-esethez tartozó tesztkontroll, nem függetlenül mintavett ground-truth korpusz. A tartományi repositoryk másolatai a verziótörténetet mutatják, nem független ismétlések.

A második forrásleltár feltáró, egykódolós, nem vak és nem volt előre befagyasztva a leképezés előtt. Egyes nyers upstream bájtdigestek nem érhetők el, ezért UNKNOWN státuszban maradnak. A dosszié forráslinkjei és rekordazonosítói lehetővé teszik az ellenőrzést, de önmagukban nem reprodukálják a történeti fejlesztési döntéseket és nem igazolják a külső szemantikai lefedettséget. Korpuszleképezésről vagy megerősítő mérésről nem számolunk be.

A géppel olvasható számegyeztetés a [CIR-02-109-85-reconciliation.json](../supplementary/CIR-02-109-85-reconciliation.json) fájlban található. A 109-et az issue-ban közölt összesítésként, a 85-öt tételesen ellenőrizhető részösszegként, a 24-et pedig az eredeti checker-kimenet hiánya miatt feloldatlanként rögzíti. A később közölt nulla-találatos ellenőrzés nem pótolja a hiányzó eredeti kimenetet.

## Kiegészítő artifactok

A kiegészítő csomagot a gépi olvasású `CIR-02-E001` evidencia-dossziéval és az abban hivatkozott, rögzített upstream rekordokkal együtt kell olvasni. Tartalmazza a forráskeret jelöltlistáját, az elvetett provider-specifikus irányt, a regiszter- és sémaelőzményeket, a validator vakfoltjait és javításait, valamint a beültetett fixture-kontrollokat. Minden tételnél meg kell őrizni a forrásrevíziót, a szűk történeti esettanulmány-állításhoz fűződő kapcsolatot és a deduplikációs családot. A rögzített forrásban nem található nyers upstream SHA-256 értékek UNKNOWN státuszúak; a csomag nem tekinthető befagyasztott korpusznak vagy lefedettségi adathalmaznak.

## Hivatkozások

1. CentralInfraCore, [CIC Primitives forrás a 411ce8070445b8ed16c7e62dfd216d5e2ebf13ad commitnál](https://github.com/CentralInfraCore/cic-primitives/tree/411ce8070445b8ed16c7e62dfd216d5e2ebf13ad).
2. CentralInfraCore, [CIC Primitives registry-csomag dokumentációja a bc8759637ca89f15dd69f60ce1a236ea6ea9bfe2 commitnál](https://github.com/CentralInfraResearch/cic-schema-registry/tree/bc8759637ca89f15dd69f60ce1a236ea6ea9bfe2/general/primitives/cic-primitives).
3. IETF, [YANG 1.1, RFC 7950](https://www.rfc-editor.org/rfc/rfc7950.html), különösen a 7.5.3, 7.6.1, 7.7.7 és 7.21.1 szakasz.
4. CUE, [nyelvi specifikáció a 757c35ec29317e5b38f6a78c9c497fecf45d4659 commitnál](https://github.com/cue-lang/cue/blob/757c35ec29317e5b38f6a78c9c497fecf45d4659/doc/ref/spec.md); [CUE bevezető](https://cuelang.org/docs/introduction/).
5. Kubernetes, [v1.34.0 forrás a f28b4c9efbca5c5c0af716d9f2d5702667ee8a45 commitnál](https://github.com/kubernetes/kubernetes/tree/f28b4c9efbca5c5c0af716d9f2d5702667ee8a45), benne a pkg/apis/apps/v1/defaults.go és staging/src/k8s.io/api/apps/v1/types.go; [Server-Side Apply dokumentáció](https://kubernetes.io/docs/reference/using-api/server-side-apply/).
6. HashiCorp, [Terraform Plugin Framework v1.19.0 a c7ac25e86333d194946fb5e3fd1114e7d101fc23 commitnál](https://github.com/hashicorp/terraform-plugin-framework/tree/c7ac25e86333d194946fb5e3fd1114e7d101fc23): resource/schema/string_attribute.go blob 749b5d65bdedd2afe77bed92f158ee7f8708a2ca; resource/schema/stringplanmodifier/use_state_for_unknown.go blob 0de0069bce47d1ef8bb165375bcff0695c8e0166; resource/schema/stringplanmodifier/use_state_for_unknown_test.go blob e756e6f1e41a9e24728f0202f27da3a3d74b693a.
7. CentralInfraResearch, [CIR-02-SOURCE-FRAME-001](https://github.com/CentralInfraResearch/semantic-primitives/blob/170ee976c77122a89fd972ac63f03b43bddd4bac/experiments/evidence/CIR-02-SOURCE-FRAME-001.md) és [CIR-02-SOURCE-INVENTORY-002](https://github.com/CentralInfraResearch/semantic-primitives/blob/170ee976c77122a89fd972ac63f03b43bddd4bac/experiments/evidence/CIR-02-SOURCE-INVENTORY-002.md), rögzített evidenciarekordok.

### További feldolgozott szakirodalom

- Chiari, M., et al. (2024). DOML: A new modeling approach to Infrastructure-as-Code. *Information Systems*, 125, 102422. https://doi.org/10.1016/j.is.2024.102422.
- Shambaugh, R., Weiss, A., & Guha, A. (2016). Rehearsal: A Configuration Verification Tool for Puppet. *Proceedings of PLDI 2016*, 416–430. https://arxiv.org/abs/1509.05100.
- Khebbeb, O., Merle, P., & Salaün, G. (2026). Visualisation and Automated Formal Verification of TOSCA Workflows. *Software: Practice and Experience*, 56(7), 908–927. https://doi.org/10.1002/spe.70065.
