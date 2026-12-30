# Android Integration

Set up the SuprSend React Native SDK on Android with Gradle configuration, package installation, and initialization for push and in-app notifications.

## Installation

### 1. Install Package

**npm**

```sh
npm install @suprsend/react-native-sdk@latest
```

**yarn**

```sh
yarn add @suprsend/react-native-sdk@latest
```

### 2. Add the below dependency

Add the this dependency in project level **build.gradle**, inside **allprojects > repositories**.

```groovy
// build.gradle
allprojects {
  repositories {
    ...
    mavenCentral()  // add this
  }
}
```

### 3. Add Android SDK dependency inside in app level build.gradle.

```groovy
// build.gradle
dependencies {
  ...
  implementation 'com.suprsend:rn:1.0.2' // add this
}
```

> **Note:**
>
> If you get any error regarding minSdkVersion please update it to 19 or more.

## Initialization

### 1. Initialise the Suprsend Android SDK

Initialise the Suprsend android SDK in **MainApplication.java** inside `onCreate` method and just above `super.onCreate()` line.

```java
import app.suprsend.SSApi; // import sdk
...
SSApi.Companion.init(this, WORKSPACE KEY, WORKSPACE SECRET); // inside onCreate method just above super.onCreate() line
```

Replace **`WORKSPACE KEY`** and **`WORKSPACE SECRET`** with your workspace values. You will get them the tokens from **Settings -> API Keys** inside [Suprsend dashboard](https://app.suprsend.com/).

### 2. Import SuprSend SDK in your client side Javascript code.

```javascript
import suprsend from "@suprsend/react-native-sdk";
```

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
