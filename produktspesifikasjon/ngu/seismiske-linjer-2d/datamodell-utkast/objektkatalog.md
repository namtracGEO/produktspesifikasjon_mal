### Datamodell

**Kilde:** [JSON Schema](inputs/seismiske-linjer-2d/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### SeismiskLinje

Linje der det er samlet inn 2D-seismikk eller sedimentekkolodddata.<br /><br />UTKAST: forslag laget fra tjenesten og metadata. Må kontrolleres av fagperson.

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
      <td>Linjen som er målt.</td>
      <td>Kurve</td>
      <td>1</td>
    </tr>
    <tr>
      <td>linjenavn</td>
      <td>Navn eller nummer på linjen.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>tokt</td>
      <td>Tokt eller prosjekt.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>år</td>
      <td>Innsamlingsår.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>utstyr</td>
      <td>Kilde/instrument.</td>
      <td><a href="#kodeliste-characterstring">Character<wbr />String</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>institusjon</td>
      <td>Hvem som samlet inn (NGU, Mareano, IKU m.fl.).</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>digitalt</td>
      <td>Sann hvis dataene finnes digitalt.</td>
      <td>Boolean</td>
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
      <td>sparker</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>boomer</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>luftkanon</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>sedimentekkolodd</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>annet</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>
