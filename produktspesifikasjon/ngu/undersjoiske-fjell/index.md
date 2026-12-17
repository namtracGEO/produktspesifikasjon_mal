---
title: "Undersjøiske fjell"
updated: "2026-12-17"
organization: "Norges geologiske undersøkelse"
logo: "https://register.geonorge.no/data/organizations/970188290_NGU_hovedlogo_svart.svg thumbnail.png"
---

# Produktspesifikasjon: Undersjøiske fjell

*Datasettet indikerer hvor det finnes fjell på havbunnen i Barentshavet, Norskehavet og Nordsjøen. Punktdata viser fjelltopper – deres høyde, dybde og omkringliggende terreng. Polygondata avgrenser forhøyet terreng i grov målestokk (1:2 000 000) og gir utvidet informasjon om utstrekning og form på hvert undersjøiske fjell. Kartleggingen har avdekket en rekke høye fjell over 1000 meter, ofte kalt sjøfjell, som kan spille en viktig rolle for marine økosystemer. De fleste er imidlertid lavere enn dette. Dataene er utarbeidet av Norges geologiske undersøkelse, basert på analyse av et sammenstilt dybdedatasett fra 2024.*

**Nøkkelord:** marin, terreng, fjell, dybde, høyde, naboterreng, sjøfjell, Geologi, Habitater og biotoper, Havområder, Mareano, Landskap, GEBCO, modellering

**Emnekategorier:** Geovitenskapelig informasjon

**Tidsmessig utstrekning**:

- **Tidsperiode**:
  - **Fra**: 10.10.2025

## Om spesifikasjonen


> **Denne versjonen av produktspesifikasjonen:** <br>
> **Opprettet dato:** 16.12.2026<br>
> **Endret dato:** 17.12.2026<br>
> **Språk:** nor<br>
> **Kontaktinformasjon:** Norges geologiske undersøkelse, [Margaret.Dolan@ngu.no](mailto:Margaret.Dolan@ngu.no)

## Om produktet


> **Romlig representasjonstype:** Vektor<br>
> **Unik identifikator:** 88ad7639-885f-4415-aded-c261f59c0071<br>
> **Kontaktinformasjon:** Norges geologiske undersøkelse, [Margaret.Dolan@ngu.no](mailto:Margaret.Dolan@ngu.no)
>
> **Romlig oppløsning:**
>
> **Ekvivalent målestokk**: 2 000 000
>
> **Begrensninger:**
>
> **Ressursbegrensninger**:
>
> - **Bruksbegrensninger**: Detaljnivået på datasettet tilsier bruk innenfor kartmålestokken: 1:500.000 - 1:5 000.000.
>
> **Juridiske begrensninger**:
>
> - **Tilgangsbegrensninger**: Åpne data
> - **Bruksbegrensninger**: Lisens
> - **Lisens**: Norsk lisens for offentlige data (NLOD) 2.0
> - **Lisenslenke**: <https://data.norge.no/nlod/no/2.0>
>
> **Sikkerhetsbegrensninger**:
>
> - **Klassifisering**: Ugradert

### Formål

Formålet med datasettet er å vise hvor det finnes fjell på havbunn. Bruksområdet er innen forvaltning, næringsutvikling, fiskeri og marint vern. Kartene gir en oversikt over fjell med ulike morfologiske egenskaper. De er nyttige for vurderinger i økosystemsammenheng, samt om det er behov for mer detaljert kartlegging eller tiltak i et område.

### Bruksområde

Havbunnen er ikke flat og ensartet. Det finnes daler, rygger og fjell med ulike størrelser. Relieffet under vann påvirker vannsirkulasjon, temperatur, fordeling av næringsstoffer og lysforhold mm. Landformer er dannet av en rekke geologiske prosesser og påvirker dagens sedimentasjonsmiljø. Spesielt større landformer som fjell og rygger har stor betydning for havets økosystemer og habitater, både på havbunnen og i vannsøylen.

## Omfang

### Hele datasettet

**Nivå**: dataset

**Nivåbeskrivelse**: Gjelder hele datasettet. Hvis omfang ikke er oppgitt under en overskrift, gjelder teksten for hele datasettet og alle leveranser

### Datamodell (utkast)

**Nivå**: dataset

**Nivåbeskrivelse**: Utkast laget av Claude ut fra tjenesten og metadata (desember 2026). Fagpersonen i etaten må sjekke navn, typer og kodelister.

## Datainnhold og struktur



### Datamodell - Datamodell (utkast)



<a href="datamodell-utkast/datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast/datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>



➡️ [Se full datamodell for omfang "Datamodell (utkast)" (diagram per pakke og objektkatalog)](datamodell-utkast/objektkatalog.html)

## Referansesystem

| EPSG-kode | Navn på referansesystem |
| --- | --- |
| [EPSG:3575](https://epsg.io/3575) | [North Pole LAEA Europe, basert på WGS84](https://register.geonorge.no/epsg-koder) |

## Datakvalitet

**Nivå**: dataset

**Kvalitetsmål**: Prosentvis dekning i forhold til datasettets utstrekning

- **Målebeskrivelse**: Datasettets faktiske kartlagte areal i forhold til datasettets spesifiserte utstrekning
- **Resultat**: 100

**Kvalitetsmål**: Prosentvis oppfyllelse av FAIR-prinsipper

- **Målebeskrivelse**: Angir fullstendighet i forhold til krav fra FAIR-prinsippene (The FAIR Guiding Principles for scientific data management and stewardship)
- **Resultat**: 71

## Datafangst og produksjon

Fjelltopper og polygoner som representerer undersjøiske fjell er laget ved hjelp av automatiske metoder. Arbeidsflyten inkluderer bruk av en rekke GIS-verktøy for gjenkjenning av morfologiske enheter fra dybdedata, samt automatisert avgrensning av forhøyet terreng og lokalisering av fjelltopper.  

Avgrensning av fjellpolygoner og videre klassifisering av topper på flat bunn eller i komplekst terreng er basert på en morfologisk «geomorphon»-analyse av dybdedata og avledede data. Et viktig avledet datasett er høyden relativ til den retningsbestemte medianverdien av dybden. Dette brukes både i den morfologiske analysen og til karakterisering av høyde av topper og polygoner over den omkringliggende havbunnen. Videre er spesialiserte geomorfologiske verktøy for avgrensing og karakterisering av morfologiske enheter brukt på resultater fra «geomorphon»-analyser. Videre filtrering av disse resultater vha. GIS-verktøy fjerner topper og polygoner som er dårlig definert eller ikke relevant i kartproduktet Undersjøiske fjell. Datagrunnlaget for hver fjelltopp ble kalkulert ut fra GEBCO_2024 «type identifier grid» (TID) ved å regne ut majoritetsklassen og prosent innen en 20 km sirkulær buffer rundt hver fjelltopp. Kvalitetsegenskap gir en indikasjon på hvor sikker man kan være på posisjon og morfologi.

Datasettet Undersjøiske fjell er i vektorformat. Det er ikke etablert SOSI-standard for temakoder og egenskaper ennå.

## Vedlikehold

**Vedlikeholdsfrekvens**: Etter behov

**Status**: Fullført

## Presentasjon

**navn**: Tegneregler

**Lenke**:
<https://register.geonorge.no/tegneregler/undersjøiske-fjell>

## Leveranse

| Tjeneste | Endepunkt | Type | Format | Leveranseenheter |
| --- | --- | --- | --- | --- |
| WMS-tjeneste | [Lenke](https://geo.ngu.no/mapserver/ModellertHavbunnsgeologiWMS?REQUEST=GetCapabilities&SERVICE=WMS&VERSION=1.3.0) | OGC:WMS | PNG | landsfiler |
| Geonorge nedlastning | [Lenke](https://nedlasting.ngu.no/api/capabilities/88ad7639-885f-4415-aded-c261f59c0071) | GEONORGE:DOWNLOAD | GDB | landsfiler |
| Atom Feed | [Lenke](https://nedlasting.ngu.no/api/atom/88ad7639-885f-4415-aded-c261f59c0071) | W3C:AtomFeed | FGDB | landsfiler |
| Modellert Havbunnsgeologi WMS | [Lenke](https://geo.ngu.no/mapserver/ModellertHavbunnsgeologiWMS/?request=getcapabilities&service=wms&version=1.3.0) | WMS-tjeneste | WMS-tjeneste |  |

## Metadata

**Metadatastandard**: ISO19115

**Metadatastandardversjon**: 2003

**Metadatadato**: 15.12.2026

**språk**: nor

**Kontakt**:

- **Organisasjon**: Norges geologiske undersøkelse
- **Kontaktperson**: Aave Lepand
- **Logo**: <https://register.geonorge.no/data/organizations/970188290_NGU_hovedlogo_svart.svg> thumbnail.png
- **Epost**: marinmetadata@ngu.no
- **rolle**: pointOfContact

**Metadataidentifikator**:

- **Utsteder**: Geonorge
- **kode**: 88ad7639-885f-4415-aded-c261f59c0071
- **koderom**: <https://kartkatalog.geonorge.no/metadata/>
- **Metadatalenke**: <https://kartkatalog.geonorge.no/metadata/88ad7639-885f-4415-aded-c261f59c0071>

## Tilleggsinformasjon

Utfyllende beskrivelser av egenskaper og klassifisering av de tre datasettene finnes i et eget dokument.

- **Hjelp:** [https://www.ngu.no/Mareano/Databeskrivelser_Undersjoiske_fjell.pdf](https://www.ngu.no/Mareano/Databeskrivelser_Undersjoiske_fjell.pdf)
- **Produktark:** [https://register.geonorge.no/produktark/undersjøiske-fjell](https://register.geonorge.no/produktark/undersjøiske-fjell)
