### Datamodell

**Kilde:** [JSON Schema](inputs/artsmangfold-svampobservasjoner-per-videotransekt/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### Videolinje

Artsmangfold – Svampobservasjoner per videotransekt.<br /><br />UTKAST: forslag laget fra metadata. Må kontrolleres av fagperson.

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
      <td>senterlinje</td>
      <td>Linjen.</td>
      <td>Kurve</td>
      <td>1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>Unik identifikasjon av objektet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>Når dataene ble samlet inn.</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tokt</td>
      <td>Tokt eller prosjekt.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>redskap</td>
      <td>Redskap eller rigg.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>art</td>
      <td>Art eller bunntype observert (hvis relevant).</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>
