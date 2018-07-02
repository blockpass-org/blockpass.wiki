# ReleaseNote1.3

## Blockpass Mobile 1.3

### Mobile App changelog

- Changes in `country` KYC field: change from using country name to 3-letters country code.
```js
// [old format]: JSON string
{"address":"Oili","extraInfo":"Kos","city":"Oakbc","state":"CO","postalCode":"99999","country":"United States"}
// [new format]: JSON string 
{"address":"Street","extraInfo":"Addition info","city":"City","state":"AL","postalCode":"700000","country":"USA"}
```
- Changes in `phone` KYC field: phone number will be sent along with the country codes that the number belongs to.
```js
// [old format]: string containing phone number
3686656494
// [new format]: JSON string containing phone number data
{"countryCode":"VNM","countryCode2":"vn","phoneNumber":"+84987543212","number":"987543212"}
```
- Update on UI:
    - User will be able to see list of registered Services, allow him/her to quickly view the status / progress of his registration
        <img src="Services/img/1.3.service_screen.jpg" alt="Registed services are display in the home screen for quick access" width="320"/>

    - Improve UI on KYC address screen
        <img src="Services/img/1.3.new_address_ui.jpg" alt="KYC Address screen is improved for better UX" width="320"/>

    - Improve UI on KYC phone screen
        <img src="Services/img/1.3.new_phone_ui.jpg" alt="KYC Phone screen is improved for better UX" width="320"/>
        <img src="Services/img/1.3.new_phone_ui_2.jpg" alt="KYC Phone screen is improved for better UX" width="320"/>

### SDK changelog
