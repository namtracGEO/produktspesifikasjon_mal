### Datamodell

**Kilde:** [JSON Schema](inputs/marine-sedimentasjonsmiljo-detaljert/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### Sedimentasjonsmiljø

Marine sedimentasjonsmiljø, detaljert: flater som viser om bunnen er preget av erosjon, transport eller avsetning.<br /><br />UTKAST: forslag laget fra metadata. Må kontrolleres av fagperson.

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
      <td>Flaten.</td>
      <td>Flate</td>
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
      <td>sedimentasjonsmiljø</td>
      <td>Bør bruke SOSI-kodelisten «Sedimentasjonsmiljø» (Geologi – Løsmasse i register.geonorge.no/sosi-kodelister). Verdiene er ikke hentet inn ennå.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
  </tbody>
</table>
