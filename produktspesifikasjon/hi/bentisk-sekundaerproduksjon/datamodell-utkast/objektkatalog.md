### Datamodell

**Kilde:** [JSON Schema](inputs/bentisk_sekundaerproduksjon/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### BentiskSekundærproduksjon

Modellert årlig sekundærproduksjon hos bunndyr. NB: Det finnes en SOSI-produktspesifikasjon (Sendt inn) for «Bentisk sekundærproduksjon (produksjonsdata) grabb» med egen UML-modell i objektkatalogen – den bør brukes i stedet når den er godkjent. Datasettet er et rutenett (raster). Hver rute har én verdi.<br /><br />UTKAST: forslag laget fra tjenesten og metadata. Må kontrolleres av fagperson.

Egenskaper

<table class="feature-attribute-table">
  <thead>
    <tr>
      <th>Egenskap</th>
      <th>Beskrivelse</th>
      <th>Type</th>
      <th>Multiplisitet</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>rutenett</td>
      <td>Rutenettet (rasteret) med cellestørrelse og utstrekning. Cellestørrelse må fylles inn.</td>
      <td>Rutenett</td>
      <td>1</td>
    </tr>
    <tr>
      <td>produksjon</td>
      <td>Modellert årlig produksjon i kilojoule per kvadratmeter per år (kJ/m²/år).</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>redskap</td>
      <td>Innsamlingsredskap modellen bygger på.</td>
      <td><a href="#kodeliste-characterstring">Character<wbr />String</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>med<wbr />Kolonidannende<wbr />Dyr</td>
      <td>Sann hvis kolonidannende dyr er tatt med i beregningen.</td>
      <td>Boolean</td>
      <td>1</td>
    </tr>
    <tr>
      <td>modellversjon</td>
      <td>Hvilken modellkjøring eller versjon rutenettet kommer fra.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

### Kodelister

#### <a id="kodeliste-characterstring"></a>«CodeList» CharacterString

**Definisjon:** Kodeliste (utkast) – fagperson må bekrefte verdiene.

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>grabb</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>bomtrål</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>
