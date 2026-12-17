### Datamodell

**Kilde:** [JSON Schema](inputs/sannsynlige-forekomster-av-korallrev-omriss/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### SannsynligKorallrev

Omriss av sannsynlig korallrev funnet ved automatisk klassifisering av høyoppløselige dybdedata.<br /><br />UTKAST: forslag laget fra tjenesten og metadata. Må kontrolleres av fagperson.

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
      <td>område</td>
      <td>Omrisset av forekomsten.</td>
      <td>Flate</td>
      <td>1</td>
    </tr>
    <tr>
      <td>forekomst<wbr />ID</td>
      <td>Identifikasjon av forekomsten.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>klassifiseringsdato</td>
      <td>Når klassifiseringen ble gjort.</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dybdedatagrunnlag</td>
      <td>Hvilke dybdedata klassifiseringen bygger på.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>
