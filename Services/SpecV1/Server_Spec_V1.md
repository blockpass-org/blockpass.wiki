<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents** 

- [Targets:](#targets)
- [Prerequisites](#prerequisites)
- [I. Blockpass API](#i-blockpass-api)
  - [1. Handshake](#1-handshake)
  - [2. Refresh AccessToken](#2-refresh-accesstoken)
  - [3. Query BlockpassProfile](#3-query-blockpassprofile)
  - [4. Single Sign on Complete](#4-single-sign-on-complete)
- [II. Service Endpoints](#ii-service-endpoints)
  - [1. /status](#1-status)
  - [2. /register and /login](#2-register-and-login)
  - [3. /uploadData:](#3-uploaddata)
- [III. MobileApp Data Exchange:](#iii-mobileapp-data-exchange)
  - [1. KycRecordStatus:](#1-kycrecordstatus)
  - [2. Multipart-UploadData](#2-multipart-uploaddata)
  - [3. Available Identities And Certificates:](#3-available-identities-and-certificates)
  - [4. Mobile App <-> Service SSO sequence diagram](#4-mobile-app---service-sso-sequence-diagram)
  - [5. Mobile App <-> Service Register sequence diagram](#5-mobile-app---service-register-sequence-diagram)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Targets:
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
* Authorize with Blockpass server (using `auth code` provided by mobile app). If this code is correct Blockpass server will return `BlockpassToken`

**Endpoint**: `/api/v0.3/oauth2/token`

**Method**: POST

**Header**:
* Content-Type: application/json

**Body(json)**:
* client_id: `$CLIENT_ID`
* client_secret: `$CLIENT_SECRET`
* code: Blockpass Mobile auth code
* grant_type: must be `authorizationcode`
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
* Re-issue a new `BlockpassToken`

**Endpoint**: `/api/v0.3/service/renewStoc`

**Method**: POST

**Body(json)**:
* stoc: `BlockpassToken.access_token`
* stoc_refresh: `BlockpassToken.refresh_token`
* client_secret: `$CLIENT_SECRET`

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
* Query User Blockpass Profile, requires a `BlockpassToken`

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
* Single Sign-on completes with Service's `extraData`. Browser will receive that `extraData` via WebSdk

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

* Mobile app communicates with Service to query user [KycRecordStatus](#1-kycrecordstatus) status

**Method**: POST
**Header**:
* Content-Type: application/json

**Body(json)**:
* code: `auth code`
* sessionCode (optional): SSO Session Code


**Response(json)**:
* [KycRecordStatus](#1-kycrecordstatus)

**Suggested Flow**: 
1. [Handshake](#1-handshake) using mobile provided `auth code` -> **BlockpassToken**
2. [Query BlockpassProfile](#3-query-blockpassprofile) -> Get **BlockpassProfileId** 
3. Query Your database and generate  [KycRecordStatus](#1-kycrecordstatus) => Return to client
4. Generate SSOPayload and forward to [Single Sign on Complete](#single-sign-on-complete) (optional if sessionCode existed )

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

//Existing user record status 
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

* Mobile app calls to start registration / login process. Service should return `nextAction` to instruct Mobile app what it should do next
    * `nextAction`: What client should do next:
      * *none*: do nothing
      * *upload*: perform user's data upload (following fields below required)
    * `accessToken`: one-time password using for next action `/uploadData`
    * `requiredFields`: Required Identity fields user must provide
    * `certs`: certificate that Services expects from User **(optional, User can choose whether to send or not)**

* Note: 
    * More information on `requiredFields` & `certs` can be found in section [Fields and Certificates](#1-available-identities-and-certificates)
    * `requiredFields` and `certs` list must be approved by Blockpass. If not Mobile application will **decline sending those data to Service**.
    * `/register` will be called when User presses Register on Mobile App. **sessionCode is not included in the request**.
    * `/login` will be called when Mobile App consumes QR code via Website. 

**Method**: POST

**Header**:
* Content-Type: application/json

**Body(json)**:
* code: `auth code`
* sessionCode (optional) : SSO Session Code

**Response(json)**:
``` javascript
{
    nextAction: 'upload',
    accessToken: '...', // one-time password for update data
    requiredFields: ['phone', 'email'], 
    certs: ['onfido']
}
```

**Suggested FLow**: 
1. [Handshake](#1-handshake) using Mobile's `auth code` -> **BlockpassToken**
2. [Query BlockpassProfile](#3-query-blockpassprofile) -> Get **BlockpassProfileId** 
3. Generate SSOPayload and forward to [Single Sign on Complete](#single-sign-on-complete) (optional if sessionCode is existed AND Profile is in good status)
4. Query Your database and generate  [KycRecordStatus](#1-kycrecordstatus) => Base on that status. Generate submit data session: 
    * accessToken: one-time password for next `uploadData` session 
    * requiredFields, certs: List of fields or certificate Service needs user to provide

### 3. /uploadData: 
**Purpose**: 
* Mobile app checks for require fields, asks for User permission and upload data and certificate (optional)) to Service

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

**Suggested Flow**: 
1. Check `accessToken` and restore uploadData session. Which created above on `/login` or `/register` endpoints
2. Consume User raw-data 
3. Generate SSOPayload and forward to [Single Sign on Complete](#single-sign-on-complete) (optional if sessionCode existed from uploadData session - redirect from `/login` )




## III. MobileApp Data Exchange:

### 1. KycRecordStatus:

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
            status: 'received|rejected|approved|missing',
            comment: 'reviewer comment'
        },
        //....
    ],
    certificates: [
        {
            slug: 'slug name',
            status: 'received|rejected|approved|missing',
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
|          | missing      | User data corrupts (mostly by network problem in previous upload session)         |
| inreview |              | User identity is in review process            |
|          | rejected     | User identity is rejected. Notice user to reupload. In this case Service must provide reason in `KycRecordStatus.Identities.comment` field |
|          | approved     | User identity is accepted                     |
| approved | *            | Review process is done (Service may proceed to issue Certificate for User)                            |


### 2. Multipart-UploadData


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

### 3. Available Identities And Certificates:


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
| onfido            | String        | Onfido certificate       |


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

### 4. Mobile App <-> Service SSO sequence diagram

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

### 5. Mobile App <-> Service Register sequence diagram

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