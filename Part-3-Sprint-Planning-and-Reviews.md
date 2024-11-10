# Sprint 1: October 16-23

## Planning and Meeting

### User stories and task assigned
* Utsha : US 01.02.01, US 01.02.02, US 01.03.01, US 01.03.02, US 01.03.03
* Kevin : US 01.01.01, US 01.01.02
* Ling : US 02.01.03, US 02.04.01, US 02.04.02, US 02.03.01
* Noah : US 01.02.01, US 01.02.02, US 01.07.01
* Haoyan : US 02.01.01, US 02.01.02
* Qinan : Responsibility to start working on the UI so that other people can use those

## Sprint Review
### Work Completed
* Integrated the app with firebase
* Users can sign up in the app with mobile id, upload profile pic and edit profile
* The app will recognize whether the user is entrant, organizer or admin start different activity
* Organizers can create facility, add and edit events

### Work not completed
* QR code function was not completed 
* There was discrepancies between the storyboard and app UI since we focused purely on the functionality
* There was still no link between entrants and events

### Current system status
* Users can create an account
* Depending on the role, the app will open activity specific to that role and allow role specific functions 

# Sprint 2: October 23-30

## Planning and Meeting

### Planning and task assigned
We noticed randomly assigning user stories to each other led to a lot of collisions since a lot of stories were related to each other. To reduce this collision between each other and to reduce lines of communication between us, we decided to split the group into three sub-teams. The sub-teams were free to pick the user-stories they wanted to implement based on which ones should be done first.
* Utsha and Kevin: Work on entrant stories
* Haoyan, Ling and Qinan: Work on organizer stories
* Noah: Work on administrator stories

## Sprint Review
### What went well and work completed 
* We were working much more efficiently since the collision between related stories were resolved
* QR code scanner works
* UI is much more consistent with the storyboard
* Users can join and unjoin event
* Organizers cannot create event without facility

### Work not complete
* We were lacking behind on writing test cases.
* Our code was properly documented but we were having trouble generating javadocs
* Organizers do not have access to the QR code

### Current system status
* Users can join events by scanning QR code with geolocation warning
* Users can see the events that they joined and click on it for more details
* Organizers have all the entrant functionality plus the organizer functionality without the notification and lottery

# Sprint 3: October 30 - November 7
## Planning and Meeting
* We were still following our previous plan of working as sub-teams
* Utsha and Kevin: Update the UI and work on entrants receiving notification
* Ling, Haoyan, Qinan: Update the organizer UI, work on organizer sending notification
* Noah: Work on administrator browsing events, users, pictures
* All: Work on the UML diagram and write test cases

## Sprint Review

### Work completed and what went well
* We finished most of the work that we planned on doing (23 user stories)
* Wrote decent amount of test cases for UI and objects
* Finished UML diagram for halfway-checkpoint

### Work not completed
* Entrants do receive notification messages but not the actual android notification. They have to click on the notification button in app to see them. Need to work on android notifications
* Tried generating javadocs again and again but kept giving error. Did not find a fix yet. Talked to TA and TA said if the code is commented nicely, that will be a substitute for now.

### Current System Status
* Organizers can now send notification to the people on waiting list
* There is still no lottery system, so notification for confirmed and cancelled is still not here
* Organizers can see their event QR code in their event details page