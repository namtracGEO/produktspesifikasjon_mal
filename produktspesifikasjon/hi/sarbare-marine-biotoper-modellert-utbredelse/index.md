---
title: "Sårbare marine biotoper – modellert utbredelse"
updated: "2026-12-17"
organization: "Havforskningsinstituttet"
logo: "https://register.geonorge.no/data/organizations/971349077_hi_liten.png"
---

# Produktspesifikasjon: Sårbare marine biotoper – modellert utbredelse

*Datasettserien  viser predikert romlig fordeling av sårbare biotoper og habitater i Mareano-kartlagte deler av norske farvann. Ved å bruke artsutbredelsesmodellering og indikatortaksonlister fra Buhl-Mortensen et al. (2019), produserer vi, for hver habitatklasse med tilstrekkelige observasjoner, (1) median predikerte tettheter av indikatortaksa og (2) tilsvarende usikkerhetsestimater. Observasjonsdata er utelukkende hentet fra MAREANO-video, og modeller kjøres for alle områder som er kartlagt gjennom Mareano-programmet. Kartene viser områder hvor vi kan forvente å finne slike naturtyper basert på resultater fra matematiske modeller.

Datasettserien inneholder forekomsten av fem forskjellige sårbare biotoper: Stylasterid-hage, Svampspikelbunn (ostur), Glassvampsamfunn (kaldtvann svampsamfunn), Svampskog og Umbellula bestander (dypvanns-sjøfjær bestander).  Nærmere informasjon om disse på www.mareano.no og i produktarket. 
Datasettet er basert på videoanalyse og dekker havområder der kartleggingsprogrammet MAREANO har samlet inn videomateriale.*

**Nøkkelord:** videorigg, biotop, naturtyper, mareano, Svampspikelbunn, Boreal ostur, Svampskog, Bloetbunnskorallskog, Hardbunnskorallskog, Stylasteridhage, Stylasterid coral gardens, Umbellula, Hard-bottom sponge aggregations, Soft bottom sponge aggregations, Deep-sea seapen fields, Dypvannssjøfjær, habitat, Norge digitalt, Natur, Kyst og fiskeri

**Emnekategorier:** Biologisk mangfold

**Geografisk område**:
Norske havområder

## Om spesifikasjonen


> **Denne versjonen av produktspesifikasjonen:** <br>
> **Opprettet dato:** 17.12.2026<br>
> **Endret dato:** 17.12.2026<br>
> **Språk:** nor<br>
> **Kontaktinformasjon:** Havforskningsinstituttet, [genoveva.gonzalez-mirelis@hi.no](mailto:genoveva.gonzalez-mirelis@hi.no)

## Om produktet


> **Romlig representasjonstype:** Rasterbilde/digital terrengmodell<br>
> **Unik identifikator:** <https://data.geonorge.no/sosi/artsmangfold/sarbare_marine_biotoper_modellert><br>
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
> - **Bruksbegrensninger**: Ingen begrensninger på bruk er oppgitt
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

Disse datasettene er ment å identifisere områder som trenger målrettet forvaltning eller ytterligere undersøkelser på grunn av forventede høye tettheter av VME-indikatortaksa (mulig VME-tilstedeværelse; Baco et al., 2023).

### Bruksområde

Datasettet kan brukes som et verktøy for marin areal- og miljøplanlegging, sårbarhetsanalyser, habitatskartlegging og i forbindelse med installasjoner på havbunnen og aktiviteter som kan ha påvirkning på havbunnen.

Disse datasettene kan brukes til å fremheve områder som kan kreve spesiell forvaltningsoppmerksomhet, eller som berettiger ytterligere datainnsamling på grunn av mulig høy tetthet av VME-indikatorer, dvs. potensiell tilstedeværelse av et VME (Baco et al. 2023). Høy tetthet betyr ikke nødvendigvis høy biomasse – (det kan være mange små individer).

Laget som viser usikkerhet kan grovt tolkes som et bufferområde rundt forventede hotspots.

Brukeren anbefales å sjekke modellens nøyaktighetsmålinger nøye (se produktark). Merk at lav CCC kan oppstå når modellen fanger opp romlige mønstre, men er skjev eller skalert feil i absolutte verdier.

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

## Datakvalitet

**Nivå**: series

**Kvalitetsmål**: SOSI produktspesifikasjon: Sårbare marine biotoper - modellert utbredelse

- **Beskrivende resultat**: Dataene er i henhold til produktspesifikasjonen

**Kvalitetsmål**: Prosentvis oppfyllelse av FAIR-prinsipper

- **Målebeskrivelse**: Angir fullstendighet i forhold til krav fra FAIR-prinsippene (The FAIR Guiding Principles for scientific data management and stewardship)
- **Resultat**: 73

## Datafangst og produksjon

A regression model is trained on observed indicator densities (derived from MAREANO video) and environmental predictors (geology, oceanography, bathymetry). All taxa were pulled together prior to modelling such that the model is oblivious of species (taxon) identity. The model predicts indicator density for each grid cell; predictions are reported as the median. When a vulnerable biotope matches a generic biotope, sample-weighting is applied to better reflect that biotope’s distribution. Uncertainty is reported as half the central 68% interval, i.e. (84th percentile − 15.9th percentile)/2 (a heuristic measure of spread around the median that equals one standard deviation only for symmetric predictive distributions).
For modelling we used Quantile Regression Forests as applied in Hengl et al. (2018)
Validation uses both internal and external approaches. Internal validation reports out‑of‑bag R². External validation uses a spatially aware, balanced split of the data (training set = 25% of observations) and reports R², variance explained by cross‑validation (VECV), and the concordance correlation coefficient (CCC). R² and VECV measure the proportion of explained variation; CCC measures agreement between predicted and observed values by combining precision and accuracy. All metrics range from 0–1 (1 = perfect).

## Vedlikehold

**Vedlikeholdsfrekvens**: Årlig

**Status**: Fullført

## Leveranse

| Tjeneste | Endepunkt | Type | Format | Leveranseenheter |
| --- | --- | --- | --- | --- |
| Webside | [Lenke](https://kart.hi.no/mareano/web/?1&workspace=mareano_sb) | WWW:LINK-1.0-http--link | GeoTIFF | landsfiler |
| Sårbare marine biotoper – modellert utbredelse WMS | [Lenke](https://kart.hi.no/mareano/mareano_sb/ows?service=WMS&version=1.3.0&request=GetCapabilities) | Tjenestelag | PNG |  |

## Metadata

**Metadatastandard**: ISO19115

**Metadatastandardversjon**: 2003

**Metadatadato**: 30.04.2026

**språk**: nor

**Kontakt**:

- **Organisasjon**: Havforskningsinstituttet
- **Kontaktperson**: Kjell Bakkeplass
- **Logo**: <https://register.geonorge.no/data/organizations/971349077_hi_liten.png>
- **Epost**: kjell.bakkeplass@hi.no
- **rolle**: pointOfContact

**Metadataidentifikator**:

- **Utsteder**: Geonorge
- **kode**: d2cf65bf-6d10-4bc8-a803-0e14349f575e
- **koderom**: <https://kartkatalog.geonorge.no/metadata/>
- **Metadatalenke**: <https://kartkatalog.geonorge.no/metadata/d2cf65bf-6d10-4bc8-a803-0e14349f575e>

## Tilleggsinformasjon

Rasterdatasettet representerer tettheten av sårbare marine biotoper. Biotopene er karakterisert av sårbare organismer som er følsomme for fysisk forstyrrelse på havbunnen. 
Kartene viser områder der slike biotoper kan forventes å forekomme basert på resultater fra prediktiv modellering, enheter er antall kolonier per 100 m2 (n/100 m2).

En regresjonsmodell trent på observerte indikatortettheter (avledet fra videomateriale samlet inn i Mareano-programmet, samt miljøprediktorer (geologi, oseanografi, batymetri). Alle taxa ble satt sammen før modellering slik at modellen er uvitende om arts- (taxon-) identitet. Modellen predikerer indikatortetthet for hver rutenettcelle; prediksjoner rapporteres som medianen. Når en sårbar biotop samsvarer med en generisk biotop, brukes utvalgsvekting for å bedre gjenspeile biotopens utbredelse. Usikkerhet rapporteres som halvparten av det sentrale 68 %-intervallet, dvs. (84. persentil − 15,9. persentil)/2 (et heuristisk mål på spredning rundt medianen som tilsvarer ett standardavvik bare for symmetriske prediktive fordelinger).

Modelleringen er gjort med "Quantile Regression Forests" slik de er anvendt i Hengl et al. (2018).
Validering bruker både interne og eksterne tilnærminger. Intern validering rapporterer out-of-bag R². Ekstern validering bruker en romlig bevisst, balansert fordeling av dataene (treningssett = 25 % av observasjonene) og rapporterer R², varians forklart ved kryssvalidering (VECV) og konkordanskorrelasjonskoeffisienten (CCC). R² og VECV måler andelen forklart variasjon; CCC måler samsvar mellom predikerte og observerte verdier ved å kombinere presisjon og nøyaktighet. Alle målinger går fra 0–1 (1 = perfekt).

- **Hjelp:** [www.mareano.no](www.mareano.no)
- **Produktark:** [https://register.geonorge.no/register/versjoner/produktark/havforskningsinstituttet/sårbare-marine-biotoper-modellert-utbredelse](https://register.geonorge.no/register/versjoner/produktark/havforskningsinstituttet/sårbare-marine-biotoper-modellert-utbredelse)
- **Produktside:** [https://www.mareano.no/tema/bunnhabitater/sarbare-biotoper](https://www.mareano.no/tema/bunnhabitater/sarbare-biotoper)
