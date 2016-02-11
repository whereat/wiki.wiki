#Research Initiatives/Spikes

##React Native
Redux, Immutable.js

#####Considerations:

- API client must implement HPKP
	- We currently have this in Java, and it will likely stay there. We will need to duplicate this work in Objective-C/Swift for the iOS implementation.
- We need an encrypted data store for at least PGP Keys, possibly for all data. 
	- Ideal solution would be to encrypt the client redux store. Has this been done?
	- We might still have to keep Keys in a native keystore. Other data could go in the redux store.
	- React Native provides a layer on top of native LocalStorage:  [AsyncStorage](https://facebook.github.io/react-native/docs/asyncstorage.html#content)

#####Transition to React Native from existing architecture
1. Create and publish separate repositories for
* Android Location Module
* IOS Location Module
* Android Map Component
* IOS Map Component\
2. Integrate above repositories in React Native Repo
3. Create IOS API
4. Move existing Android app to React Native Repo
5. Kill Android Repo

####Android Custom MapView Component
######Potential Architecture
![](https://github.com/whereat/wiki/blob/master/images/AndroidCustomMapViewComponent.png)
######Inspirations
[Android Implementation of MapView Component Using Google Maps](https://github.com/lelandrichardson/react-native-maps)
* Look at AirMapView and AirMapManager

[Connect existing Android code to React](https://facebook.github.io/react-native/docs/embedded-app-android.html#content)


##Block Chaining

##Server vs No Server

##Google Map alternative

##Fused Location Provider API
- Our issue with using Fused Location Provider API is that it's not open source and we aren't sure what Google will log. It also requires significantly more setup than the older and less performant Location Manager. We will be replacing our current implementation of the Fused Location Provider API with [Mapzen's LOST project](https://github.com/mapzen/LOST).
- When we move our native mobile implementations to React Native, we will be plugging the above module into a fork of the [React Native Android Geolocation](https://github.com/lxsameer/react-native-geolocation-android) package.

##HMAC

## Kafka as a relay server backend

Story #89 was a Spike involving Kafka integration with a simple Websocket chat server. The spike architecture is shown below, and the spike code can be found at https://github.com/ajablonski/websocket-scratch

![](https://github.com/whereat/wiki/blob/master/images/89KafkaSpikeArchitecture.png)

##How to use websockets on React-Native

We are planning to fork OkHttp to implement HPKP. [React Native’s Websocket](https://facebook.github.io/react-native/docs/network.html#websocket) solution for Android uses OkHTTP; so we plan on monkey patching this dependency. We created a [React Native client](https://github.com/anirudh-eka/ReactNativeWebSockets) and [Node server](https://github.com/timothyakampa/web-sockets) to test the websockets functionality.

*Note: In IOS, React-Native is using a custom HTTP client, found [here](https://github.com/facebook/react-native/blob/master/Libraries/Network/RCTNetworking.m).*


