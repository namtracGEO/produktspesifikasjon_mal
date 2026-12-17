### Datamodell

**Kilde:** [JSON Schema](inputs/mareanoprover-artsmangfold-individer-og-biomasse/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### Stasjon

Mareanoprøver - Artsmangfold, individer og biomasse.<br /><br />UTKAST: forslag laget fra metadata. Må kontrolleres av fagperson.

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
      <td>stasjonsnummer</td>
      <td>Stasjonsnummer.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>redskap</td>
      <td>Redskap.</td>
      <td><a href="#kodeliste-characterstring">Character<wbr />String</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dybde</td>
      <td>Dybde i meter.</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>art</td>
      <td>Art (vitenskapelig navn, helst med AphiaID).</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>antall<wbr />Individer</td>
      <td>Antall individer.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>biomasse</td>
      <td>Våtvekt i gram.</td>
      <td>Real</td>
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
      <td>grabb</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>bomtrål</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>slede</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>boxcorer</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>multicorer</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>video</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>
