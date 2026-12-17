---
title: "Sannsynlige forekomster av korallrev - pålitelighet"
updated: "2026-12-17"
organization: "Norges geologiske undersøkelse"
logo: "https://register.geonorge.no/data/organizations/970188290_NGU_hovedlogo_svart.svg thumbnail.png"
---

# Produktspesifikasjon: Sannsynlige forekomster av korallrev - pålitelighet

*'Sannsynlige forekomster av korallrev' omfatter fire datasett, som er et resultat av automatisk klassifisering av høyoppløselige dybdedata. Datasettene viser sannsynlig utbredelse av korallrev. Datasettene dekker deler av Norskehavet fra kysten til eggakanten, fra Aktivneset i sør til Tromsøflaket i nord. 'Sannsynlige forekomster av korallrev, pålitelighet' viser flater med sannsynlige forekomster av korallrev, hvor fargen angir om den automatiske klassifiseringen av forekomsten har høy eller lav pålitelighet. 'Sannsynlige forekomster av korallrev, dekningskart' viser områder hvor det er gjort klassifisering ved hjelp av høyoppløselige dybdedata. Detaljnivået på datasettet tilsier bruk i målestokk 1:500 000-1:5000. Datasettet vil ajourholdes og oppdateres fortløpende etter hvert som nye områder kartlegges.*

**Nøkkelord:** korall, korallrev, rev, sannsynlig, forekomst, pålitelighet, kontinentalsokkel, marin, MAREANO, NGU, Norge digitalt, ØkologiskGrunnkart, fellesDatakatalog, Geologi, Kyst og fiskeri

**Emnekategorier:** Geovitenskapelig informasjon

**Geografisk utstrekning**:

- **Vest**: 4.0
- **Øst**: 20.0
- **Sør**: 62.0
- **Nord**: 84.0

**Geografisk område**:
Norge, Norsk kontinentalsokkel, Norskehavet

**Tidsmessig utstrekning**:

- **Tidsperiode**:
  - **Fra**: 30.09.2019

## Om spesifikasjonen


> **Denne versjonen av produktspesifikasjonen:** <br>
> **Opprettet dato:** 16.12.2026<br>
> **Endret dato:** 17.12.2026<br>
> **Språk:** nor<br>
> **Kontaktinformasjon:** Norges geologiske undersøkelse, [markus.diesing@ngu.no](mailto:markus.diesing@ngu.no)

## Om produktet


> **Romlig representasjonstype:** Vektor<br>
> **Unik identifikator:** <https://data.geonorge.no/sosi/geologi/sannsylige_forekomster_korallrev_palitelighet><br>
> **Kontaktinformasjon:** Norges geologiske undersøkelse, [markus.diesing@ngu.no](mailto:markus.diesing@ngu.no)
>
> **Romlig oppløsning:**
>
> **Ekvivalent målestokk**: 5000
>
> **Begrensninger:**
>
> **Ressursbegrensninger**:
>
> - **Bruksbegrensninger**: Detaljnivået på datasettet tilsier bruk i målestokk 1:500 000-1:5000.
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

Formålet med kartet er å vise hvor det sannsynligvis finnes korallrev, basert på analyser av dybdedata, i områder hvor det hverken er gjort vitenskapelige observasjoner med foto eller video, eller fiskere har registrert korallbiter i f.eks. trål. Bruksområdet er innen forvaltning (f.eks. i forbindelse med forvaltningsplaner), petroleumsindustri (i forbindelse med installasjoner) og fiskeri (slik at fiskeriaktivitet som kan skade korallrevene unngås). Kartet gir en komplett oversikt over sannsynlig utbredelse av korallrev i områdene som er kartlagt, og er et nyttig verktøy for å vurdere behov for mer detaljert kartlegging eller tiltak i et område.

### Bruksområde

Bruksområdet er innen forvaltning (f.eks. i forbindelse med forvaltningsplaner), petroleumsindustri (i forbindelse med installasjoner) og fiskeri (slik at fiskeriaktivitet som kan skade korallrevene unngås). Kartet gir en komplett oversikt over sannsynlig utbredelse av korallrev i områdene som er kartlagt, og er et nyttig verktøy for å vurdere behov for mer detaljert kartlegging eller tiltak i et område.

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
| [EPSG:25833](https://epsg.io/25833) | [EUREF89 UTM sone 33, 2d](https://register.geonorge.no/epsg-koder) |

## Datakvalitet

**Nivå**: dataset

**Kvalitetsmål**: Prosentvis oppfyllelse av FAIR-prinsipper

- **Målebeskrivelse**: Angir fullstendighet i forhold til krav fra FAIR-prinsippene (The FAIR Guiding Principles for scientific data management and stewardship)
- **Resultat**: 71

## Datafangst og produksjon

Korallrev over en viss størrelse danner haugformede strukturer på havbunnen. Disse kan gjenkjennes ved hjelp av høyoppløselige dybdedata. For å fremstille disse kartene er det gjort en klassifisering. Først er flere terrengparametre beregnet fra dybdedataene. Disse lagene er behandlet med objektbasert bildeanalyse, som deretter er kjørt gjennom statistisk prediksjon (Random Forest) og klassifisert. Pålitelighet (konfidens) for prediksjonen er beregnet ved hjelp av sannsynlighet for hvert objekt. Underveis er det brukt ekspertbasert gjenkjenning av korallrev (haugformer), og direkte observasjoner fra videofilming for å hjelpe og teste modelleringen. Datasettet produseres av NGU, men grunnlaget for tolkningene er data fra Norges geologiske undersøkelse, Statens kartverk, og Havforskningsinstituttet. Datagrunnlaget for tolkningen er dybdedata med 5 meters oppløsning. Dybdedataene er bearbeidet og analysert med eCognition, ArcGIS og R programvare. Datasettene Sannsynlig forekomst av korallrev er i vektorformat.

## Vedlikehold

**Vedlikeholdsfrekvens**: Etter behov

**Status**: Kontinuerlig oppdatert

## Presentasjon

**navn**: Tegneregler

**Lenke**:
<https://register.geonorge.no/register/versjoner/tegneregler/norges-geologiske-undersokelse/sannsynlige-forekomster-av-korallrev>

## Leveranse

| Tjeneste | Endepunkt | Type | Format | Leveranseenheter |
| --- | --- | --- | --- | --- |
| Egen nedlastningsside | [Lenke](http://metadata.nmdc.no/metadata-api/landingpage/8ff829369e2be43f4bbe859021b4f9f4) | WWW:DOWNLOAD-1.0-http--download | Shape |  |
| WMS-tjeneste | [Lenke](http://geo.ngu.no/mapserver/MarinSannsynligeKorallrevWMS?request=GetCapabilities&service=WMS) | OGC:WMS | XML | regional inndeling |
| Marin sannsynlige korallrev WMS | [Lenke](https://geo.ngu.no/mapserver/MarinSannsynligeKorallrevWMS?request=GetCapabilities&service=WMS) | WMS-tjeneste | OGC/WMS |  |

## Metadata

**Metadatastandard**: ISO19115

**Metadatastandardversjon**: 2003

**Metadatadato**: 16.06.2026

**språk**: nor

**Kontakt**:

- **Organisasjon**: Norges geologiske undersøkelse
- **Kontaktperson**: Janne Grete Wesche
- **Logo**: <https://register.geonorge.no/data/organizations/970188290_NGU_hovedlogo_svart.svg> thumbnail.png
- **Epost**: janne.wesche@ngu.no
- **rolle**: pointOfContact

**Metadataidentifikator**:

- **Utsteder**: Geonorge
- **kode**: 72773d9f-a804-4023-aca7-bbff7ffda2f0
- **koderom**: <https://kartkatalog.geonorge.no/metadata/>
- **Metadatalenke**: <https://kartkatalog.geonorge.no/metadata/72773d9f-a804-4023-aca7-bbff7ffda2f0>

## Tilleggsinformasjon

Detaljnivået på datasettet tilsier bruk i målestokk 1:500 000-1:5000. 'Sannsynlig utbredelse av korallrev, pålitelighet' er et stort datasett med mange tusen objekter, og kan derfor oppfattes treg i bruk. Ved nedlasting anbefales det derfor å velge et utsnitt av interesseområde i stedet for å laste ned hele datasettet.

- **Produktark:** [https://register.geonorge.no/register/versjoner/produktark/norges-geologiske-undersokelse/sannsynlige-forekomster-av-korallrev-felles](https://register.geonorge.no/register/versjoner/produktark/norges-geologiske-undersokelse/sannsynlige-forekomster-av-korallrev-felles)
- **Produktside:** [https://www.mareano.no/tema/sannsynlige-forekomster-av-korallrev](https://www.mareano.no/tema/sannsynlige-forekomster-av-korallrev)
