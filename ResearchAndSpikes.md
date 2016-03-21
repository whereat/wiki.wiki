#Research Initiatives/Spikes

##EC2 Container Service

Working ECS task JSON configuration (with environment variable values and AWS identifiers omitted).
Runs on single t2.micro.

```
{
  "requiresAttributes": [],
  "taskDefinitionArn": "",
  "status": "ACTIVE",
  "revision": 1,
  "containerDefinitions": [
    {
      "volumesFrom": [],
      "memory": 900,
      "extraHosts": null,
      "dnsServers": null,
      "disableNetworking": null,
      "dnsSearchDomains": null,
      "portMappings": [
        {
          "hostPort": 80,
          "containerPort": 5000,
          "protocol": "tcp"
        }
      ],
      "hostname": null,
      "essential": true,
      "entryPoint": [
        "bash",
        "-c",
        "cd /whereat-location-server/ && sbt run"
      ],
      "mountPoints": [],
      "name": "whereat-location-server",
      "ulimits": null,
      "dockerSecurityOptions": null,
      "environment": [
        {
          "name": "WHEREAT_PKP_PUBLIC_KEY",
          "value": ""
        },
        {
          "name": "WHEREAT_DEV_DATABASE_URL",
          "value": ""
        },
        {
          "name": "WHEREAT_TEST_DATABASE_URL_1",
          "value": ""
        },
        {
          "name": "WHEREAT_PKP_REPORT_URI",
          "value": ""
        },
        {
          "name": "WHEREAT_TEST_DATABASE_URL_2",
          "value": ""
        },
        {
          "name": "WHEREAT_PKP_MAX_AGE",
          "value": ""
        },
        {
          "name": "WHEREAT_PKP_BACKUP_KEY",
          "value": ""
        },
        {
          "name": "WHEREAT_PKP_EMERGENCY_KEY",
          "value": ""
        },
        {
          "name": "WHEREAT_ENVIRONMENT",
          "value": ""
        },
        {
          "name": "WHEREAT_PROD_DATABASE_URL",
          "value": ""
        }
      ],
      "links": [],
      "workingDirectory": null,
      "readonlyRootFilesystem": null,
      "image": "whereat/whereat-location-server:0.1",
      "command": [],
      "user": null,
      "dockerLabels": null,
      "logConfiguration": null,
      "cpu": 10,
      "privileged": null
    }
  ],
  "volumes": [],
  "family": "whereat-location-server-task"
}
```

##AWS Beanstalk

Upload a .zip containing a Dockerfile. A sample Dockerfile that got the application running in the spike was:

```
FROM whereat/whereat-location-server:0.1

ENV WHEREAT_ENVIRONMENT=...
ENV WHEREAT_STRIPE_SECRET_KEY_TEST=...
ENV WHEREAT_STRIPE_SECRET_KEY_PROD=...
ENV WHEREAT_GOOGLE_ANDROID_API_KEY=...
ENV WHEREAT_GOOGLE_BROWSER_API_KEY=...
ENV WHEREAT_MAPBOX_API_KEY=...
ENV WHEREAT_APK_KEY_PASSWORD=...
ENV WHEREAT_PRIVATE_KEYSTORE_PASSWORD=...
ENV WHEREAT_PUBLIC_KEYSTORE_PASSWORD=...
ENV WHEREAT_PKP_PUBLIC_KEY=...
ENV WHEREAT_PKP_BACKUP_KEY=...
ENV WHEREAT_PKP_EMERGENCY_KEY=...
ENV WHEREAT_PKP_REPORT_URI=...
ENV WHEREAT_PKP_MAX_AGE=...
ENV WHEREAT_PROD_DATABASE_URL=...
ENV WHEREAT_DEV_DATABASE_URL=...
ENV WHEREAT_TEST_DATABASE_URL_1=...
ENV WHEREAT_TEST_DATABASE_URL_2=...
ENV WHEREAT_DEV=...
ENV WHEREAT_PROD=...

WORKDIR /whereat-location-server

EXPOSE 5000
ENTRYPOINT ["sbt", "-mem", "512", "run"]
```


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

####iOS MapView and Location Component
######Potential Architecture
* Use the MapView provided by ReactNative, with MKTileOverlay pointing to an open source map tile provider (eg. openstreetmap). 
* Use Apple's CoreLocation framework for getting the user's location
######Explanation
If the tile overlay for MapKit is set to an open source map tile provider so that we are not dependent on a closed source map tile provider like Apple or Google. 

Proof of Concept that using OpenStreetMap MapKit tile overlays and CoreLocation do not communicate with Apple's servers: See below steps, OR use the spike OpenStreetMap iOS project with [netfox](https://github.com/kasketis/netfox) logging to see that Apple's servers are not hit. The spike project is attached to mingle cards 115 and 116. 

1. Open Charles, install iOS SSL certificate
1. Reset iOS simulator (Top Menu -> Reset Content and Settings) to ensure nothing is cached. Run an iOS app with a MapKit MKMapView and get user's location using CoreLocation.
1. Observe in Charles traffic hitting apple site downloading tile .png files (eg. gape21.ls.apple.com)
1. Switch code in viewController with example code below
1. Run app, simulate different locations, observe traffic while scrolling around map, and see that only openstreetmap servers are hit and not apple servers. 

######Example iOS Code


    class ViewController: UIViewController, MKMapViewDelegate, CLLocationManagerDelegate {
	    @IBOutlet weak var mapView: MKMapView!
	    let locationManager = CLLocationManager()

	    override func viewDidLoad() {
	        super.viewDidLoad()
	        let template = "http://tile.openstreetmap.org/{z}/{x}/{y}.png"
	        let overlay = MKTileOverlay(URLTemplate: template)
	        overlay.canReplaceMapContent = true
	        mapView.addOverlay(overlay, level: .AboveLabels)
	        locationManager.delegate = self
	        if CLLocationManager.authorizationStatus() == .NotDetermined {
	            locationManager.requestWhenInUseAuthorization()
	        }
	    }

	    func mapView(mapView: MKMapView, rendererForOverlay overlay: MKOverlay) -> MKOverlayRenderer {
	        if (overlay is MKTileOverlay) {
	            return MKTileOverlayRenderer(overlay: overlay)
	        } else {
	            return MKOverlayPathRenderer()
	        }
	    }

	    func locationManager(manager: CLLocationManager, didChangeAuthorizationStatus status: CLAuthorizationStatus) {
	        if status == .AuthorizedAlways || status == .AuthorizedWhenInUse {
	            manager.startUpdatingLocation()
	            mapView.showsUserLocation = true
	        }
	    }

	}

###### Example code for getting iOS location module running in a boilerplate iOS project
Refer to Facebook's react-native [MapView documentation](https://facebook.github.io/react-native/docs/mapview.html)
```
render() {
      return (
        <MapView
          style={styles.map}
          showsUserLocation={true}
          followUserLocation={true}
        />
      );
    }
```

##Block Chaining

##Server vs No Server

##Google Map alternative

### Decided: OSMDroid
* [tutorial on osmdroid](https://github.com/osmdroid/osmdroid/wiki/how-to-use-the-osmdroid-library)
  * note: perf maxes out at 6k icons?


##Fused Location Provider API
- Our issue with using Fused Location Provider API is that it's not open source and we aren't sure what Google will log. It also requires significantly more setup than the older and less performant Location Manager. We will be replacing our current implementation of the Fused Location Provider API with [Mapzen's LOST project](https://github.com/mapzen/LOST).
- When we move our native mobile implementations to React Native, we will be plugging the above module into a fork of the [React Native Android Geolocation](https://github.com/lxsameer/react-native-geolocation-android) package.

##Apple Mapkit alternative
- Because there is no iOS analog to the Google FusedLocationProvider API that we found, we will use iOS's built-in Core Location framework. From what we've seen, it doesn't log data, and any framework that we use is going to use Core Location anyway, as it's the only access point to any geolocation information.  React Native provides a geolocation polyfill that utilizes Core Location on iOS. It is all we need.
- A good example is found n the FB [docs](https://facebook.github.io/react-native/docs/geolocation.html#content)
- **NOTE:** Using the React Native built-in component for iOS and a custom component for android means that wherever they are used in the react native app, there must be two files, one for each environment, XXX.ios.js and XXX.android.js. The implementation of the files will be mostly the same, but refer to different React components.
- Useful reference for CoreLocation API explanation on accuracy and sources and battery life: http://sense360.com/blog/location-api-usecase/

##HMAC

## Kafka as a relay server backend

Story #89 was a Spike involving Kafka integration with a simple Websocket chat server. The spike architecture is shown below, and the spike code can be found at https://github.com/ajablonski/websocket-scratch

![](https://github.com/whereat/wiki/blob/master/images/89KafkaSpikeArchitecture.png)

##How to use websockets on React-Native

We are planning to fork OkHttp to implement HPKP. [React Native’s Websocket](https://facebook.github.io/react-native/docs/network.html#websocket) solution for Android uses OkHTTP; so we plan on monkey patching this dependency. We created a [React Native client](https://github.com/anirudh-eka/ReactNativeWebSockets) and [Node server](https://github.com/timothyakampa/web-sockets) to test the websockets functionality.

*Note: In IOS, React-Native is using a custom HTTP client, found [here](https://github.com/facebook/react-native/blob/master/Libraries/Network/RCTNetworking.m).*

## Key Exchange

### Safe Slinger

* [homepage](https://www.cylab.cmu.edu/safeslinger/)
* [github: android](https://github.com/safeslingerproject/safeslinger-android)
* [android dev demo](https://play.google.com/store/apps/details?id=edu.cmu.cylab.starslinger.demo)
* [github: ios](https://github.com/safeslingerproject/safeslinger-ios)
* [ios dev demo](https://itunes.apple.com/app/safeslinger-exchange-for-developers/id909442873)
* [wiki](https://github.com/safeslingerproject/safeslinger-media/wiki)
