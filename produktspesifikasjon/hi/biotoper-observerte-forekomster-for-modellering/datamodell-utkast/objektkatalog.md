### Datamodell

**Kilde:** [JSON Schema](inputs/biotoper-observerte-forekomster-for-modellering/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### ObservertBiotop

Observert forekomst av en biotop fra videotransekt, kvalitetssikret i felt og reanalysert på land. NB: Metadata sier 45 biotoper, men tegnforklaringen i tjenesten har 27 verdier. Fagperson må avklare hele listen.<br /><br />UTKAST: forslag laget fra tjenesten og metadata. Må kontrolleres av fagperson.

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
      <td>Observasjonens posisjon.</td>
      <td>Punkt</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Samp<wbr />ID</td>
      <td>Identifikasjon av prøven/videosekvensen.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Biotope</td>
      <td>Biotopen som er observert.</td>
      <td><a href="#kodeliste-characterstring">Character<wbr />String</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Description</td>
      <td>Beskrivelse av biotopen.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>Longitude</td>
      <td>Lengdegrad i desimalgrader.</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Latitude</td>
      <td>Breddegrad i desimalgrader.</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Depth</td>
      <td>Dybde i meter.</td>
      <td>Integer</td>
      <td>1</td>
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
      <td>Dyphavsrørormsamfunn</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Fjærformet rovsvampsamfunn</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Muddersjørose samfunn</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Brunpølsesamfunn</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Gravende anemoner og stilksvamp samfunn</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Sylindersjørosehage</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Spredte rovsvamper</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Eggsvamphage</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Begerkorallhage</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Korallrev</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Sjøtannormbunn</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Skorpesvampteppe forekomst</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Svampskog</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Bunn med spredte hardbunnssvamper</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Vorteanemoner og skorpesvamptepper</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Huletangloppebunn</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Blomkålkorallhage</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Vorteanemoner og blomkålkoraller</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ostursvamphage</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Kalkskorpeteppe</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Rørormsamfunn</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Sjøfjærsamfunn</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Smårørormsamfunn</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Sjøliljehage</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Lampeskjermsvamphage</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Ankersvamphage</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>Spredte krypende bunndyr</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>
