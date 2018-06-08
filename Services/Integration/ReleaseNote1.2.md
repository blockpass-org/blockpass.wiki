# Blockpass Mobile 1.2

## Mobile App ChangeLogs

- Certificate slug ‘onfido’ format deprecated
- New format standard for certificate `onfido-service-cert` and `complyadvantage-service-cert` (and future certificates)
- Update UI of service screens
- Display BPID of current user for each service (local and  staging versions only). Click on BPID to copy to clipboard

![Debug](Services/img/1.2.bpid.png =200x)

- Display HTTP request error for service API (local and  staging versions only)

![Debug](Services/img/1.2.error.png =200x)

## Integration ChangeLogs

### Critical

- add support for new format of certificate “onfido-service-cert”, “complyadvantage-service-cert”  (“onfido” certificate format is deprecated)

### Optional (new features)

- Send push notifications to users via new endpoints
- Reject user fields and add reason of rejection => allow user to re-upload data


