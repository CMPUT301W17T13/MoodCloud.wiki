**To do:**
* Implement offline editing
    - Some code written for this
* Fix lag (probably caused by threading issues)
* Make tabs actual tabs (instead of buttons)
* Update storyboard and UI mockup
    - There are minor differences in the finished product
* Reorganize UML class diagram and add notes to it
* Change how the controller classes handle requesting more objects via elasticsearch because pagination is expensive
    - https://www.elastic.co/guide/en/elasticsearch/guide/current/pagination.html
* If one or two location fields empty (but not all three) show an error message to the user instead of ignoring all three fields
    - Maybe if altitude is empty, assign an altitude of 0.0

**Finished after deadline:**
* Finish map functionality
    - Filtering by distance, getting current location, and entering custom location were done before the deadline
* Support profile pictures (as shown in original UI mockup)
    - Support for trigger images for posts was finished before the deadline
* Fixed crash when trying to sign in with non-existent username
* Fixed: user could leave 1 or 2 location fields empty and program would still try to create a location from the fields
    - This was not a problem if all three fields were empty
    - #BooleanLogicFail
* Fixed: user was able to delete a decimal point in a location field to end up with an invalid value
* Fixed back button issue in activity for viewing follow requests

# Deadline 1: Half-Way Prototype

**Monday, 13 March 2017**

- [x] [[03.01.01|Use-Cases#03-01-01]] **CreateProfileUsername**
- [x] [[01.01.01|Use-Cases#01-01-01]] **AddMoodEvent**
- [x] [[02.01.01|Use-Cases#02-01-01]] **MoodEventExplanation**
- [x] [[04.01.01|Use-Cases#04-01-01]] **ShowMoodHistory**
- [x] [[01.02.01|Use-Cases#01-02-01]] **EmotionalStates**
- [x] [[02.04.01|Use-Cases#02-04-01]] **MoodEventSocialSituation**
- [x] [[05.03.01|Use-Cases#05-03-01]] **ShowFollowingUpdates**

# Deadline 2: Final Prototype

**Monday, 3 April 2017**

- [x] A [[01.05.01|Use-Cases#01-05-01]] **EditMood**
* [x] T [[01.03.01|Use-Cases#01-03-01]] **EmotionalDepiction**
- [ ] M [[06.02.01|Use-Cases#06-02-01]] **MoodMap**
* [x] M [[06.03.01|Use-Cases#06-03-01]] **MoodNameMap**
- [x] T [[01.04.01|Use-Cases#01-04-01]] **ViewMoodEvent**
* [x] T [[05.02.01|Use-Cases#05-02-01]] **ConfirmFollowRequest**
- [x] T [[05.01.01|Use-Cases#05-01-01]] **SendFollowRequest**
* [ ] A [[07.01.01|Use-Cases#07-01-01]] **EditOffline**
- [x] T [[01.06.01|Use-Cases#01-06-01]] **DeleteMoodEvent**

* [x] A [[02.02.01|Use-Cases#02-02-01]]/[[02.03.01|Use-Cases#02-03-01]] **MoodEventPhotograph**
- [x] M [[06.01.01|Use-Cases#06-01-01]] **AttachLocation**
* [x] EO [[04.02.01|Use-Cases#04-02-01]] **FilterHistoryByWeek**
- [x] EO [[04.03.01|Use-Cases#04-03-01]] **FilterHistoryByMood**
* [x] EO [[04.04.01|Use-Cases#04-04-01]] **FilterHistoryByReasonWord**
- [x] EO [[05.04.01|Use-Cases#05-04-01]] **ShowRecentWeek**
* [x] EO [[05.05.01|Use-Cases#05-05-01]] **ShowOneEmotion**
- [x] EO [[05.06.01|Use-Cases#05-06-01]] **ShowWord**
* [x] M [[06.04.01|Use-Cases#06-04-01]] **MoodMapDistance**