### Datamodell

**Kilde:** [JSON Schema](inputs/bentisk-sekundaerproduksjon-produksjonsdata-bomtral/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### BentiskSekundærproduksjon

Modellert årlig sekundærproduksjon fra bomtrål. NB: SOSI-PS «Bentisk sekundærproduksjon (produksjonsdata)» er sendt inn i registeret med egen UML-modell. Datasettet er et rutenett (raster). Hver rute har én verdi.<br /><br />UTKAST: forslag laget fra metadata. Må kontrolleres av fagperson.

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
      <td>Rutenettet med cellestørrelse og utstrekning. Cellestørrelse må fylles inn.</td>
      <td>Rutenett</td>
      <td>1</td>
    </tr>
    <tr>
      <td>produksjon</td>
      <td>kJ/m²/år.</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>med<wbr />Kolonidannende<wbr />Dyr</td>
      <td>Sann hvis kolonidannende dyr er med.</td>
      <td>Boolean</td>
      <td>1</td>
    </tr>
    <tr>
      <td>modellversjon</td>
      <td>Modellkjøring eller versjon.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>
