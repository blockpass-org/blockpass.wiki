# Target

This document gives a brief introduction on how to integrate your front-end(Web or Mobile App) with Blockpass system.

## Prerequisites
Service front-end will need following information to connect with Blockpass APIs:
- `$CLIENT_ID`: ID for Service
- `$BASE_URL`: base url to request Blockapss APIs

At the moment these information will be provided directly from Blockpass team. Later Services can use Blockpass Developer page to generate these infos respectively.

Service side will need to give Blockpass team the list of required KYC fields that they want User to provide (eg name, dob, selfie, Onfido certificate etc...)

Service side will need to implement Server Sepcification along with this document 


# Client Blockpass APIs

### 1. Create SSO SessionCode

**Purpose**: 
* Client create new SSO session. After that
    *  Create new [QR code](#QRCode-format) for Website
    *  [App-link](#App-link-Format) paramater for Mobile app


**Endpoint**: `/api/v0.3/service/register/${clientId}`
**Method**: POST
**Header**:
* Content-Type: application/json

**Response**: 
* **BlockpassToken** (JSON):
``` javascript
{
  "status": "success",
  "session": "b052cb34-faed-47b4-b1bb-ac38c718eace"
}
```

### 2. Query status of SessionCode

**Purpose**: 
* Client monitor SessionCode status 

**Endpoint**: `/api/v0.3/service/register/${session}`
**Method**: GET
**Header**:
* Content-Type: application/json

**Response**: 
* [SessionCodeStatus](#SessionCodeStatus) (JSON):

Example
``` javascript
{
  "status": "success", // created|processing|success|failed
  "extraData": {
      "sessionData": "b052cb34-faed-47b4-b1bb-ac38c718eace",
      "extraData": {
          // service custom data
      }
  }
}
```

# MobileApp Data Exchange

## QRCode format 

Web browser display QRCode contain json format below in order Mobile app can perform SSO

``` javascript
{
  "clientId": "...",
  "session": "b052cb34-faed-47b4-b1bb-ac38c718eace"
}
```

## SessionCodeStatus

Session Code Status returned by Blockpass Apis. 

Note:
* When SessionCode change to state `processing`. QRCode can't consumed by MobileApp any more. (Client must request new session in case previous login failed )

Example
``` javascript
{
  "status": "created", 
  "extraData": ""
}
```

Status:

| status      | Description 
| --------    | --------
| created     | SSO session created
| processing  | SSO consumed by Mobile app. Data exchange between Mobile app and Service endpoints is processing
| success     | SSO session processing complete
| failed      | SSO session processing failed




## App-link Format 
To be update in V2