# Requirements

Requirements are organized as ordered packages.

Package files live in `requirements/packages/`.
Package-run evidence lives in `requirements/package-runs/`.

All requirement text must use synthetic examples and neutral terminology.

## Current implementation handover

[P0038 — Local resource hybrid prototype](packages/P0038-resource-hybrid-local-prototype.md)
is ready for Codex to implement in the existing application on the Mac.
It covers B2C events, a ten-resource advisor call-off, Modern/Classic reports,
customer and market legs, and q-factor changes. Status: requirements only.

## Kravbild och täckning 2026-12-17

De 29 verksamhetskraven nedan gäller målmodellen. De ändrar varken P0038 eller körbar kod. Bedömningen avser den version som finns i detta repo vid [2accf8e](https://github.com/marlov1974/Hedging/commit/2accf8e22e14bd86580a4e7a547dfa588b30af34). En separat lokal implementation ingår inte i bedömningen.

**Kodstöd** betyder att den angivna funktionen finns i prototypen. **Delvis** betyder att en del går att demonstrera. **Design** betyder att det finns en beskriven lösning eller ett planerat test. **Öppet** betyder att en tillräcklig lösning inte har kunnat beläggas. Sista kolumnen anger vad som finns och vad som behöver verifieras.

### Risk, pris och kundsegment

| ID | Krav | Bedömning och kontroll |
|---|---|---|
| 01 | En säljprognos ska kunna ligga till grund för förhandssäkring för att minska offertrisk. | Design. Visa hur ny försäljningsprognos ändrar förköp. Skilj den från förbrukningsprognosen. |
| 02 | Varje risk ska kunna följas upp separat. | Design. Stäm av premie, kostnad och utfall per riskkonto mot totalen. |
| 03 | Priset ska kunna differentieras efter kundtyp. | Öppet. Prissätt samma underlag för två grupper med olika villkor. |
| 04 | Kundgrupper ska kunna konfigureras från breda segment till detaljerade grupper utan hårdkodning. | Öppet. Dela en grupp utan kodändring och bevara historiska prisunderlag. |
| 05 | Marknadsmotparten ska få aggregerade avrop utan kontraktens mikrotransaktioner. | Design. P0038 T12. Stäm av nettot mot alla interna bidrag och kontrollera utgående data. |
| 06 | Samma modell ska stödja automatiska prognos- och kontraktsbaserade B2C-flöden samt aktivt beslutade B2B-avrop. | Design. P0038 T01 och T07–09 beskriver delar av flödet. |
| 07 | En B2B-kund med enkelt fastpris ska kunna följa samma automatiska flöde som en B2C-kund och behålla sitt segment. | Öppet. Visa att produktens hanteringsregler kan väljas oberoende av segment. |

### Produkt och kundvy

| ID | Krav | Bedömning och kontroll |
|---|---|---|
| 08 | B2B-kunden ska kunna se hela modellen i Peak/Off-Peak. | Delvis. Classic-projektion finns. Verifiera även avräkning och ekonomisk likhet enligt T10. |
| 09 | Kunden ska också kunna välja Base/Peak. | Delvis. Modern-vyn finns. Växling ska bevara totalvolym och värde i alla rapporter. |
| 10 | Avräkningen ska kunna visas per månad och per kvart om 15 minuter. | Delvis. Månadsberäkning finns. Kontrollera att summan av kvartsvärden ger rätt månadsbelopp. |
| 11 | En B2B-kund ska kunna byta produkt utan komplex omhandel. | Design. Visa att gemensamma komponenter och historik består och att endast ändrad exponering behöver hanteras. |
| 12 | Riskkomponenter ska kunna kombineras till produkter med kontrollerade beroenden. Volymrisk kräver grundsäkring. | Delvis. Komponentkatalog finns. Testa att ogiltiga kombinationer avvisas även vid produktbyte. |
| 13 | Samma fastpris ska kunna visas som ett pris eller som en avräkning där varje komponent bidrar till samma slutbelopp. | Design. Jämför båda beloppen för samma förbrukning. |
| 14 | Kunden ska kunna jämföra utfallet med och utan en komponent, exempelvis profilriskskydd. | Design. Håll mätvärden och marknadsutfall konstanta. Definiera hur beroende komponenter behandlas. Jämförelsen får inte bokföras som en ny affär. |
| 15 | Kunden ska kunna se SYS och EPAD som i en egen derivatportfölj. | Delvis. Marknadsprojektion finns. Håll kundens härledda vy skild från verkliga marknadsaffärer. |

### Avrop och resultat

| ID | Krav | Bedömning och kontroll |
|---|---|---|
| 16 | Priser ska kunna hämtas via API eller lämnas individuellt av ett handelsbord för ett större avrop. | Delvis. Pris-API finns. Koppla manuell offert och accepterat pris till rätt avrop. |
| 17 | Kunden via portal eller app, en rådgivare för kunden eller en automatisk strategi över tid ska kunna initiera avrop. | Delvis. Avropsflöde finns. Verifiera aktör, mandat och strategi för samtliga vägar. |
| 18 | Rådgivaren ska kunna få ett gemensamt pris, genomföra en marknadsaffär och fördela volymen mellan flera kunder enligt en nyckel. | Design enligt krav 28. P0038 T01 gäller flera resurser hos en kund. Testa flera självständiga kundportföljer, avrundning och avstämning mot affären. |
| 19 | En referensportfölj ska byggas upp med simulerade affärer över tid och jämföras med kundportföljer för att mäta rådgivningens mervärde. | Öppet. Kör samma behov och tidshorisont med en förutbestämd strategi utan verkliga order. |
| 20 | Riskpremien ska kunna styras av önskad andel år med positivt resultat per risk. Exempel på mål är 9 av 10 eller 14 av 15 år. | Design. Följ upp faktiskt antal vinstår och förlusternas storlek. Målet är statistiskt. |
| 21 | Kunden ska kunna sälja av säkringar till noll nettovolym med bibehållen priseffekt per komponent från marknadspris och premie. | Delvis. Se [beslut om avyttring](#beslut-om-avyttring) och P0038 T11. Nuvarande månadsrapport saknar separat restbelopp, se kontroll nedan. |

### Kontrakt, hedgingfönster och historik

| ID | Krav | Bedömning och kontroll |
|---|---|---|
| 22 | Fram till ett definierat steg i kontraktets livscykel ska alla berörda affärer bokföras mot rätt hedgingfönster. Prognosens effekt på offertrisk och resultat ska följas upp per fönster. | Design. Fastställ övergångshändelsen och stäm av förköp, överföring, eventuell täckningsaffär och restresultat utan dubbelräkning. |
| 23 | Om offerten tillhör ett hedgingfönster ska kontraktet behålla den relationen under hela livscykeln, även vid senare accept. | Design. Öppna fönster B före accept av en offert från A. Ursprung ska förbli A även efter att exponeringen flyttats. |
| 24 | Prisfrågan får bidra till bedömningen av offertrisk. Först vid accept får kontraktet sitt ID och börjar bygga sin egen portfölj. | Design. Tillåt förhandssäkring på prognosnivå. Verifiera att accept endast skapar kontraktsexponeringen en gång. |
| 25 | För fastpris får ny Q-faktor, profil, prognos eller årsvolym inte ändra kundens avtalade pris. Leverantörens kompletterande handel för förändrat behov ska knytas till kontraktet även när leverantören bär kostnaden. | Design. Utöka P0038 T04 med avstämning från nettad affär till kontraktsbidrag och separat kostnadsansvar. |
| 26 | Två familjer av churnrisk ska prognostiseras, prissättas, hanteras och följas upp separat. Kortsiktig omfattar ångerrätt och nekad kredit. Långsiktig omfattar dödsfall, flytt och andra lagliga grunder för förtida avslut. | Design. Kontrollera reserver och utfall för båda familjerna var för sig. |
| 27 | Varje ekonomisk effekt för kund eller leverantör ska kunna spåras till utlösande händelse och de indata som faktiskt användes. Bevara originalresultat och bokför varje rättelse som ett separat spårbart delta. Historisk programlogik behöver inte sparas. | Delvis. Transaktioner finns. Verifiera frysta indata och flera rättelser mot senast gällande resultat. Syftet är rimlighetskontroll. |

### Krav 25 – öppna frågor om Q-faktor och kompletteringsavrop

**Diskussionsunderlag inför 18 december 2026.** Kundens fasta pris ligger kvar. Vid oförändrad månadsvolym kan säkringsbehovet i baseload-ekvivalenter ändras både när den förväntade prisbilden ändras och när förbrukningen väntas flytta mellan kvartar.

**Förslag att pröva.** Räkna först om den ursprungliga profilen med den nya prisbilden. Särredovisa eventuell Peak-effekt och hänför återstående priseffekt till Profile Price. Byt sedan till den nya förbrukningsprofilen med samma prisbild. Det andra steget ger Profile Deviation och inkluderar då samspelet mellan pris och profil. Jämför det nya säkringsbehovet med faktisk säkrad position inför ett eventuellt avrop.

1. Täcker dessa riskkomponenter hela förändringen? Ska samspelet fördelas på annat sätt?
2. Om priseffekten är +5 MWh och profiländringen −5 MWh i baseload-ekvivalenter, hur ska riskkontona spegla förändringen när nettobehovet är oförändrat?
3. När ska en ny beräkning leda till handel? Vilka gränser, mandat och regler för nettning gäller? Hur följer vi upp en medvetet öppen exponering?
4. Vilket riskkonto bär resultatet av respektive kompletteringsavrop, och hur följer vi det tillbaka till leveransobjekt och kontrakt utan att påverka kundpriset?

### Fördelning och extern portfölj

| ID | Krav | Bedömning och kontroll |
|---|---|---|
| 28 | Matcha en genomförd affär från handelsdesken mot en fördelningsinstruktion via motpartens unika order-ID. Kontrollera effekt, pris och leveransperiod innan fördelning på leveransobjekt. | Design. Prova båda ankomstordningarna. Saknad matchning ska vänta, avvikande villkor ska utredas och dubbletter får aldrig ge dubbla avrop. |
| 29 | Varje avrop som ska vidare till marknadsmotparten ska bära motpartens portfölj-ID. Aggregera kompatibla avrop per sådant ID och skicka respektive position till rätt extern portfölj. | Design. Stoppa avrop utan giltigt ID före aggregering. Kontrollera att skilda ID:n aldrig nettas mot varandra och att varje bidrag kan spåras. |

**Fördelning (18, 28).** Via pris-API skapas avrop direkt per leveransobjekt, även vid ett gemensamt urval för flera kunder. För en gemensam baseload-affär från handelsdesken ska instruktionen innehålla order-ID, förväntade villkor, valda leveransobjekt, deras årsvolymer och andelar samt matchnings- och fördelningsstatus. Varje andel är objektets årsvolym delad med summan av valda årsvolymer. Bevara ursprungsaffären och underlaget så att senare prognoser inte ändrar fördelningen. Stäm av fördelad effekt och ekonomiskt resultat mot affären efter avrundning. En redan genomförd affär får inte skickas tillbaka som ny order.

**Portföljval (05, 29).** Behåll avropen per leveransobjekt och summera internt per kundportfölj. Den externa portföljen kan vara kundunik för exempelvis en större företagskund eller kollektiv för exempelvis mindre företagskunder respektive privatkunder. Testa fyra kunder med identiska leveransvillkor. En har egen extern portfölj, två delar en företagsportfölj och en tillhör ett privatkundskollektiv. Förväntat utfall är fyra separata kundpositioner och tre externa positioner.

### Beslut om avyttring

Krav 21, beslutat 2026-12-17. Detta preciserar målbilden för P0038 T11. Implementering och verifiering återstår.

**Underliggande position.** Följ kvarvarande volym, kvarvarande anskaffningsvärde och ackumulerat realiserat handelsresultat separat. Beräkna dem i affärsordning per kontrakt, komponent och leveransperiod med samma valuta, enhet och prisreferens. Bevara varje avrop som en egen transaktion med signerad volym, avtalat pris, signerat belopp, transaktions-ID och initierande händelse-ID. Köp ger positiv volym och försäljning negativ. Samma princip gäller för marknadsben och för riskpremier som får säljas tillbaka enligt produktvillkoren.

- Vid köp ökar anskaffningsvärdet med köpbeloppet. Beräkna det nya vägda anskaffningspriset på den öppna volymen. Tidigare realiserat resultat ligger kvar separat.
- Vid avyttring av en lång position minskar anskaffningsvärdet med såld kvantitet gånger det vägda anskaffningspriset omedelbart före försäljningen. Realiserat resultat ökar med såld kvantitet gånger skillnaden mellan försäljningspris och detta anskaffningspris. Såld kvantitet anges här som ett positivt tal. Vinst är positiv och förlust negativ.
- När hela positionen säljs blir volym och kvarvarande anskaffningsvärde noll. Resultatet ligger kvar på ursprunglig komponent och leveransperiod för avräkning även utan öppen volym. Ett nytt köp börjar då med sitt eget anskaffningspris.
- Nettobeloppet är summan av signerade transaktionsbelopp och ska motsvara kvarvarande anskaffningsvärde minus realiserat resultat. Avräkningen ska ta med resultatet exakt en gång. Ett negativt nettobelopp är ett tillgodohavande för kunden.

**Kundvy.** Visa anskaffningspris och realiserat resultat separat. Kunden ska även kunna se effektivt nettopris som nettobelopp delat med kvarvarande volym. Vid nollvolym visas beloppet och ett streck för priserna. Det effektiva priset används aldrig som anskaffningspris för nästa affär.

**Acceptansexempel.** Varje rad bygger vidare på föregående rad. Volymer anges i MWh, priser i kr/MWh och belopp i kr.

| Affär | Volym kvar | Anskaffningspris | Anskaffningsvärde | Realiserat resultat hittills | Nettobelopp | Effektivt pris |
|---|---:|---:|---:|---:|---:|---:|
| Köp 100 à 500 | 100 | 500 | 50 000 | 0 | 50 000 | 500 |
| Köp 100 à 600 | 200 | 550 | 110 000 | 0 | 110 000 | 550 |
| Sälj 150 à 700 | 50 | 550 | 27 500 | 22 500 | 5 000 | 100 |
| Köp 50 à 600 | 100 | 575 | 57 500 | 22 500 | 35 000 | 350 |
| Sälj 100 à 650 | 0 | – | 0 | 30 000 | −30 000 | – |
| Köp 100 à 580 | 100 | 580 | 58 000 | 30 000 | 28 000 | 280 |

Separat förlustfall för en återförsäljningsbar premie. Köp 100 MWh à 35 och sälj 100 MWh à 20. Vid nollvolym återstår ett realiserat resultat på −1 500 kr och ett nettobelopp på 1 500 kr.

Beslutet gäller avyttring ned till noll. Hur en affär som passerar noll ska delas upp samt hur beloppet fördelas över kvartarna är fortsatt öppet.

### Kontroller att prioritera

1. **Nollvolym med restvärde (21).** Separat funktionsprov av [calculateMonthlyComponentPosition](../src/hedging/positionReport.ts) med två syntetiska SYS-ben för samma månad om 720 timmar. Köp 1 MW till 50 och sälj 1 MW till 60. Kundens resultat före andra kostnader är 720 × (60 − 50) = +7 200 valutaenheter. Rapporten ger 0 MWh, pris 0 och två transaktioner. Den visar inget separat belopp. [Medelprisfunktionen](../src/hedging/calloffList.ts) returnerar 0 vid nollvolym. Provet gäller rapporten, inte om de underliggande transaktionerna har försvunnit.
2. **Två riktningar för fördelning (05, 18, 25).** Kontrollera dels hur kontraktsbehov blir en nettoorder, dels hur en genomförd affär fördelas tillbaka. Bevara vem som orsakade behovet, vem som bär resultatet och vad kunden ska betala.
3. **Historik (22–27).** Låt en offert från A accepteras under B. Ändra profilen efter accept. Korrigera sedan ett syntetiskt resultat från 100 till 115 och därefter 110. Journalen ska visa 100, +15 och −5 med separat underlag för varje steg. Fönster A förblir spårbart och kundens fasta pris ligger kvar.

### Underlag

Alla 262 befintliga tester passerade med Node 24.24.0 och `node --test tests/**/*.test.ts`. Det separata nollvolymprovet ingår inte i den sviten. [P0038](packages/P0038-resource-hybrid-local-prototype.md) är en kravspecifikation. Dess testfall beskriver önskade resultat.

Se även [riskjournal](../memory/06-risk-journal-and-events.md), [produktbyte](../memory/07-settlement-product-migration.md), [riskpremier](../memory/14-risk-premium-and-portfolio-risk-appetite.md), [kundvyer](../memory/18-value-normalised-risk-accounts-and-customer-views.md), [profilrisk](../memory/19-profile-price-deviation-and-risk-lifecycle.md) och [samlad målbild](../memory/21-integrated-design-handover-and-demo.md).
