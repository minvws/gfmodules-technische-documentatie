---
title: "PRS"
type: "page"
sections:
  - id: wat-de-prs-doet
    title: "Wat de PRS doet"
  - title: "Ontwerp"
    children:
      - id: concept-pseudonimiseringsstromen
        title: "Gebruiksmogelijkheden"
      - id: concept-ontwerpprincipes
        title: "Ontwerpprincipes"
      - id: architectuur
        title: "Architectuur en vertrouwen"
  - id: oauth-token
    title: "OAuth: parameters en scopes"
    children:
      - id: oauth-token-ophalen
        title: "Token ophalen"
  - id: api-overzicht
    title: "API-overzicht"
    children:
      - id: persoonsgegevens-en-context
        title: "Persoonsnummer en context"
      - id: api-omkeerbaar
        title: "Omkeerbaar pseudoniem"
      - id: api-niet-omkeerbaar
        title: "Niet-omkeerbaar pseudoniem"
      - id: api-persoonsnummer
        title: "Persoonsnummer terugleveren"
      - id: jwe-contract
        title: "JWE ontvangen en controleren"
  - id: api-oprf-uitwisseling
    title: "Geblindeerde OPRF-uitwisseling"
    children:
      - id: oprf-uitleg
        title: "OPRF en de drie partijen"
      - id: oprf-flow
        title: "Uitwisseling in vier stappen"
      - id: bsn-afschermen
        title: "1. Persoonsnummer afschermen"
      - id: evaluatie-aanvragen
        title: "2. Evaluatie aanvragen"
      - id: doorsturen-naar-receiver
        title: "3. Doorsturen naar de ontvanger"
      - id: ontsleutelen-unblinden
        title: "4. Ontsleutelen en unblinden"
  - id: receiver-instellen
    title: "Ontvanger en sleutelbeheer"
    children:
      - id: sleutelversies
        title: "Sleutelversies en rotatie"
  - id: saml-exchange
    title: "SAML-exchange in testomgevingen"
  - id: foutafhandeling
    title: "Foutafhandeling"
  - id: service-informatie
    title: "Service-informatie en testroutes"
heading: "👤 PRS — Pseudoniemendienst"
service: prs
---

Op deze pagina lees je hoe je de Pseudoniemendienst gebruikt om persoonsnummers om te zetten naar pseudoniemen.

{{% card %}}

### Wat de PRS doet {#wat-de-prs-doet}

Met de PRS kunnen organisaties over een persoon communiceren zonder onderling het persoonsnummer uit te wisselen. Een pseudoniem is afgeleid van een persoonsnummer en hoort bij een specifieke ontvanger, toepassing en sleutelversie. Voor dezelfde ontvangende organisatie, toepassing en sleutelversie levert hetzelfde persoonsnummer steeds hetzelfde pseudoniem op. Zo kan de ontvanger gegevens over dezelfde persoon met elkaar in verband brengen.

Bij directe pseudonimisering verwerkt de PRS het persoonsnummer tijdelijk in leesbare vorm. Bij een geblindeerde OPRF-uitwisseling blijft het persoonsnummer ook voor de PRS afgeschermd.

{{% /card %}}

{{% card %}}

### Gebruiksmogelijkheden {#concept-pseudonimiseringsstromen}

{{% columns %}}

{{% column %}}

#### [Omkeerbaar pseudoniem](#api-omkeerbaar)

Lever een persoonsnummer aan, of een eerder voor jouw organisatie uitgegeven omkeerbaar pseudoniem. De PRS maakt een deterministisch pseudoniem dat zij later kan terugrekenen. De uitkomst wordt versleuteld voor de ontvanger.

{{% /column %}}

{{% column %}}

#### [Niet-omkeerbaar pseudoniem](#api-niet-omkeerbaar)

Lever een persoonsnummer aan, of een eerder voor jouw organisatie uitgegeven omkeerbaar pseudoniem. De PRS berekent een pseudoniem met een eenrichtingsfunctie en versleutelt de uitkomst voor de ontvanger.

{{% /column %}}

{{% column %}}

#### [Persoonsnummer terugleveren](#api-persoonsnummer)

Een bevoegde organisatie kan een eerder aan haar uitgegeven omkeerbaar pseudoniem laten omzetten naar het oorspronkelijke persoonsnummer, versleuteld voor een bevoegde ontvanger.

{{% /column %}}

{{% column %}}

#### [Geblindeerde OPRF-uitwisseling](#api-oprf-uitwisseling)

De client blindeert het persoonsnummer lokaal. De PRS evalueert de geblindeerde waarde en versleutelt het resultaat voor de ontvanger. De ontvanger ontsleutelt en berekent het pseudoniem lokaal.

{{% /column %}}

{{% column %}}

#### [SAML-exchange voor tests](#saml-exchange)

Een afzonderlijk inschakelbare testkoppeling stuurt JSON door naar een interne SAML-dienst. Deze koppeling retourneert de invoer en voert geen SAML-validatie, ontsleuteling of pseudonimisering uit.

{{% /column %}}

{{% /columns %}}

{{% /card %}}

{{% card %}}

### Ontwerpprincipes {#concept-ontwerpprincipes}

#### Stabiele uitkomsten binnen een context

Dezelfde genormaliseerde invoer levert voor hetzelfde pseudoniemtype, dezelfde ontvanger, hetzelfde domein en dezelfde sleutelversie hetzelfde pseudoniem op. Een andere context levert een andere uitkomst. Zo kunnen systemen of onderzoeken elk hun eigen pseudoniemnamespace gebruiken. Sleutelrotatie verandert de pseudoniemen; plan daarom de [migratie van opgeslagen verwijzingen](#sleutelversies-migreren).

Een domein is een zelfgekozen naam voor de toepassing waarvoor je het pseudoniem gebruikt. Het domein wordt in aanvragen meegegeven als `recipientScope`. De ontvanger registreert de domeinen voor een ontvangstsleutel in het veld `domains` bij het [sleutelbeheer](#receiver-instellen). De OAuth-scope bepaalt welke API-operatie je mag uitvoeren. Spreek de domeinwaarde vooraf af met de ontvanger en gebruik exact dezelfde waarde bij iedere aanvraag.

#### Versleuteling voor de ontvanger

De PRS verpakt directe pseudoniemen, teruggeleverde persoonsnummers en OPRF-evaluaties in een JWE. De geregistreerde publieke RSA-sleutel van de ontvanger bepaalt wie de uitvoer kan lezen. De ontvanger beheert de bijbehorende private key en bewaart die in de eigen omgeving. Deze decryptiesleutel staat los van de PRS-sleutels waarmee pseudoniemen worden berekend.

Versleuteling bewijst niet dat de PRS de uitvoer heeft gemaakt: iedereen met de publieke sleutel van de ontvanger kan een JWE voor die ontvanger maken. De PRS ondertekend eerst de claims en versleutelt daarna het ondertekende JWT. De ontvanger controleert de handtekening met de publieke sleutels die de PRS zonder mTLS publiceert. Zie [Handtekening van de PRS controleren](#jwt-handtekening).

#### Gescheiden berekeningen en opslag

Omkeerbare pseudoniemen gebruiken AES-256-CBC met een deterministische IV uit twee HMAC-SHA256-bewerkingen en een integriteitscontrole bij omkering. AES en HMAC gebruiken afzonderlijke sleutels. Niet-omkeerbare pseudoniemen gebruiken HMAC-SHA256 met eigen sleutelmateriaal. De OPRF-berekening gebruikt een afzonderlijk OPRF-secret.

De PRS slaat geen persoonsnummer-pseudoniemkoppelingen op. De database bevat organisaties, bevoegdheden, publieke ontvangstsleutels en metadata over sleutelversies. Pseudoniemen worden bij een aanvraag opnieuw berekend. De functionele audit-events leggen de operatie en organisatiecontext vast zonder persoonsnummer of pseudoniem.

{{% /card %}}

{{% card %}}

### Architectuur en vertrouwen {#architectuur}

Een aanvraag doorloopt de volgende onderdelen:

| Onderdeel                     | Verantwoordelijkheid                                                                                                                                      |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| OAuth-service                 | Authenticeert de geregistreerde client via mTLS en geeft een access token uit voor de gevraagde organisatie, doelservice en bevoegdheden.                 |
| Toegangsgateway               | Controleert het clientcertificaat en het Bearer-token.                                                                                                    |
| PRS API en pseudoniemservices | Controleren de audience, scope, organisatiebevoegdheden en ontvangstsleutel; valideren directe persoonsnummers en voeren de gekozen pseudonimisering uit. |
| HSM                           | Voert cryptografische operaties uit met het betreffende sleutelmateriaal.                                                                                 |
| PRS-database                  | Bewaart organisatieregistraties, verzoek- en ontvangstbevoegdheden, publieke sleutels met domeinen en sleutelversies met geldigheidsperioden.             |
| Auditlogging                  | Registreert onder meer operatie, handelende organisatie, organisatie namens wie wordt gehandeld, ontvanger en gebruikte sleutelversie.                    |
| Ontvanger                     | Ontsleutelt de JWE, controleert de handtekening van de PRS en de claims en gebruikt het pseudoniem. Bij OPRF voert de ontvanger ook het unblinden uit.    |

Autorisatie kent twee lagen. De OAuth-scope geeft toegang tot de operatie. Daarnaast moet de organisatie namens wie je handelt het betreffende pseudoniemtype mogen aanvragen, en moet de ontvanger dat pseudoniemtype mogen ontvangen. Voor het terugleveren van een persoonsnummer zijn afzonderlijke bevoegdheden voor het aanvragen en ontvangen van persoonsnummers nodig. De PRS controleert eerst de aanvrager en daarna de ontvanger. Sleutelbeheer is altijd beperkt tot de organisatie namens wie de aanvraag wordt gedaan.

{{% /card %}}

{{% anchor id="oauth-token" %}}

{{% card %}}

### OAuth-token voor PRS

Vraag bij de PRS OAuth-service een access token aan met onderstaande parameters.

{{< endpoint method="POST" oauth=true path="/token" >}}

#### Parameters

{{% oauth-parameters %}}

#### Scopes

<div class="oauth-scopes-wrap" tabindex="0" role="region" aria-label="Scopes voor PRS">

| Scope                | Omschrijving                                                |
| -------------------- | ----------------------------------------------------------- |
| `prs:pseudonym`      | Omkeerbare en niet-omkeerbare directe exchanges.            |
| `prs:oprf-pseudonym` | Geblindeerde OPRF-evaluatie.                                |
| `prs:administration` | Eigen publieke ontvangstsleutels en sleutelversies beheren. |
| `prs:saml-pseudonym` | SAML-testkoppeling, indien ingeschakeld.                    |

</div>

Vraag alleen de benodigde scopes aan. Meerdere scopes worden door spaties gescheiden. Een token met een geldige scope vervangt de organisatiebevoegdheden voor aanvragen en ontvangen niet.

{{% /card %}}

{{% card %}}

### Token ophalen {#oauth-token-ophalen}

Vervang `{{% service "oauth.url_placeholder" %}}` door het basisadres van de OAuth-omgeving, inclusief `https://` en een eventuele versieprefix, zonder afsluitende slash. Vul de geregistreerde client-ID, organisatie en target audience in. De voorbeelden vragen een token aan voor de OPRF-operatie.

{{% tabs %}}

{{% tab "cURL" %}}

```bash
curl --fail-with-body -sS -X POST \
  --cert client-cert.pem \
  --key client-key.pem \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "grant_type=client_credentials" \
  --data-urlencode "scope=prs:oprf-pseudonym" \
  --data-urlencode "target_audience={{% service "oauth.target_audience_example" %}}" \
  --data-urlencode "organization_external_id=<oin-aanvrager>" \
  --data-urlencode "client_id=<geregistreerde-client-uuid>" \
  "{{% service "oauth.url_placeholder" %}}{{% service "oauth.base_path" %}}/token"
```

{{% /tab %}}

{{% tab "PHP" %}}

```php
$handle = curl_init('{{% service "oauth.url_placeholder" %}}{{% service "oauth.base_path" %}}/token');
curl_setopt_array($handle, [
    CURLOPT_POST => true,
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_SSLCERT => 'client-cert.pem',
    CURLOPT_SSLKEY => 'client-key.pem',
    CURLOPT_HTTPHEADER => ['Content-Type: application/x-www-form-urlencoded'],
    CURLOPT_POSTFIELDS => http_build_query([
        'grant_type' => 'client_credentials',
        'scope' => 'prs:oprf-pseudonym',
        'target_audience' => '{{% service "oauth.target_audience_example" %}}',
        'organization_external_id' => '<oin-aanvrager>',
        'client_id' => '<geregistreerde-client-uuid>',
    ]),
]);
$body = curl_exec($handle);
$status = curl_getinfo($handle, CURLINFO_HTTP_CODE);
if ($body === false || $status !== 200) {
    throw new RuntimeException('Tokenaanvraag mislukt');
}
$token = json_decode($body, true, 512, JSON_THROW_ON_ERROR)['access_token'];
curl_close($handle);
```

{{% /tab %}}

{{% tab "Python" %}}

```python
import requests

session = requests.Session()
session.cert = ("client-cert.pem", "client-key.pem")
response = session.post(
    "{{% service "oauth.url_placeholder" %}}{{% service "oauth.base_path" %}}/token",
    data={
        "grant_type": "client_credentials",
        "scope": "prs:oprf-pseudonym",
        "target_audience": "{{% service "oauth.target_audience_example" %}}",
        "organization_external_id": "<oin-aanvrager>",
        "client_id": "<geregistreerde-client-uuid>",
    },
    timeout=30,
)
response.raise_for_status()
access_token = response.json()["access_token"]
```

{{% /tab %}}

{{% /tabs %}}

De succesvolle respons is `200 OK` met JSON:

```json
{
  "token_type": "Bearer",
  "access_token": "<jwt-access-token>",
  "scope": "prs:oprf-pseudonym"
}
```

Gebruik `Authorization: Bearer <jwt-access-token>` bij beschermde API-aanroepen. De [algemene OAuth-uitleg](/integration/oauth/#metadata-en-tokenverificatie) beschrijft hoe de infrastructuur het token controleert.

{{% /card %}}

{{% /anchor %}}

{{% card %}}

### API-overzicht {#api-overzicht}

Alle onderstaande paden zijn relatief aan `{{% service "base_path" %}}`. Vul het serveradres inclusief een eventuele versieprefix in als `{{% service "url_placeholder" %}}`. De API-basis-URL in de voorbeelden is `{{% service "url_placeholder" %}}{{% service "base_path" %}}`. Stuur JSON-aanvragen met `Content-Type: application/json`, een Bearer-token met de vereiste scope en het clientcertificaat voor mTLS.

| Methode  | Pad                                 | OAuth-scope          | Succesrespons                                                   |
| -------- | ----------------------------------- | -------------------- | --------------------------------------------------------------- |
| `POST`   | `/exchange/reversible-pseudonym`    | `prs:pseudonym`      | `201`, `application/jwe`: compact JWE-token.                    |
| `POST`   | `/exchange/irreversible-pseudonym`  | `prs:pseudonym`      | `201`, `application/jwe`: compact JWE-token.                    |
| `POST`   | `/exchange/personal-id`             | `prs:pseudonym`      | `201`, `application/jwe`: compact JWE-token met persoonsnummer. |
| `POST`   | `/oprf/eval`                        | `prs:oprf-pseudonym` | `200`, JSON-object met `jwe`.                                   |
| `POST`   | `/administration/keys`              | `prs:administration` | `201`, geregistreerde publieke sleutel.                         |
| `GET`    | `/administration/keys`              | `prs:administration` | `200`, lijst van eigen publieke sleutels.                       |
| `PUT`    | `/administration/keys/{id}`         | `prs:administration` | `200`, bijgewerkte publieke sleutel.                            |
| `DELETE` | `/administration/keys/{id}`         | `prs:administration` | `200`, `{"message":"key deleted"}`.                             |
| `POST`   | `/administration/key-versions`      | `prs:administration` | `201`, nieuwe sleutelversie.                                    |
| `GET`    | `/administration/key-versions`      | `prs:administration` | `200`, lijst van eigen sleutelversies.                          |
| `PUT`    | `/administration/key-versions/{id}` | `prs:administration` | `200`, bijgewerkte sleutelversie.                               |

{{% /card %}}

{{% card %}}

### Persoonsnummer en context {#persoonsgegevens-en-context}

Directe exchanges gebruiken de volgende velden:

| Veld                    | Type             | Betekenis                                                                        |
| ----------------------- | ---------------- | -------------------------------------------------------------------------------- |
| `personalId`            | String of object | `NL:bsn:950000012`, of `{"landCode":"NL","type":"bsn","value":"950000012"}`.     |
| `recipientOrganization` | String           | OIN van de ontvanger met prefix `oin:`, bijvoorbeeld `oin:00000099000000001000`. |
| `recipientScope`        | String           | Afgesproken domein van de ontvanger; 1–100 tekens, zonder `\|`.                  |

Het OIN telt 20 posities: acht cijfers voor de prefix, een hoofdnummer van acht of negen alfanumerieke tekens en respectievelijk vier of drie afsluitende nullen. Geef een OIN altijd als string door, zodat voorloopnullen behouden blijven.

Het persoonsnummertype is `bsn`. De PRS normaliseert de landcode naar hoofdletters, het type naar kleine letters en verwijdert witruimte rondom het nummer. Voor dit type moet het persoonsnummer negen cijfers bevatten en aan de elfproef voldoen. Gebruik het nummer als string om voorloopnullen te behouden. De voorbeelden gebruiken een testwaarde.

De ontvangende organisatie moet geregistreerd zijn, het gevraagde pseudoniemtype mogen ontvangen en een publieke sleutel hebben voor het domein. Voor directe pseudonimisering en OPRF is ook een actieve berekeningssleutelversie nodig. De aanvragende organisatie moet het betreffende type mogen aanvragen.

{{% /card %}}

{{% card %}}

### Omkeerbaar pseudoniem aanvragen {#api-omkeerbaar}

{{< endpoint method="POST" path="/exchange/reversible-pseudonym" >}}

Vereiste OAuth-scope: `prs:pseudonym`. De aanvrager moet omkeerbare pseudoniemen mogen aanvragen en de ontvanger moet omkeerbare pseudoniemen mogen ontvangen.

```bash
curl --fail-with-body -sS -X POST \
  --cert client-cert.pem --key client-key.pem \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/jwe" \
  -d '{
    "personalId": {"landCode":"NL","type":"bsn","value":"950000012"},
    "recipientOrganization": "oin:00000099000000001000",
    "recipientScope": "zorgportaal"
  }' \
  "{{% service "url_placeholder" %}}{{% service "base_path" %}}/exchange/reversible-pseudonym"
```

De respons is `201 Created` met `Content-Type: application/jwe`. De body bevat rechtstreeks het compact geserialiseerde JWE-token. Lees deze respons als tekst. De ontsleutelde payload bevat `subject: "pseudonym:reversible:<waarde>"` en `keyVersion` met de gebruikte, hoogste actieve sleutelversie.

Alleen de PRS kan het omkeerbare pseudoniem terugrekenen. De organisatie voor wie het is uitgegeven kan de ontsleutelde waarde als `reversiblePseudonym` aanbieden voor een nieuw omkeerbaar of niet-omkeerbaar pseudoniem, of voor het [terugleveren van het persoonsnummer](#api-persoonsnummer). De JWE zelf is geen geldige waarde voor dat veld. Bij het aanvragen van een nieuw omkeerbaar pseudoniem geef je, net als bij de niet-omkeerbare operatie, precies één van `personalId` en `reversiblePseudonym` op.

{{% /card %}}

{{% card %}}

### Niet-omkeerbaar pseudoniem aanvragen {#api-niet-omkeerbaar}

{{< endpoint method="POST" path="/exchange/irreversible-pseudonym" >}}

Vereiste OAuth-scope: `prs:pseudonym`. De aanvrager moet niet-omkeerbare pseudoniemen mogen aanvragen en de ontvanger moet niet-omkeerbare pseudoniemen mogen ontvangen. De uitkomst wordt met HMAC-SHA256 berekend; er is geen API-operatie die deze uitkomst terugrekent naar een persoonsnummer.

Lever **precies één** van de velden `personalId` en `reversiblePseudonym` aan, samen met `recipientOrganization` en `recipientScope`.

{{% tabs %}}

{{% tab "Persoonsnummer" %}}

```json
{
  "personalId": "NL:bsn:950000012",
  "recipientOrganization": "oin:00000099000000001000",
  "recipientScope": "zorgportaal"
}
```

{{% /tab %}}

{{% tab "Omkeerbaar pseudoniem" %}}

```json
{
  "reversiblePseudonym": "pseudonym:reversible:<base64url-waarde>",
  "recipientOrganization": "oin:00000099000000001000",
  "recipientScope": "zorgportaal"
}
```

Het prefix `pseudonym:reversible:` is optioneel. De waarde moet zijn uitgegeven voor de organisatie namens wie je de aanvraag doet. De PRS rekent het pseudoniem intern terug en berekent vervolgens de uitkomst voor de nieuwe ontvanger en het opgegeven domein. Het persoonsnummer wordt niet teruggegeven.

{{% /tab %}}

{{% /tabs %}}

Gebruik hetzelfde aanroeppatroon als bij de omkeerbare exchange, met het pad `/exchange/irreversible-pseudonym`. De respons is `201 Created`, `application/jwe`, met het JWE-token rechtstreeks in de body. Na ontsleuteling bevat `subject` de waarde `pseudonym:irreversible:<waarde>`. `keyVersion` identificeert de hoogste actieve sleutelversie. Zijn oudere versies tegelijk actief, dan bevat `extraVersions` hun waarden:

```json
{
  "subject": "pseudonym:irreversible:<waarde-versie-2>",
  "aud": "oin:00000099000000001000",
  "scope": "zorgportaal",
  "version": "1.1",
  "iat": 1792620000,
  "exp": 1792620300,
  "keyVersion": 2,
  "extraVersions": { "1": "<waarde-versie-1>" }
}
```

`extraVersions` ontbreekt bij deze operatie wanneer er geen oudere actieve versies zijn. De waarden in die map bevatten geen `pseudonym:irreversible:`-prefix. Gebruik de oude en nieuwe waarde tijdens een [migratie](#sleutelversies-migreren) om bestaande verwijzingen aan de nieuwe sleutelversie te koppelen.

{{% /card %}}

{{% card %}}

### Persoonsnummer terugleveren {#api-persoonsnummer}

{{< endpoint method="POST" path="/exchange/personal-id" >}}

De PRS levert het oorspronkelijke persoonsnummer versleuteld voor een ontvangende organisatie. Hiervoor gebruik je een omkeerbaar pseudoniem dat is uitgegeven aan de organisatie namens wie je handelt. Niet-omkeerbare pseudoniemen en OPRF-uitkomsten kunnen hiervoor niet worden gebruikt.

De ontvangende organisatie mag een andere organisatie zijn dan de organisatie namens wie je de aanvraag doet.

Vereiste OAuth-scope: `prs:pseudonym`. De aanvragende organisatie moet persoonsnummers mogen aanvragen en de ontvanger moet persoonsnummers mogen ontvangen. De ontvanger moet bovendien een publieke sleutel voor het opgegeven domein (`recipientScope`) hebben.

```bash
curl --fail-with-body -sS -X POST \
  --cert client-cert.pem --key client-key.pem \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/jwe" \
  -d '{
    "reversiblePseudonym": "pseudonym:reversible:<base64url-waarde>",
    "recipientOrganization": "oin:00000099000000001000",
    "recipientScope": "zorgportaal"
  }' \
  "{{% service "url_placeholder" %}}{{% service "base_path" %}}/exchange/personal-id"
```

Gebruik de ontsleutelde `subject`-waarde van het oorspronkelijke pseudoniem; de JWE zelf is geen geldige invoer. Het prefix `pseudonym:reversible:` is optioneel.

De respons is `201 Created` met `Content-Type: application/jwe` en het compacte JWE-token rechtstreeks in de body. Na ontsleuteling bevat `subject` het persoonsnummer als string, bijvoorbeeld `NL:bsn:950000012`.

Een ongeldig pseudoniem of een pseudoniem van een andere organisatie leidt tot `400`; heeft de aanvrager niet de vereiste bevoegdheid, dan volgt `403`; een onbekende of onbevoegde ontvanger of ontbrekende ontvangstsleutel leidt tot `404`; en een niet meer beschikbare sleutelversie tot `410`. Zie ook de algemene [foutafhandeling](#foutafhandeling).

{{% /card %}}

{{% card %}}

### JWE ontvangen en controleren {#jwe-contract}

De PRS gebruikt een compact JWE-token met vijf door punten gescheiden delen. De beschermde header bevat:

| Header | Waarde                                                 |
| ------ | ------------------------------------------------------ |
| `alg`  | `RSA-OAEP`                                             |
| `enc`  | `A256GCM`                                              |
| `cty`  | `JWT`                                                  |
| `kid`  | `kid` van de geregistreerde publieke ontvangstsleutel. |

De ontsleutelde inhoud is een compact, door de PRS ondertekend JWT (een genest JWT volgens RFC 7519 §5.2). Controleer eerst de handtekening zoals beschreven in [Handtekening van de PRS controleren](#jwt-handtekening); de claims staan in de payload van dat JWT.

De claims zijn:

| Claim           | Betekenis                                                                                                                                                       |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `subject`       | `pseudonym:reversible:<waarde>`, `pseudonym:irreversible:<waarde>`, `pseudonym:eval:<waarde>` of bij het terugleveren van een persoonsnummer `NL:bsn:<waarde>`. |
| `aud`           | Ontvanger als `oin:<oin>`.                                                                                                                                      |
| `scope`         | Het aangevraagde domein (`recipientScope`).                                                                                                                     |
| `version`       | Payloadformaat `"1.1"`; dit is geen berekeningssleutelversie.                                                                                                   |
| `iat`           | Uitgiftetijd als Unix-timestamp in seconden.                                                                                                                    |
| `exp`           | Vervaltijd, 300 seconden na `iat`.                                                                                                                              |
| `keyVersion`    | Gebruikte, hoogste actieve sleutelversie bij directe pseudoniemen en OPRF; ontbreekt bij het terugleveren van een persoonsnummer.                               |
| `extraVersions` | Oudere actieve uitkomsten bij niet-omkeerbare pseudoniemen en OPRF.                                                                                             |
| `iss`           | Alleen bij een ondertekend JWT: de uitgever, het basisadres van de PRS (`{{% service "url_placeholder" %}}`).                                                   |

Kies de eigen private key op basis van `kid`, beperk de toegestane algoritmen tot bovenstaande waarden, ontsleutel de JWE, controleer de handtekening en controleer `aud`, `scope`, `version`, het verwachte `subject`-type en de tijdclaims. Het succesvol ontsleutelen alleen voert die toepassingscontroles niet uit. De versleuteling beschermt de uitvoer tijdens de overdracht; de vervaltijd hoort bij de JWE en bepaalt niet de levensduur van een daarna opgeslagen pseudoniem.

De ontvangstsleutel heeft een eigen `kid`. Het vervangen van die sleutel verandert de versleutelde verpakking, terwijl de berekeningssleutelversie bepaalt welk pseudoniem wordt afgeleid.

### Handtekening van de PRS controleren {#jwt-handtekening}

Met de handtekening stelt de ontvanger vast dat de uitvoer door de PRS is gemaakt en onderweg niet is gewijzigd. De PRS ondertekent met PS256 (RSA-PSS met SHA-256) en een RSA-sleutel van minimaal 3072 bits. De header van het ondertekende JWT bevat:

| Header | Waarde                                                                              |
| ------ | ----------------------------------------------------------------------------------- |
| `alg`  | Altijd `PS256`.                                                                     |
| `kid`  | RFC 7638-thumbprint van de ondertekeningssleutel; selecteert de sleutel in de JWKS. |
| `typ`  | `JWT`                                                                               |

Stel eenmalig, buiten het token om, twee waarden in:

- de uitgever: het basisadres van de PRS, `{{% service "url_placeholder" %}}{{% service "base_path" %}}`;
- de JWKS-URL: `{{% service "well_known_url_placeholder" %}}/.well-known/jwks.json`.

Haal de JWKS-URL nooit uit het token. De `iss`-claim vergelijk je alleen met de ingestelde uitgever.

Accepteer een pseudoniem alleen na de volgende stappen:

1. Ontsleutel de JWE met je eigen private key.
2. Controleer dat `cty` gelijk is aan `JWT`. Weiger een token met andere waardes.
3. Lees de ontsleutelde inhoud als compact JWS en controleer dat `alg` gelijk is aan `PS256`. Weiger elk ander algoritme, in het bijzonder `none`.
4. Zoek in de JWKS de sleutel met de opgegeven `kid` en controleer daarmee de handtekening. Je kunt de JWKS cachen op basis van de `max-age`-waarde in de `Cache-Control`-header. Ontbreekt de sleutel in de gecachete JWKS? Haal de JWKS dan opnieuw op en probeer de controle één keer opnieuw: mogelijk is er een nieuwe sleutel actief geworden.
5. Controleer dat `iss` gelijk is aan de ingestelde uitgever, dat `aud` je eigen OIN is als `oin:<oin>` en dat `exp` in de toekomst ligt. Houd rekening met een kleine klokafwijking, bijvoorbeeld een minuut.
6. Gebruik pas daarna `subject`.

#### JWKS ophalen {#jwks}

`GET {{% service "well_known_url_placeholder" %}}/.well-known/jwks.json` is openbaar. Er is geen OAuth-token en geen clientcertificaat nodig; standaard TLS (minimaal TLS 1.2) is voldoende. Daardoor kunnen ontvangers die geen eigen PKIoverheid-clientcertificaat hebben de handtekening ook controleren. Het domein bedient alleen dit pad.

```bash
curl "{{% service "well_known_url_placeholder" %}}/.well-known/jwks.json"
```

De respons is een JSON Web Key Set (RFC 7517) met elke sleutel waarmee de PRS een nog geldig token kan hebben ondertekend, ook sleutels die niet meer actief ondertekenen:

```json
{
  "keys": [
    {
      "kty": "RSA",
      "kid": "8XnMgBBynigdp-ThfbpM_hIyitWL61KhaiZD_W5ib5w",
      "n": "s0cnsXqt3jVewh9J...",
      "e": "AQAB",
      "alg": "PS256",
      "use": "sig"
    }
  ]
}
```

| Eigenschap      | Waarde                                                                                                                                                                                                           |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Content-Type`  | `application/json`                                                                                                                                                                                               |
| `Cache-Control` | `public, max-age=3600`. Cache de JWKS maximaal een uur; bij sleutelrotatie gaat de PRS ervan uit dat ontvangers een nieuwe sleutel binnen dat uur oppikken.                                                      |
| Rate limiting   | Per IP-adres. Overschrijding geeft `429 Too Many Requests`; de headers `RateLimit-Remaining` en `RateLimit-Reset` tonen de resterende ruimte. Met cachen volgens `Cache-Control` blijf je ruim binnen de limiet. |

{{% /card %}}

{{% card %}}

### Geblindeerde OPRF-uitwisseling {#api-oprf-uitwisseling}

Bij OPRF (Oblivious Pseudo-Random Function) wordt het persoonsnummer lokaal afgeschermd voordat het naar de PRS gaat. De PRS verwerkt een geblindeerd Ristretto255-groepselement en retourneert de evaluatie als JWE voor de ontvangende organisatie. De client geeft de JWE en de blind factor aan die ontvanger; de ontvanger berekent het deterministische pseudoniem.

{{% /card %}}

{{% card %}}

### OPRF en de drie partijen {#oprf-uitleg}

| Partij    | Beschikt over                                                                | Ontvangt via dit protocol niet           |
| --------- | ---------------------------------------------------------------------------- | ---------------------------------------- |
| Client    | Persoonsnummer, afgesproken ontvangercontext en willekeurige blind factor.   | Serversleutel en ontsleutelde evaluatie. |
| PRS       | Geblindeerde invoer, eigen OPRF-secret en publieke sleutel van de ontvanger. | Persoonsnummer en blind factor.          |
| Ontvanger | Eigen private key, evaluatie en doorgegeven blind factor.                    | Persoonsnummer en OPRF-secret.           |

Blinding verbergt de oorspronkelijke invoer voor de PRS. De JWE voorkomt dat de client, die de blind factor kent, het evaluatieresultaat zelf kan unblinden. De rolverdeling veronderstelt dat de client niet over de private key van de ontvanger beschikt.

De OPRF-evaluatie controleert of de geblindeerde invoer een geldig Ristretto255-groepselement is. De PRS kan achter de blinding niet controleren of de client werkelijk een persoonsnummer heeft gebruikt of de afgesproken ontvangercontext correct heeft verwerkt. Daarom moeten de aangesloten clients dezelfde invoerafspraken volgen.

{{% /card %}}

{{% card %}}

### Uitwisseling in vier stappen {#oprf-flow}

![OPRF swimlane: Client → PRS → Ontvanger](/assets/img/oprf-flow.svg)

{{% /card %}}

{{% card %}}

### Stap 1 — Persoonsnummer afschermen {#bsn-afschermen}

Het onderstaande Python-voorbeeld gebruikt `requests`, `cryptography` en `pyoprf`. Voor `pyoprf` moet ook de native bibliotheek `liboprf` op het systeem beschikbaar zijn. Spreek één serialisatie af voor alle clients: een andere hoofdletter, andere veldvolgorde of witruimte in de gehashte invoer kan een ander pseudoniem opleveren. Het voorbeeld gebruikt exact `{"landCode":"NL","type":"BSN","value":"950000012"}` als UTF-8-invoer voor HKDF.

`RECV_ORG` is het OIN met `oin:`-prefix. `RECV_SCOPE` is het domein dat bij de ontvangstsleutel is geregistreerd. De HKDF-context is exact `<RECV_ORG>|<RECV_SCOPE>|v1`. De suffix `v1` hoort bij deze invoerafspraak en is geen keuze voor een PRS-sleutelversie.

```python
import base64
import json

import pyoprf
import requests
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.hkdf import HKDF

RECV_ORG = "oin:00000099000000001000"
RECV_SCOPE = "nationale-verwijsindex"

personal_id = json.dumps(
    {"landCode": "NL", "type": "BSN", "value": "950000012"},
    sort_keys=True,
    separators=(",", ":"),
).encode("utf-8")
# personal_id: b'{"landCode":"NL","type":"BSN","value":"950000012"}'

hkdf = HKDF(
    algorithm=hashes.SHA256(),
    length=32,
    salt=None,
    info=f"{RECV_ORG}|{RECV_SCOPE}|v1".encode("utf-8"),
)
derived_input = hkdf.derive(personal_id)
blind_factor, blinded_input = pyoprf.blind(derived_input)

blinded_input_b64 = base64.urlsafe_b64encode(blinded_input).decode("ascii")
blind_factor_b64 = base64.urlsafe_b64encode(blind_factor).decode("ascii")
```

Genereer bij iedere aanvraag een nieuwe blind factor. Stuur alleen de geblindeerde invoer naar de PRS. Bewaar de blind factor totdat de ontvanger de bijbehorende evaluatie heeft verwerkt.

{{% /card %}}

{{% card %}}

### Stap 2 — Evaluatie aanvragen {#evaluatie-aanvragen}

{{< endpoint method="POST" path="/oprf/eval" >}}

Vereiste OAuth-scope: `prs:oprf-pseudonym`. De aanvragende organisatie moet geblindeerde pseudoniemen mogen aanvragen en de ontvanger moet geblindeerde pseudoniemen mogen ontvangen.

| Veld                    | Type   | Betekenis                                                                                                       |
| ----------------------- | ------ | --------------------------------------------------------------------------------------------------------------- |
| `encryptedPersonalId`   | String | Base64url van het geblindeerde, niet-neutrale Ristretto255-element van 32 bytes. Padding `=` mag aanwezig zijn. |
| `recipientOrganization` | String | OIN met `oin:`-prefix.                                                                                          |
| `recipientScope`        | String | Domein voor de ontvangstsleutel; minimaal twee tekens.                                                          |

Ondanks de veldnaam bevat `encryptedPersonalId` een geblindeerde waarde. Lever hier geen onversleuteld persoonsnummer, direct pseudoniem of JWE aan.

Dit voorbeeld sluit aan op stap 1. Vul het PRS-serveradres en token in:

```python
PRS_BASE_URL = "{{% service "url_placeholder" %}}{{% service "base_path" %}}"

session = requests.Session()
session.cert = ("client-cert.pem", "client-key.pem")
response = session.post(
    f"{PRS_BASE_URL}/oprf/eval",
    headers={"Authorization": "Bearer <token-met-prs:oprf-pseudonym>"},
    json={
        "encryptedPersonalId": blinded_input_b64,
        "recipientOrganization": RECV_ORG,
        "recipientScope": RECV_SCOPE,
    },
    timeout=30,
)
response.raise_for_status()
jwe_token = response.json()["jwe"]
```

De respons is `200 OK` met `Content-Type: application/json`:

```json
{ "jwe": "<compact-jwe-token>" }
```

Na ontsleuteling bevat het veld `subject` de hoogste actieve evaluatie als `pseudonym:eval:<base64url-evaluatie>`. `keyVersion` noemt de versie daarvan. Het veld `extraVersions` bevat oudere actieve evaluaties met hun versienummer als sleutel, bijvoorbeeld `{"1":"<base64url-evaluatie>"}`. Als er geen oudere actieve versie is, bevat `extraVersions` een leeg object. Iedere evaluatie moet met dezelfde blind factor afzonderlijk worden geünblind.

Voorbeeld van de ontsleutelde inhoud:

```json
{
  "subject": "pseudonym:eval:<evaluatie-met-nieuwste-sleutel>",
  "aud": "oin:00000099000000001000",
  "scope": "nationale-verwijsindex",
  "version": "1.1",
  "iat": 1791977856,
  "exp": 1791978156,
  "keyVersion": 3,
  "extraVersions": {
    "1": "<evaluatie-met-sleutelversie-1>",
    "2": "<evaluatie-met-sleutelversie-2>"
  }
}
```

{{% /card %}}

{{% card %}}

### Stap 3 — Doorsturen naar de ontvanger {#doorsturen-naar-receiver}

Stuur de ontvangen `jwe_token` en de bijbehorende `blind_factor_b64` naar de ontvanger via het door die dienst voorgeschreven endpoint en formaat. Dit is een afzonderlijke aanroep aan de ontvanger, met diens eigen authenticatie en autorisatie.

Voor registratie bij de NVI volg je de instructies voor [lokalisatie registreren](/integration/nvi/#lokalisatie-registreren).

{{% /card %}}

{{% card %}}

### Stap 4 — Ontsleutelen en unblinden {#ontsleutelen-unblinden}

De ontvanger gebruikt `jwcrypto` en `pyoprf`. De private key blijft bij de ontvanger. Vul `EXPECTED_KID` in met de geregistreerde sleutelidentificatie en gebruik de afgesproken organisatie en het domein. De invoervariabelen `jwe_token` en `blind_factor_b64` komen uit de aanlevering door de client.

```python
import base64
import json
import time
from pathlib import Path

import pyoprf
from jwcrypto import jwe, jwk

EXPECTED_ORG = "oin:00000099000000001000"
EXPECTED_SCOPE = "nationale-verwijsindex"
EXPECTED_KID = "<geregistreerde-kid>"

private_key = jwk.JWK.from_pem(Path("receiver-private-key.pem").read_bytes())
token = jwe.JWE(algs=["RSA-OAEP", "A256GCM"])
token.deserialize(jwe_token)
if token.jose_header.get("kid") != EXPECTED_KID:
    raise ValueError("Onbekende ontvangstsleutel")
token.decrypt(private_key)
payload = json.loads(token.payload)

now = int(time.time())
if payload.get("aud") != EXPECTED_ORG or payload.get("scope") != EXPECTED_SCOPE:
    raise ValueError("Onverwachte ontvangercontext")
if payload.get("version") != "1.1":
    raise ValueError("Onbekend payloadformaat")
if not isinstance(payload.get("iat"), int) or not isinstance(payload.get("exp"), int):
    raise ValueError("Ontbrekende of ongeldige tijdclaims")
if not payload["iat"] <= now < payload["exp"]:
    raise ValueError("JWE is niet geldig op dit tijdstip")

prefix = "pseudonym:eval:"
subject = payload.get("subject", "")
if not isinstance(subject, str) or not subject.startswith(prefix):
    raise ValueError("Onverwacht pseudoniemtype")

blind_factor = base64.urlsafe_b64decode(blind_factor_b64)

def unblind_value(value):
    evaluated = base64.urlsafe_b64decode(value)
    result = pyoprf.unblind(blind_factor, evaluated)
    return base64.urlsafe_b64encode(result).decode("ascii")

pseudonym = unblind_value(subject[len(prefix):])
older_pseudonyms = {
    version: unblind_value(value)
    for version, value in payload.get("extraVersions", {}).items()
}
```

Sla het resultaat op volgens het gegevensmodel van de ontvanger. De pseudoniemwaarde uit `subject` en de oudere waarden kunnen tijdens een [sleutelrotatie](#sleutelversies-migreren) naar dezelfde persoon verwijzen binnen de afgesproken context.

{{% /card %}}

{{% card %}}

### Ontvanger instellen en publieke sleutels beheren {#receiver-instellen}

Zorg dat de ontvangende organisatie is geregistreerd en de benodigde ontvangstbevoegdheden heeft. De organisatie kan daarna met `prs:administration` haar eigen publieke decryptiesleutels beheren. Deze sleutels worden apart aangeleverd; de PRS neemt de ontvangstsleutel niet automatisch over uit het mTLS-clientcertificaat.

#### Publieke sleutel registreren

{{< endpoint method="POST" path="/administration/keys" >}}

Maak een RSA-sleutelpaar van minimaal 3072 bits. Bewaar de private key bij de ontvanger. Lever de publieke sleutel als JWK aan in de header van een met dezelfde private key ondertekende JWS. Daarmee bewijs je dat je de bijbehorende private key bezit.

| Veld of onderdeel     | Vereiste                                                                                     |
| --------------------- | -------------------------------------------------------------------------------------------- |
| Requestveld `domains` | Lijst domeinen waarvoor de sleutel wordt gebruikt. De waarde `*` is een wildcard.            |
| Requestveld `jws`     | Geserialiseerde, zelf ondertekende JWS; minimaal 32 tekens.                                  |
| JWS-header `jwk`      | Publieke RSA-JWK, minimaal 3072 bits, inclusief `kid`; geen private sleutelcomponenten.      |
| JWS-payload `oin`     | Kaal OIN, zonder `oin:`-prefix, gelijk aan de organisatie namens wie je handelt.             |
| JWS-payload `iat`     | Actuele Unix-timestamp; registraties ouder dan één uur worden afgewezen.                     |
| JWS-handtekening      | Geldige handtekening onder de meegeleverde publieke sleutel. Het voorbeeld gebruikt `RS256`. |

Genereer voor een bestaande sleutel met `jwcrypto` de registratieaanvraag. Zorg dat `receiver-private-key.pem` een RSA-private key met de vereiste sleutelgrootte bevat:

```python
import json
import time
from pathlib import Path

from jwcrypto import jwk, jws

key = jwk.JWK.from_pem(Path("receiver-private-key.pem").read_bytes())
key["kid"] = key.thumbprint()
proof = jws.JWS(json.dumps({
    "oin": "00000099000000001000",
    "iat": int(time.time()),
}).encode("utf-8"))
proof.add_signature(
    key,
    protected=json.dumps({
        "alg": "RS256",
        "jwk": key.export_public(as_dict=True),
    }),
)
registration = {
    "domains": ["zorgportaal"],
    "jws": proof.serialize(compact=True),
}
Path("key-registration.json").write_text(json.dumps(registration), encoding="utf-8")
```

Verstuur het bestand met een token met `prs:administration`:

```bash
curl --fail-with-body -sS -X POST \
  --cert client-cert.pem --key client-key.pem \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @key-registration.json \
  "{{% service "url_placeholder" %}}{{% service "base_path" %}}/administration/keys"
```

De respons is `201 Created` met een JSON-object van deze vorm:

```json
{
  "id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "domains": ["zorgportaal"],
  "jwk": {
    "kty": "RSA",
    "kid": "<sleutelidentificatie>",
    "n": "<modulus>",
    "e": "AQAB"
  }
}
```

Geef bij een aanvraag het afgesproken domein op als `recipientScope`. De PRS zoekt eerst een sleutel waarvan `domains` dat domein bevat en daarna een sleutel met de wildcard `*`. Een domein dat al aan een andere sleutel van dezelfde organisatie is gekoppeld geeft `409 Conflict`.

#### Opvragen, vervangen en verwijderen

| Operatie                           | Aanvraag                                                                                                      | Respons                                                 |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| `GET /administration/keys`         | Geen body.                                                                                                    | `200`, array van objecten met `id`, `domains` en `jwk`. |
| `PUT /administration/keys/{id}`    | UUID van de eigen sleutel; body met `domains` en een nieuwe `jws` volgens hetzelfde contract als registratie. | `200`, bijgewerkt object met `id`, `domains` en `jwk`.  |
| `DELETE /administration/keys/{id}` | UUID van de eigen sleutel; geen body.                                                                         | `200`, `{"message":"key deleted"}`.                     |

Vervangen wijzigt zowel de domeinenlijst als de sleutel. Maak een nieuw bewijs met een actuele `iat`. Een onbekend ID of een sleutel van een andere organisatie geeft `404`. Een organisatie die niet geregistreerd is geeft `403`. Een ongeldig registratiebewijs geeft `422`.

Bewaar een oude private key zolang eerder voor die sleutel uitgegeven JWE's nog moeten worden verwerkt. Het vervangen of verwijderen van de publieke registratie verandert reeds uitgegeven JWE's niet.

{{% /card %}}

{{% card %}}

### Sleutelversies en rotatie {#sleutelversies}

Berekeningssleutelversies bepalen de pseudoniemuitkomst en worden per organisatie beheerd. De publieke ontvangstsleutel en haar `kid` hebben een afzonderlijke levenscyclus. Alle onderstaande beheeraanroepen vereisen `prs:administration` en werken alleen op de eigen organisatie.

Een versie is actief wanneer `removed_at` leeg is, `from_dt` is bereikt en `until_dt` leeg is of in de toekomst ligt. Directe exchanges en OPRF gebruiken deze actieve versies.

{{% columns %}}

{{% column %}}

![Levenscyclus van een sleutelversie: gepland, actief, verlopen, verwijderd](/assets/img/sleutelversie-levenscyclus.svg)

{{% /column %}}

{{% column %}}

| Toestand   | Kenmerk                                                                                  |
| ---------- | ---------------------------------------------------------------------------------------- |
| Gepland    | `from_dt` ligt in de toekomst en `removed_at` is leeg.                                   |
| Actief     | `removed_at` is leeg, `from_dt` is bereikt en `until_dt` is leeg of ligt in de toekomst. |
| Verlopen   | `until_dt` is bereikt en `removed_at` is nog leeg.                                       |
| Verwijderd | `removed_at` is gevuld. Het sleutelmateriaal is vernietigd.                              |

{{% /column %}}

{{% /columns %}}

| Methode en pad                          | Request                                                     | Respons                                                               |
| --------------------------------------- | ----------------------------------------------------------- | --------------------------------------------------------------------- |
| `GET /administration/key-versions`      | Geen body.                                                  | `200`, array met alle eigen versies, ook verlopen en verwijderde.     |
| `POST /administration/key-versions`     | Optionele body met `from_dt` en `until_dt`.                 | `201`, nieuwe versie met het hoogste bestaande versienummer plus één. |
| `PUT /administration/key-versions/{id}` | `{"until_dt":"<RFC3339-tijdstip>"}` of `{"until_dt":null}`. | `200`, bijgewerkte versie.                                            |

Een versieobject bevat `id` (UUID), `organization_id` (interne organisatie-UUID), `version` (integer), `from_dt`, `until_dt` en `removed_at`. Tijdstippen bevatten een tijdzone, bijvoorbeeld `2026-11-01T00:00:00Z`. `until_dt` en `removed_at` kunnen `null` zijn.

Bij `POST` geldt: zonder `from_dt` start de versie direct; een opgegeven starttijd mag in het verleden liggen. Een opgegeven `until_dt` moet in de toekomst en na `from_dt` liggen. Er moet al een versie voor de organisatie bestaan; anders volgt `409` en moet de initiële inrichting worden geregeld. `PUT` wijzigt alleen `until_dt` van een versie die nog niet is verlopen; een opgegeven eindtijd moet in de toekomst en na `from_dt` van die versie liggen. `null` of een lege JSON-body wist de bestaande eindtijd.

#### Rotatie uitvoeren

1. Vraag de bestaande versies op en maak een nieuwe versie aan. Dit beëindigt de oude versie niet automatisch.
2. Stel voor de oude versie met `PUT` een eindtijd in. Kies die ruim: vanaf de start van de nieuwe versie tot die eindtijd loopt de overgangsperiode, de enige tijd om te migreren.
3. [Migreer je opgeslagen pseudoniemen](#sleutelversies-migreren) in de overgangsperiode.
4. Rond de migratie af voordat de oude versie afloopt. Een afzonderlijk opruimproces verwijdert het verlopen berekeningssleutelmateriaal en registreert `removed_at`.

Een omkeerbaar pseudoniem kan **alleen** worden teruggeleverd zolang zijn sleutelversie actief is. Daarna volgt `410 Gone`, ook als het opruimproces de versie nog niet heeft verwijderd. Er is geen beheerroute om een verwijderde versie te herstellen. Het wijzigen van een versie die al is verlopen of verwijderd geeft `409`.

#### Voorbeeld: sleutelversie roteren

Vraag eerst de bestaande versies op:

```bash
curl --fail-with-body -sS \
  --cert client-cert.pem --key client-key.pem \
  -H "Authorization: Bearer $TOKEN" \
  "{{% service "url_placeholder" %}}{{% service "base_path" %}}/administration/key-versions"
```

Maak daarna een nieuwe versie aan. Zonder body is die direct actief:

```bash
curl --fail-with-body -sS -X POST \
  --cert client-cert.pem --key client-key.pem \
  -H "Authorization: Bearer $TOKEN" \
  "{{% service "url_placeholder" %}}{{% service "base_path" %}}/administration/key-versions"
```

De respons is `201 Created`. Een organisatie die voor het eerst wordt aangemeld, krijgt versie `0`, dus de eerste rotatie geeft versie `1`:

```json
{
  "id": "9b2e4c1a-7d3f-4e8b-a6c5-1f0d2e3b4a59",
  "organization_id": "0d7a3d0e-1c9b-4d1e-9a6b-3e2f1c0d9b8a",
  "version": 1,
  "from_dt": "2026-11-26T10:00:00+00:00",
  "until_dt": null,
  "removed_at": null
}
```

Wil je op een vast moment wisselen, stuur dan een body mee zoals `{"from_dt":"2027-01-01T00:00:00Z"}`, met `Content-Type: application/json`.

Geef tot slot de oude versie een eindtijd. Gebruik het `id` van versie `0` uit de lijst:

```bash
curl --fail-with-body -sS -X PUT \
  --cert client-cert.pem --key client-key.pem \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"until_dt":"2027-03-01T00:00:00Z"}' \
  "{{% service "url_placeholder" %}}{{% service "base_path" %}}/administration/key-versions/<id-van-versie-0>"
```

#### Opgeslagen pseudoniemen migreren {#sleutelversies-migreren}

Vanaf het moment dat een nieuwe versie actief is, levert elke nieuwe aanvraag voor een persoon een ander pseudoniem op. De PRS slaat geen pseudoniemen op en maakt ze niet opnieuw aan: wat je al hebt opgeslagen, blijft ongewijzigd en valt onder de oude versie. Migreren kan alleen in de overgangsperiode: van de start van de nieuwe versie tot de `until_dt` van de oude versie. Die eindtijd kies je zelf met `PUT`. Je kunt de eindtijd verlengen zolang die nog niet is verstreken.

Bewaar bij elke waarde onder welke versie die valt, zodat je weet wat nog moet worden gemigreerd. `subject` bevat altijd de waarde van de hoogste actieve versie, en `keyVersion` noemt die versie.

| Soort           | Tijdens de overgangsperiode                                                                                                                                                                                                                                                                                                                                                                                                                                          | Na afloop van de oude versie                                                                                                       |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Omkeerbaar      | Zet je opgeslagen waarden direct aan het begin om. Bied elke waarde als `reversiblePseudonym` aan voor een [nieuw omkeerbaar pseudoniem](#api-omkeerbaar), met je eigen organisatie als ontvanger en hetzelfde domein als `recipientScope`. Het resultaat is gelijk aan wat verzenders vanaf nu voor die persoon sturen; tot je een waarde hebt omgezet, herken je hun nieuwe waarde niet. Je organisatie moet omkeerbare pseudoniemen mogen aanvragen en ontvangen. | Terugleveren en omzetten geven `410 Gone`.                                                                                         |
| Niet-omkeerbaar | Zelf omzetten is niet mogelijk. Elke uitkomst voor een persoon bevat de nieuwe waarde in `subject` en de oude in `extraVersions`, zonder prefix. Zoek met de oude waarde je opgeslagen gegevens op en vervang de oude waarde door de nieuwe.                                                                                                                                                                                                                         | De PRS berekent de oude waarde niet meer. Een waarde die je niet hebt gemigreerd, kun je niet meer aan een nieuwe waarde koppelen. |
| OPRF            | Zoals bij niet-omkeerbaar. Unblind elke waarde met dezelfde blind factor.                                                                                                                                                                                                                                                                                                                                                                                            | Zoals bij niet-omkeerbaar.                                                                                                         |

Niet-omkeerbare pseudoniemen en OPRF-uitkomsten kun je dus alleen migreren voor personen die in de overgangsperiode worden uitgewisseld. Stem de eindtijd van de oude versie af op hoe vaak je voor dezelfde persoon een uitkomst ontvangt, of spreek met de verzenders af dat ze in die periode alle personen opnieuw uitwisselen die ze eerder voor je uitwisselden.

#### Aandachtspunten

- Houd altijd minstens één versie actief. Zonder actieve versie krijgen verzenders `404`, alsof je organisatie onbekend is. Verhelp dit door een nieuwe versie aan te maken die direct actief is (`POST` zonder body).
- Een nieuwe versie beëindigt de oude niet. Geef de oude versie een eindtijd. Anders berekent de PRS elke niet-omkeerbare en OPRF-aanvraag voor beide versies.
- Geef je de nieuwe versie een latere `from_dt`, laat de oude `until_dt` dan ruim daarna liggen. Zonder overlap is er geen overgangsperiode en kun je niets migreren. Ligt de oude eindtijd vóór de nieuwe start, dan krijgen verzenders bovendien `404` tot de nieuwe versie start. De PRS controleert dit niet.
- Verleng een eindtijd voordat die verstrijkt. Een verlopen versie kun je niet meer wijzigen (`409`); dan helpt alleen een nieuwe versie, met nieuwe pseudoniemen. Controleer daarom elke eindtijd op je huidige versie.
- Wordt je organisatie afgemeld, dan eindigen al haar versies en worden de sleutels vernietigd. Wordt je organisatie daarna weer actief gemaakt of opnieuw aangemeld, dan begin je met een nieuwe versie. De pseudoniemen die je dan ontvangt, zijn **niet** te koppelen aan die van vóór de afmelding. Afmelden, weer actief maken en opnieuw aanmelden regelt de beheerder.

#### Afhankelijkheden

| Operatie                           | Gebruikte sleutelversies                                                       |
| ---------------------------------- | ------------------------------------------------------------------------------ |
| Omkeerbaar pseudoniem maken        | De hoogste actieve versie.                                                     |
| Omkeerbaar pseudoniem terugleveren | De versie in het pseudoniem. Die moet actief zijn, anders volgt `410 Gone`.    |
| Niet-omkeerbaar pseudoniem         | Alle actieve versies: de hoogste in `subject`, de oudere in `extraVersions`.   |
| OPRF-evaluatie                     | Alle actieve versies, op dezelfde manier.                                      |

#### Beveiliging

- Beheeraanroepen vereisen `prs:administration` en werken alleen op je eigen organisatie.
- Elke client met die scope kan je versies beëindigen. Geef `prs:administration` daarom alleen aan beheerclients.
- Het opruimproces vernietigt sleutels onomkeerbaar. Een omkeerbaar pseudoniem onder een verwijderde versie is niet meer terug te leveren.
- Een rotatie verandert de pseudoniemen die elke verzender voor je organisatie maakt.
- Het sleutelmateriaal verlaat de HSM nooit. De API toont alleen versienummers en tijdstippen.

{{% /card %}}

{{% card %}}

### SAML-exchange in testomgevingen {#saml-exchange}

`POST /saml-exchange/reversible-pseudonym` is alleen beschikbaar wanneer de SAML-testkoppeling is ingeschakeld. De vereiste OAuth-scope is `prs:saml-pseudonym`.

Deze route accepteert een JSON-body en stuurt die door naar de interne SAML-dienst. De testdienst geeft de invoer terug. Een succesvolle respons is `200 OK` met die JSON-uitvoer. Er wordt geen DigiD-handtekening gecontroleerd, geen assertion ontsleuteld en geen pseudoniem gegenereerd. Bij een fout of onbereikbaarheid van de interne SAML-dienst volgt `502` met `{"detail":"SAML exchange failed"}`.

{{% /card %}}

{{% card %}}

### Foutafhandeling {#foutafhandeling}

Fouten uit de PRS API gebruiken `Content-Type: application/json`. Een functionele fout bevat een `detail`-string, bijvoorbeeld:

```json
{ "detail": "Invalid personal ID" }
```

Bij ongeldige requestvelden is de status `422` en bevat `detail` een lijst van validatiefouten met `type`, `loc` en `msg`:

```json
{
  "detail": [
    {
      "type": "missing",
      "loc": ["body", "recipientScope"],
      "msg": "Field required"
    }
  ]
}
```

| Status | Betekenis en vervolgactie                                                                                                                                                                                                  |
| ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `400`  | Ongeldig persoonsnummer, ongeldig omkeerbaar pseudoniem of ongeldige OPRF-groepsinvoer. Corrigeer de invoer.                                                                                                               |
| `403`  | Ontbrekende of ongeldige autorisatiecontext, verkeerde audience, ontbrekende scope, onbekende aanvragende organisatie of de aanvrager heeft niet de vereiste bevoegdheid. Controleer registratie en token.                 |
| `404`  | Ontvanger onbekend of niet bevoegd, ontvangstsleutel voor het domein ontbreekt, geen actieve berekeningssleutelversie, of gevraagd beheerobject bestaat niet voor de eigen organisatie. Controleer de ontvangerinrichting. |
| `409`  | Domein al gekoppeld aan een andere sleutel, geen initiële sleutelversie om te roteren, of wijziging van een al verlopen of verwijderde versie. Controleer de bestaande inrichting.                                         |
| `410`  | Sleutelversie van een aangeleverd omkeerbaar pseudoniem is niet meer beschikbaar. Opnieuw aanbieden van hetzelfde pseudoniem herstelt die versie niet.                                                                     |
| `422`  | Ongeldig requestmodel, OIN, tijdstip of sleutelregistratiebewijs. Controleer de velden en foutlocaties.                                                                                                                    |
| `500`  | Interne fout of mislukte directe pseudoniemberekening.                                                                                                                                                                     |
| `502`  | OPRF-evaluatie geweigerd door de cryptodienst, of fout in de SAML-testkoppeling.                                                                                                                                           |
| `503`  | Cryptodienst onbereikbaar bij een exchange; of databasecontrole ongezond bij `/health`.                                                                                                                                    |
| `504`  | Time-out bij OPRF-evaluatie.                                                                                                                                                                                               |

De toegangsgateway en OAuth-service kunnen een aanvraag al afwijzen voordat die de PRS bereikt. Het foutformaat van die componenten hoort bij hun eigen koppelvlak. Voorkom bij retries dat dezelfde functionele verwerking bij de ontvanger dubbel wordt uitgevoerd. De pseudoniemuitkomst is binnen dezelfde context stabiel; de JWE en haar tijdclaims worden per aanvraag opnieuw gemaakt.

{{% /card %}}

{{% card %}}

### Service-informatie en testroutes {#service-informatie}

De volgende endpoints zijn zonder OAuth-token bereikbaar. Gebruik wel mTLS met je PKIoverheid-clientcertificaat en de bijbehorende private key.

| Methode en pad                                      | Informatie                                                                                                                                         |
| --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GET /oauth/.well-known/oauth-authorization-server` | OAuth-servermetadata.                                                                                                                              |
| `GET /oauth/health`                                 | Health check van de OAuth-service.                                                                                                                 |
| `GET /api/health`                                   | Health check van de API: `200` met `{"status":"ok","components":{"database":"ok"}}`, of `503` met `error` wanneer de databasecontrole faalt.       |
| `GET /api/version.json`                             | Buildinformatie met `features`: een array van ingeschakelde functies, elk met `id`, `title` en `description`. `404` als buildinformatie ontbreekt. |

De API-healthcheck controleert de database en is geen volledige test van alle cryptografische afhankelijkheden. `GET /api/` toont een tekstbanner met versie- en commitinformatie wanneer beschikbaar. De gateway kan voor dit pad authenticatie vereisen.

Als testroutes zijn ingeschakeld, zijn daarnaast de volgende helpers beschikbaar. Zij vereisen een geauthenticeerde aanvraag met een voor de PRS bekende OAuth-scope, zonder aanvullende operatiescope:

| Methode en pad             | Request                                                                                 | Succesrespons                                                     |
| -------------------------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `POST /test/oprf/client`   | `{"personalId":"<testinvoer>"}`; de waarde is een string en wordt rechtstreeks geblind. | `200` met `blinded_input` en `blind_factor`, beide base64url.     |
| `POST /test/oprf/receiver` | `jwe`, `blind_factor` en `priv_key_pem`.                                                | `200` met diagnostiek, ontsleutelde payload en `final_pseudonym`. |
| `POST /test/jwe/decode`    | `jwe` en `priv_key_pem`.                                                                | `200` met JWE-diagnostiek en ontsleutelde payload.                |

De helpers zijn bedoeld voor testgegevens en testsleutels. Gebruik bij de eigenlijke uitwisseling de lokale client- en ontvangerstappen: de helpers versturen testinvoer of private key naar de PRS en veranderen daarmee de gegevensverdeling. Bij decryptiefouten kan de helper diagnostiek met status `200` teruggeven; controleer de inhoud van de respons.

{{% /card %}}

{{< page-nav >}}
[← Terug naar overzicht](/integration/) [Volgende: NVI →](/integration/nvi/)
{{< /page-nav >}}
