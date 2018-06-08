<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Blockpass Mobile 1.2](#blockpass-mobile-12)
  - [Mobile App ChangeLog](#mobile-app-changelog)
  - [SDK ChangeLog](#sdk-changelog)
    - [Critical (must be updated)](#critical-must-be-updated)
    - [Optional (new features)](#optional-new-features)
  - [Steps to upgrade a NodeJS integration](#steps-to-upgrade-a-nodejs-integration)
  - [Steps to upgrade a Python integration](#steps-to-upgrade-a-python-integration)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Blockpass Mobile 1.2

## Mobile App ChangeLog

- Certificate slug ‘onfido’ format `deprecated`

- New format standard for certificate `onfido-service-cert` and `complyadvantage-service-cert` (and future certificates)

- Update UI of service screens

    - User profile under review by service

        ![User profile under review by service](Services/img/inreview.png)

    - Some identity fields user should correct

        ![Some identity fields user should correct](Services/img/rejected.png)

    - Kyc process completed

        ![Kyc process completed](Services/img/approve.png)

- Display BPID of current user for each service (local and  staging versions only). Click on BPID to copy to clipboard

    ![Debug](Services/img/1.2.bpid.png)

- Display HTTP request error for service API (local and staging versions only)

    ![Debug](Services/img/1.2.error.png)

## SDK ChangeLog

### Critical (must be updated)

- add support for new format of certificate “onfido-service-cert”, “complyadvantage-service-cert”  (“onfido” certificate format is deprecated)

### Optional (new features)

- Send push notifications to users via new endpoints
- Reject user fields and add reason of rejection => allow user to fix data and re-upload

## Steps to upgrade a NodeJS integration

- Get the last version of the [Javascript Server SDK](https://github.com/blockpass-org/blockpass-serversdk) (example included)

- **(Critical)** Change configuration to allow reception of new certificates [onfido-service-cert]((https://github.com/blockpass-org/blockpass/wiki/Server_Spec_V1#31-onfido-service-cert-version-12)) and [complyadvantage-service-cert](https://github.com/blockpass-org/blockpass/wiki/Server_Spec_V1#32-complyadvantage-service-cert-version-12)

``` javascript
// old:
    OPTIONAL_CERTS: ['onfido']

// new:
    OPTIONAL_CERTS: ['onfido', "onfido-service-cert", "complyadvantage-service-cert"]

```

- **(Optional)** Send push notification to user using [SendPushAPI](https://github.com/blockpass-org/blockpass/wiki/Server_Spec_V1#4-send-user-online-push-notification) endpoint

``` javascript

//...

const response = await serverSdk.userNotify({
    title,
    message,
    bpToken: kycRecord.bpToken
})

const { bpToken } = response

// SDK will check if token expired and need to be refreshed
// In that case, we update the kycRecord with new bpToken value
if (bpToken != kycRecord.bpToken) {
    kycRecord.bpToken = bpToken
    await kycRecord.save()
}

```

- **(Optional)** Return user-friendly identity verification status to mobile app. [More details](https://github.com/blockpass-org/blockpass/wiki/Server_Spec_V1#1-kycrecordstatus)

  - `received`: data received by service and under review
  - `approved`: data fields approved by service
  - `rejected`: data rejected by service. Dashboard operator can provide comment
        => Mobile app will prompt user to update rejected fields
  - `missing`: data fields missing - probably due to upload error
        => Mobile app will prompt user to re-upload missing data

``` javascript

//...
async function queryKycStatus({ kycRecord }) {
    const { status, identities, certs } = kycRecord

    const identities_status = Object.keys(identities).map((key) => {
        const itm = identities[key]
        const { slug, status, comment } = itm;
        return {
            slug,
            status,
            comment
        }
    })

    const certs_status = Object.keys(certs).map((key) => {
        const itm = certs[key]
        const { slug, status } = itm;
        return {
            slug,
            status
        }
    })

    return {
        status,
        message: 'This process usually take 2 working days',
        createdDate: new Date(),
        identities: identities_status,
        certificates: certs_status
    }
}
```

## Steps to upgrade a Python integration

[updating]
