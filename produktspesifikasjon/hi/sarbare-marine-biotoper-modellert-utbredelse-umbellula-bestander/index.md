---
title: "Sårbare marine biotoper – modellert utbredelse Umbellula bestander"
updated: "2026-12-17"
organization: "Havforskningsinstituttet"
logo: "https://register.geonorge.no/data/organizations/971349077_hi_liten.png"
---

# Produktspesifikasjon: Sårbare marine biotoper – modellert utbredelse Umbellula bestander

*Modellert utbredelse av sårbare marine biotoper basert på mengdefordeling fra observasjoner på MAREANO tokt og miljødata fra andre kilder. Biotopene er karakterisert av skjøre organismer som lett knuses ved fysisk påvirkning av havbunnen. Kartene viser områder hvor vi kan forvente å finne slike naturtyper basert på resultater fra matematiske modeller. Verdi-enheten er n/100m2.
Datasettet viser forekomsten av dyphavssjøfjæren Umbellula encrinus og er definert som en sårbar biotop av Havforskningsinstituttet. Datasettet er basert på videoanalyse og dekker havområder der kartleggingsprogrammet MAREANO har samlet inn videomateriale.

Dyphavssjøfjæren Umbellula encrinus forekommer stedvis relativt tett fra midtre kontinentalskråning (ca 800 m dyp) og nedover. Denne store sjøfjæren kan bli mer enn 2 meter høy. Umbellula kan sies å representere dyphavets svar på sjøfjærbunn som finnes på grunnere vann i Atlantisk vann. Ofte forekommer det høye tettheter av hulebyggende amfipoder (samme krepsdyrgruppe som tanglopper tilhører) i områder med Umbellula.*

**Nøkkelord:** Umbellulabestander, Dyphavssjøfjær, sjøfjær, Sårbare arter, Mareano, Norge digitalt, fellesDatakatalog, Kyst og fiskeri, Natur, Norge

**Emnekategorier:** Kyst og sjø

**Geografisk område**:
Norske havområder, Barentshavet, Norskehavet

## Om spesifikasjonen


> **Denne versjonen av produktspesifikasjonen:** <br>
> **Opprettet dato:** 17.12.2026<br>
> **Endret dato:** 17.12.2026<br>
> **Språk:** nor<br>
> **Kontaktinformasjon:** Havforskningsinstituttet, [genoveva.gonzalez-mirelis@hi.no](mailto:genoveva.gonzalez-mirelis@hi.no)

## Om produktet


> **Romlig representasjonstype:** Rasterbilde/digital terrengmodell<br>
> **Unik identifikator:** <https://data.geonorge.no/sosi/artsmangfold/sarbare_marine_biotoper_modellert_umbellula-bestander><br>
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
> **Ressursbegrensninger**:
>
> - **Bruksbegrensninger**: Ingen begrensninger på bruk er oppgitt.
>
> **Juridiske begrensninger**:
>
> - **Tilgangsbegrensninger**: Åpne data
> - **Bruksbegrensninger**: Lisens
> - **Lisens**: Creative Commons BY-NC 4.0 (CC BY-NC 4.0)
> - **Lisenslenke**: <https://creativecommons.org/licenses/by-nc/4.0/>
>
> **Sikkerhetsbegrensninger**:
>
> - **Klassifisering**: Ugradert

### Formål

Datasettet viser leveområdene til habitater definert som sårbare og som det bør tas hensyn til i forbindelsen med planlegging av aktiviteter som kan føre til forstyrrelser.

### Bruksområde

Datasettet kan brukes som et verktøy for marin areal- og miljøplanlegging, sårbarhetsanalyser, habitatskartlegging og i forbindelse med installasjoner på havbunnen og aktiviteter som kan ha påvirkning på havbunnen.

## Omfang

### Hele datasettet

**Nivå**: dataset

**Nivåbeskrivelse**: Gjelder hele datasettet. Hvis omfang ikke er oppgitt under en overskrift, gjelder teksten for hele datasettet og alle leveranser

### Datamodell (utkast)

**Nivå**: dataset

**Nivåbeskrivelse**: Utkast laget av Claude ut fra metadata (desember 2026). Fagpersonen i etaten må sjekke navn, typer og kodelister.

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

**Kvalitetsmål**: SOSI produktspesifikasjon: Sårbare marine biotoper - modellert utbredelse

- **Beskrivende resultat**: Dataene er ikke vurdert iht produktspesifikasjonen

**Kvalitetsmål**: Prosentvis oppfyllelse av FAIR-prinsipper

- **Målebeskrivelse**: Angir fullstendighet i forhold til krav fra FAIR-prinsippene (The FAIR Guiding Principles for scientific data management and stewardship)
- **Resultat**: 86

## Datafangst og produksjon

A regression model is trained on observed indicator densities (derived from MAREANO video) and environmental predictors (geology, oceanography, bathymetry). All taxa were pulled together prior to modelling such that the model is oblivious of species (taxon) identity. The model predicts indicator density for each grid cell; predictions are reported as the median. When a vulnerable biotope matches a generic biotope, sample-weighting is applied to better reflect that biotope’s distribution. Uncertainty is reported as half the central 68% interval, i.e. (84th percentile − 15.9th percentile)/2 (a heuristic measure of spread around the median that equals one standard deviation only for symmetric predictive distributions).
For modelling we used Quantile Regression Forests as applied in Hengl et al. (2018)
Validation uses both internal and external approaches. Internal validation reports out‑of‑bag R². External validation uses a spatially aware, balanced split of the data (training set = 25% of observations) and reports R², variance explained by cross‑validation (VECV), and the concordance correlation coefficient (CCC). R² and VECV measure the proportion of explained variation; CCC measures agreement between predicted and observed values by combining precision and accuracy. All metrics range from 0–1 (1 = perfect).

## Vedlikehold

**Vedlikeholdsfrekvens**: Årlig

**Status**: Fullført

## Presentasjon

**navn**: Tegneregler

**Lenke**:
<https://register.geonorge.no/register/versjoner/tegneregler/havforskningsinstituttet/sårbare-marine-biotoper-modellert-utbredelse-umbellula-bestander>

## Leveranse

| Tjeneste | Endepunkt | Type | Format | Leveranseenheter |
| --- | --- | --- | --- | --- |
| Geonorge nedlastning | [Lenke](https://nedlasting.geonorge.no/api/capabilities/a35cde28-ccb1-4310-a84d-7e6797de3e64) | GEONORGE:DOWNLOAD | GeoTIFF | landsfiler |
| Atom Feed | [Lenke](http://nedlasting2.geonorge.no/geonorge/ATOM-feeds/SarbareMarineBiotoperModellertUmbellulaBestander_AtomFeedTIFF.xml) | W3C:AtomFeed | GeoTIFF | landsfiler |
| produksjonsdata_bomtraal_xC | [Lenke](https://kart.hi.no/mareano/mareano_biologi/ows?service=WMS&version=1.3.0&request=GetCapabilities) | Tjenestelag | PNG |  |
| korallrev_modellerte_omraader | [Lenke](https://kart.hi.no/mareano/mareano_biologi:korallrev_modellerte_omraader/wms?service=WMS&version=1.3.0&request=GetCapabilities) | Tjenestelag | PNG |  |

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
- **kode**: a35cde28-ccb1-4310-a84d-7e6797de3e64
- **koderom**: <https://kartkatalog.geonorge.no/metadata/>
- **Metadatalenke**: <https://kartkatalog.geonorge.no/metadata/a35cde28-ccb1-4310-a84d-7e6797de3e64>

## Tilleggsinformasjon



- **Produktark:** [https://register.geonorge.no/register/versjoner/produktark/havforskningsinstituttet/sårbare-marine-biotoper-modellert-utbredelse](https://register.geonorge.no/register/versjoner/produktark/havforskningsinstituttet/sårbare-marine-biotoper-modellert-utbredelse)
- **Produktside:** [https://www.mareano.no/tema/bunnhabitater/sarbare-biotoper](https://www.mareano.no/tema/bunnhabitater/sarbare-biotoper)
