# Proposals V2

### 1. Participants: 
- **Web**: 3rd party website integrating our JS-SDK:
	-   QR Code generation 
	-   Hooked to BlockPass server to receive notification callback
- **App**: Blockpass mobile app
- **API**: Blockpass API Server
- **3rdPartyServer**: 3rd Party Server
- **3rdPartyMobileApp**: 3rd Party Mobile App

### 2. Blockpass

#### 2.1. User Identities Root Hash:
- **User Root Hash**: 
  - Root of Merkle tree with leaves as double hash of user identity fields 
  - Latest user root hash is stored in Smart Contract
``` 
a = h(phone)
b = h(email)
rootHash = h(aabb)

      h(aabb)
 h(aa)      h(bb)
a      a   b      b
```
- **User Identity**: Client stores raw data. And submit to **API** when:
  - 1st time user fill critical fields (=circle 100%)
  - When a field change respecting Rate Limit rules ( see below )

- **Rate Limit**: In order to prevent user / bot spam our server and consume too much gas. **Server will return a timeout for each fields** after user change has been accepted ( Ref facebook behavior )

- **Verification for each field:** 
  1. Hash of user raw data
  2. Asking **API** for Proof of Path & (BlockNumber - TransactionIndex)  
  3. Calculate Root Hash based on Proof of Path
  4. (optional) verify Smart Contract double check Root Hash


#### 2.2. Block Chain and Root Hash:
- **API** server maintains data structure as below: 
```
- b: Block number. Where user root hash was updated
- t: Transaction Index in Block number
- ..: Meaning waiting root has submit to block chain

root1                      root2      
|-nameHash1                |-nameHash2
|-...                      |-...
|-emailHash1               |-emailHash1
|(b, t)                    |(.., ..)
|ref -> root0              |ref -> root1
```

![info](../TechnicalDocuments/img/flow_update_root.png)

- Work Flow: 
```mermaid
sequenceDiagram
participant API
participant BlockParser
participant Ether

API ->> BlockParser: req-updateUser1Root
API ->> BlockParser: req-updateUser2Root
Note right of BlockParser: Collect and Pack request
BlockParser ->> Ether: Commit Transaction
Ether -->> BlockParser: Event (b,t) 
BlockParser -->> API: update(b,t) for user1,2
```

- Note: 
  - Only one pending update at a time / userID in Block parser queue   
  - With (b,n) we can query ether state and root hash at any specific time for each userID ( if needed )

#### 2.3. Overview Certificate Requirements :
- Each service when registering with Blockpass needs to publish their public key to Blockpass smart contract:
  - Blockpass can publish the pub_key on behalf of Service, after that Service has x days to check if their pub_key is correct (not altered by Blockpass)
  - Blockpass can allow Service address to publish its own pub_key
  - Old pub_keys are retrievable through the smart contract because contract stores all history for the pub_keys
  - Blockpass will maintain a Blacklist of Services & their pub_keys (in case a Service is known for cheating / giving away fake Certificates)

#### 2.4. Json-LD Certificate:
- Certificate stored under [JSON-LD format 1.1](https://json-ld.org/spec/latest/json-ld/)
- Schema structure (TBUpdate)
- Certificate signing implementation follows [ld-signature](https://w3c-dvcg.github.io/ld-signatures/)`EcdsaKoblitzSignature2016` 
- Certificate signature is using [ld-signature-chain](https://w3c-dvcg.github.io/ld-signatures/#signature-chains)
- Singin Order: 3rdPartyServices -> Blockpass
- (to Consider later: User should sign Certificate before send to external services)

- Certificate Payload
``` javascript
{
    "@context": [{
        "@version": 1.1,
    },
        "http://schema.org",
        "https://w3id.org/security/v2",
    {
        'Claim': { '@type': 'schema:Review' }
    }],

    // User identities & hash 
    // Following schema. http://schema.org/Person
    "Person": {
        "scId": "0x12345679",                // Smart contract Id
        "transactionId": "yyyyyyy",          // Last submit Root hash sync trasaction Id
        "rootHash": "zxzxczxczxc",
        "givenName": "axasxasqweqweqwe",
        "familyName": "werwerwerwerwerwer",
        "phone": "123123123123",
        "email": "asdzxczxcadasd"
    },
    
    // Services meta data 
    // Following schema. http://schema.org/Organization
    "Organization": {                        
        "identifier": "service_xxxxxx",
        "legalName": "abc cooperation",
        "logo": "http://abc.logo.com/img"
    },

    // Review & Comments of services 
    // Following schema. http://schema.org/Review
    "Claim": {
        "identifier": "internal service id",
        "image": "base64:Image here",
        "reviewBody": "markdown review comments",
        "accessMode": "A",
        "expires": "20/03/2010",
        "_customFields": {

        }
    }
}
```

- Certificate signature Example:
``` javascript
{
    signature: [ 
     // Services sign
     { type: 'EcdsaKoblitzSignature2016',
       created: '2018-04-19T16:16:37Z',
       creator: '/hashPubKeyServices01',
       signatureValue: 'ICkDVhC0pXZtS8vbeyCkOpJe3keJVM8p6y7DDxZ9Eg2+aIpsp2feU5VQ2tTrrnn689Tp4MHhfDV+5WAkQZNXS1s=' 
     },
     // Blockpass sign
     { type: 'EcdsaKoblitzSignature2016',
       created: '2018-04-19T16:16:40Z',
       creator: '/hashPubKeyBp01',
       signatureValue: 'IMw4o+UhwWrHT7zK4G0NzNCpOm7PY+sXoOua4lJe5Sk1QOpORngOoETqBC/012sijsCZlmFUPW9ZNghvJ8wC1xc=',
       nonce: 'sandbox@0.0.1,rinkeby:0x000' // meta data. Need for validation
     } 
    ]
}
```


**Validate Procedures (ld-signature verify)**: 

1. Init context with nonce => (SmartContract & BlockpassApi connection establish )
2. Check creator by query blockpassApi: `(hashPubKey) => json-ld`
Example: 
``` javascript
'/hashPubKeyServices01' => { 
  '@context': 'https://w3id.org/security/v2',
  id: '/hashPubKeyServices01',
  owner: '0x01@0',
  type: 'CryptographicKey',
  publicKeyWif: '1LGpGhGK8whX23ZNdxrgtjKrek9rP4xWER' 
}
```
3. validate owner object by query SmartContract `ownerScId => hashPubKey`. Provided Json-ld present owner object
Example: 
``` javascript
'0x01@0' => { 
  '@context': 'https://w3id.org/security/v2',
  id: '/0x01@0',
  publicKey: [ 'hashPubKeyServices01' ] 
}
```

Ref implement [link](https://gist.github.com/tinnhlt-ibl/9254ad85bb87bade295335b6d77f3e47)
Console Output Log:
```
[Nonce] sandbox@0.0.1,rinkeby:0x000
[Query Key] /hashPubKeyServices01
....Query api by: /hashPubKeyServices01
[Query Key] /hashPubKeyBp01
....Query api by: /hashPubKeyBp01
[Query Owner] /0x01@0
....sc checker by: /0x01@0
[Query Owner] /0x02@0
....sc checker by: /0x02@0
{ keyResults:
   [ { verified: true, publicKey: '/hashPubKeyServices01' },
     { verified: true, publicKey: '/hashPubKeyBp01' } ],
  verified: true }
```



### 3. 3rd Party Service communication 

#### Terms:
- **AuthenticateCode (AC)**: One time authentication code issued by our **API**
- **QRCode**: Image generated by our JS-SDK. Contain service information and extraData
- **ServiceAccessToken (SToc)**: AccessToken issued by our **API**  => 3rd Party service (access control)
-  **UserInfo** : Information of user exposed to 3rd Party Services (following service metadata requirements)

- **ClientServiceToken(CStoc)**: Token issued by 3rdPartyServer returned to **App** ( noticing client about  completed handshake between BlockPass and 3rdPartyServer)

- **Certificate**: Certificate stores as json-ld format: 
  - Scheme: stored inside http://blockpass.org/ (service_Id/ver) - Defined by 3rd Services 
  - Data: 
     - Hash of identity fields / Certificate
     - Report url of 3rd Service 
     - TransactionId - Using for user history data verification
- **RawUserData**: Service required identities raw data & certificates 
 


### Sequence Chart for User Registration

![info](../TechnicalDocuments/img/user_register.png)

```mermaid
sequenceDiagram
participant API
participant App
participant 3rdServer

App ->> API: Asking AC 
API -->> App: AC
App ->> 3rdServer: AC
3rdServer ->> API: Handshake 
API -->> 3rdServer: SToc
3rdServer ->> API: Query UserInfo
Note right of 3rdServer: Matching User information
3rdServer -->> App: CStoc
Note right of App: Depend on Service nextAction
App ->> 3rdServer: (optional) Raw user 
Note right of 3rdServer: Triple check user identities ( API Hash, Client Raw Identities, Smart Contract) 
```

### Sequence Chart for Website (SSO)
![info](../TechnicalDocuments/img/user_sso_website.png)

```mermaid
sequenceDiagram
participant Web
participant App
participant 3rdServer
participant API

Web ->> App: Scan QRCode
App ->> API: Asking AC 
API -->> App: AC
App ->> 3rdServer: AC + QR extraData
3rdServer ->> API: Handshake 
API -->> 3rdServer: SToc
3rdServer ->> API: Query UserInfo
Note over 3rdServer,API: Matching User infomation
3rdServer -->> App: CStoc
Note right of App: Depend on Service nextAction
App ->> 3rdServer: (optional) Raw user + QR ExtraData
Note right of 3rdServer: Triple check user identities ( API Hash, Client Raw Identities, SmartContract) 

3rdServer ->> API: Validate Success (CustomData)
API -->> Web: Login Complete (CustomData)
```

### Sequence Chart for 3rdApp (SSO)
![info](../TechnicalDocuments/img/user_sso_app.png)

```mermaid
sequenceDiagram
participant 3rdPartyApp
participant App
participant 3rdServer
participant API

3rdApp ->> App: Applink(CustomData)
App ->> API: Asking AC 
API -->> App: AC
App ->> 3rdServer: AC + QR extraData
3rdServer ->> API: Handshake 
API -->> 3rdServer: SToc
3rdServer ->> API: Query UserInfo
Note over 3rdServer,API: Matching User information
3rdServer -->> App: CStoc
Note right of App: Depend on Service nextAction
App ->> 3rdServer: (optional) Raw user + CustomData
Note right of 3rdServer: Triple check user identities ( API Hash, Client Raw Identities, Smart Contract) 

3rdServer ->> API: Validate Success (CustomData)
API -->> App: Login Complete (CustomData)
App ->> 3rdApp: AppLink(CustomData)

```

### Sequence Chart for 3rd Certificate
![info](../TechnicalDocuments/img/cert_issues.png)

```mermaid
sequenceDiagram
participant 3rdServer
participant API
participant App

Note Left of 3rdServer: Sign using pkserviceKey
3rdServer ->> API: webhookApi (CertData)
Note Left of API: Validate And Sign bpKey
API -->> 3rdServer: Ok
API ->> App: Send PN(cerId)
App ->> API: Query Pending Certificate
API -->> App: Certificate
Note Left of API: API Delete Certificate Data
API -->> 3rdServer: Notify
```

# Targets:
- BlockPass Foundation V2. Following flow above 
- Dashboard for BlockPassFoundation => Allow issues certificate to user 

# Action Plan (V1 -> V2)

## API: 
1. new api ws hook ( used for JS-SDK) 

**Request:**
``` javascript
 {
	serviceId
 }
```
**Response:**
``` javascript
{
	sessionId
}
```
2. POST  `oauth2/sso/success` . Notify ws to webSDK
**Request:**
``` javascript
 {
	sessionId,
	extraData: {}
 }
```

3. POST  `oauth2/certificate` . Update Certificate for uer ( whitelist api )
**Request:**
``` javascript
 {
	serviceSecret,
	certificate
 }
```

3. `oauth2/profile/` response: 
``` javascript
{
	_id: <blockPassId>,
	contractAddress: 
	profileHash:
	merkleTree: // HNTon: Comments ? 
}
```
## Client: 
1. Service Scheme Modify: 
``` javascript
"registerEndpoint" : {
    "sso" : "http://....", // SSO - QR Code / APPLink
    "upload": "http://...", // Upload user Data (required service token)
    "register": "http://....", // 1stTime user register services. HNToan: Comments ?
    "website" : "http://...." // service website
}
```

2. Handle response code following format below: 
``` javascript
{
	"token": "", 	//Service access token
	"nextAction": "upload|website|none"
  //... extra fields depend on action
}
```

### `upload` payload:
``` javascript
  {
    requiredFields: []      // list of required identities id
    optionalFields: []      // list of optional identities id 
    certs: []               // list of certificate id 
    serviceExtraFields: []  // list of service extra fields id
  }
```

## SmartContract: 
1. Public function to query user rootHash

## WebSDK: 
1. init(serviceId, serviceSecret)
2. startSSO() -> Promise 
3. QrCodeGenerate 

## ServerSDK: 
1. Example handle register 
2. Example handle sso 
3. Verify Merkle roots 