### Datamodell

**Kilde:** [JSON Schema](inputs/biomangfold-arter-ti-pa-topp-pr-stasjon/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### TiPåToppStasjon

Stasjon med de ti mest dominerende artene per redskap, vist som kumulativ antall individ og kumulativ våtvekt i prosent.<br /><br />UTKAST: forslag laget fra tjenesten og metadata. Må kontrolleres av fagperson.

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
      <td>posisjon</td>
      <td>Stasjonens posisjon.</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr>
      <td>cruise_<wbr />no</td>
      <td>Toktnummer.</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>refstation</td>
      <td>Referansestasjon (stasjonsnummer).</td>
      <td>Integer</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Latitude</td>
      <td>Breddegrad i desimalgrader.</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Longitude</td>
      <td>Lengdegrad i desimalgrader.</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>POINT_<wbr />X</td>
      <td>X-koordinat (projisert). Koordinatsystem må oppgis.</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>POINT_<wbr />Y</td>
      <td>Y-koordinat (projisert). Koordinatsystem må oppgis.</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>redskap</td>
      <td>Redskapet listen gjelder for.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>faktaark</td>
      <td>Lenke til den klikkbare pdf-filen for stasjonen.</td>
      <td>URI</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>
