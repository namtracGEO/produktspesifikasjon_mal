### Datamodell

**Kilde:** [JSON Schema](inputs/sarbare-marine-biotoper-modellert-utbredelse-umbellula-bestander/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### ModellertTetthet

Modellert forventet tetthet av Umbellula bestander. NB: Godkjent SOSI-PS «Sårbare marine biotoper – modellert utbredelse» finnes og bør gjenbrukes. Datasettet er et rutenett (raster). Hver rute har én verdi.<br /><br />UTKAST: forslag laget fra metadata. Må kontrolleres av fagperson.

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
      <td>tetthet</td>
      <td>Forventet antall per 100 m² (n/100m²).</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>biotop</td>
      <td>Hvilken sårbar biotop rutenettet gjelder.</td>
      <td>Character<wbr />String</td>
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
