Architecture as of 27 January 2016.

# Server-side architecture

![](https://github.com/whereat/wiki/blob/master/images/current_architecture.png)

![](https://github.com/whereat/wiki/blob/master/images/current_architecture_db.png)
#####Terminology
* DAO: Database Accessor Object

# Android client

![](https://github.com/whereat/wiki/blob/master/images/current_android_architecture.png)

*uses Retrofit (square.github.io/retrofit)
#####Problem Areas
* Fused Location Provider API
     * This is a black box, there are security risks
* GoogleMaps
     * Another black box
     * class marked Final, can't extend it
     * Hard to test


# Web client