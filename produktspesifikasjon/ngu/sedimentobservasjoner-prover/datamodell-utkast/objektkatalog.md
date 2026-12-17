### Datamodell

**Kilde:** [JSON Schema](inputs/sedimentobservasjoner-prover/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### Sedimentprøve

Lokalitet på havbunnen undersøkt med sedimentprøvetaking.<br /><br />UTKAST: forslag laget fra tjenesten og metadata. Må kontrolleres av fagperson.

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
      <td>Prøvestedet.</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr>
      <td>prøvenummer</td>
      <td>Identifikasjon av prøven.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>redskap</td>
      <td>Prøvetakingsutstyr.</td>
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
      <td>Dato for prøvetakingen.</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>dybde</td>
      <td>Vanndyp i meter.</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kjernelengde</td>
      <td>Lengde på prøven i cm.</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>institusjon</td>
      <td>Hvem som tok prøven (NGU eller annen institusjon).</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>bunntype</td>
      <td>Kornstørrelse/bunntype. Bør bruke SOSI-kodelisten SedKornstørrelse (Geologi – Løsmasse).</td>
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
      <td>grabb</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>multicorer</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>gravitasjonskjerne</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>stempelkjerne</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>boxcorer</td>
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
