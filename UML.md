![](https://github.com/CMPUT301W17T13/MoodCloud/blob/master/doc/UML.png)

Suggested revisions (Omar):
* Maybe use double for locations for precision [added 2017-02-27]
* Change Profile.followRequests from ArrayList\<Profile\> to ArrayList\<FollowRequest\> or remove FollowRequest class [added 2017-02-27]
* Add Post.triggerImage (which stores the location of the image in the file system)[added 2017-02-27]
    - in requirements (eClass: 02.02.01)
* Add PostFilter.emotionalState (or PostFilter.mood)[added 2017-02-27]
    - in requirements (eClass: 04.03.01)
* Add to PostFilter (eClass: 06.04.01):[added 2017-02-27]
    - location
    - maxDistance

Suggested methods (besides simple getters/setters) (Omar):[added 2017-02-27]
* PostFilter:
    - getFilteredPosts():ArrayList\<Post\>
* Profile:
    - hasPost(post:Post)
    - addFollower(follower:Profile)
    - addFollowRequest(followRequest:FollowRequest)
    - acceptFollowRequest(profile:Profile)
    - getFollower(index:int):Profile
    - getFollowRequest(index:int):FollowRequest
    - followerCount
    - followRequestCount
    - postCount
    - removeFollower(profile:Profile)
    - removeFollowRequest(profile:Profile)
    - acceptFollowRequest(profile:Profile)
    - hasFollower(profile:Profile)
    - hasFollowRequest(profile:Profile)
    - removePost(post:Post) (instead of removePost(index:int))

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

How we might save images:
https://stackoverflow.com/questions/15214321/saving-pictures-taken-by-camera-in-android-app

Distance calculator:
http://www.nhc.noaa.gov/gccalc.shtml

How we might use map:
https://developers.google.com/maps/documentation/android-api/start