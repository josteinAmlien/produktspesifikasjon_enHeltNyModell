### Datamodell

**Kilde:** [JSON Schema](inputs/befolkning-pa-grunnkretsniva/grunnkretser-2026.feature_types.json)





<a href="grunnkretser-2026_feature_catalogue.png" title="Klikk for stor visning"><img src="grunnkretser-2026_feature_catalogue.png" alt="Datamodell Grunnkretser-2026" style="max-width: 100%; height: auto;" /></a>

#### Grunnkrets

den minste geografiske enhet det blir beregnet statistikk på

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
      <td>flategeometri</td>
      <td>GM_<wbr />Multi<wbr />Surface</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>grunnkrets<wbr />Id</td>
      <td>navn og nummer som identifiserer grunnkretsen</td>
      <td>Område<wbr />Id<br />(datatype)</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- nummer</td>
      <td>numerisk streng på 8 siffer, som entydig identifiserer området</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navn</td>
      <td>offisielt navn på området</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kommunenummer</td>
      <td>identifikasjon av hvilken kommune grunnkretsen tilhører</td>
      <td><a href="#kodeliste-kommunenummer">Kommunenummer</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra SOSIObjekt</th>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>dato for uttak fra en database</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av dataobjektet</td>
      <td>Identifikasjon</td>
      <td>1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>tidspunkt for siste endring på objektet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gyldig<wbr />Til</td>
      <td>Tidspunktet når fenomenet opphørte å eksistere</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gyldig<wbr />Fra</td>
      <td>Tidspunktet når fenomenet oppsto</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
SOSIObjekt

**Assosiasjoner**
Delområde – rolle: delområde – kardinalitet: 0..1
Grense – rolle: avgrensesAv – kardinalitet: 0..*

#### Delområde

statistisk mellomnivå mellom grunnkrets og kommune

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
      <td>flategeometri</td>
      <td>GM_<wbr />Multi<wbr />Surface</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>delområde<wbr />Id</td>
      <td>nummer og navn som identifiserer delområdet</td>
      <td>Område<wbr />Id<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nummer</td>
      <td>numerisk streng på 8 siffer, som entydig identifiserer området</td>
      <td>Character<wbr />String</td>
      <td>1</td>
    </tr>
    <tr>
      <td>- navn</td>
      <td>offisielt navn på området</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>kommunenummer</td>
      <td>identifikasjon av kommunen som delområdet tilhører</td>
      <td><a href="#kodeliste-kommunenummer">Kommunenummer</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra SOSIObjekt</th>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>dato for uttak fra en database</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av dataobjektet</td>
      <td>Identifikasjon</td>
      <td>1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>tidspunkt for siste endring på objektet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gyldig<wbr />Til</td>
      <td>Tidspunktet når fenomenet opphørte å eksistere</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gyldig<wbr />Fra</td>
      <td>Tidspunktet når fenomenet oppsto</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
SOSIObjekt

**Assosiasjoner**
Grunnkrets – rolle: grunnkrets – kardinalitet: 0..*
Grense – rolle: avgrensesAv – kardinalitet: 0..*

#### SOSIObjekt (abstrakt)

Kan ikke bruke definisjonen fra SOSI Del 1 direkte.<br />Verktøyet tillater ikke å kalle objekttypen for SOSI_Objekt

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
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>dato for uttak fra en database</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av dataobjektet</td>
      <td>Identifikasjon</td>
      <td>1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>tidspunkt for siste endring på objektet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gyldig<wbr />Til</td>
      <td>Tidspunktet når fenomenet opphørte å eksistere</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gyldig<wbr />Fra</td>
      <td>Tidspunktet når fenomenet oppsto</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

#### Grense

avgrensingslinje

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
      <td>kvalitet</td>
      <td>stedfestingens kvalitet</td>
      <td>Posisjonskvalitet<br />(datatype)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- målemetode</td>
      <td>metode for måling i grunnriss</td>
      <td><a href="#kodeliste-målemetode">Målemetode</a><br />(kodeliste)</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>- nøyaktighet</td>
      <td>linjas tverravvik i cm</td>
      <td>Integer</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>grenselinje</td>
      <td>linjegeometri</td>
      <td>GM_<wbr />Curve</td>
      <td>1</td>
    </tr>
    <tr>
      <td>avgrensningstype</td>
      <td>type avgrensingslinje</td>
      <td><a href="#kodeliste-avgrensningstype">Avgrensningstype</a><br />(kodeliste)</td>
      <td>1</td>
    </tr>
    <tr class="inherited-from">
      <th colspan="4" scope="rowgroup">Arvet fra SOSIObjekt</th>
    </tr>
    <tr>
      <td>datafangstdato</td>
      <td>dato når objektet siste gang ble registrert/observert/målt i terrenget</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>datauttaksdato</td>
      <td>dato for uttak fra en database</td>
      <td>Date<wbr />Time</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>opphav</td>
      <td>referanse til opphavsmaterialet, kildematerialet, organisasjons/publiseringskilde</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>identifikasjon</td>
      <td>unik identifikasjon av dataobjektet</td>
      <td>Identifikasjon</td>
      <td>1</td>
    </tr>
    <tr>
      <td>oppdateringsdato</td>
      <td>tidspunkt for siste endring på objektet</td>
      <td>Character<wbr />String</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gyldig<wbr />Til</td>
      <td>Tidspunktet når fenomenet opphørte å eksistere</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
    <tr>
      <td>gyldig<wbr />Fra</td>
      <td>Tidspunktet når fenomenet oppsto</td>
      <td>Date</td>
      <td>0..1</td>
    </tr>
  </tbody>
</table>

Relasjoner

**Arv**
SOSIObjekt

### Kodelister

#### <a id="kodeliste-kommunenummer"></a>«CodeList» Kommunenummer

**Definisjon:** Nummerering av kommuner i henhold til SSB sin offisielle liste Merknad: Inneholder fremtidige, gyldige og utgåtte kommunenummer. Det presiseres at kommune alltid skal ha 4 sifre, dvs. eventuelt med ledende null. Kommune benyttes for kopling mot en rekke andre registre som også benytter 4 sifre.

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/inndelinger/inndelingsbase/kommunenummer">https://register.geonorge.no/sosi-kodelister/inndelinger/inndelingsbase/kommunenummer</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-målemetode"></a>«CodeList» Målemetode

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>true</td>
    </tr>
    <tr>
      <th scope="row">codeList</th>
      <td><a href="https://register.geonorge.no/sosi-kodelister/generelle-konsepter/4.5/målemetodekode">https://register.geonorge.no/sosi-kodelister/generelle-konsepter/4.5/målemetodekode</a></td>
    </tr>
  </tbody>
</table>

#### <a id="kodeliste-avgrensningstype"></a>«CodeList» Avgrensningstype

Profilparametre i tagged values

<table class="feature-attribute-table">
  <colgroup>
    <col style="width: 35%;" />
    <col style="width: 65%;" />
  </colgroup>
  <tbody>
    <tr>
      <th scope="row">asDictionary</th>
      <td>false</td>
    </tr>
  </tbody>
</table>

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
      <td>kommunegresne</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>
