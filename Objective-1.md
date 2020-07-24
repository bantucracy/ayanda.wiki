## Objective 1

## Activity 1: Refactoring

Activity 1: Refactoring:
1. Refactored Ayanda to [only discover Ayanda enabled devices when using WiFi Direct](https://github.com/bantucracy/ayanda/pull/54/commits/25bb4bb3ea5c5fbc30a68f349469f58dd608ae7a), in the past it was discovering all nearby WiFi Direct devices that were broadcasting, overwhelming Ayanda.

To successfully limit our discovery enabled Ayanda devices, we unveiled an undocumented work-around from the Android libraries, which is that to a device must first broadcast itself before it is discovered.  
 

2. Made [WifiDirect more robust](https://github.com/bantucracy/ayanda/pull/54/commits/e5428d2daf06cf6e33af700a5d470437c48b374d) by

  * checking if wifi direct is supported,  if wifi is enabled
  * improved error messaging (when wifi is turned off for example the library opens a dialog box where a user can click to enable wifi) – before this feature Ayanda would silently fail if Wifi was turned off. 
  * [Custom Device Name, Service Name, and DNS TxtRecords](https://github.com/bantucracy/ayanda/pull/54/commits/c158605d2359f04f7e9d3fd4f674d918adb585fa) when discovering and broadcasting – make it easy for developers to config Ayanda by being able to uniquely identify their services and each device uniquely that’s using their service.
  * Alert the user if they are a [client or server](https://github.com/bantucracy/ayanda/blob/0eac0065c0ec79f606d8cc7936038551fd743f02/ayanda/src/main/java/sintulabs/p2p/Ayanda.java#L173-L179) during an Ayanda connection – this allows app developer to create custom server functionality or custom client functionality. 

3. [commit](https://github.com/bantucracy/ayanda/pull/54/commits/e02252ab59e6f6377091b4e4e458b51f0b018ad2) Refactored Ayanda to be only setup once during the lifetime of the session – default behavior Ayanda would be setup multiple times during Activity/Fragment life cycles.   

4. [A Messenger Test App](https://github.com/bantucracy/messenger) for verifying ongoing Ayanda features.