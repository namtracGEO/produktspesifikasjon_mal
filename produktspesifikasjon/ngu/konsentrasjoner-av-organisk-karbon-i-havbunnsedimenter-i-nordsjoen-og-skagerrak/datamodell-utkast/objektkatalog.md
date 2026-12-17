### Datamodell

**Kilde:** [JSON Schema](inputs/konsentrasjoner-av-organisk-karbon-i-havbunnsedimenter-i-nordsjoen-og-skagerrak/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### OrganiskKarbonKonsentrasjon

Modellert konsentrasjon av organisk karbon i de øverste 10 cm av havbunnsedimentene. Datasettet er et rutenett (raster). Hver rute har én verdi.<br /><br />UTKAST: forslag laget fra tjenesten og metadata. Må kontrolleres av fagperson.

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
      <td>konsentrasjon</td>
      <td>Organisk karbon i vektprosent av tørt sediment (enhet må bekreftes).</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>usikkerhet</td>
      <td>Usikkerhet i estimert konsentrasjon (samme enhet). Ligger som eget lag i tjenesten.</td>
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
