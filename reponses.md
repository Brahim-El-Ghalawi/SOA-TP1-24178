# TP1 — SOAP et WSDL — Réponses

## Étape 1

1. `@WebService` sur `EmpruntService` en fait un service web. `@WebFault` sur `LivreIndisponibleException` en fait une erreur déclarée dans le contrat (elle apparaît comme `fault` dans le WSDL).
2. JAXB instancie les objets par réflexion lors de la (dé)sérialisation XML : il crée l'objet avec le constructeur sans argument, puis remplit les champs. Sans constructeur vide, l'instanciation échoue.

## Étape 2

Fichiers : `emprunt-codefirst/xml/wsdl-codefirst.xml`, `schema-codefirst.xsd`, `00-etape2-requete.xml`, `00-etape2-reponse.xml`.

1. **URL et opérations.**
   - URL : `http://localhost:8080/bib/EmpruntService` (`<soap:address location=...>`, service `EmpruntService`, port `EmpruntPort`).
   - `emprunterLivre` : entrée `tns:emprunterLivre` (idAdherent, isbn), sortie `tns:emprunterLivreResponse` (emprunt : numero, dateRetour), fault `tns:LivreIndisponibleException`.
   - `rendreLivre` : entrée `tns:rendreLivre` (numeroEmprunt), sortie `tns:rendreLivreResponse` (penalite : `xs:decimal`).

2. **Style / use / version SOAP.** Le style est `document` et le use `literal`, ce qui correspond au mode document/literal wrapped : un seul part `parameters` par message, et l'élément porte le nom de l'opération. La version est SOAP 1.1. La preuve se trouve dans le binding : le préfixe `soap` y vaut `http://schemas.xmlsoap.org/wsdl/soap/`, l'espace de noms de SOAP 1.1. SOAP 1.2 utiliserait `http://schemas.xmlsoap.org/wsdl/soap12/`.
   ```xml
   <soap:binding transport="http://schemas.xmlsoap.org/soap/http" style="document"/>
   <soap:body use="literal"/>
   ```
   La réponse le confirme : son enveloppe utilise `http://schemas.xmlsoap.org/soap/envelope/` (SOAP 1.1) avec `Content-type: text/xml`.

3. **Types XSD.** `isbn` et `dateRetour` sont tous les deux en `xs:string`. La règle de format de l'ISBN n'apparaît **pas** dans le XSD : il n'y a ni `xs:pattern` ni `xs:restriction`. Le XSD ne contient que (ligne 22) :
   ```xml
   <xs:element name="isbn" type="xs:string" minOccurs="0"/>
   ```
   Et pour dateRetour (ligne 33) :
   ```xml
   <xs:element name="dateRetour" type="xs:string" minOccurs="0"/>
   ```
   En code-first, le contrat ne publie que le type Java (`String`). Les règles métier restent dans le code. De plus, tous les champs sont optionnels (`minOccurs="0"`).

4. **Préfixes.** `idAdherent` et `isbn` n'ont **pas** de préfixe, alors que `bib:emprunterLivre` en a un. La balise `<xs:schema>` (ligne 3) ne déclare pas d'`elementFormDefault`, donc la valeur par défaut `unqualified` s'applique. Seuls les éléments globaux comme `emprunterLivre` appartiennent au `targetNamespace` `http://supnum.mr/bib`. Les éléments locaux déclarés dans un `complexType` (`idAdherent`, `isbn`) sont sans espace de noms. La réponse suit la même règle : `ns2:emprunterLivreResponse` est préfixé, `<emprunt><numero><dateRetour>` ne le sont pas.

5. **Couches dans la requête brute (`curl -v`).**
   - **HTTP** : c'est le transport. On le voit dans la ligne de requête `POST /bib/EmpruntService HTTP/1.1` et dans les en-têtes `Host`, `Content-Type: text/xml; charset=utf-8`, `SOAPAction: ""`, `Content-Length: 348`. La réponse est `HTTP/1.1 200 OK`. HTTP achemine le message vers l'URL du service.
   - **XML** : c'est le format du corps HTTP (prologue `<?xml version="1.0" encoding="UTF-8"?>`, espaces de noms). Il rend le message structuré et vérifiable (`xmllint`).
   - **SOAP** : c'est la structure du message. On le voit dans `soapenv:Envelope` (espace de noms SOAP 1.1), `soapenv:Header` (vide, réservé aux méta-données comme la sécurité) et `soapenv:Body`, qui contient la charge utile `bib:emprunterLivre`. SOAP fixe le protocole d'échange (enveloppe, en-têtes, faults).
   - **WSDL** : c'est le contrat lisible par machine. Il donne l'adresse (`service`), les opérations et leurs messages (`portType`), le format sur le fil (`binding` : SOAP 1.1, document/literal, `soapAction=""`) et les types (XSD importé). Il permet de générer clients et requêtes, par exemple avec SoapUI ou wsimport.

### Résumé

- Le serveur répond : le WSDL et le XSD (`?xsd=1`, un seul schéma importé) ont été récupérés, et `emprunterLivre` renvoie `HTTP/1.1 200 OK` avec l'emprunt `E-2026-0812` et la date de retour `2026-12-09`.
- Le binding est SOAP 1.1 en document/literal wrapped, avec `soapAction=""` et une fault déclarée `LivreIndisponibleException` sur `emprunterLivre` uniquement.
- Écarts à signaler : `dateRetour` est en `xs:string` et non en `xs:date`, la règle de format de l'ISBN est absente du XSD, et tous les éléments sont `minOccurs="0"`. Le contrat est donc moins strict que les règles métier.
- `elementFormDefault` est absent, donc `unqualified` : les éléments enfants ne sont pas préfixés, contrairement à l'élément racine du Body.

### Vérification dans SoapUI

La requête et la réponse de référence (capturées avec `curl -i -v`) sont dans `00-etape2-requete.xml` et `00-etape2-reponse.xml` ; `00-etape2-attendu-soapui.md` liste ce que l'onglet Raw de SoapUI doit afficher (mêmes en-têtes `Content-Type: text/xml` et `SOAPAction: ""`, même enveloppe SOAP 1.1, mêmes éléments non préfixés).

## Étape 3

Fichiers : `emprunt-codefirst/xml/01-emprunter.xml`, `02-emprunter-12.xml`, `04-rendre-errone.xml` (message fourni, avec ses 5 erreurs), `05-rendre-corrige.xml` (message corrigé). Les sorties curl complètes sont dans `resultats-etape3.txt` (serveur fraîchement redémarré).

Résultats :

| Fichier | HTTP | Réponse |
|---|---|---|
| `01-emprunter.xml` | 200 OK | `emprunterLivreResponse` : `numero` = `E-2026-0812`, `dateRetour` = aujourd'hui + 14 jours |
| `02-emprunter-12.xml` | 500 | Fault `S:VersionMismatch` |
| `04-rendre-errone.xml` | 500 | Fault `S:Client` (« unexpected XML tag … found envelope ») |
| `05-rendre-corrige.xml` | 200 OK | `rendreLivreResponse` : `penalite` = `0` |

1. **Pourquoi POST ?** Le binding SOAP/HTTP (`transport="http://schemas.xmlsoap.org/soap/http"`) transmet toujours l'enveloppe SOAP dans le **corps** de la requête HTTP. Or seul POST porte un corps. SOAP n'utilise pas la sémantique HTTP (GET = lire, POST = créer…) : HTTP n'est qu'un tuyau, une seule URL pour toutes les opérations, et c'est l'élément du Body (`emprunterLivre`, `rendreLivre`) qui dit quelle opération appeler. GET sert uniquement à récupérer les métadonnées (`?wsdl`, `?xsd=1`).

2. **Le jeton a-t-il bloqué le traitement ?** Non : réponse 200. Le bloc `bib:jeton` ne porte pas l'attribut `soap:mustUnderstand="1"`, donc il est **facultatif** : un nœud SOAP qui ne le connaît pas a le droit de l'ignorer. Le service n'a aucun gestionnaire (handler) pour `{http://supnum.mr/bib}jeton` : il l'ignore et traite le Body.

3. **Message SOAP 1.2.** Le service répond `HTTP 500` avec une Fault **`VersionMismatch`** :
   `Couldn't create SOAP message. Expecting Envelope in namespace http://schemas.xmlsoap.org/soap/envelope/, but got http://www.w3.org/2003/05/soap-envelope`.
   Le binding lu à l'étape 2 utilise `xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/"`, c'est-à-dire **SOAP 1.1 uniquement**. La version SOAP est identifiée par l'espace de noms de l'enveloppe : le serveur ne reconnaît pas celui de SOAP 1.2 et renvoie donc la faute standard prévue pour ce cas, elle-même formulée en SOAP 1.1. (Si on envoie en plus le Content-Type SOAP 1.2 `application/soap+xml`, le serveur répond `415 Unsupported Media Type` avant même de lire le XML.)

4. **Les cinq erreurs et leur correction.**

   | # | Erreur | Correction | Détectée par le serveur ? |
   |---|---|---|---|
   | 1 | `<soap:envelope>` en minuscule (XML est sensible à la casse) | `<soap:Envelope>` | **Oui** : Fault `Client`, « expected Envelope but found envelope » |
   | 2 | Balise fermante `</rendreLivre>` sans préfixe, alors que l'ouvrante est `<bib:rendreLivre>` : XML mal formé | `</bib:rendreLivre>` | **Oui** : erreur de parsing (aussi signalée par `xmllint`) |
   | 3 | Espace de noms `http://supnum.mr/bibliotheque` au lieu du `targetNamespace` du WSDL | `xmlns:bib="http://supnum.mr/bib"` | **Oui** : Fault `Client`, « Cannot find dispatch method for {http://supnum.mr/bibliotheque}rendreLivre » |
   | 4 | Paramètre `<bib:numero>` : mauvais nom et préfixé, alors que le XSD déclare `numeroEmprunt` non qualifié | `<numeroEmprunt>E-2026-0812</numeroEmprunt>` | **Non** : 200 OK, `penalite` = 0 |
   | 5 | `soap:Header` placé **après** `soap:Body` (SOAP impose Header, s'il existe, comme premier enfant de l'Envelope) | Déplacer le Header avant le Body | **Non** : 200 OK |

   Chaque erreur a été testée isolément pour savoir lesquelles le serveur détecte. Deux erreurs passent **silencieusement** :
   - **Erreur 4** : JAX-WS (JAXB) ne valide pas le message contre le XSD par défaut. Un élément inconnu est ignoré et le paramètre `numeroEmprunt` reçoit simplement `null`. Comme `rendreLivre` renvoie toujours `0` à ce stade, la réponse semble correcte alors que le numéro n'a jamais été lu. (Après l'étape 4, ce même message provoque la Fault « Numéro d'emprunt inconnu : null ».)
   - **Erreur 5** : l'implémentation Metro est tolérante sur l'ordre Header/Body : elle trouve le Body et ignore le Header facultatif mal placé. Le message n'est pourtant pas conforme à SOAP 1.1.

   Ces erreurs silencieuses sont les plus dangereuses : le client croit que l'appel a réussi. Seule une validation de schéma (voir `@SchemaValidation`, étape 6) les ferait remonter.

## Étape 4

Fichiers : `06-fault-isbn-invalide.xml` (cas 1), `07-fault-livre-indisponible.xml` (cas 2), `08-mustunderstand-1.xml` et `09-mustunderstand-0.xml` (cas 3), `10-rendre-numero-invalide.xml` (cas 4), `03-fault-sender-12.xml` (cas 5). Sorties curl complètes : `resultats-etape4.txt`.

Code ajouté dans `rendreLivre` (puis serveur redémarré) :
```java
if (numeroEmprunt == null || !numeroEmprunt.startsWith("E-2026-"))
    throw faultClient("Numéro d'emprunt inconnu : " + numeroEmprunt);
```
Test avec `X-1999-0001` → `HTTP 500`, `faultcode` = `S:Client`, `faultstring` = `Numéro d'emprunt inconnu : X-1999-0001`. Avec `E-2026-0812` → 200, `penalite` = 0.

1. **Cas 1 et 2.**

   | Cas | HTTP | faultcode | faultstring |
   |---|---|---|---|
   | 1 — ISBN `978-2-10` | 500 Internal Server Error | `S:Client` | `ISBN mal formé : 978-2-10` |
   | 2 — ISBN `978-2-10-074444-4` | 500 Internal Server Error | `S:Server` | `Livre indisponible` |

   En SOAP 1.1 sur HTTP, **toute** Fault est renvoyée avec le code HTTP 500, quel que soit le coupable : c'est le `faultcode` qui distingue Client et Server.

2. **Le `<detail>` du cas 2.**
   ```xml
   <detail>
     <ns2:LivreIndisponible xmlns:ns2="http://supnum.mr/bib">
       <isbn>978-2-10-074444-4</isbn>
       <retourPrevu>2026-12-02</retourPrevu>
     </ns2:LivreIndisponible>
   </detail>
   ```
   C'est l'objet `LivreIndisponibleInfo` (le `faultInfo` de l'exception) sérialisé par JAXB. Sa structure est décrite dans le contrat :
   - le `portType` déclare `<fault name="LivreIndisponibleException" message="tns:LivreIndisponibleException"/>` sur `emprunterLivre` ;
   - le `message` `LivreIndisponibleException` a un part `fault` qui pointe vers l'élément `tns:LivreIndisponible` ;
   - dans le XSD (`?xsd=1`), `LivreIndisponible` est de type `tns:livreIndisponibleInfo` (séquence `isbn`, `retourPrevu`) ;
   - le `binding` le déclare `<soap:fault name="LivreIndisponibleException" use="literal"/>`.

   Le cas 1, lui, n'a **pas** de `<detail>` : c'est une `SOAPFaultException` construite à la main, non déclarée dans le WSDL.

3. **Code choisi pour le livre indisponible.** JAX-WS a choisi **`Server`**. Pour une exception applicative déclarée (`@WebFault`), Metro met toujours `Server` par défaut, sans regarder la cause. Pourtant ce n'est **pas** une panne du serveur : le serveur fonctionne, la requête est bien formée, c'est une règle métier qui refuse la demande. Renvoyer exactement le même message plus tard (après le 2026-12-02) réussira. J'aurais choisi **`Client`** (`Sender` en 1.2) : la demande du client ne peut pas être satisfaite en l'état, et c'est à lui de changer d'action (choisir un autre livre, attendre `retourPrevu`). `Server` laisse croire à un incident technique, qu'un client pourrait réessayer en boucle. Par contraste, l'ISBN mal formé (cas 1) est bien un `Client`, car le code le fixe explicitement dans `faultClient`.

4. **`mustUnderstand`.**
   - `mustUnderstand="1"` : `HTTP 500`, `faultcode` = `S:MustUnderstand`, `faultstring` = `MustUnderstand headers:[{http://supnum.mr/bib}jeton] are not understood`. Le service ne possède aucun handler pour `bib:jeton`. Or la règle SOAP est stricte : un en-tête obligatoire qu'on ne comprend pas interdit de traiter le message. Le Body n'est **pas** exécuté (aucun emprunt créé).
   - `mustUnderstand="0"` (ou attribut absent, comme à l'étape 3) : `HTTP 200`, emprunt `E-2026-0813` créé. L'en-tête est facultatif et simplement ignoré.

5. **Fault 1.2 écrite à la main vs Faults 1.1 reçues.** `xmllint --noout xml/03-fault-sender-12.xml` ne signale rien.

   | | SOAP 1.1 (reçues) | SOAP 1.2 (`03-fault-sender-12.xml`) |
   |---|---|---|
   | Espace de noms de l'enveloppe | `http://schemas.xmlsoap.org/soap/envelope/` | `http://www.w3.org/2003/05/soap-envelope` |
   | Code | `<faultcode>S:Client</faultcode>` : texte simple, non qualifié par l'espace SOAP | `<soap:Code><soap:Value>soap:Sender</soap:Value>` + `<soap:Subcode>` facultatif et imbricable (`bib:IsbnMalForme`) |
   | Valeurs du code | `Client` / `Server` / `MustUnderstand` / `VersionMismatch` | `Sender` / `Receiver` / `MustUnderstand` / `VersionMismatch` / `DataEncodingUnknown` |
   | Message | `<faultstring>` : un seul texte, sans langue | `<soap:Reason><soap:Text xml:lang="fr">` : un texte par langue (`xml:lang` obligatoire) |
   | Détail | `<detail>` sans préfixe | `<soap:Detail>` dans l'espace SOAP |
   | Éléments | `faultcode`, `faultstring`, `faultactor`, `detail` non qualifiés | `Code`, `Reason`, `Node`, `Role`, `Detail`, tous qualifiés |
   | HTTP | toujours 500 | `400` pour `Sender`, `500` pour `Receiver` |
   | Content-Type | `text/xml` + en-tête `SOAPAction` | `application/soap+xml` (l'action passe en paramètre `action=`) |

   La Fault 1.2 est donc plus structurée : code hiérarchique (Subcode), raisons multilingues, et un code HTTP cohérent avec le coupable.

## Étape 5

Projet `emprunt-contractfirst/` : `pom.xml` (copie de la partie A, `artifactId` = `emprunt-contractfirst`, `mainClass` = `mr.supnum.bib.impl.Serveur`, plugin `jaxws-maven-plugin` 4.0.2 / `wsimport`) et le contrat `src/main/resources/wsdl/EmpruntService.wsdl`.

`mvn generate-sources` (« parsing WSDL... Generating code... ») a produit dans `target/generated-sources/wsimport/mr/supnum/bib/contrat/` : `EmpruntPortType.java`, `EmpruntService.java` (classe `Service` côté client), `EmpruntType.java`, `EmprunterLivre.java`, `EmprunterLivreResponse.java`, `LivreIndisponible.java`, `LivreIndisponibleFault.java`, `ObjectFactory.java`, `package-info.java`. Le dossier `target/` n'est pas versionné : il est recréé à chaque build.

1. **Opération, fault et action SOAP.**
   - Opération : `emprunterLivre` dans le `portType` `EmpruntPortType` (entrée `bib:emprunterLivreRequest` → élément `bib:emprunterLivre`, sortie `bib:emprunterLivreResponse` → élément `bib:emprunterLivreResponse`).
   - Message de fault : `<wsdl:fault name="LivreIndisponible" message="bib:LivreIndisponibleFault"/>`. Le message `LivreIndisponibleFault` a un part `fault` qui référence l'élément `bib:LivreIndisponible` (`isbn` : `IsbnType`, `retourPrevu` : `xs:date`).
   - Action SOAP : `<soap:operation soapAction="http://supnum.mr/bib/emprunterLivre"/>` dans le binding `EmpruntSoapBinding`. Le client doit donc envoyer l'en-tête HTTP `SOAPAction: "http://supnum.mr/bib/emprunterLivre"`. On la retrouve dans le code généré : `@WebMethod(action = "http://supnum.mr/bib/emprunterLivre")`.

2. **Signature dans `EmpruntPortType`.**
   ```java
   @WebMethod(action = "http://supnum.mr/bib/emprunterLivre")
   @WebResult(name = "emprunt", targetNamespace = "http://supnum.mr/bib")
   @RequestWrapper(localName = "emprunterLivre", ..., className = "mr.supnum.bib.contrat.EmprunterLivre")
   @ResponseWrapper(localName = "emprunterLivreResponse", ..., className = "mr.supnum.bib.contrat.EmprunterLivreResponse")
   public EmpruntType emprunterLivre(
       @WebParam(name = "idAdherent", targetNamespace = "http://supnum.mr/bib") String idAdherent,
       @WebParam(name = "isbn", targetNamespace = "http://supnum.mr/bib") String isbn)
       throws LivreIndisponibleFault;
   ```
   Comme le WSDL est en document/literal *wrapped* (élément nommé comme l'opération, un seul part `parameters`), wsimport « déballe » le wrapper : les enfants deviennent des paramètres Java. Remarque : chaque `@WebParam` porte `targetNamespace = "http://supnum.mr/bib"`, à cause de `elementFormDefault="qualified"`. Le type `IsbnType` devient un simple `String` : le motif n'existe pas en Java.

3. **Type Java de `dateRetour`.** `javax.xml.datatype.XMLGregorianCalendar` (dans `EmpruntType` ; même chose pour `retourPrevu` dans `LivreIndisponible`), car le contrat déclare `xs:date`. En partie A c'était l'inverse : le champ Java `String dateRetour` a produit `xs:string` dans le XSD généré. Le contrat ne disait donc pas que c'est une date, et n'importe quelle chaîne était acceptée. Ici le type est imposé par le contrat ; d'où la méthode utilitaire `date(LocalDate)` dans l'implémentation pour convertir `LocalDate` → `XMLGregorianCalendar`.

4. **Classe d'exception générée.** `LivreIndisponibleFault` (annotée `@WebFault(name = "LivreIndisponible", targetNamespace = "http://supnum.mr/bib")`, constructeur `LivreIndisponibleFault(String message, LivreIndisponible faultInfo)`). Son nom vient de l'attribut `name` du **`wsdl:message`** référencé par la fault : `<wsdl:message name="LivreIndisponibleFault">`. Le bean de détail `LivreIndisponible` tire, lui, son nom de l'**élément** XSD `LivreIndisponible`, et le `name` de `@WebFault` vient aussi de cet élément. En partie A, c'était l'inverse : le nom de la classe Java `LivreIndisponibleException` avait donné son nom au message du WSDL.

## Étape 6

Fichiers : `emprunt-contractfirst/src/main/java/mr/supnum/bib/impl/EmpruntServiceImpl.java` (avec `@SchemaValidation`) et `Serveur.java`. Messages dans `emprunt-contractfirst/xml/` : `01-emprunter.xml` (version qualifiée), `02-livre-indisponible.xml`, `03-isbn-invalide.xml`. Sorties curl : `resultats-etape6.txt`. WSDL publiés : `wsdl-publie-avec-wsdlLocation.xml`, `wsdl-sans-wsdlLocation.xml` + `schema-sans-wsdlLocation.xsd`.

Résultats (SOAPAction `"http://supnum.mr/bib/emprunterLivre"`) :

| Message | Sans `@SchemaValidation` | Avec `@SchemaValidation` |
|---|---|---|
| `01-emprunter.xml` de la partie A (non qualifié) | 500, `S:Server`, `Cannot invoke "String.equals(Object)" because "isbn" is null` | 500, `S:Client`, `cvc-complex-type.2.4.a: Invalid content was found starting with element 'idAdherent'. One of '{"http://supnum.mr/bib":idAdherent}' is expected.` |
| `01-emprunter.xml` qualifié | 200, `E-2026-0812` | 200, `E-2026-0812` |
| ISBN `978-2-10-074444-4` | 500, `S:Server`, `Livre indisponible` + `<detail><LivreIndisponible>` | idem |
| ISBN `978-2-10` | **200**, emprunt accepté | **500, `S:Client`**, `cvc-pattern-valid` |

1. **Le WSDL publié est-il celui fourni ?** Oui. Après normalisation (`xmllint --c14n | xmllint --format`), la seule différence avec `src/main/resources/wsdl/EmpruntService.wsdl` est le commentaire `<!-- Published by XML-WS Runtime ... -->` ajouté par Metro. Le schéma reste **inline** (pas de `?xsd=1`), et on y retrouve bien `<xs:pattern value="97[89]-\d-\d{2,5}-\d{2,6}-\d"/>` dans `IsbnType`, ainsi que `xs:date` pour `dateRetour` et `retourPrevu`, le binding `EmpruntSoapBinding` et `soapAction="http://supnum.mr/bib/emprunterLivre"`. Grâce à `wsdlLocation`, Metro republie le contrat d'origine au lieu d'en générer un.

2. **Faut-il modifier `01-emprunter.xml` ?** **Oui.** Envoyé tel quel, il échoue : `isbn` arrive à `null` dans l'implémentation (NullPointerException → Fault `Server`). Ce contrat déclare `elementFormDefault="qualified"` : les éléments locaux `idAdherent` et `isbn` appartiennent à l'espace `http://supnum.mr/bib`. Or le message de la partie A les écrivait **sans préfixe** (sans espace de noms), comme l'exigeait le schéma code-first (`unqualified`). JAXB ne reconnaît donc pas les éléments et laisse les paramètres à `null`. Correction : `<bib:idAdherent>` et `<bib:isbn>`. On le voit déjà dans le code généré : `@WebParam(name = "isbn", targetNamespace = "http://supnum.mr/bib")`. L'en-tête `SOAPAction` a été ajouté comme demandé. Remarque : Metro dispatche sur le nom qualifié de l'élément du Body, si bien qu'une `SOAPAction` vide ou erronée (`"urn:autre"`) a aussi donné 200 ; la `SOAPAction` reste néanmoins exigée par le contrat et d'autres serveurs (ou WS-Addressing activé) la vérifient.

3. **ISBN `978-2-10`.**
   - Sans `@SchemaValidation` : **accepté** (200, emprunt `E-2026-0812` créé). JAXB désérialise sans valider contre le XSD, et l'implémentation ne vérifie pas le format : le motif du contrat n'est qu'une documentation.
   - Avec `@SchemaValidation` : **refusé** avant d'appeler le code, par une Fault `S:Client` (HTTP 500) :
     `org.xml.sax.SAXParseException; cvc-pattern-valid: Value '978-2-10' is not facet-valid with respect to pattern '97[89]-\d-\d{2,5}-\d{2,6}-\d' for type 'IsbnType'.`
     Le code est bien `Client`, car c'est la requête qui viole le contrat. La validation attrape aussi les erreurs silencieuses de l'étape 3 (éléments mal nommés ou non qualifiés).

4. **Sans `wsdlLocation`.** Metro ne publie plus le fichier fourni : il **régénère** un WSDL à partir des annotations Java, comme en code-first (`wsdl-sans-wsdlLocation.xml`). Changements observés :
   - le schéma n'est plus inline mais importé via `schemaLocation="...?xsd=1"` ;
   - **le type `IsbnType` et son motif ont disparu** : `isbn` devient `xs:string`. Java n'a aucune trace du motif. Conséquence vérifiée : avec `@SchemaValidation` toujours présent, `978-2-10` est de nouveau **accepté (200)**, car la validation se fait contre le schéma généré ;
   - `xs:date` est **conservé**, grâce à l'annotation `@XmlSchemaType(name = "date")` que wsimport a placée sur `dateRetour` ;
   - les noms changent : binding `EmpruntPortBinding` (au lieu de `EmpruntSoapBinding`), message `emprunterLivre` (au lieu de `emprunterLivreRequest`), fault `LivreIndisponibleFault` (au lieu de `LivreIndisponible`) ;
   - ajout de préfixes génériques (`tns`, espace WSDL par défaut), de nombreux espaces de noms de policy/sécurité et d'attributs `wsam:Action` sur input/output/fault.

   Le contrat publié n'est donc plus le contrat convenu : il est plus pauvre et différent dans ses noms. `wsdlLocation` est indispensable en contract-first. Il a été remis dans le code final.

## Conclusion

1. **Deux différences (au moins) entre le WSDL de la partie A et celui de la partie B.**
   - **Types et contraintes** : en A, `isbn` et `dateRetour` sont des `xs:string` sans contrainte, et tous les éléments sont `minOccurs="0"`. En B, `isbn` est de type `IsbnType` avec un `xs:pattern`, `dateRetour` est un `xs:date`, et les éléments sont obligatoires (`minOccurs` = 1 par défaut). Le contrat B porte les règles métier ; le contrat A ne reflète que les types Java.
   - **Qualification des éléments** : en A, pas d'`elementFormDefault`, donc `unqualified` : `<idAdherent>` est sans préfixe. En B, `elementFormDefault="qualified"` : `<bib:idAdherent>`. Le même message n'est donc pas compatible avec les deux services (vérifié à l'étape 6).
   - **Action SOAP** : `soapAction=""` en A, `soapAction="http://supnum.mr/bib/emprunterLivre"` en B.
   - **Noms et structure** : en A, ils sont dérivés du code (portType `EmpruntService`, binding `EmpruntPortBinding`, message de fault `LivreIndisponibleException`, schéma externe `?xsd=1`). En B, ils sont choisis par le concepteur (portType `EmpruntPortType`, binding `EmpruntSoapBinding`, message `LivreIndisponibleFault`, schéma inline). Le WSDL B n'a qu'une opération (pas de `rendreLivre`).

2. **Renommer `dateRetour` dans le code.** C'est le projet **code-first (partie A)** qui voit son contrat changer : le WSDL/XSD étant régénéré depuis les champs Java au démarrage, l'élément `<dateRetour>` change de nom en silence, sans aucune modification visible d'un fichier de contrat. En contract-first, le WSDL est la source : renommer un champ dans l'implémentation est impossible sans régénérer les classes depuis le WSDL (le code ne compilerait plus), donc le contrat ne bouge pas par accident.
   Risque pour les clients : leurs stubs générés depuis l'ancien WSDL attendent toujours `<dateRetour>`. JAXB ignore les éléments inconnus : le client ne plante pas, il reçoit `dateRetour = null` en silence (comme l'erreur `bib:numero` de l'étape 3). C'est une rupture de compatibilité silencieuse, détectée trop tard, en production.

3. **Choix d'approche.**
   - **Service Paiement** (consommé par Scolarité en .NET, Bibliothèque en PHP et le portail en Node.js) : **contract-first**. Le WSDL est l'accord entre trois équipes et trois langages. Il doit être écrit, revu et versionné avant le code, être indépendant de Java, et exprimer les contraintes (montants en `xs:decimal`, motifs, `xs:date`, éléments obligatoires, faults typées). Chaque équipe génère son client (`svcutil`/`dotnet-svcutil`, `wsdl2php`, `soap` pour Node) à partir du même fichier, et une évolution du code Java ne peut pas casser les clients par accident. On ajoute `@SchemaValidation` pour faire respecter le contrat.
   - **Prototype interne de deux jours** : **code-first**. Un seul consommateur, aucun besoin de négocier un contrat : on écrit la classe Java, le WSDL est produit automatiquement, et on itère vite. À condition, si le prototype devient un vrai service, de **figer le WSDL** (le récupérer via `?wsdl`, le versionner et passer en contract-first avec `wsdlLocation`) avant la production.
