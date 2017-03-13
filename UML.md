![](https://github.com/CMPUT301W17T13/MoodCloud/blob/master/doc/UML.png)

To do:
* Use the new SimpleLocation class in place of double arrays
    - Reasons for using SimpleLocation instead of [Location](https://developer.android.com/reference/android/location/Location.html) when storing data:
        - Simple data structure and easily portable (to non-Android platforms)
            - Data stored online (and even locally) probably shouldn't rely on complex platform-specific data types
        - Need to store a lot of locations, and SimpleLocation is small (takes up little memory)
        - Location is typically expected to have a timestamp, and we are breaking that expectation by not including a date/time
        - We still leverage methods from Location in LocationTools (we are not needlessly rewriting methods)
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
* Move some tests from androidTests to tests?

Location/distance restrictions for queries in elasticsearch:<br>
https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-geo-distance-query.html

Date/numeric restrictions for queries in elasticsearch:<br>
https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-range-query.html

How we might save images:<br>
https://stackoverflow.com/questions/15214321/saving-pictures-taken-by-camera-in-android-app

Distance calculator:<br>
http://www.nhc.noaa.gov/gccalc.shtml

How we might use map:<br>
https://developers.google.com/maps/documentation/android-api/start

How we might do tabs (see note in UI page):<br>
http://www.mkyong.com/android/android-tablayout-example/

What we might need to convert our location data to:<br>
[Location](https://developer.android.com/reference/android/location/Location.html)

---"Wow factor" suggestions---

1. activity graph available for own user (or perhaps followed users) showing post frequency/volume by date/time

2. mood correlation graphs; shows frequency/volume of posts with a certain commonality (eg. mood) by date/time/location/etc

3. "user active X hours ago"; time since last active shown on user profile

4. "user active near you"; notification or added text field on followed user profile showing that user is active and within a certain distance of local user

5. suggested users to follow; users are suggested for following based on email addresses/phone numbers of phone contacts