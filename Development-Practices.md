# Development Practices

## Repo

### Repo Structure
**Folder naming scheme: [kebab-case](https://en.wikipedia.org/wiki/Letter_case#Kebab_case)**
```
admin/
├── assets/
├── meetings/
└── sprints/
   ├── sprint-0/
   ├── sprint-1/
   ├── sprint-2/
   └── sprint-3/

comp4350-project/
├── backend/
├── frontend/
|   ├── react/
|   └── flutter/
└── .github/
   └── ISSUE_TEMPLATE
```


<!-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ -->
---
<!-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ -->


## Issue Tracking

### Issue Hierarchy
```
Feature > UserStory > Task

NonFunctionalRequirement(NFR) > Task
```

### Issue Labels
Same naming conventions found as [SE-EDU: Working with GitHub labels](https://se-education.org/guides/guidelines/labels.html)
*our Names and Descriptions may not be the same*

Category (c.):
`[Bug] [Enhancement] [Feature] [Message] [UserStory]`

Priority (p.):
`[Low] [Medium] [High] [Urgent] [Critical]`

Status (s.):
`[OnHold] [Rejected] [ToReview]`

Attribute (a-):
`[Documentation] [MVP]`


<!-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ -->
---
<!-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ -->


# Branching
## Example (work in progress)
```mermaid
%%{init: {'gitGraph': {'showBranches': true,'showCommitLabel': false}} }%%
gitGraph
   commit
   branch staging
   commit
   commit
   checkout main
   commit
   commit
   branch Production
```

<!-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ -->
---
<!-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ -->


## Dev Tools & Programs
### Backend

### Frontend
- Flutter (For Mobile Client)
  - Version: 3.24.3
- Dart (For Flutter)
  - Version: 3.5.3 *(Flutter handles)*
- Visual Studio Code (For Flutter)
  - Version: 1.77 (or later)
  - Extensions:
    - [Flutter extension for VS Code](https://marketplace.visualstudio.com/items?itemName=Dart-Code.flutter)
    - [Dart dependency for Flutter](https://marketplace.visualstudio.com/items?itemName=Dart-Code.dart-code)

### Testing & Deployment - Devices/Environments
**- Web Client for Testing:**
  - Browser: --> 
  - Version: --> 
  - API Level: --> 

**- Mobile Client Emulator:**
  - Phone: Pixel 7a
  - Version: Android 15 
  - API Level: 35 <!--  -->
  - *(Default settings in Android Strudio's emulator for all other settings)*