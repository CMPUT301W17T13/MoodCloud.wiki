## <a name="01-01-01" /> 01.01.01 #

**Use Case Name**: AddMoodEvent 

**Goal**: Add mood event to user's mood history

**Trigger**: User chooses the add emotional state option

**Postcondition**: On success, a new emotional state is added to the user's mood history 

**Basic Flow**:
- User enters in emotional state
- User may enter in a trigger
- User may enter in a social situation
- User chooses to save the mood event and the system adds the mood event to the mood history 

**Alternative Flow**:
- The user may also choose to cancel
- The system does not save the mood event and goes back to the previous view

## <a name="01-02-01" />01.02.01 #

**Use Case Name**: EmotionalStates

**Qualities**: Emotional States (at least)
- Anger = red
- Confusion
- Disgust = green
- Fear
- Happiness = yellow
- Sadness = blue
- Shame
- Surprise

## <a name="01-03-01" />01.03.01 #

**Use Case Name**: EmotionalDepiction

**Qualities**: In all views, emotional states can be distinguished by consistent emoticons and colours

## <a name="01-04-01" />01.04.01 #

**Use Case Name**: ViewMoodEvent

**Goal**: View a given mood event and all its available details

**Trigger**: User selects a mood event from the mood collection

**Postcondition**: On success, the details of a mood event are displayed

**Basic Flow**:
- User selects a mood event
- The system displays the mood event and its details (emotional state, optional trigger, optional social situation)

## <a name="01-05-01" />01.05.01 #

**Use Case Name**: EditMood

**Goal**: User edits the details of one of their mood events

**Trigger**: User selects the edit option when viewing a mood event (which is theirs)

**Precondition**: The user must be the owner of the mood event

**Postcondition**: On success, the mood event is changed to contain the new information

**Basic Flow**:
- The system shows the current values of the mood event attributes
- The user may change any of the attributes
- The system updates the mood event attributes when the user selects save
- The system goes back to the mood event detail view

**Alternative Flow**:
- The user may also choose to cancel 
- The system does not update the mood event
- The system goes back to the mood event detail view

## <a name="01-06-01" />01.06.01 #

**Use Case Name**: DeleteMoodEvent

**Goal**: User deletes a mood event of theirs from their mood history

**Triggers**: User selects the delete event option when in the detailed mood event view

**Precondition**: The mood event is owned by the user

**Postcondition**: On success, the mood event is removed from the user's mood history

**Basic Flow**:
- On the detailed mood event view, the user selects the delete option
- The system removes the mood event from the user mood history

## <a name="02-01-01" />02.01.01 #

**Use Case Name**: MoodEventExplanation

**Goals**: User expresses the reason why for a mood event with a brief explanation

**Trigger**: The user selects this edit text field when creating or editing a mood 

**Precondition**: User is creating or editing a mood event and that mood event is owned by them

**Postcondition**: The explanation is added to that mood event

**Basic Flow**:
- User selects the edit text explanation field
- User writes their explanation
- System checks if the explanation is appropriate (no more than 20 characters or 3 words)
- System updates the mood event with the explanation

**Constraints**:
- Text must be no more than 20 characters or 3 words

**Exceptions**:
- If the system deems the explanation inappropriate, the system tells the user to change the explanation

## <a name="02-02-01" />02.02.01 and <a name="02-03-01" />02.03.01 #

**Use Case Name**: MoodEventPhotograph

**Goal**: User expresses the reason why for a mood event using a photograph

**Trigger**: User selects to add photo when creating or editing a mood event

**Precondition**: User is creating or editing a mood event that is owned by them

**Postcondition**: A photograph is added to the details of that mood event

**Basic Flow**:
- User selects to add a photograph
- System checks if the mood event already has a photograph
- If the mood event doesn't have a photograph, the system prompts the user to upload a photo
- The system updates the mood event to include the selected photograph

**Alternative Flow**:
- If the mood event already has a photograph, the system asks the user if they would like to change the photo
- If the user selects to keep the photo, the system does not update the mood event photo attribute
- If the user selects to change the photo, the old photo is discarded 
- The system prompts the user to upload a photo
- The system updates the mood event to include the new photograph

**Constraints**:
- The storage for each image is to be under 65536 bytes

**Exceptions**:
- If the storage for the selected image is over 65536 bytes then
- The system discards the image and asks the user to select a smaller sized image
- (Or the system could automatically change the size of the image if a large image is selected)

## <a name="02-04-01" />02.04.01 #

**Use Case Name**: MoodEventSocialSituation

**Goal**: User specifies the social situation for one of their mood events

**Trigger**: The user is creating or editing a mood event

**Postcondition**: The mood event is updated with a social situation

**Constraints**: A user may select one of the given social situations
- Alone
- With one other person
- With two to several people
- With a crowd

**Basic Flow**:
- The system provides the above mentioned options
- The user selects one of the options
- The system saves the selected option to the mood event

**Alternative Flow**:
- The user may select to not have a social situation
- The system removes the original social situation (if one existed previously)
- Or the system does not add a social situation (if none existed previously)

## <a name="03-01-01" />03.01.01 #

**Use Case Name**: CreateProfileUsername

**Goal**: User creates a profile with a unique username identifier

**Trigger**: User chooses the submit option from the profile creation page

**Precondition**: User has a unique username chosen

**Postcondition**: Profile is created

**Basic Flow**:
- User navigates to profile creation/login 
- System prompts username input
- User submits username
- System creates profile

**Exception**: If the submitted username is not available
- Display massage alerting the user that the chosen username is taken
           
## <a name="04-01-01" />04.01.01 #

**Use Case Name**: ShowMoodHistory

**Goal**: Display user's posted mood events, ordered from most recent to least recent

**Trigger**: User navigates to home page ("news feed" page)

**Precondition**: User has an account

**Postcondition**: Posted mood events displayed in correct sorted order

**Exception**: User has no posted mood events to display
- Empty list is displayed in home page
           
## <a name="04-02-01" />04.02.01 #

**Use Case Name**: FilterHistoryByWeek

**Goal**: Mood event history list filtered to show only events from the most recent week

**Trigger**: User selects the filter option for most recent week on posted mood event list

**Precondition**: User has an account

**Postcondition**: User's posted mood events from the most recent week are displayed on the user's mood event list

**Basic Flow**:
- User selects the filter mood events option from the mood event history page
- Prompted to select filter type/scope
- User selects recent week option
- System updates list of displayed mood events

**Exception**: User has no posted mood events from the most recent week to display
- Empty list is displayed in home page
           
## <a name="04-03-01" />04.03.01 #

**Use Case Name**: FilterHistoryByMood

**Goal**: Mood event history list filtered to show only events with a certain emotional state

**Trigger**: User selects the filter option for specific emotional state on posted mood event list

**Precondition**: User has an account, user has a chosen emotional state by which to filter

**Postcondition**: User's posted mood events with the specified associated emotional state are displayed on the user's mood event list

**Basic Flow**:
- User selects the filter mood events option from the mood event history page
- Prompted to select filter type/scope
- User selects specific emotional state option
- Prompted to select a specific emotional state
- User selects state
- System updates list of displayed mood events

**Constraints**: User may select one of the emotional states from 1.02.01

**Exception**: User has no posted mood events associated with the specified emotional state
- Empty list is displayed in the home page
           
## <a name="04-04-01" />04.04.01 #

**Use Case Name**: FilterHistoryByReasonWord

**Goal**: Mood event history list filtered to show only events containing a specified word in the reason why text

**Trigger**: User selects the filter option for reason why text word

**Precondition**: User has an account, user has a chosen reason why text word by which to filter

**Postcondition**: User's posted mood events with reason why text containing the specified word are displayed on the user's mood event list

**Basic Flow**:
- User selects the filter mood events option from the mood event history page
- Prompted to select filter type/scope
- User selects reason why text word option
- Prompted to enter a search keyword
- User enters word
- System updates list of displayed mood events

**Constraints**: Search term can be no more than 15 characters or one word

**Exception**: User has no posted mood events with reason why text containing the specified word
- Empty list is displayed
           
## <a name="05-01-01" />05.01.01 #

**Use Case Name**: SendFollowRequest

**Goal**: Request to follow mood event updates sent from one user to another

**Trigger**: User selects "request to follow" option on another user's account

**Precondition**: User knows username of user to follow (or can find username through search)

**Postcondition**: Follow request sent from one user to another

**Basic Flow**:
- User selects the search option
- Prompted to enter username or keyword to use to search users
- User enters username or keyword
- System displays list of matching users (or search hits)
- User selects "request follow" option on desired item
- System sends follow request, "request sent" notification displayed

## <a name="05-02-01" />05.02.01 #

**Use Case Name**: ConfirmFollowRequest

**Goal**: User confirms request from another user to follow their recent mood event updates 

**Trigger**: User selects confirm option beside selected follow request

**Precondition**: Another user has sent a request to follow the user's recent mood event updates

**Postcondition**: Requesting user is allowed to follow user's recent mood event updates

**Basic Flow**:
- User navigates to "follow requests" 
- System displays active follow requests with usernames of requesters and confirm or deny options
- User selects confirm option
- Request is removed from list of active follow requests, updates are now available to following user

**Alternate Flow**:
- User selects deny option
- Request is removed from list of active follow requests, updates are not made available to following user

## <a name="05-03-01" />05.03.01 #

**Use Case Name**: ShowFollowingUpdates

**Goal**: Display all mood events posted by followed users in order from most recent to least recent

**Trigger**: User navigates to "followed user updates" 

**Precondition**: User has an account

**Postcondition**: Updates from followed users are displayed in correct order

**Exception**: User has not followed any other users
- Empty list is displayed

## <a name="05-04-01" />05.04.01 #

**Use Case Name**: ShowRecentWeek

**Goal**: User filters his following list to show the mood in the recent week 

**Trigger**: User selects the show recent week option in the filter option when viewing his following list

**Precondition**: User already has followed another user's mood event that is in the recent week

**Postcondition**: On success, other users' mood event in the recent week will be displayed in the following list 

**Exception**: If user's following list is empty or no mood event posted in the recent week 
- Show a message that tells the user no result is found 
- Return to the original following list  

## <a name="05-05-01" />05.05.01 #

**Use Case Name**: ShowOneEmotion

**Goal**: User filters his following list to only show mood with one type of emotion

**Trigger**: User selects the choose emotion option in the filter option when viewing his following list

**Precondition**: User has a non-empty following list, and the the mood contains the emotion user wants is in the list
- User also knows the types of emotions      

**Postcondition**: On success, other user's mood event with this particular emotion will be displayed

**Basic Flow**:
- User selects the choose motion option in the filter option
- User type the emotion he wants and press enter

**Exception**: If user's following list is empty or no mood event posted has the emotion user wants 
- Show a message that tells the user no result is found 
- Return to the original following list

## <a name="05-06-01" />05.06.01 #

**Use Case Name**: ShowWord

**Goal**: User filter his following list to only display the moods that has explanation in words

**Trigger**: User selects the show mood with word option in the filter option when viewing his following list

**Precondition**: User has a non-empty following list, and some moods in the following list has word explanation

**Postcondition**: On success, other user's mood with word explanation will be displayed

**Exception**: If user's following list is empty or no mood has word explanation 
- Show a message that tells the user no result is found
- Return to the original following list

## <a name="06-01-01" />06.01.01 #

**Use Case Name**: AttachLocation

**Goal**: User can choose to add his current location attach to the mood event that is about to be save in the mood history

**Trigger**: User selects to enter his current location in the add emotional state option

**Postcondition**: On success, user's mood event with current location as well as other details are displayed

## <a name="06-02-01" />06.02.01 #

**Use Case Name**: MoodMap

**Goal**: User can choose to view a map that contains and display all other users' mood event with their location in his following list

**Trigger**: User selects the view map option in the filter option

**Precondition**: User has a non-empty following list, and some moods in the following list has other users' current location

**Postcondition**: On success, a map that contains and display all other users' mood event with their location will show up

**Exception**: If user's following list is empty or no mood has location 
- Show a message that tells the user no result is found
- Return to the original following list

## <a name="06-03-01" />06.03.01 #

**Use Case Name**: MoodNameMap

**Goal**: An expansion of the MoodMap use case
- Now the map also display the names of other users as well as their mood event

**Trigger**: User selects the view map option in the filter option, and select the view name also option

**Precondition**: User has a non-empty following list, and some moods in the following list has other users' current location

**Postcondition**: On success, a map that contains and display all other users' mood event with their location and their name will show up

**Exception**: If user's following list is empty or no mood has location 
- Show a message that tells the user no result is found
- Return to the original following list

## <a name="06-04-01" />06.04.01 #

**Use Case Name**: MoodMapDistance

**Goal**: An expansion of the MoodMap use case
- Now the map only displays the most recent mood of other users that have locations within 5km of the user's current location        

**Trigger**: User selects the view map option in the filter option, and select most recent option and the distance option

**Precondition**: User has a non-empty following list, and some moods in the following list has other users' current location

**Postcondition**: On success, a map that contains and display all other users' most recent mood event within 5km of user's current location

**Exception**: If user's following list is empty or no mood has location or no mood within 5km
- Show a message that tells the user no result is found
- Return to the original following list

## <a name="07-01-01" />07.01.01 #

**Use Case Name**: EditOffline

**Goal**: An expansion of EditMood and DeleteMoodEvent use cases
- Now the user can do the edit and delete activities offline and the updates will automatically be uploaded once user is connected

**Trigger**: User selects the edit option when viewing a mood event (which is theirs)
- User selects the delete option when viewing a mood event (which is theirs) 

**Precondition**: The user must be the owner of the mood event

**Postcondition**: On success, the new formatted mood event is saved locally and will be uploaded as user become connected 

**Basic Flow**:
- The system shows the current values of the mood event attributes
- The system alters the user that he is editing offline
- The user may change any of the attributes or delete the mood event
- The system saves the updates of mood event attributes locally when the user selects save
- The system goes back to the mood event detail view

**Alternative Flow**:
- The user may also choose to cancel 
- The system does not save the updates of the mood event locally
- The system goes back to the mood event detail view   

## Wow Factor #

**Use Case Name**: MoodStats

**Goal**: An expansion of search and filter: Show stats or graph when searching or filtering

**Trigger**: User does a normal search or User selects to see the search graph 

**Precondition**: The user is searching

**Postcondition**: On success, the appropriate stats are shown:
- show most common mood if mood not part of filter
- show count of posts if mood is part of filter
- OR show a graph of the percents of the moods 

**Basic Flow**:
- The user selects the basic search
- The system provides the appropriate stats at the top of the results list

**Alternative Flow**:
- The user selects to show graph
- The user is only able to select show graph if mood is not a part of the filter
- A graph is shown with the counts of the moods


    
