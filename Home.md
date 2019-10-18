# Introduction
# PAL Devices
The PalBleAndroid Library currently supports four PAL Technologies' devices:

[Activator](https://github.com/PALtechnologies/PalBleAndroidExample/wiki/Activator) - A long-term activity and behaviour monitor. With Bluetooth connectivity to access summaries and download data the Activator is a pocket-worn monitor designed to allow an entire year of data collection without charging.

[Activator Micro](https://github.com/PALtechnologies/PalBleAndroidExample/wiki/Activator-Micro) - A miniaturized version of the Activator. Featuring real-time event based data in addition to the data offered by the original Activator, packaged in PAL's iconic micro case with a rechargeable battery able to deliver 14 days of continuous capture.

[LAM](https://github.com/PALtechnologies/PalBleAndroidExample/wiki/LAM) - A version of the Activator specifically designed for use with lower-limb prosthetic monitoring.

[Dynamic Dice](https://github.com/PALtechnologies/PalBleAndroidExample/wiki/Dynamic-Dice) - An interactive teaching tool that streams real-time accelerometer data, to help understand how accelerometery converts raw signals into useful data.

# Getting Started
This example application is a great place to get started developing with PAL devices. It’s currently setup to demonstrate the Activator Micro, but interacting with PAL’s other devices follows a very similar pattern.

To get started please clone this repository to your local machine. Alternatively, if you’d like to feed back into the project, feel free to fork the project and make a pull request with your changes.
## Structure
The application has a three-element structure; Application, Activity, and Service.
### Application
This provides static access to the single instance of `PalBle` that will exist throughout the application. `PalBle` is one of the core components of the library, and helps handle much of the complexity of working with Bluetooth devices for you.
### Activity
`MainActivity` is a standard Android activity, and as such is linked to `activity_main.xml` in the res/layout folder for its visual appearance. 

Much of the library works through you implementing interfaces where you can respond to outputs from the PAL device.

The example app implements both `ScanListener` and `PalActivatorMicroListener`. As the names imply, `ScanListerner` deals with scanning for devices – this is the first step in finding new devices to communicate with, while `PalActivatorMicroListener` deals with communicating specifically with an Activator Micro device.
#### Scanning
The app demonstrates using [`ScanParameters`](/components/scan_parameters/) to start a scan looking for a specific serial number that’s gathered from the UI. All PAL devices have a unique serial number that allows them to be individually identified. The scan is started using the `PalBle` instance from the `ExampleApplication`. The results of the scan (any found devices within range) are returned via the `onScanResultsChanged` interface. Here you’ve got the opportunity to do any extra checks upon the device, for example using the information returned by the `PalDevice` method [`getAdvertisingInfo()`](/components/advertising_info/). Once you’re happy you found the right device, you may start a connection.
#### Connecting
The app demonstrates four types of standard (discreate) connection.
##### Summary Connection
The `connectForSummary(String key)` method attempts to connect to the Activator and fetch the daily and hourly summary. It takes a 64-bit encoded web-safe formatted string of a 128-bit [encryption key](#) which is used to ensure the mobile device is authorised to communicate with the Activator.

If this is the first use the of the Activator it may be in sleep mode – this is an ultra-low power mode where no data is collected by communication channels are open. The library will automatically wake up a sleeping device and initialise it. If an Activator is sleeping you may have to hold it close to the mobile device, as the communication range is reduced to save power. Information about this waking process is made available via the `onWake…` methods of the `PalActivatorMicroListener` interface.

Once the summaries have been retrieved from the Activator, they are returned via the `onSummary` method of the `PalActivatorMicroListener`. This returns the [`ActivatorMicroSummaies`](#) object which contains the available summary information, which includes: step count, lying time, sitting time, upright time, and stepping time (with all times in seconds). The example app prints this information for both the current hour (last 60 minutes) and current day to screen.

Upon fetching the summaries, the connection is automatically closed.
##### Download Connection
Following disconnection of fetching the summary data the example app reconnects to download the sored detailed data via the `connectForDownload()` method of the `PalDevice` object. Depending upon the amount of stored data (the Activator Micro may store several months of data) this process may take up to a few minutes, with typical rates of 1-2 seconds per day of data. The progress of data transfer may be observed via the `onDownloadProgress` interface method.

Upon completion of download the `onDownloadFinished` method returns the [`DownloadInfo`](#) object. This contains the downloaded data and associated metadata. The app demonstrates have the `getDatx()` method may be used to save a `.datx` format data file to the mobile devices `Documents/uActivator` folder. This fill may be opened in the modern PALanalysis software (pending update as of 18/10/19).

As with the summary connection, once the download is completed the connection is automatically closed.
##### Delete Connection
The all also demonstrates how the `connectForDelete()` method may be used to clear both summary and all long-erm data from the Activator. Doing so between participants allows for the greatest degree of data protection.

To reduce the risk of the accidental deletion of data, it is implemented as a two-stage process. Once the deletion connection has been established the `onDeleteArmed()` interface method is returned. The `delete()` method should then be called upon the Activator. The `onDeleteFinished()` interface method is called once all data has been deleted.
##### DFU Connection
DFU or Device Firmware Update is the mechanism by which the firmware onboard the Activator Micro may be updated wirelessly. This is demonstrated by the app where a firmware file is fetched from the mobile devices `Documents/uActivator/fw` folder. Applying new firmware to an Activator will delete the current daily summaries, but it will not delete the detailed data stored within memory.
### Service
`ContinuousService` is a foreground service that maintains a continuous connection to an Activator Micro and displays the real-time updating results upon a notification panel. It extends upon the `ActivatorMicroService` and allows the client to decide how to react to the different events of the Activator.

The example application overrides several event methods from `ActivatorMicroService` to display messages and trigger tactile cues for the user.
#### `onConnect`
Called when a connection is established. This may be called more than once if the connection fails, for example if the mobile device and Activator are too far apart.
#### `onDisconnect`
Called when the connection is closed or fails. When this is called the library will automatically attempt to reconnect to the Activator.
#### `onPostureEvent`
Called each time the Activator detects a change in posture. The `EventType` has four values; `SIT_TO_STAND`, `STAND_TO_SIT`, `SIT_TO_STAND_CONFIRMED`, and `STAND_TO_SIT_CONFIRMED`. The first events are sent immediately upon posture change, the ‘confirmed’ events are sent once the individual has stayed in the new posture for five seconds.
#### `onSitToStandConfirmed`
Called by `onPostureEvent` for confirmed sit to stand events.
#### `onStandToSitConfirmed`
Called by `onPostureEvent` for confirmed stand to sit events.
#### `onStepEvent`
Called each time a step is detected. Please note steps with the worn leg are detected.
#### `onSedentaryAlarm`
The Activator Micro currently has a 30-minute sedentary alarm that is sent after 30-minutes of sitting is detected.
#### `onEvent`
Called each time an event is received, these may be filtered using the `EventType`. The ‘EPOCH’ type is sent each time the Activator completes a 15 second epoch.
#### `onChageEvent`
Called every minute when the Activator is plugged in to charge. This value should decrease from 1.0 V to 0.1 V as the Activator is charged.
#### `onBatteryEvent`
Called every minute when the Activator is in use. This value should decrease from 3.9 V to 3 V as the battery is drained. Below 3 V the Activator will enter a hibernation mode and cease data collection.
#### `onSummaryUpdate`
Called every time new summary data is retrieved. This returns the `ActivatorMicroContinuousSummaries` object which extends the `ActivatorMicroSummaries` object to include time in the current posture bout. Internally the library fetches a new summary every 15 second epoch.

The example application `ContinuousService` keeps a reference to the `ActivatorMicroContinuousSummaries` instance. This is updated in real-time each time an event occurs and the example application uses this to display a sub-section of the current results in the notification panel.

