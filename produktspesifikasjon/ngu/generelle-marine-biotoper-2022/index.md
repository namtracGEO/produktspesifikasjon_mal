---
title: "Generelle marine biotoper (2022)"
updated: "2026-12-17"
organization: "Norges geologiske undersøkelse"
logo: "https://register.geonorge.no/data/organizations/970188290_NGU_hovedlogo_svart.svg thumbnail.png"
---

# Produktspesifikasjon: Generelle marine biotoper (2022)

*Kartet viser predikert fordeling av generelle marine biotoper i områdene undersøkt av kartleggingsprogrammet Mareano med video fram til 2019. Biotoper er områder med særegne bunndyrsamfunn og likt fysisk miljø. Hver biotop har oftest en unik sammensetning av arter. Hvilke arter dette er, bestemmes av miljøforholdene i området. NB! Det finnes en nyere modellering av generelle marine biotoper fra 2026.*

**Nøkkelord:** havbunn, miljø, sjøbunn, natur, naturtype, sediment, kontinentalsokkel, artsmangfold, biotop, bunndyr, kornstørrelse, miljøforhold, videoanalyse, modellering, prediksjon, habitat, Havområder, Habitater og biotoper, Artsfordeling, Biogeografiske områder, Åpne data, Norge digitalt, Mareano, modellbaserteVegprosjekter, fellesDatakatalog, Geologi, NGU, HI, Norge

**Emnekategorier:** Geovitenskapelig informasjon

**Geografisk utstrekning**:

- **Vest**: 1.3
- **Øst**: 37.0
- **Sør**: 62.0
- **Nord**: 80.5

**Geografisk område**:
Norge, Barentshavet, Norskehavet

## Om spesifikasjonen


> **Denne versjonen av produktspesifikasjonen:** <br>
> **Opprettet dato:** 16.12.2026<br>
> **Endret dato:** 17.12.2026<br>
> **Språk:** nor<br>
> **Kontaktinformasjon:** Norges geologiske undersøkelse, [Margaret.Dolan@ngu.no](mailto:Margaret.Dolan@ngu.no)

## Om produktet


> **Romlig representasjonstype:** Rasterbilde/digital terrengmodell<br>
> **Unik identifikator:** <https://data.geonorge.no/sosi/natur/generelle_marine_biotoper_raster><br>
> **Kontaktinformasjon:** Norges geologiske undersøkelse, [Margaret.Dolan@ngu.no](mailto:Margaret.Dolan@ngu.no)
>
> **Romlig oppløsning:**
>
> **Ekvivalent målestokk**: 100000
>
> **Begrensninger:**
>
> **Ressursbegrensninger**:
>
> - **Bruksbegrensninger**: Detaljnivået på de ulike data tilsier bruk innenfor kartmålestokken: 1:50.000 - 1:2.000.000
>
> **Juridiske begrensninger**:
>
> - **Tilgangsbegrensninger**: Åpne data
> - **Bruksbegrensninger**: Lisens
> - **Lisens**: Norsk lisens for offentlige data (NLOD)
> - **Lisenslenke**: <http://data.norge.no/nlod/no/1.0>
>
> **Sikkerhetsbegrensninger**:
>
> - **Klassifisering**: Ugradert

### Formål

Biotopdata er en viktig kunnskap, og er svært interessant for vurdering av sårbarhet, artsrikhet og unikhet i et område. Dette er viktig informasjon ved utforming av forvaltningsplaner og annen rådgivning knyttet til bruk av havet.

### Bruksområde

Artene som lever på havbunnen er ikke jevnt fordelt, men opptrer flekkvis knyttet til ulike miljø og bunntyper, eller naturtyper. Denne fordelingen er viktig å kjenne til for å kunne forvalte havbunnen på en mest mulig bærekraftig måte. Kartene benyttes ved utforming av forvaltningsplaner og til annen rådgivning knyttet til bruk av havet.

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
- **Resultat**: 88

## Datafangst og produksjon

Mareano bruker multivariat statistikk og romlig modellering for klassifikasjon, modellering og predikert utbredelse av biotopene. Basert på kvantitative videoobservasjoner av havbunnsfauna ved hjelp av TWINSPAN analyse ble 43 biotoper identifisert i området. Disse er representert som punktdata klassifisert etter biotop i medfølgende punktkartet. Geologiske, morfologiske og oseanografiske variabler er brukt som prediktorvariabler til å modellere og predikere de ulike biotopenes romlige utstrekning ved hjelp av en Random Forest modell som kobler sammen punktobservasjoner og prediktorvariabler.

## Vedlikehold

**Vedlikeholdsfrekvens**: Ikke planlagt

**Status**: Fullført

## Presentasjon

**navn**: Tegneregler

**Lenke**:
<https://register.geonorge.no/tegneregler/generelle-marine-biotoper>

## Leveranse

| Tjeneste | Endepunkt | Type | Format | Leveranseenheter |
| --- | --- | --- | --- | --- |
| WMS-tjeneste | [Lenke](https://geo.ngu.no/mapserver/MarinNaturtyperWMS2?REQUEST=GetCapabilities&SERVICE=WMS) | OGC:WMS | PNG | regional inndeling |
| Geonorge nedlastning | [Lenke](https://nedlasting.ngu.no/api/capabilities/6121ce08-156f-480a-a6e4-d1f664d6ab00) | GEONORGE:DOWNLOAD | GeoTIFF | fylkesvis |
| Atom Feed | [Lenke](https://nedlasting.ngu.no/api/atom/6121ce08-156f-480a-a6e4-d1f664d6ab00) | W3C:AtomFeed | GeoTIFF | regional inndeling |
| Marine naturtyper WMS | [Lenke](https://geo.ngu.no/mapserver/MarinNaturtyperWMS2?request=GetCapabilities&service=WMS) | WMS-tjeneste | image/png |  |

## Metadata

**Metadatastandard**: ISO19115

**Metadatastandardversjon**: 2003

**Metadatadato**: 15.12.2026

**språk**: nor

**Kontakt**:

- **Organisasjon**: Norges geologiske undersøkelse
- **Kontaktperson**: Janne Grete Wesche
- **Logo**: <https://register.geonorge.no/data/organizations/970188290_NGU_hovedlogo_svart.svg> thumbnail.png
- **Epost**: metadataansvarlig@ngu.no
- **rolle**: pointOfContact

**Metadataidentifikator**:

- **Utsteder**: Geonorge
- **kode**: 6121ce08-156f-480a-a6e4-d1f664d6ab00
- **koderom**: <https://kartkatalog.geonorge.no/metadata/>
- **Metadatalenke**: <https://kartkatalog.geonorge.no/metadata/6121ce08-156f-480a-a6e4-d1f664d6ab00>

## Tilleggsinformasjon

Biotopkartet dekker også noen områder som ble kartlagt i 2020 men så langt er ikke videoobservasjoner fra 2020 inkludert i modelleringen. Tolkningsgrunnlaget for disse data er detaljerte digitale dybdedata, geologiske tolkninger av havbunnssedimenter, distribusjon av marine arter og en rekke hydrologiske parametre.

- **Hjelp:** [https://mareano.no/en/topics/habitats/general-biotope-map/mareano-general-biotopes--2022-update-technical-summary](https://mareano.no/en/topics/habitats/general-biotope-map/mareano-general-biotopes--2022-update-technical-summary)
- **Produktark:** [https://register.geonorge.no/produktark/generelle-marine-biotoper](https://register.geonorge.no/produktark/generelle-marine-biotoper)
- **Produktside:** [https://www.mareano.no/tema/bunnhabitater/generelle-biotoper](https://www.mareano.no/tema/bunnhabitater/generelle-biotoper)
