# Feature Breakdowns

```md
Feature Name
└── Feature Description 
   └── User Story
      └── Acceptance Criteria
```

## Core features

### [Core Feature #1] Ability to Share the Current Path Taken *(functional feature)*
Description: Tracking of position, with the ability to share this track with other users and RCs. (key feature 1)
#### User Stories:
- As a racer, I want to track my trip so that I can later save, view, and share my track. Tracking should be attachable to a race but it is not required. The tracks will all be stored on the local device and uploadable to the greater database. Since many racers can create many tracks and all connect back to the internet at the same time, the system should be able to handle the concurrent uploading of at least 7 tracks from 150 users at the same time. Tracks that are attached to the same race should be visible all together with the race course.
  - Acceptance criteria:
    - As a user I open the app and am immediately able to start tracking a course. 
    - If I have joined a race that starts close to the time that I start tracking the app will prompt if this track is a part of that race. 
    - While tracking the app will show how long I have been tracking, how far I have gone, and my current speed. 
    - While tracking the app will have the option to stop tracking.
    - Once a track has been stopped if it was a part of a race, the app will attempt to upload that track to the server. If the server is not available, it will upload during the next connection. 
    - I should be able to attach my name, position, as well as boat name to an uploaded track
- Racer locations connected to a race event should be uploaded and visible in real-time, with live update race position available to the racers.
  - *Acceptance Criteria:*
    - If an internet connection is available while tracking the app should upload tracks as each new GPS position.
    - All racer locations should be visible on the race map
    - The tracking page should include your current placement in the race and the difference between you, the boat behind and the boat in front.

***

### [Core Feature #2] Server can Handle Moderat Loads *(non-functional feature)*
Description: The ability to handle at least 7 tracks being uploaded by 150 users at the same time. (key feature 1)
#### User Stories:

***

### [Core Feature #3] Ability to Manage Race Course *(functional feature)*
Description: Creation of race courses and attached race events. (key feature 2)
#### User Stories:
- As RC I want to set up races that define a course so that Racers can join and all the joined Racers tracks are visible in one place. Each course will have a start and finish line, as well as waypoints that must be rounded in specific directions and gates that must be passed. Each race course should have a shortest distance that is either measurable or automatically calculated. Several race courses can be grouped into a “Regatta” event. 
  - *Acceptance criteria:*
    - Racecourse creation should be available through the website. 
    - Race courses are a set of gates and turning marks that create a course, these can be placed on a map.
    - Any race course will have a minimum of two gates, defining a start line and finish line
    - Marks are one of two types, starboard or port roundings displayed in the corresponding green and red.
    - Each race course will also have a recommended path that also defines the course length. The recommended path will be a series of waypoints.
    - Once a race course has been created it should be able to be saved for later editing, or duplication
    - Saved race courses should be publishable for viewing and joining by Racers
    - Race courses can be selected and grouped into a regatta event which is publishable all at once. 
- As RC I want to be able to add notes to race events. Each course will have a written set of instructions that go with the mapped course, this set of instructions is visible to racers. The instructions could contain information other than just course details and could include PDF files.
  - *Acceptance Criteria:*
    - Within a mapped race there should be a section to add text notes and attach pdf files.
    - Notes are visible to racers alongside the mapped course.

***

### [Core Feature #4] Offline Capabilities *(functional feature)*
Description: The ability to create a local instance of the program so that full functionality is available without a greater internet connection. (key feature 3)
#### User Stories:
- As RC I want to be able to start an instance of the backend so that if there is no greater internet connection racers can locally share their tracks. Later tracks can be uploaded for wider viewing either by RC or each Racer individually.
  - *Acceptance Criteria:*
    - All regular functionality should be available on a local network without any greater internet connection 

***

### [Core Feature #5] Ability to See Race Results *(functional feature)*
Description: Race result calculations are available within the application (key feature 5) 
#### User Stories:
- As RC I want the application to automatically calculate race results. The program should use the start time, along with the tracked time for a finish line to calculate the corrected time for each boat. The start and end times should both be editable by RC, as well as the handicap used to calculate the time for each boat.
  - *Acceptance Criteria:*
    - Once tracks are available for a race event the system should automatically calculate race results using the information available to the app. 
    - Start time is a variable that applies to all boats and is editable by RC
    - Finish time is unique to each boat and is editable by RC


<!-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ -->

## Features

- As RC I want to set up races that define a course so that Racers can join and all the joined Racers tracks are visible in one place. Each course will have a start and finish line, as well as waypoints that must be rounded in specific directions and gates that must be passed. Each race course should have a shortest distance that is either measurable or automatically calculated. Several race courses can be grouped into a “Regatta” event. 
  - *Acceptance criteria:*
    - Racecourse creation should be available through the website. 
    - Race courses are a set of gates and turning marks that create a course, these can be placed on a map.
    - Any race course will have a minimum of two gates, defining a start line and finish line
    - Marks are one of two types, starboard or port roundings displayed in the corresponding green and red.
    - Each race course will also have a recommended path that also defines the course length. The recommended path will be a series of waypoints.
    - Once a race course has been created it should be able to be saved for later editing, or duplication
    - Saved race courses should be publishable for viewing and joining by Racers
    - Race courses can be selected and grouped into a regatta event which is publishable all at once. 


 
***