---
id: TVG-06
tittel: Algoritmisk monokultur
del: Kap. 10 – Tverrgående mønstre
status: kandidat
risikotype: strukturell
horisont: nær
sist_endret: 2026-11-04
---

# TVG-06 Algoritmisk monokultur

## Stikkord og materiale

*Utvidet 2026-10-25 etter gjennomgang. «Sjekk» betyr at kilden er satt opp fra hukommelsen og at detaljer må bekreftes.*

- **Kjerne:** de som eier modellene, kan skrive morgendagens sannhet. Når vennene som diskuterer lokalpolitikk, lederne som legger strategi og debattantene som skriver manus alle bruker de samme få modellene, går samfunnets diskurs gjennom samme filter. Det gir en monokultur vi ikke har sett maken til – og en ekstrem maktkonsentrasjon.
- **Avgrensning:** leverandørbinding som mekanisme i [[RET-15]]; leie, ikke eie i [[TVG-07]]; verdiene i modellene og påvirkning ved å være der i [[DEM-01]]; nektelser i [[DEM-09]]; feil i kritisk drift i [[SIK-18]]; mønstrene samlet i [[TVG-03]].

### A All diskurs gjennom samme filter

- **Filteret sitter i alle ledd:** når vi *skriver* (skrivehjelp til innlegget, høringssvaret, talen, strategidokumentet), når vi *leser* (oppsummeringen av saken, debatten, rapporten) og når vi *bestemmer* (sparringen før vedtaket). Diskursen blir ikke styrt utenfra – den formes innenfra, i hver enkelt skriveprosess.
- **Hverdagen:** venner som diskuterer lokalpolitikk og får hjelp til å formulere seg; ledere som drøfter strategi med KI; samfunnsdebattanter som skriver manus med KI. Hver for seg harmløst – samlet går alt gjennom samme filter.
- **Prompting løser det ikke:** man kan be modellen trekke i en retning, men rommet av mulige trekk er modellens. Formuleringene, motargumentene den foreslår, det den vektlegger og det den nekter, kommer fra samme kilde. Selv når den er enig med deg, er den enig *på sin måte* ([[DEM-01]]).
- **Evidensen:** å skrive med en meningssterk språkmodell påvirket brukernes egne meninger [K0657] (sjekk), og skriving med språkmodeller gir mindre variasjon i innholdet [K0556] [K1173] (sjekk). Enkeltverk blir bedre, men samlet mer like [K0555].

### B Systematiske nektelser og full integrering

- **Nektelser som sensur i stor skala:** det modellen ikke vil skrive, forsvinner fra utkastene – uten at noen merker at det manglet ([[DEM-09]]).
- **Ingen vei utenom:** når modellen ligger i kontorpakken, telefonen og søket, blir det et aktivt valg å skrive uten den – og stadig færre velger det ([[DEM-15]]).

### C Uten sidestykke i historien

- **Fra kanaler til skriveprosessen:** makt over diskursen krevde før mange kanaler – aviser, kringkasting – og var synlig. Nå sitter én modell *inne i* hver persons skriveprosess, før tanken blir uttrykt.
- **Eierskapet er samlet** hos noen få selskaper i ett eller to land ([[OKO-02]]).

### D Den forsterker seg selv

- **Dagens tekster er morgendagens treningsdata:** det modellen skriver i dag, er det neste modell lærer av – innsnevringen vokser ([[DEM-05]], [[DEM-06]]).
- **Den som publiserer mest, former neste modell** ([[SIK-12]], avsnitt B). Monokulturen er både et resultat av makt og en kilde til mer makt.

### E Utslag i beslutninger – ingen annen dør

- **Avvist overalt:** samme person kan bli avvist i rekruttering, kreditt og saksbehandling fordi systemene bygger på de samme modellene og gjør samme feil [K0239] [K0238].
- **Klageinstansen som kopi:** bruker første- og andreinstans samme verktøy, gir klagen ingen reell ny vurdering ([[RET-09]]).
- **Det juridiske gjennomsnittet:** mindretallssyn forsvinner når alle tolker loven med samme modell ([[RET-13]], avsnitt H).
- **Begge parter med samme modell:** gjennomsnittsargumentet blir gratis for alle, men fordelen går til den som har råd til mer enn gjennomsnittet ([[RET-11]], avsnitt C).

### F Samme feil overalt på en gang

- **Felles feilårsak:** én feil hos én leverandør treffer hele samfunnet samtidig ([[SIK-18]], avsnitt D). CrowdStrike-hendelsen (2024) viser mekanismen uten KI: én feilaktig oppdatering slo ut rundt 8,5 millioner Windows-maskiner [K0820] [K1262]. Det var under 1 % av alle Windows-maskiner, men følgene ble store fordi de ble brukt av virksomheter som driver «many critical services» [K1262]. International AI Safety Report omtaler det som ett enkelt feilpunkt [K0012].
- **Tiltaket var trinnvis utrulling:** CrowdStrike skriver selv at oppdateringen burde vært rullet ut trinnvis, og at kundene nå kan velge hvor og når oppdateringer installeres [K0820].

### G Paradokset

- **Egen virkelighet – og samme svar:** alle får sin egen virkelighet, samtidig som alle får de samme svarene og blindsonene ([[LIV-13]], avsnitt E). Det første tar det felles grunnlaget, det andre tar alternativene.

### H Hvordan monokulturen oppstår – og en analogi

- **Mekanismene:** leverandørbinding og felles statlige løsninger ([[RET-15]]); tilsyn som bruker samme verktøy som de fører tilsyn med ([[RET-14]]); bruken først, kontrollen etterpå ([[TVG-07]]).
- **Landbruket:** monokulturer gir høy avkastning, men én sykdom kan slå ut alt – potetpesten i Irland på 1840-tallet rammet et land avhengig av én sort [K1175]. Mangfold er forsikring, ikke ineffektivitet.

### I Reguleringshull

- **Ingen regel krever mangfold,** og anskaffelsesreglene favoriserer ofte én leverandør.
- **Risiko per system:** KI-forordningen vurderer risiko per system, ikke konsentrasjonen av hele samfunnet på få modeller ([[REG-02]]).
- **Ingen regler for modellene som felles filter for diskursen** – verken DSA eller KI-forordningen dekker det.

### J Kandidater til [[ANB-01]]

- Mangfold i modeller for offentlig diskurs, skole og forvaltning – og ulike modeller i første- og klageinstans.
- Åpenhet om modellenes standardvalg og nektelser.
- Trinnvis utrulling av oppdateringer i kritiske systemer, og at virksomhetene selv styrer når oppdateringer installeres [K0820].
- Ikke én statsmodell i offentlig sektor ([[SIK-02]]) – men heller ikke panikk som gir maktkonsentrasjon: mangfold betyr også mindre, åpne og norske modeller ([[SIK-12]], avsnitt H; [[SIK-19]]).
- Norske og nordiske alternativer.
- Opplæring i å skrive *uten* KI ([[TVG-02]]).

### K Nyanse

- **Menneskelig skjønn har også feil:** det varierer tilfeldig – samme sak kan få ulikt utfall hos ulike saksbehandlere («støy») [K1174]. Monokulturen fjerner støyen, men erstatter den med en felles skjevhet.
- **Folk har alltid lånt formuleringer** – fra lærebøker, aviser og taleskrivere. Det nye er ikke at vi får hjelp, men at kilden er den samme for alle, sitter inne i skriveprosessen og eies av noen få.
