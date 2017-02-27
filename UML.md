![](https://github.com/CMPUT301W17T13/MoodCloud/blob/master/doc/UML.png)

Suggested revisions (Omar):
* Change Profile.followRequests from ArrayList\<Profile\> to ArrayList\<FollowRequest\> or remove FollowRequest class [added 2017-02-27]

To do:
* Use the new SimpleLocation class in place of double arrays
* Make enumerations to replace mood strings and social context strings
* Figure out how and where data will be stored locally
    - gson?
    - Class to save/load data?
* Figure out how and where data will be stored on the cloud
    - elasticsearch?
    - Class to get/send data?
* Figure out how we will get data from the cloud
* Figure out how we will move data to the cloud
* Figure out how we will send data between activities
    - Make some classes implement [Parcelable](https://developer.android.com/reference/android/os/Parcelable.html)?
    - Just send usernames (strings) and indexes (integers)?
* Figure out exactly what we need when storing location
    - Just latitude and longitude?
    - Altitude?
    - Store whole [Location](https://developer.android.com/reference/android/location/Location.html) object?
        - But our data is supposed to be as platform-independent as possible

How we might save images:<br>
https://stackoverflow.com/questions/15214321/saving-pictures-taken-by-camera-in-android-app

Distance calculator:<br>
http://www.nhc.noaa.gov/gccalc.shtml

How we might use map:<br>
https://developers.google.com/maps/documentation/android-api/start

How we might do tabs (see note in UI page):<br>
http://www.mkyong.com/android/android-tablayout-example/