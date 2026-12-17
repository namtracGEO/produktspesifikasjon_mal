### Datamodell

**Kilde:** [JSON Schema](inputs/sedimentobservasjoner-video/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### Videolinje

Linje med videoopptak fra havbunnen, gjort med sleperigg eller miniubåt (ROV).<br /><br />UTKAST: forslag laget fra tjenesten og metadata. Må kontrolleres av fagperson.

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
      <td>Linjen opptaket følger.</td>
      <td>Kurve</td>
      <td>1</td>
    </tr>
    <tr>
      <td>linje<wbr />ID</td>
      <td>Identifikasjon av videolinjen.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>metode</td>
      <td>Utstyr brukt.</td>
      <td><a href="#kodeliste-characterstring">Character<wbr />String</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>tokt</td>
      <td>Tokt eller prosjekt.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dato</td>
      <td>Dato for opptaket.</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>eier</td>
      <td>Hvem som eier dataene (NGU eller ekstern).</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

### Kodelister

#### <a id="kodeliste-characterstring"></a>«CodeList» CharacterString

**Definisjon:** Kodeliste (utkast) – fagperson må bekrefte verdiene.

Koder

<table class="code-list-table">
  <thead>
    <tr>
      <th>Kodenavn:</th>
      <th>Definisjon:</th>
      <th>Kodeverdi:</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>sleperigg</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>ROV</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>
