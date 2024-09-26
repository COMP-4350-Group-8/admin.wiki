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

---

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

---

## Dev Tools & Programs

### Tested Devices/Environments
**Web Client for Testing:**
<!-- - Browser --> 
<!--   - Version: --> 
<!--   - API Level: --> 

**Mobile Client:**
- Android Emulator:
  - Phone: Pixel 7a
  - Version: Android 14 
  - API Level: 34 <!-- Google Play Intel x86_64 Atom System Image API 34 (revision 14) -->
  - *(Default settings in Android Strudio's emulator for all other settings)*