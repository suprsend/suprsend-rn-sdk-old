# iOS Integration

Add the SuprSend React Native SDK to the iOS side of your app with Swift bridging headers, CocoaPods install, and AppDelegate setup for notifications.

## Installation

### 1. Install Package.

**npm**

```sh
npm install @suprsend/react-native-sdk@latest
```

**yarn**

```sh
yarn add @suprsend/react-native-sdk@latest
```

> **Note:** If you are upgrading the SDK version, run `pod update` inside **ios** folder.

### 2. Adding Swift support and Bridge header

This step is needed only if your react native project iOS side doesn't support swift language.

To check for swift support in Xcode, open `Project Settings --> Build Settings --> Swift Language Version` (attached image). If entry is present, you already have swift support in your project.

![Swift Language Version entry in Xcode Build Settings](images/6382d706-e2f8-41dc-b166-613e46a5b5ac.png)

If your project doesn't support swift then its mandatory to add Swift support in your project by following the steps below.

* Open "xcodeworkspace" file inside iOS folder. This will open Xcode.

* Add Swift file to project like shown below.

  ![Adding a new Swift file to the project in Xcode](images/2dadcb0-Screenshot_2022-05-19_at_5.47.31_PM.png)

* Select **Swift File** and click on **`Next`** button.

* Now give a suitable name to your file and click Create.

* After that popup will be shown asking to configure Objective-C bridge header. Click on **`Create Bridge Header`**.

  ![Create Bridge Header popup in Xcode](images/4e4d8ea-Screenshot_2022-05-19_at_6.02.20_PM.png)

Thats it! your React native iOS project can now understand code written in Swift language.

### 3. Inside PodFile change iOS platform version to 13 or greater if it's less than 13.

```ruby
# PodFile
platform :ios, '13.0' # this version has to be 13 or greater
```

### 4. Run pod install from inside iOS folder.

```sh
pod install
```

### 5. Update the Target

SuprSend SDK needs an iOS deployment target of 13 or above, update the target as given in below image if needed.

![iOS Deployment Target setting in Xcode](images/18650ad-Screenshot_2022-07-27_at_12.36.03_PM.png)

## Initialization

### 1. AppDelegate changes

In **AppDelegate** add the below code inside `didFinishLaunchingWithOptions` method, just before last returning line. Refer any one of code snippet below based on your projects AppDelegate file language.

**AppDelegate.m**

```objectivec
#import <SuprSendSdk/SuprSendSdk-Swift.h> //add this

...

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
  ...
  SuprSendSDKConfiguration* configuration = [[SuprSendSDKConfiguration alloc] initWithKey:@workspace_key secret:@workspace_secret]; // add this line
  [SuprSend.shared configureWithConfiguration:configuration launchOptions:launchOptions]; // add this line
  return YES;
```

**AppDelegate.swift**

```swift
import SuprSendSdk // Add this

...

override func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey : Any]? = nil) -> Bool {
  ......

  // Add below 2 lines
  let suprSendConfiguration = SuprSendSDKConfiguration(withKey: "your_workspace_key", secret:"your_workspace_secret")
  SuprSend.shared.configureWith(configuration: suprSendConfiguration, launchOptions: launchOptions)

  return super.application(application, didFinishLaunchingWithOptions: launchOptions)
}
```

### 2. Replace workspace_key and workspace_secret

Replace the **`workspace_key`** and **`workspace_secret`** with your workspace values. You will get both the tokens from **Settings -> API Keys** in [SuprSend dashboard](https://app.suprsend.com/).

## Logging

By default the logs of SuprSend SDK are disabled. You can enable the logs just in debug mode while in development by the below condition.

```javascript
suprsend.enableLogging(); // available from v2.0.2

// deprecated from v2.0.2
suprsend.setLogLevel(level)
suprsend.setLogLevel("VERBOSE")
suprsend.setLogLevel("DEBUG")
suprsend.setLogLevel("INFO")
suprsend.setLogLevel("ERROR")
suprsend.setLogLevel("OFF")
```
