# Blockpass AuthBackend Services

This document target to build a service handle basic usercase blow using [Blockpass Server SpecV1](https://github.com/blockpass-org/blockpass/wiki/Server_Spec_V1)

## Expected Outcome

1. Using Blockpass Mobile App (V1.1+) scan Blockpass QRCode on our website

2. Mobile App call to our backend server to perform SSO process:

   - Old User: Generate our service `access_token` and return to website

   - New user: Upload user data (email and selfe) from Mobile App in order to registration -> Generate our service `access_token` and return to website

## Blockpass Mobile App behavior

According to [Login sequence chart](https://github.com/blockpass-org/blockpass/wiki/Server_Spec_V1#4-mobile-app---service-sso-sequence-diagram). Blockpass Mobile App will call following endpoints in sequence:

### 1. POST `/status`

Query current status of user. Mobile app will give us `code` and `sessionCode` as paramaters

- `code`: Auth Code. Which our server using this to [bp-api-handshake](https://github.com/blockpass-org/blockpass/wiki/Server_Spec_V1#1-handshake) and [bp-api-queryBlockpassId](https://github.com/blockpass-org/blockpass/wiki/Server_Spec_V1#3-query-blockpassprofile) (Make sure that this request come from Blockpass mobile app)

- `sessionCode`: Website session code. Which we can using [bp-api-sso-complete](https://github.com/blockpass-org/blockpass/wiki/Server_Spec_V1#4-single-sign-on-complete) to send our `service_access_token` back to website

Request Payload Example:

``` javascript
{'sessionCode': '...', 'code': '.......'}
```

---

Our server should do following steps:

1. Perform [BasicAuth](#BasicAuth) using `code` and `sessionCode` -> `blockpassId`.

2. Base on `blockpassId` gathering data and construct [KycRecordStatus](https://github.com/blockpass-org/blockpass/wiki/Server_Spec_V1#1-kycrecordstatus). 

- **Old User**: Since this user already complete our registration process => We create our `service_access_token` and send back to Website via [bp-api-sso-complete](https://github.com/blockpass-org/blockpass/wiki/Server_Spec_V1#4-single-sign-on-complete)

``` javascript
{ 
  identities: [ 
     { slug: 'email', status: 'approved' },
     { slug: 'selfie', status: 'approved' }
   ],
  createdDate: 'ISO-Date-Format'
  status: 'approved' 
}
```

- **New User**: This is not found user. We expect user provide`email` and `selfie` for signUp

``` javascript
{ 
  identities: [ 
     { slug: 'email', status: '' },
     { slug: 'selfie', status: '' } 
   ],
  status: 'notFound' 
}
```

### 2. POST `/login`

When user `notFound` returned by `/status` api. Blockpass Mobile App will call `/login` to begin upload user data procedure.

Request Payload Example:

``` javascript
{'sessionCode': '...', 'code': '.......'}
```

---

Our Server Should Do following steps:

1. Perform [BasicAuth](#BasicAuth) using `code` and `sessionCode` -> `blockpassId`.

2. Create new **DataRecord** with`blockpassId` and **Upload Session** which identities by `one_time_pass` -> (`blockpass_token`, `sessionCode`, `record_id`)

Our Server Response:

``` javascript
{
    nextAction: 'upload', // action code for mobile app
    accessToken: '...',   // one-time password for update data

    // expected fileds and certificates
    requiredFields: ['phone', 'email'],
    certs: ['onfido']
}
```

### 3. POST `/upload`

Mobile app will collect Raw user data, certificate ( asking user permission ) and send request `/uploadData` with user data fields and certificates. Of couse `one_time_pass` in step 1 attached for Authentication

This request body will be format with `multipart/form-data`

Request Payload Example:

``` text
POST  HTTP/1.1
Host: auth-blockpass.org
Cache-Control: no-cache
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="accessToken"

xxxxxxxxxxxxxyyyyyyyy
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="email"

abc@def.com
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="selfie"; filename="image.svg"
Content-Type: image/svg+xml


------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

---

Our server should do following steps:

1. Check `one_time_pass` under `accessToken` params for authentication and restore upload session context

2. Fill user raw data to **DataRecord** and complete user registration flow (We can perform matching user base on their provided data) and create **User**

3. We create our `service_access_token` and send back to Website via [bp-api-sso-complete](https://github.com/blockpass-org/blockpass/wiki/Server_Spec_V1#4-single-sign-on-complete)

## Blockpass Data Exchange

### BasicAuth

ToBeUpdate

### SSO Complete

ToBeUpdate
