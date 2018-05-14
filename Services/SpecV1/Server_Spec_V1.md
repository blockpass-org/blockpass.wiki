# Targets:
This document gives a brief introduction on how to integrate your backend with Blockpass system.
- First we introduce some [Blockpass APIs](#blockpass-api) (**yes, we provided these APIs**) which let Services create a user session, query user info and notice user when login/registration finishes.
- Then we describe the [4 endpoints](#ii-service-endpoints) that **need to be implemented on Service backend**. 
- The data structure for the 4 endpoints' request parameter and response can be found in the [final section](#iii-mobileapp-data-exchange).

## Prerequisites
Service backend will need following information to connect with Blockpass APIs:
- `$CLIENT_ID`: ID for Service
- `$CLIENT_SECRET`: secret key used to generate handshake session
- `$BASE_URL`: base url to request Blockapss APIs (Blockpass APIs Host)

At the moment these information will be provided directly from Blockpass team. Later Services can use Blockpass Developer page to generate these infos respectively.

Service side will need to give Blockpass team the list of required KYC fields that they want User to provide (eg name, dob, selfie, Onfido certificate etc...)


## I. Blockpass API

### 1. Handshake

**Purpose**: 
* Authorize with Blockpass server (using`auth code` provided by mobile app). If this code is correct Blockpass server will return `BlockpassToken`



**Endpoint**: `/api/v0.3/oauth2/token`
**Method**: POST
**Header**:
* Content-Type: application/json

**Body(json)**:
* client_id: Service clientId
* client_secret: Service secretId
* code: BlockpassMobile auth code
* grant_type: must be `authoriaztioncode`
* session_code (optional): SSO SessionCode

**Response**: 
* **BlockpassToken** (JSON):
``` javascript
{
    "access_token" : "....",
    "expires_in" : 36000, // miliseconds
    "refresh_token" : "...."
}
```

### 2. Refresh AccessToken

**Purpose**: 
* Refresh expired `BlockpassToken`


**Endpoint**: `/api/v0.3/service/renewStoc`
**Method**: POST

**Body(json)**:
* stoc: `BlockpassToken.access_token`
* stoc_refresh: `BlockpassToken.refresh_token`
* client_secret: Service secretId

**Response**: 
* Renew **BlockpassToken** (JSON):
``` javascript
{
    "access_token" : "....",
    "expires_in" : 36000, // miliseconds
    "refresh_token" : "...."
}
```

### 3. Query BlockpassProfile

**Purpose**: 
* Query User Blockpass Profile. `BlockpassToken` required


**Endpoint**: `/api/v0.3/oauth2/profile`
**Method**: POST
**Header**:
* Content-Type: application/json
* Authorization: `BlockpassToken.access_token`

**Response**: 
* **KycProfile** (JSON):
``` javascript
{
    "id" : "....",          // BlockpassProfileId
    // Please ignore others fields. in-development status
}
```

### 4. Single Sign on Complete

**Purpose**: 
* Single Sign-on complete with services `extraData`. Browser will get that `extraData` via WebSdk


**Endpoint**: `/api/v0.3/service/complete/`
**Method**: POST
**Header**:
* Content-Type: application/json
* Authorization: `BlockpassToken.access_token`

**Body(json)**:
* result: should be `success` of `failed`
* custom_data: Json Object as String
``` javascript
{
    session_Code, // SSO Session code
    extraData     // Custom data forward to web-browser
}
```


**Response**: 
* **KycProfile** (JSON):
``` javascript
{
    "id" : "....",          // BlockpassProfileId
        
    // Please ignore others fields. in-development status
}
```

## II. Service Endpoints


### 1. /status
**Purpose**: 

* Mobile app communicate with services to query user [KycRecordStatus](#1-kycrecordstatus) status

**Method**: POST
**Header**:
* Content-Type: application/json

**Body(json)**:
* code: Service secretId
* sessionCode (optional): SSO Session Code


**Response(json)**:
* [KycRecordStatus](#1-kycrecordstatus)

**Suggestion FLow**: 
1. [Handshake](#1-handshake) using mobile provided `auth code` -> **BlockpassToken**
2. [Query BlockpassProfile](#3-query-blockpassprofile) -> Get **BlockpassProfileId** 
3. Query Your database and generate  [KycRecordStatus](#1-kycrecordstatus) => Return to client
4. Generate SSOPayload and forward to [Single Sign on Complete](#single-sign-on-complete) (optional if sessionCode exited )

Example:
``` javascript
//New user record status 
{
    status: 'notFound',
    message: 'wellcome new user. We need below info to continue registration',
    identities: [
        {slug: 'phone', status:''},
        {slug: 'email', status:''}
    ]
}

//Exiting user record status 
{
    status: 'waiting|inreview|approved',
    message: 'summary text',
    identities: [
        {slug: 'phone', status:'received|rejected| approved|missing'},
        {slug: 'email', status:'received|rejected| approved|missing'}
    ],
    certificates: [
        {slug: 'onfido', status:'received|rejected| approved|missing'}
    ]
}
```

### 2. /register and /login
**Purpose**: 

* Mobile app call to start  registation / login process. Service should return. What is the next thing Mobile app should do
    * `nextAction`: What client should do next:
      * *none*: Mobile App do nothing
      * *upload*: Mobile app will perform user 's data upload (following fields below required)

    
    * `accessToken`: 1 time password using for next action`/uploadData`
    * `requiredFields`: Required slugs user must provide
    * `certs`: Optional certificate user should provide 

* Note: 
    * All requestable fields can be found below [Fields and Certificates](#1-available-identities-and-certificates)
    * `requiredFields` and `certs` list must be approved by Blockpass via developer portal. if not mobile app will **reject to send data to service**
    * *Optional*: It is mean user can deny to provided that info
    * `/register` will be called when user press Register on Mobile App. **Don't provide sessionCode** 
    * `/login` will be called when Mobile App consumed QR code via Website. 

**Method**: POST
**Header**:
* Content-Type: application/json

**Body(json)**:
* code: Service secretId
* sessionCode (optional) : SSO Session Code


**Response(json)**:
``` javascript
{
    accessToken: '...', // 1 time password for update data
    requiredFields: ['phone', 'email'], 
    certs: ['onfido']
}
```

**Suggestion FLow**: 
1. [Handshake](#1-handshake) using mobile provided `auth code` -> **BlockpassToken**
2. [Query BlockpassProfile](#3-query-blockpassprofile) -> Get **BlockpassProfileId** 
3. Generate SSOPayload and forward to [Single Sign on Complete](#single-sign-on-complete) (optional if sessionCode exited AND Profile in good status)
4. Query Your database and generate  [KycRecordStatus](#1-kycrecordstatus) => Base on that status. Generate submit data session: 
    * accessToken: 1 time password for next uploadData session 
    * requiredFields, certs: List of fields or certificate service need user provide

### 3. /uploadData: 
**Purpose**: 

* Mobile app collect and asking user permission and upload data to services (optional certificate)
**Method**: POST
**Header**:
* Content-Type: multipart/form-data

**Body(multipart/form-data)**:
* [Multipart-UploadData](#2-multipart-uploaddata)

**Response(json)**:
``` javascript
{
    nextAction: 'none', // Finish
}
```

**Suggestion FLow**: 
1. Check `accessToken` and restore uploadData session. Which created above on `/login` or `/register` endpoints
2. Consumed user raw-data 
3. Generate SSOPayload and forward to [Single Sign on Complete](#single-sign-on-complete) (optional if sessionCode exited from uploadData session - redirect from `/login` )




## III. MobileApp Data Exchange:

## 1. KycRecordStatus:

Object stored kycRecord status following Mobile App format

``` javascript
// Format
{
    status: 'notFound|waiting|inreview|approved',
    message: 'text summary current status',
    createdDate: 'DateTime KycRecord created',
    identities: [
        {
            slug: 'slug name',
            status: 'received|rejected| approved|missing',
            comment: 'reviewer comment'
        },
        //....
    ],
    certificates: [
        {
            slug: 'slug name',
            status: 'received|rejected| approved|missing',
            comment: 'reviewer comment'
        },
        //....
    ]
}
```


`KycRecordStatus.status` tables: 

| Status   | Descripton                                    |
| -------- | --------------------------------------------- |
| notFound | User has not registered with this Service     |
| waiting  | Waiting for user data to upload completely    |
| inreview | User identity is in review                    |
| approved | Review process is success, (Service may proceed to issue Certificate to User) |

State Transition:

![State Transition](Services/img/status-transition.png)

``` mermaid
graph LR
    NotFound --> Waiting
    Waiting --> |Operator Begin Review|InReview
    InReview -->|Reject|Waiting
    InReview -->|Issued Certificate|Approved
    Approved -->|User Request New Certificate|Waiting

```


`KycRecordStatus.Identities.status` tables:

| Status   | (Identities or Certificate).status | Description             |
| -------- | ---------------------------------- | ------------------------|
| notFound | empty        | User has not registered with this Service     |
| waiting  | received     | User data has been successfully uploaded      |
|          | missing      | User data corrupting (mostly by network issues last upload session)         |
| inreview |              | User identity is in review process            |
|          | rejected     | User identity is rejected. Notice user to reupload. In this case service must provide reason in `KycRecordStatus.Identities.comment` field |
|          | approved     | User identity is accepted                     |
| approved | *            | Review process is done (Service may proceed to issue Certificate for User)                            |


## 2. Multipart-UploadData


``` 
POST  HTTP/1.1
Host: auth-blockpass.org
Cache-Control: no-cache
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="accessToken"

xxxxxxxxxxxxxyyyyyyyy
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="phone"

090123456
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="email"

abc@def.com
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="selfie"; filename="image.svg"
Content-Type: image/svg+xml


------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

## 3. Available Identities And Certificates:


Identities Slug:

| Name              | Type          | Description |
| --------          | --------      | ----------- |
| email             | String        | Email       |
| family_name       | String        | Family name       |
| given_name        | String        | Given name       |
| phone             | String        | Mobile Phone number       |
| selfie            | Binary        | Selfie images       |
| passport          | Binary        | Passport images       |
| proof_of_address  | Binary        | Proof of address image       |
| dob               | String        | Birthday       |
| address           | Json String   | Address     |

Example:
``` javascript
{
    "identities" : {
    "address" : '{"address":"Oili","extraInfo":"Kos","city":"Oakbc","state":"CO","postalCode":"99999","country":"United States"}',
    "dob" : "05/24/2005",
    "email" : "hutbs@os.ks",
    "fristName" : "Pop",
    "lastName" : "Eye",
    "passport" : "5af16a902b6aac0011574937",
    "phone" : "3686656494",
    "picture" : "....",
    "proofOfAddress" : "....."
    }
}
```

Certificate Slug:

| Name              | Type          | Description |
| --------          | --------      | ----------- |
| ondido            | String        | Onfido certificate       |


Example: 
``` javascript 
{
  "@context": {
    "schema": "http://blockpass.org/api/",
    "given_name": "schema:given_name",
    "family_name": "schema:family_name",
    "address": "schema:address",
    "dob": "schema:dob",
    "phone": "schema:phone",
    "passport": "schema:passport",
    "selfie": "schema:selfie",
    "proof_of_address": "schema:proof_of_address"
  },
  "@did": "bp:5af137ed2ade3e29b62bb75a",
  "@type": "Person",
  "service": {
    "name": "Onfido",
    "logo": "/api/private/image/onfido_cert_logo.png",
    "thumbnail": "/api/private/image/onfido_cert_thumbnail.png"
  },
  "given_name": "a4653401c07a2c7fa5380cb31cc306357c57d06094c6c61b88a7e100915c98ff",
  "family_name": "e6c371d9a774ae850330032a2ea778404e3ca0c3482133d680df183599e1955d",
  "address": "4c54f7acf3fd435c112738837bd289b14616dc089d380a2be8bf020c97c27751",
  "dob": "ef5bb9fb03da52cc0ff2917a520caf8e8d161b27fa3d0dd9ca9c942c347cee8f",
  "phone": "d64cec9375d622a6cbd771cc5b691b36e4a9ce33e98e8157c9c42202b3156751",
  "passport": "a8f06e0a2472132feddc68c42bbe3a508abd91c59d10e03652e43eeef81b3a15",
  "selfie": "3e24fd057965e3e32d733cf240b777cd3cc617560eebaf3d4402dbdb78a97829",
  "proof_of_address": "187db1114251f0842e9a587dd2d879afd165fde10f9c66ad595ae7ef1c93e983",
  "onfido_report": {
    "result": "clear",
    "breakdown": {
      "visual_authenticity": {
        "result": "clear",
        "breakdown": {
          "other": {
            "result": "clear"
          },
          "face_detection": {
            "result": "clear"
          }
        }
      },
      "data_consistency": {
        "result": "clear",
        "breakdown": {
          "document_type": {
            "result": "clear"
          },
          "nationality": {
            "result": "clear"
          },
          "date_of_expiry": {
            "result": "clear"
          },
          "date_of_birth": {
            "result": "clear"
          },
          "document_numbers": {
            "result": "clear"
          },
          "gender": {
            "result": "clear"
          },
          "last_name": {
            "result": "clear"
          },
          "first_name": {
            "result": "clear"
          },
          "issuing_country": {
            "result": "clear"
          }
        }
      },
      "image_integrity": {
        "result": "clear",
        "breakdown": {
          "image_quality": {
            "result": "clear"
          },
          "supported_document": {
            "result": "clear"
          }
        }
      },
      "police_record": {
        "result": "clear"
      },
      "data_validation": {
        "result": "clear",
        "breakdown": {
          "expiry_date": {
            "result": "clear"
          },
          "date_of_birth": {
            "result": "clear"
          },
          "document_expiration": {
            "result": "clear"
          },
          "document_numbers": {
            "result": "clear"
          },
          "gender": {
            "result": "clear"
          },
          "mrz": {
            "result": "clear"
          }
        }
      },
      "data_comparison": {
        "result": "clear",
        "breakdown": {
          "document_type": {
            "result": "clear"
          },
          "date_of_expiry": {
            "result": "clear"
          },
          "date_of_birth": {
            "result": "clear"
          },
          "document_numbers": {
            "result": "clear"
          },
          "gender": {
            "result": "clear"
          },
          "last_name": {
            "result": "clear"
          },
          "first_name": {
            "result": "clear"
          },
          "issuing_country": {
            "result": "clear"
          }
        }
      }
    },
    "variant": "standard",
    "created_at": "2018-05-08T05:38:40Z",
    "name": "document",
    "sub_result": "clear",
    "status": "complete"
  },
  "email": "7ab73c2ad216c880251179650d13ba6b063cd19bcdd564e9b05b2d5d3947ee35",
  "_id": "bp:5af137ed2ade3e29b62bb75a",
  "raw": {
    "@context": {
      "schema": "http://blockpass.org/api/",
      "given_name": "schema:given_name",
      "family_name": "schema:family_name",
      "address": "schema:address",
      "dob": "schema:dob",
      "phone": "schema:phone",
      "passport": "schema:passport",
      "selfie": "schema:selfie",
      "proof_of_address": "schema:proof_of_address"
    },
    "@did": "bp:5af137ed2ade3e29b62bb75a",
    "@type": "Person",
    "service": {
      "name": "Onfido",
      "logo": "/api/private/image/onfido_cert_logo.png",
      "thumbnail": "/api/private/image/onfido_cert_thumbnail.png"
    },
    "given_name": "a4653401c07a2c7fa5380cb31cc306357c57d06094c6c61b88a7e100915c98ff",
    "family_name": "e6c371d9a774ae850330032a2ea778404e3ca0c3482133d680df183599e1955d",
    "address": "4c54f7acf3fd435c112738837bd289b14616dc089d380a2be8bf020c97c27751",
    "dob": "ef5bb9fb03da52cc0ff2917a520caf8e8d161b27fa3d0dd9ca9c942c347cee8f",
    "phone": "d64cec9375d622a6cbd771cc5b691b36e4a9ce33e98e8157c9c42202b3156751",
    "passport": "a8f06e0a2472132feddc68c42bbe3a508abd91c59d10e03652e43eeef81b3a15",
    "selfie": "3e24fd057965e3e32d733cf240b777cd3cc617560eebaf3d4402dbdb78a97829",
    "proof_of_address": "187db1114251f0842e9a587dd2d879afd165fde10f9c66ad595ae7ef1c93e983",
    "onfido_report": {
      "result": "clear",
      "breakdown": {
        "visual_authenticity": {
          "result": "clear",
          "breakdown": {
            "other": {
              "result": "clear"
            },
            "face_detection": {
              "result": "clear"
            }
          }
        },
        "data_consistency": {
          "result": "clear",
          "breakdown": {
            "document_type": {
              "result": "clear"
            },
            "nationality": {
              "result": "clear"
            },
            "date_of_expiry": {
              "result": "clear"
            },
            "date_of_birth": {
              "result": "clear"
            },
            "document_numbers": {
              "result": "clear"
            },
            "gender": {
              "result": "clear"
            },
            "last_name": {
              "result": "clear"
            },
            "first_name": {
              "result": "clear"
            },
            "issuing_country": {
              "result": "clear"
            }
          }
        },
        "image_integrity": {
          "result": "clear",
          "breakdown": {
            "image_quality": {
              "result": "clear"
            },
            "supported_document": {
              "result": "clear"
            }
          }
        },
        "police_record": {
          "result": "clear"
        },
        "data_validation": {
          "result": "clear",
          "breakdown": {
            "expiry_date": {
              "result": "clear"
            },
            "date_of_birth": {
              "result": "clear"
            },
            "document_expiration": {
              "result": "clear"
            },
            "document_numbers": {
              "result": "clear"
            },
            "gender": {
              "result": "clear"
            },
            "mrz": {
              "result": "clear"
            }
          }
        },
        "data_comparison": {
          "result": "clear",
          "breakdown": {
            "document_type": {
              "result": "clear"
            },
            "date_of_expiry": {
              "result": "clear"
            },
            "date_of_birth": {
              "result": "clear"
            },
            "document_numbers": {
              "result": "clear"
            },
            "gender": {
              "result": "clear"
            },
            "last_name": {
              "result": "clear"
            },
            "first_name": {
              "result": "clear"
            },
            "issuing_country": {
              "result": "clear"
            }
          }
        }
      },
      "variant": "standard",
      "created_at": "2018-05-08T05:38:40Z",
      "name": "document",
      "sub_result": "clear",
      "status": "complete"
    },
    "email": "7ab73c2ad216c880251179650d13ba6b063cd19bcdd564e9b05b2d5d3947ee35"
  },
  "addedToProfileTime": 1525760218959
}
```

## 4. Mobile App <-> Service SSO sequence diagram

![Mobile app sso](Services/img/mobile-app-login.png)

``` mermaid
sequenceDiagram
participant MobileApp
participant Services

MobileApp->>Services: /status
Note right of Services: bpId -> status -> has record -> Sso Complete
Services-->>MobileApp: your kyc status
Note left of MobileApp: status='notFound'
MobileApp->>Services:/login
Note right of Services: create record -> uploadToken
Services-->>MobileApp:upload following data
Note left of MobileApp: requiredFields, certs (ask user)
MobileApp->>Services:/upload
Note right of Services: store data -> Sso Complete
```

## 5. Mobile App <-> Service Register sequence diagram

![Mobile app register](Services/img/mobile-app-register.png)

``` mermaid
sequenceDiagram
participant MobileApp
participant Services

MobileApp->>Services: /status
Note right of Services: bpId -> status -> has record -> finish
Services-->>MobileApp: your kyc status
Note left of MobileApp: status='notFound'
MobileApp->>Services:/register
Note right of Services: create record -> uploadToken
Services-->>MobileApp:upload following data
Note left of MobileApp: requiredFields, certs (ask user)
MobileApp->>Services:/upload
Note right of Services: store data -> finish
```