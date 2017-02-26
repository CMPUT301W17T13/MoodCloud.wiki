![](https://github.com/CMPUT301W17T13/MoodCloud/blob/master/doc/UML.png)

Suggested revisions (Omar):
* Instead of Post.trigger, have Post.triggerText and Post.triggerImage (which stores the location of the image in the file system)
* Add Post.location and figure out how we are going to store location
* Add FollowRequest.followee or add Profile.followRequests
* Add Profile.followers
* Maybe rename Account.name to Account.username for clarity and to distinguish from Profile.name
* Add Account.profile or Account.profiles

Suggested methods (besides simple getters/setters) (Omar):
* + Profile.addPost(post:Post)
* + Profile.getPost(index:int):Post
* + Profile.removePost(index:int)

Suggested classes (Omar):
* PostFilter (for getting Posts from a collection of Posts given filters and/or keywords)

How we might save images:
https://stackoverflow.com/questions/15214321/saving-pictures-taken-by-camera-in-android-app