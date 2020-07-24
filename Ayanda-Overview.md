## Ayanda

Ayanda Ayanda is an Open Source Android Library that makes it easy to create offline peer-to-peer networks. The Ayanda library allows for Android devices to discover and connect to nearby Android devices and share files and data using peer-to-peer technology entirely offline through a simple interface. This library currently uses:  
* [Bluetooth Classic](https://developer.android.com/guide/topics/connectivity/bluetooth), 
* [Wifi Direct](https://developer.android.com/guide/topics/connectivity/wifip2p), 
* [Network Service Discovery/Local Area Network](https://developer.android.com/training/connect-devices-wirelessly/nsd) 
 for service discovery and to broadcast a service to nearby Android devices. 

## Why the need of this library (and documentation)?
Creating offline networks for Android is challenging due to that different Android OS versions and the varying hardware features across devices. Not all hardware features are standard in Android devices, for example Wifi-Direct is not universally available for Android Devices.

Other inconsistencies: 
* Additionally the same hardware features may differ in performance. In some cases it may take one or two seconds to connect to nearby device, in some instances it may take 10 seconds or more, using wifi direct or bluetooth. 
* In Android 8 and above, [discovering nearby users](https://github.com/bantucracy/ayanda/issues/17) using Wifi Direct requires GPS to be turned on along with the Location permission. 

This repository will help to democratize knowledge around creating Offline Networks for mobile devices. 

## Current Project Status
This project is in Beta stage. It can be used as it is, however essential updates are needed to ensure it is stable. 

## Objectives
### Objective 1 for stability include:
[Activity 1](https://github.com/bantucracy/ayanda/wiki/Objective-1#activity-1-refactoring):
Refactoring: this phase is the initial work to be done and it is meant to update old libraries and code and to create unity and clear expectations within the library. This should be refactored so the discovery, pairing and communication are abstracted to the user.

Activity 2 (code sprint):
Unit Tests:  Unit Tests are needed for Ayanda in order to stabilize it and to address the inconsistencies of varying Android versions and devices. This foundational work will make it easier for community members to participate in the development of Ayanda and will become part of the standard routine for any new feature.
* [ ] Unit Tests for Ayanda's Bluetooth, Wifi and LAN Functionality.
* [ ] Ayanda Sample App for Testing Functionality
* [ ] Refactoring
  * [ ] File format for communicating with nearby devies
  * [ ] Backlog of [issues](https://github.com/bantucracy/ayanda/issues)
  * [ ] Create Manifest listing hardware features for Service Discovery & Service Broadcast
* [ ] Comprehensive Documentation

### Objective 2: Seamless connection and interoperability between devices using data-over-sound.

The purpose of this activity is to introduce ultrasonic sound into the Ayanda library to create better service discovery, pairing and device-agnostic communication between mobile devices that have, at minimum, a microphone and a speaker. This helps to overcome the nuances in discovery and pairing between devices with different hardware and different Android versions. In essence any device that emit sound and listen to sound, and with proper authentication, can communicate and participate. This will be designed through three features:

* [ ] Activity 1.1: Device discovery using data over sound

* [ ] Activity 1.2: Device pairing using data over sound
  * [ ] Transmit manifest over Data over Sound

### Activity 2 (code sprint): Ultrasonic + Bluetooth + Wifi + LAN integration
The purpose of this activity is to abstract the underlying discovery, pairing and communication technologies (LAN, Bluetooth classic, Bluetooth Low Emission, Wifi Direct, Wifi access point, Ultrasonic) in a way that simplifies and standardizes the three main uses of Ayanda: discovery, pairing and data communication between peers. This will allow the library to consider available hardware settings and best decide which particular tool to use when scanning, pairing or connecting.

### Activity 3 (code sprint): End-to-End Encryption when sending bytes between connected devices.

Ayanda will provide a default end-to-end encryption module for securing communication between nearby devices. This replaceable module is useful for providing an out-of-the-box secure solution which will allow developers and activists to worry less about security.

* [ ] Activity 1.1: End-to-End data encryption



