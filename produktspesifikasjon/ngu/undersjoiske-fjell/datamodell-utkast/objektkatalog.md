### Datamodell

**Kilde:** [JSON Schema](inputs/undersjoiske-fjell/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### Fjelltopp

Toppen av et undersjøisk fjell.<br /><br />UTKAST: forslag laget fra tjenesten og metadata. Må kontrolleres av fagperson.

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
      <td>Fjelltoppens posisjon.</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr>
      <td>fjell<wbr />ID</td>
      <td>Identifikasjon, kobler toppen til fjellflaten.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>høyde</td>
      <td>Høyde over omkringliggende havbunn i meter.</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>dybde</td>
      <td>Dybde til toppen i meter.</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>omkringliggende<wbr />Terreng</td>
      <td>Beskrivelse av terrenget rundt (for eksempel kontinentalsokkel, skråning, dyphav).</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>sjøfjell</td>
      <td>Sann hvis høyden er over 1000 meter.</td>
      <td>Boolean</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### UndersjøiskFjell

Avgrensning av forhøyet terreng i målestokk 1:2 000 000.<br /><br />UTKAST: forslag laget fra tjenesten og metadata. Må kontrolleres av fagperson.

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
      <td>Fjellets utstrekning.</td>
      <td>Flate</td>
      <td>1</td>
    </tr>
    <tr>
      <td>fjell<wbr />ID</td>
      <td>Identifikasjon.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>areal</td>
      <td>Areal i km².</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>form</td>
      <td>Beskrivelse av formen.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>
