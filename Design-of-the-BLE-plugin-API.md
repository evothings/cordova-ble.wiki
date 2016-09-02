This is a design document for the updated BLE plugin API.

The purpose of this document is to discuss an updated BLE plugin API.

## Background

The BLE plugin API is rather low-level as it is. The EasyBLE library was created to make the plugin API easier to use. 

Having a library on top of the plugin API has however been a source of confusion. The Evothings library structure for EasyBLE has also been overly complex and hard to use (much because of async script loading and lack of a single distribution JS file, which has been fixed now).

Then there is also the Web Bluetooth library implemented in Bleat (and the Bleat Classic API), which is available for the BLE plugin.

This results in 3-4 different APIs to choose from, with varying degree of abstraction level.

We have decided to revise the BLE plugin library structure. The purpose of this document is to discuss the future direction of the BLE plugin API and high-level libraries.

## Proposal

We are currently proposing the following:

* Deprecate the EasyBLE library since it is overlapping with the BLE plugin API and has caused confusion.
* Introduce a few new functions from EasyBLE to the BLE plugin API, to make the API more straightforward to use.
* Focus on Web Bluetooth as high level BLE API, since it is a promising standard likely to become widespread among JavaScript developers.

Work on updated BLE plugin API is in progress in the following branch, please feel free to comment and contribute: https://github.com/mikaelkindborg/cordova-ble/tree/new-api

Feedback on this proposal is most welcome.

## Updated BLE plugin API

With some additions to the BLE plugin it can become much more straightforward to use, and thus eliminate the need for EasyBLE.

The plugin API will still be fully backwards compatible.

This section will outline the BLE plugin API extensions in progress in this branch: https://github.com/mikaelkindborg/cordova-ble/tree/new-api

### Making is easier to find services, characteristics and descriptors

One thing that requires to write your own code in the BLE plugin API is to get handles for services, characteristics and descriptors. Function readAllServiceData() helps to read services, characteristics and descriptors, but to find the object with the handle for use in the other functions, you need to search the service tree manually.

Three new functions can help with this:

* `evothings.ble.getService(services, uuid)`
* `evothings.ble.getCharacteristic(service, uuid)`
* `evothings.ble.getDescriptor(characteristic, uuid)`

## EasyBLE

The plan is to deprecate EasyBLE and recommend using the updated BLE plugin API, or Web Bluetooth.

TODO: Add futher notes aboyt EasyBLE.

## Web Bluetooth

TODO: Add notes about Web Bluetooth.

## Reference devices

We are using NRF52 as a reference device and also the TI SensorTag CC2650 for the BLE API development.

For future examples, one idea is to use the Heart Rate service, as specified by the Bluetooth standard:

https://www.bluetooth.com/specifications/gatt/services

https://www.bluetooth.org/docman/handlers/downloaddoc.ashx?doc_id=239865

A heart rate service can be implemented on NRF52 and be used for testing.


