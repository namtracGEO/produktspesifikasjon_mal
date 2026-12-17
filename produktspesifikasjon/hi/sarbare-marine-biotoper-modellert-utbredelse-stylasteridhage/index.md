---
title: "Sårbare marine biotoper – modellert utbredelse Stylasteridhage"
updated: "2026-12-17"
organization: "Havforskningsinstituttet"
logo: "https://register.geonorge.no/data/organizations/971349077_hi_liten.png"
---

# Produktspesifikasjon: Sårbare marine biotoper – modellert utbredelse Stylasteridhage

*Modellert utbredelse av sårbare marine biotoper basert på mengdefordeling fra observasjoner på MAREANO tokt og miljødata fra andre kilder. Biotopene er karakterisert av skjøre organismer som lett knuses ved fysisk påvirkning av havbunnen. Kartene viser områder hvor vi kan forvente å finne slike naturtyper basert på resultater fra matematiske modeller, med verdi-enhet n/100m2.

Dette datasettet viser den forventede fordelingen av  Stylasterid-hage, «Stylasterid corals on hard bottom» sensu Buhl-Mortensen et al. (2019), type 1; men se også Burgos et al. (2020). Andre navn inkluderer (men er ikke begrenset til): «Hydrocoral gardens». 
Dette habitatet er ennå ikke knyttet til noen generisk biotop. Listen over indikatorer som brukes inkluderer alle arter i fam. Stylasteridae, f.eks. Stylaster norvegicus, S. gemmascens. En oppsummering av modellvalideringen er:

OOB R2	Ext. R2	VECV	CCC
0.27	0.28	~0	        ~0*

**Nøkkelord:** Stylasterid, korall, coral, sårbare modellerte biotoper, habitater, Mareano

**Emnekategorier:** 

**Geografisk område**:
Barentshavet, Norskehavet, Nordsjøen, Skagerrak

## Om spesifikasjonen


> **Denne versjonen av produktspesifikasjonen:** <br>
> **Opprettet dato:** 16.12.2026<br>
> **Endret dato:** 17.12.2026<br>
> **Språk:** nor<br>
> **Kontaktinformasjon:** Havforskningsinstituttet, [genoveva.gonzalez-mirelis@hi.no](mailto:genoveva.gonzalez-mirelis@hi.no)

## Om produktet


> **Romlig representasjonstype:** Rasterbilde/digital terrengmodell<br>
> **Unik identifikator:** eb9a33a8-1c0b-4c57-b9a2-8bcfc922e8dc<br>
> **Kontaktinformasjon:** Havforskningsinstituttet, [genoveva.gonzalez-mirelis@hi.no](mailto:genoveva.gonzalez-mirelis@hi.no)
>
> **Romlig oppløsning:**
>
> **Avstand**:
>
> - **Måleenhet**: meter
> - **Verdi**: 200
>
> **Begrensninger:**
>
> **Juridiske begrensninger**:
>
> - **Tilgangsbegrensninger**: Åpne data
> - **Bruksbegrensninger**: Lisens
> - **Lisens**: Creative Commons BY 4.0 (CC BY 4.0)
> - **Lisenslenke**: <https://creativecommons.org/licenses/by/4.0/>
>
> **Sikkerhetsbegrensninger**:
>
> - **Klassifisering**: Ugradert

### Formål

Disse datasettene er ment å identifisere områder som trenger målrettet forvaltning eller ytterligere undersøkelser på grunn av forventede høye tettheter av VME-indikatortaksa (mulig VME-tilstedeværelse; Baco et al., 2023).

### Bruksområde

Disse datasettene kan brukes til å fremheve områder som kan kreve spesiell forvaltningsoppmerksomhet, eller som berettiger ytterligere datainnsamling på grunn av mulig høy tetthet av VME-indikatorer, dvs. potensiell tilstedeværelse av et VME (Baco et al. 2023). Høy tetthet betyr ikke nødvendigvis høy biomasse – (det kan være mange små individer).
Laget som viser usikkerhet kan grovt tolkes som et bufferområde rundt forventede hotspots.

Brukeren anbefales å sjekke modellens nøyaktighetsmålinger nøye (se nedenfor). Merk at lav CCC kan oppstå når modellen fanger opp romlige mønstre, men er skjev eller skalert feil i absolutte verdier.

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
| [EPSG:32633](https://epsg.io/32633) | [WGS84 UTM sone 33, 2d](https://register.geonorge.no/epsg-koder) |

## Datakvalitet

**Nivå**: dataset

**Kvalitetsmål**: Prosentvis oppfyllelse av FAIR-prinsipper

- **Målebeskrivelse**: Angir fullstendighet i forhold til krav fra FAIR-prinsippene (The FAIR Guiding Principles for scientific data management and stewardship)
- **Resultat**: 75

## Datafangst og produksjon

A regression model is trained on observed indicator densities (derived from MAREANO video) and environmental predictors (geology, oceanography, bathymetry). All taxa were pulled together prior to modelling such that the model is oblivious of species (taxon) identity. The model predicts indicator density for each grid cell; predictions are reported as the median. When a vulnerable biotope matches a generic biotope, sample-weighting is applied to better reflect that biotope’s distribution. Uncertainty is reported as half the central 68% interval, i.e. (84th percentile − 15.9th percentile)/2 (a heuristic measure of spread around the median that equals one standard deviation only for symmetric predictive distributions).
For modelling we used Quantile Regression Forests as applied in Hengl et al. (2018)
Validation uses both internal and external approaches. Internal validation reports out‑of‑bag R². External validation uses a spatially aware, balanced split of the data (training set = 25% of observations) and reports R², variance explained by cross‑validation (VECV), and the concordance correlation coefficient (CCC). R² and VECV measure the proportion of explained variation; CCC measures agreement between predicted and observed values by combining precision and accuracy. All metrics range from 0–1 (1 = perfect).

## Vedlikehold

**Vedlikeholdsfrekvens**: Etter behov

**Status**: Fullført

## Leveranse

| Tjeneste | Endepunkt | Type | Format | Leveranseenheter |
| --- | --- | --- | --- | --- |
| Geonorge nedlastning | [Lenke](https://nedlasting.geonorge.no/api/capabilities/eb9a33a8-1c0b-4c57-b9a2-8bcfc922e8dc) | GEONORGE:DOWNLOAD | GeoTIFF | landsfiler |
| Egen nedlastningsside | [Lenke](https://kart.hi.no/mareano/web/?2&workspace=mareano_sb) | WWW:DOWNLOAD-1.0-http--download | GeoTIFF | landsfiler |

## Metadata

**Metadatastandard**: ISO19115

**Metadatastandardversjon**: 2003

**Metadatadato**: 16.12.2026

**språk**: nor

**Kontakt**:

- **Organisasjon**: Havforskningsinstituttet
- **Kontaktperson**: datahjelp@hi.no
- **Logo**: <https://register.geonorge.no/data/organizations/971349077_hi_liten.png>
- **Epost**: datahjelp@hi.no
- **rolle**: pointOfContact

**Metadataidentifikator**:

- **Utsteder**: Geonorge
- **kode**: eb9a33a8-1c0b-4c57-b9a2-8bcfc922e8dc
- **koderom**: <https://kartkatalog.geonorge.no/metadata/>
- **Metadatalenke**: <https://kartkatalog.geonorge.no/metadata/eb9a33a8-1c0b-4c57-b9a2-8bcfc922e8dc>

## Tilleggsinformasjon

Datasettet er basert på videoanalyse og dekker havområder der kartleggingsprogrammet Mareano har samlet inn videomateriale.

- **Hjelp:** [https://mareano.no/](https://mareano.no/)
- **Produktark:** [https://register.geonorge.no/produktark/sårbare-marine-biotoper-modellert-utbredelse](https://register.geonorge.no/produktark/sårbare-marine-biotoper-modellert-utbredelse)
- **Produktside:** [https://www.mareano.no](https://www.mareano.no)
