## Installation (Android Studio)
There are two methods to install Ayanda:
Importing Ayanda as a Module, or "linking" to Ayanda.
### Import as Module
1. Git clone Ayanda or Download as Zip file.
2. If downloaded as Zip file, unzip file.
3. [File] -> [New] -> [Import Module] -> Go to Ayanda folder and click the Ayanda sub-folder.
This will update the `settings.grade` file to add ayanda module: `include ':app', ':ayanda'`.

### Linking
1. Steps 1 & 2 from above as they apply
2. Within `settings.grade` add the following two lines
```
include ':app', ':ayanda'
project (':ayanda').projectDir = new File('path/to/ayanda/project/folder')
```
Note: The "ayanda" folder is not the root folder for Ayanda but is the "ayanda" folder contained within "ayanda".
Example of [sample implementation](https://github.com/bantucracy/messenger/blob/develop/settings.gradle).

4. When first declaring the Ayanda class (`private Ayanda ayanda;`...) You may see an error message in Android Studio that suggests to "add dependency on module 'ayanda'". This is the equivalent of going to `app/build.grade` and adding the following line: `compile project(path: ':ayanda')`.


## Usage
 [The example app](https://github.com/bantucracy/ayanda/tree/c6399d5fbbb9c74a1ba5868384b1be724cc68ea0/app/src/main/java/sample) shows how to use Ayanda to discover devices on the local network, through Wifi Direct
and through Bluetooth classic. Actions to be taken when nearby devices are discovered by each discovery method
are defined by user defined interfaces.

```java
/* Ex: Discovering Devices on Local Network
  *peers* is an ArrayList to store Lan peers discovered.

*/

// Define how to respond when nearby devices are discovered on network
private List peers = new ArrayList();
private List peerNames = new ArrayList();
private ArrayAdapter<String> peersAdapter = null;
ILan iLan = new ILan() {
    @Override
    public void deviceListChanged() {
        // Clear the list of discovered peers
        peers.clear();
        peerNames.clear();
        peersAdapter.clear();
        // update list with all peers within range
        peers.addAll(a.lanGetDeviceList());
        for (int i = 0; i < peers.size(); i++) {
            Lan.Device d = (Lan.Device) peers.get(i);
            peersAdapter.add(d.getName());
        }
    }
};

a = new Ayanda(this, null, iLan, null);
a.lanDiscover();
// INFO: lanDiscover() automatically makes an HTTP connection to services discovered
```

To share a file using NSD (LAN)
```java
/* Share a file to nearby devices through LAN */

String filePath = "sdcard/somepic.jpg";
// NearbyMedia is a helper class to describe a file
NearbyMedia nearbyMedia = new NearbyMedia();
nearbyMedia.setMimeType("image/jpeg");
nearbyMedia.setTitle("pic");
nearbyMedia.setFileMedia(new File(filePath));

//get a JSON representation of any metadata we want to share
Gson gson = new GsonBuilder()
        .setDateFormat(DateFormat.FULL, DateFormat.FULL).create();
nearbyMedia.mMetadataJson = gson.toJson("key:value");

// Share the file to devices on LAN registered for current service
try {
    // Will store on nearby device's "Download" folder.
    a.lanShare(nearbyMedia);
} catch (IOException e) {
    e.printStackTrace();
}
```

Discovering nearby devices by WifiDirect
```java
/* Discovering nearby devices by WifiDirect */
private List peers = new ArrayList();
private List peerNames = new ArrayList();
private ArrayAdapter<String> peersAdapter = null;

a = new Ayanda(this, null, null, new IWifiDirect() {
        @Override
        public void wifiP2pStateChangedAction(Intent intent) {

        }

        // Decide what to do when the list of nearby devices changes
        @Override
        public void wifiP2pPeersChangedAction() {
            peers.clear();
            peers.addAll(a.wdGetDevicesDiscovered() );
            peerNames.clear();
            for (int i = 0; i < peers.size(); i++) {
                WifiP2pDevice device = (WifiP2pDevice) peers.get(i);
                peersAdapter.add(device.deviceName);
            }
        }

        @Override
        public void wifiP2pConnectionChangedAction(Intent intent) {
        }

        @Override
        public void wifiP2pThisDeviceChangedAction(Intent intent) {
        }
    });
    
a.wdDiscover();
```
Sharing a file (bytes) using Bluetooth
```java
private List peers = new ArrayList();
private List peerNames = new ArrayList();
private ArrayAdapter<String> peersAdapter = null;

  a = new Ayanda(this, new IBluetooth() {
            @Override
            public void actionDiscoveryStarted(Intent intent) {}

            @Override
            public void actionDiscoveryFinished(Intent intent) {}

            @Override
            public void stateChanged(Intent intent) {}

            @Override
            public void scanModeChange(Intent intent) {}

            @Override
            public void actionFound(Intent intent) {
                peersAdapter.clear();
                peersAdapter.addAll(a.btGetDeviceNamesDiscovered());
                devices = a.btGetDevices();
            }

            @Override
            public void dataRead(byte[] bytes, int length) {
                String readMessage = new String(bytes, 0, length);
                Toast.makeText(BluetoothActivity.this, readMessage, Toast.LENGTH_LONG)
                        .show();
            }

            // Send "Hello World" after connecting to a device
            @Override
            public void connected(BluetoothDevice device) {
                String message = "Hello World";
                try {
                    a.btSendData(device, message.getBytes()); // maybe a class for a device that's connected
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
        }, null, null);
        // Discover nearby Bluetooth devices paired or not
        a.btDiscover();
        // Connect to device from list
        @Override
        public void onItemClick(AdapterView<?> adapterView, View view, int pos, long l) {
            BluetoothDevice device = devices.get(peerNames.get(pos));
            a.btConnect(device); // will trigger "connected" event
        }

  /* register the broadcast receiver with the intent values to be matched */
    @Override
    protected void onResume() {
        super.onResume();
        a.wdRegisterReceivers();
    }

    /* unregister the broadcast receiver */

    @Override
    protected void onPause() {
        super.onPause();
        super.onPause();
        a.wdUnregisterReceivers();
    }
}
```
See [Example App](https://github.com/bantucracy/sample-ayanda) for more specific implementation details.
The peer-to-peer functionality is acted upon by interfaces, which are called by broadcast receivers. When setting up Ayanda, always keep in mind to:
1. Supply the necessary interface
2. Register and Unregister Receivers.
3. If using Wifi Direct or NSD (LAN) supply a custom Server and Custom client class. In these two connection modes, the devices take on a client-server relationship.

## Webservers for NSD & WifiDirect
Using NSD/Local Area Network and WifiDirect to connect peers is essentially using traditional Socket connections. Once a connection has been established a _client_ _server_ relationship is established. Ultimately the Android OS decides who is the _groupOwner_. The _groupOwner_ is treated as the _server_ in the server-client relationship. 

The server the user provides must implement the _IServer_ interface. The _IServer_ implementation must be passed to Ayanda by calling Ayanda's `setServer(IServer interface, int hostPort)` method.

### Permissions
Permissions must be granted for Location, Network.