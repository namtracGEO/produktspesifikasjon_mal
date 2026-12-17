### Datamodell

**Kilde:** [JSON Schema](inputs/sedimentasjonsrater-i-havbunnsedimenter-i-nordsjoen-og-skagerrak/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### Sedimentasjonsrate

Modellert sedimentasjonsrate i de øverste 10 cm av havbunnsedimentene. Datasettet er et rutenett (raster). Hver rute har én verdi.<br /><br />UTKAST: forslag laget fra tjenesten og metadata. Må kontrolleres av fagperson.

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
      <td>sedimentasjonsrate</td>
      <td>Sedimentasjonsrate (enhet må fylles inn, for eksempel g/cm²/år eller mm/år).</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>usikkerhet</td>
      <td>Usikkerhet i estimert rate (samme enhet).</td>
      <td>Real</td>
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
