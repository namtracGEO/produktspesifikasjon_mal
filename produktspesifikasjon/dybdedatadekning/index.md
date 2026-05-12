---
title: "Dybdedata - dekning"
updated: "2026-05-12"
organization: "Kartverket"
logo: "https://register.geonorge.no/data/organizations/971040238_Kartverket_liten.png"
---

# Produktspesifikasjon: Dybdedata - dekning

*Datasettet viser en oversikt over hvilke norske sjøområder som har blitt dybdekartlagt/sjømålt. Dybdedata er samlet inn over en lang tidsperiode, av ulike aktører og med ulikt utstyr. I egenskapstabellen til datasettet finnes det opplysninger som måleårstall, kartleggingsmetode, dataeier/hvilken aktør som har samlet inn dataene, utstyr, ekkolodd-type, spesifikasjon og oppløsning. 
Innholdet i datasettet er basert på tilgjengelig data hos Kartverket.*

**Nøkkelord:** MAREANO, batymetri, dybdedata, DTM, Marine grunnkart, sjømåling, ekkolodd, Nordsjøen, Barentshavet, Havområde, Hav, Norge, Svalbard, Høyde, Norge digitalt, fellesDatakatalog, Høydedata

**Emnekategorier:** Kyst og sjø

**Tidsmessig utstrekning**:

- **Tidsperiode**:
  - **Fra**: 2021-11-26
  - **Til**: 2021-11-26

## Om spesifikasjonen


> **Denne versjonen av produktspesifikasjonen:** <br>
> **Opprettet dato:** 2021-11-26<br>
> **Endret dato:** 2021-11-26<br>
> **Språk:** nor<br>
> **Kontaktinformasjon:** Kartverket, [kundesenter@kartverket.no](mailto:kundesenter@kartverket.no)

## Om produktet Dybdedata - dekning


> **Romlig representasjonstype:** Vektor<br>
> **Unik identifikator:** <https://data.geonorge.no/sosi/dybdedata/dybdedata_dekning_sjomaling><br>
> **Kontaktinformasjon:** Kartverket, [kundesenter@kartverket.no](mailto:kundesenter@kartverket.no)
>
> **Romlig oppløsning:**
>
> **Avstand**:
>
> - **Måleenhet**: meter
> - **Verdi**: 50
>
> **Begrensninger:**
>
> **Juridiske begrensninger**:
>
> - **Tilgangsbegrensninger**: Åpne data
> - **Bruksbegrensninger**: Lisens
> - **Lisens**: No conditions apply to access and use
> - **Lisenslenke**: <http://inspire.ec.europa.eu/metadata-codelist/ConditionsApplyingToAccessAndUse/noConditionsApply>
>
> **Sikkerhetsbegrensninger**:
>
> - **Klassifisering**: Ugradert

### Formål

Formålet med datasettet er å gi en oversikt over innsamlede og tilgjengelige dybdedata.

### Bruksområde

Datasettet kan benyttes til å få en oversikt over tilgjengelige dybdedata, f.eks. i forbindelse med planlagte aktiviteter i et spesifikt område. Ved hjelp av informasjon tilgjengelig i egenskapstabellen, vil man kunne få et innblikk i kvalitet og egnethet av dybdedata. Nyere data er å anse av best kvalitet, da det har hovedsakelig blitt samlet inn ved bruk av multistråle ekkolodd, mens eldre data er samlet inn med enkeltstråle ekkolodd eller annet eldre utstyr.  
Datasettet kan også benyttes til kart, presentasjoner, ulike analyser eller som beslutningsgrunnlag.

## Omfang

### Hele datasettet

**Nivå**: dataset

**Nivåbeskrivelse**: Gjelder hele datasettet. Hvis omfang ikke er oppgitt under en overskrift, gjelder teksten for hele datasettet og alle leveranser

### Datamodell for dybdedata dekning

**Nivå**: dataset

**Nivåbeskrivelse**: Datamodellen brukes for å visualisere dekningsgrad for dybdedata i norske havområder

## Datainnhold og struktur



### Datamodell - Datamodell for dybdedata dekning



<a href="datamodell-for-dybdedata-dekning/datamodell-for-dybdedata-dekning_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-for-dybdedata-dekning/datamodell-for-dybdedata-dekning_feature_catalogue.png" alt="Datamodell Datamodell for dybdedata dekning" style="max-width: 100%; height: auto;" /></a>



➡️ [Se full datamodell for omfang "Datamodell for dybdedata dekning" (diagram per pakke og objektkatalog)](datamodell-for-dybdedata-dekning/objektkatalog.html)

## Datakvalitet

**Nivå**: dataset

- **Kvalitetsmål**: Prosentvis oppfyllelse av FAIR-prinsipper
  **Målebeskrivelse**: Angir fullstendighet i forhold til krav fra FAIR-prinsippene (The FAIR Guiding Principles for scientific data management and stewardship)
  **Resultat**: 76

- **Kvalitetsmål**: FAIR
  **Resultat**: Prosentvis oppfyllelse av FAIR-prinsipper: 76%

## Datafangst og produksjon

**Datainnsamling og prosessering**:

- **Prosesstrinn**:
  - **Beskrivelse**: Datasettet tar utgangspunkt i Kartverkets oversikt over dekning sjømålte områder. Datasettet er delt inn i polygoner, hvor hvert polygon representerer et måleoppdrag (et oppdrag, tokt eller datasett med dybdedata) og viser utstrekningen av sjømålt område. Måleoppdragene er identifisert med en unik og persistent ID, som benyttes som identifikator for det bestemte måleoppdraget/toktet.

## Vedlikehold

**Vedlikeholdsfrekvens**: Kontinuerlig

**Status**: Kontinuerlig oppdatert

## Leveranse

| Tjeneste | Endepunkt | Type | Format | Leveranseenheter |
| --- | --- | --- | --- | --- |
| OGC API-Features | [Lenke](https://hybasapi.atgcp1-prod.kartverket.cloud/) | OGC:API-Features | GeoJSON |  |
| WMS-tjeneste | [Lenke](http://survey.kartverket.no/) | OGC:WMS | [{}] |  |
| Dybdedata - dekning WMS | [Lenke](https://survey.kartverket.no/?service=WMS&request=GetCapabilities) | WMS-tjeneste | WMS |  |

## Metadata

**Metadatastandard**: ISO19115

**Metadatastandardversjon**: 2003

**Metadatadato**: 2026-02-13

**språk**: nor

**Kontakt**:

- **Organisasjon**: Kartverket
- **Logo**: <https://register.geonorge.no/data/organizations/971040238_Kartverket_liten.png>
- **Epost**: kundesenter@kartverket.no
- **rolle**: pointOfContact

**Metadataidentifikator**:

- **Utsteder**: Geonorge
- **kode**: 7fd4a1f7-be17-4dcb-8a16-df891dd0be9c
- **koderom**: <https://kartkatalog.geonorge.no/metadata/>
- **Metadatalenke**: <https://kartkatalog.geonorge.no/metadata/7fd4a1f7-be17-4dcb-8a16-df891dd0be9c>

