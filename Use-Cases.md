**01.01.01**

Use Case Name: AddMoodEvent 

Goal: add mood event to user's mood history

Trigger: User chooses the add emotional state option

Postcondition: On success, a new emotional state is added to the user's mood history 

Basic Flow:
- user enters in emotional state
- user may enter in a trigger
- user may enter in a social situation
- user chooses to save the mood event and the system adds the mood event to the mood history 

Alternative Flow:
- the user may also choose to cancel
- the system does not save the mood event and goes back to the previous view

**01.02.01**

Use Case Name: EmotionalStates

Qualities: Emotional States (at least)
- anger
- confusion
- disgust
- fear
- happiness
- sadness
- shame
- surprise

**01.03.01**

Use Case Name: EmotionalDepiction

Qualities: In all views, emotional states can be distinguished by consistent emoticons and colours

**01.04.01**

Use Case Name: ViewMoodEvent

Goal: view a given mood event and all its available details

Trigger: user selects a mood event from the mood collection

Postcondition: on success, the details of a mood event are displayed

Basic Flow:
- user selects a mood event
- the system displays the mood event and its details (emotional state, optional trigger, optional social situation)

**01.05.01**

Use Case Name: EditMood

Goal: User edits the details of one of their mood events

Trigger: User selects the edit option when viewing a mood event (which is theirs)

Precondition: The user must be the owner of the mood event

Postcondition: On success, the mood event is changed to contain the new information

Basic Flow:
- The system shows the current values of the mood event attributes
- The user may change any of the attributes
- The system updates the mood event attributes when the user selects save
- The system goes back to the mood event detail view

Alternative Flow:
- The user may also choose to cancel 
- The system does not update the mood event
- The system goes back to the mood event detail view

 **05.04.01**