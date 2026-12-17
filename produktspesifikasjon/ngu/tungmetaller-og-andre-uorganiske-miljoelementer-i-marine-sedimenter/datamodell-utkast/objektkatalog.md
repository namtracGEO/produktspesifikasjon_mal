### Datamodell

**Kilde:** [JSON Schema](inputs/tungmetaller-og-andre-uorganiske-miljoelementer-i-marine-sedimenter/datamodell-utkast.feature_types.json)





<a href="datamodell-utkast_feature_catalogue.png" title="Klikk for stor visning"><img src="datamodell-utkast_feature_catalogue.png" alt="Datamodell Datamodell (utkast)" style="max-width: 100%; height: auto;" /></a>

#### Sedimentanalyse

Analyse av organiske miljøgifter i en sedimentprøve.<br /><br />UTKAST: forslag laget fra metadata. Må kontrolleres av fagperson.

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
      <td>prøvenummer</td>
      <td>Prøvens identifikasjon.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>dybde<wbr />IKjerne</td>
      <td>Dybde i kjernen (cm) prøven er tatt fra.</td>
      <td>Real</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>parameter</td>
      <td>Analysert stoff (organiske miljøgifter). Kodeliste må fylles inn.</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>verdi</td>
      <td>Målt verdi.</td>
      <td>Real</td>
      <td>1</td>
    </tr>
    <tr>
      <td>enhet</td>
      <td>Enhet for verdien (for eksempel mg/kg tørrvekt).</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>analysemetode</td>
      <td>Analysemetode.</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>
