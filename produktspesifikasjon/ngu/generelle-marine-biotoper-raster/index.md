---
title: "Generelle marine biotoper (raster)"
updated: "2026-12-17"
organization: "Norges geologiske undersøkelse"
logo: "https://register.geonorge.no/data/organizations/970188290_NGU_hovedlogo_svart.svg thumbnail.png"
---

# Produktspesifikasjon: Generelle marine biotoper (raster)

*Kartet viser predikert fordeling av generelle marine biotoper på norsk kontinentalsokkel. Biotoper er områder der bunndyrsamfunn og fysiske miljøforhold danner særpregede kombinasjoner. Prediksjonene bygger på analyserte videodata, miljøvariabler og tolkede sedimentdata fra områder kartlagt av det nasjonale Mareano-programmet. Dekningen av videodata varierer mellom områdene, og dette er vist i et eget dekningskart. Modelleringen ble utført i 2026. Dataene støtter bærekraftig forvaltning og er levert av Havforskningsinstituttet og Norges geologiske undersøkelse.*

**Nøkkelord:** biotop, naturtype, artsmangfold, Habitater og biotoper, Artsfordeling, Biogeografiske områder, Mareano, Natur, Geologi

**Emnekategorier:** 

**Geografisk utstrekning**:

- **Vest**: 1.0
- **Øst**: 37.0
- **Sør**: 56.0
- **Nord**: 88.0

**Geografisk område**:
Nordsjøen, Norskehavet, Barentshavet

**Tidsmessig utstrekning**:

- **Tidsperiode**:
  - **Fra**: 28.02.2026

## Om spesifikasjonen


> **Denne versjonen av produktspesifikasjonen:** <br>
> **Opprettet dato:** 16.12.2026<br>
> **Endret dato:** 17.12.2026<br>
> **Språk:** nor<br>
> **Kontaktinformasjon:** Norges geologiske undersøkelse, [Margaret.Dolan@ngu.no](mailto:Margaret.Dolan@ngu.no)

## Om produktet


> **Romlig representasjonstype:** Rasterbilde/digital terrengmodell<br>
> **Unik identifikator:** fdee3cc0-afb2-46fc-a492-4b0bb26538de<br>
> **Kontaktinformasjon:** Norges geologiske undersøkelse, [Margaret.Dolan@ngu.no](mailto:Margaret.Dolan@ngu.no)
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
> - **Lisens**: Norsk lisens for offentlige data (NLOD)
> - **Lisenslenke**: <http://data.norge.no/nlod/no/1.0>
>
> **Sikkerhetsbegrensninger**:
>
> - **Klassifisering**: Ugradert

### Formål

Artene som lever på havbunnen er ikke jevnt fordelt, men opptrer flekkvis knyttet til ulike miljø og bunntyper, eller naturtyper. Denne fordelingen er viktig å kjenne til for å kunne forvalte havbunnen på en mest mulig bærekraftig måte.

### Bruksområde

Biotopdata er en viktig kunnskap, og er svært interessant for vurdering av sårbarhet, artsrikhet og unikhet i et område. Kartet benyttes ved utforming av forvaltningsplaner og til annen rådgivning knyttet til bruk av havet.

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

## Datakvalitet

**Nivå**: dataset

**Kvalitetsmål**: Prosentvis dekning i forhold til datasettets utstrekning

- **Målebeskrivelse**: Datasettets faktiske kartlagte areal i forhold til datasettets spesifiserte utstrekning
- **Resultat**: 20

**Kvalitetsmål**: Prosentvis oppfyllelse av FAIR-prinsipper

- **Målebeskrivelse**: Angir fullstendighet i forhold til krav fra FAIR-prinsippene (The FAIR Guiding Principles for scientific data management and stewardship)
- **Resultat**: 58

## Datafangst og produksjon

Mareano bruker multivariat statistikk og romlig modellering for klassifikasjon, modellering og predikert utbredelse av biotopene. Basert på kvantitative videoobservasjoner av havbunnsfauna  ble 27 biotoper identifisert i området. Disse er representert som punktdata klassifisert etter biotop i medfølgende punktkartet. Geologiske, morfologiske og oseanografiske variabler er brukt som prediktorvariabler til å modellere og predikere de ulike biotopenes romlige utstrekning ved hjelp av en Random Forest modell som kobler sammen punktobservasjoner og prediktorvariabler.

## Vedlikehold

**Vedlikeholdsfrekvens**: Årlig

**Status**: Kontinuerlig oppdatert

## Leveranse

| Tjeneste | Endepunkt | Type | Format | Leveranseenheter |
| --- | --- | --- | --- | --- |
| WMS-tjeneste | [Lenke](https://geo.ngu.no/mapserver/MarinNaturtyperWMS2?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetCapabilities) | OGC:WMS | PNG | landsfiler |
| Marine naturtyper WMS | [Lenke](https://geo.ngu.no/mapserver/MarinNaturtyperWMS2?request=GetCapabilities&service=WMS) | WMS-tjeneste | image/png |  |

## Metadata

**Metadatastandard**: ISO19115

**Metadatastandardversjon**: 2003

**Metadatadato**: 16.06.2026

**språk**: nor

**Kontakt**:

- **Organisasjon**: Norges geologiske undersøkelse
- **Kontaktperson**: Aave Lepand
- **Logo**: <https://register.geonorge.no/data/organizations/970188290_NGU_hovedlogo_svart.svg> thumbnail.png
- **Epost**: marinmetadata@ngu.no
- **rolle**: pointOfContact

**Metadataidentifikator**:

- **Utsteder**: Geonorge
- **kode**: fdee3cc0-afb2-46fc-a492-4b0bb26538de
- **koderom**: <https://kartkatalog.geonorge.no/metadata/>
- **Metadatalenke**: <https://kartkatalog.geonorge.no/metadata/fdee3cc0-afb2-46fc-a492-4b0bb26538de>

