### Datamodell

**Kilde:** [JSON Schema](inputs/biotoper-video-observasjoner-for-klassifisering/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### Fellesegenskaper (abstrakt)

abstrakt objekttype som bærer sentrale egenskaper som er anbefalt for bruk i produktspesifikasjoner. Merknad: Disse egenskapene skal derfor ikke modelleres inn i fagområdemodeller.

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
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt Merknad FKB: Unik identifikasjon av et objekt, ivaretas av den ansvarlige produsent/forvalter, og som kan benyttes av eksterne applikasjoner som referanse til objektet. Den unike identifikatoren er unik for kartobjektet og skal ikke endres i kartobjektets levetid. Dette må ikke forveksles med en tematisk identifikator (for eksempel bygningsnummer) som unikt identifiserer et objekt i virkeligheten. En bygning med samme bygningsnummer vil kunne representeres i mange kartprodukter der det finnes en unik identifikasjon i hver av dem. For FKB benyttes UUID (Universally unique identifier) som lokalId. Dette innebærer at lokalId alene alltid vil være unik. Likevel skal alltid navnerom også angis. Navnerom angir FKB-datasettet.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator av et objekt Merknad: Det er dataleverendørens ansvar å sørge for at den lokale identifikatoren er unik innenfor navnerommet. For FKB-data benyttes UUID som lokalId.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til et objekt, anbefales å være en http-URI Eksempel: <a href="http://data.geonorge.no/SentraltStedsnavnsregister/1.0">http://data.geonorge.no/SentraltStedsnavnsregister/1.0</a> Merknad : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og må være registrert i data.geonorge.no eller data.norge.no</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans)</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget Merknad: I mange tilfeller er denne forskjellig fra Oppdateringsdato, da registrerte endringer kan bufres i en kortere eller lengre periode før disse legges inn i databasen. Ved førstegangsregistrering settes Datafangstdato lik førsteDatafangstdato.</td>
      <td>Date</td>
      <td>1</td>
    </tr>
    <tr>
      <td>gyldig<wbr />Fra</td>
      <td>dato for når objektet er gyldig fra</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gyldig<wbr />Til</td>
      <td>dato for når objektet ikke lenger er gyldig</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### VideoobservasjonBiotop

Videoobservasjon brukt til å klassifisere generelle biotoper i Barentshavet. Metadata sier 27 biotoper; kodelisten er hentet fra tegnforklaringen til «observerte forekomster» og må sjekkes.<br /><br />UTKAST: forslag laget fra tjenesten og metadata. Må kontrolleres av fagperson.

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
      <td>GM_<wbr />Point</td>
      <td>1</td>
    </tr>
    <tr>
      <td>videolinje</td>
      <td>Identifikasjon av videolinjen/stasjonen.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>biotop</td>
      <td>Biotopen som er klassifisert.</td>
      <td><a href="#kodeliste-characterstring">Character<wbr />String</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>dybde</td>
      <td>Dybde i meter.</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>toktnummer</td>
      <td>Toktet observasjonen ble gjort på.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra Fellesegenskaper</th>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av et objekt Merknad FKB: Unik identifikasjon av et objekt, ivaretas av den ansvarlige produsent/forvalter, og som kan benyttes av eksterne applikasjoner som referanse til objektet. Den unike identifikatoren er unik for kartobjektet og skal ikke endres i kartobjektets levetid. Dette må ikke forveksles med en tematisk identifikator (for eksempel bygningsnummer) som unikt identifiserer et objekt i virkeligheten. En bygning med samme bygningsnummer vil kunne representeres i mange kartprodukter der det finnes en unik identifikasjon i hver av dem. For FKB benyttes UUID (Universally unique identifier) som lokalId. Dette innebærer at lokalId alene alltid vil være unik. Likevel skal alltid navnerom også angis. Navnerom angir FKB-datasettet.</td>
      <td>Identifikasjon<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- lokal<wbr />Id</td>
      <td>lokal identifikator av et objekt Merknad: Det er dataleverendørens ansvar å sørge for at den lokale identifikatoren er unik innenfor navnerommet. For FKB-data benyttes UUID som lokalId.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navnerom</td>
      <td>navnerom som unikt identifiserer datakilden til et objekt, anbefales å være en http-URI Eksempel: <a href="http://data.geonorge.no/SentraltStedsnavnsregister/1.0">http://data.geonorge.no/SentraltStedsnavnsregister/1.0</a> Merknad : Verdien for nanverom vil eies av den dataprodusent som har ansvar for de unike identifikatorene og må være registrert i data.geonorge.no eller data.norge.no</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- versjon<wbr />Id</td>
      <td>identifikasjon av en spesiell versjon av et geografisk objekt (instans)</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget Merknad: I mange tilfeller er denne forskjellig fra Oppdateringsdato, da registrerte endringer kan bufres i en kortere eller lengre periode før disse legges inn i databasen. Ved førstegangsregistrering settes Datafangstdato lik førsteDatafangstdato.</td>
      <td>Date</td>
      <td>1</td>
    </tr>
    <tr>
      <td>gyldig<wbr />Fra</td>
      <td>dato for når objektet er gyldig fra</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gyldig<wbr />Til</td>
      <td>dato for når objektet ikke lenger er gyldig</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
Fellesegenskaper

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
