### Datamodell

**Kilde:** [JSON Schema](inputs/akkumulasjonsrater-for-organisk-karbon-i-havbunnsedimenter-i-nordsjoen-og-skager/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### AkkumulasjonsrateOrganiskKarbon

Modellert akkumulasjonsrate for organisk karbon i havbunnsedimentene. NB: SOSI-PS for datasettet finnes i registeret (NGU). Datasettet er et rutenett (raster). Hver rute har én verdi.<br /><br />UTKAST: forslag laget fra metadata. Må kontrolleres av fagperson.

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
      <td>akkumulasjonsrate</td>
      <td>Gram karbon per kvadratmeter per år (enhet må bekreftes).</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>usikkerhet</td>
      <td>Usikkerhet i estimatet.</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>modellversjon</td>
      <td>Modellkjøring eller versjon.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>
