### Datamodell

**Kilde:** [JSON Schema](inputs/sedimentobservasjoner-bilder/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### Sedimentbilde

Lokalitet med bilde av prøvemateriale eller av havbunnen.<br /><br />UTKAST: forslag laget fra tjenesten og metadata. Må kontrolleres av fagperson.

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
      <td>Hvor bildet er tatt.</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr>
      <td>bilde<wbr />ID</td>
      <td>Identifikasjon av bildet.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>bildetype</td>
      <td>Hva bildet viser.</td>
      <td><a href="#kodeliste-characterstring">Character<wbr />String</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>stasjon</td>
      <td>Stasjon eller prøvenummer.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>tokt</td>
      <td>Tokt eller prosjekt.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dato</td>
      <td>Dato for bildet.</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dybde</td>
      <td>Dybde i meter.</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>institusjon</td>
      <td>Hvem som har samlet inn.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>bildelenke</td>
      <td>Lenke til bildet.</td>
      <td>URI</td>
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
      <td>prøvemateriale</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>havbunn</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>
