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

**01.02.01**

Use Case Name: EmotionalStates

Requirement: Emotional States (at least)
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

Requirement: In all views, emotional states can be distinguished by consistent emoticons and colours

**01.04.01**

Use Case Name: ViewMoodEvent

Goal: view a given mood event and all its available details

Trigger: user selects a mood event from the mood collection (maybe)

Postcondition: on success, the details of a mood event are displayed

Basic Flow:
- user selects a mood event
- the system displays the mood event and its details (emotional state, optional trigger, optional social situation)