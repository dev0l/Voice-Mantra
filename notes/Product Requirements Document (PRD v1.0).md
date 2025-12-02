# ✅ **Voice Mantra — Product Requirements (PRD v1.0)**

## **1. Overview**

Voice Mantra is a simple iOS affirmation app where users can:

* Create lists of affirmations
* Add affirmations (title + voice recording + editable transcript)
* Organize recordings into lists
* Play a list of affirmations
* Track basic listening history

The focus is presence, calm UX, and beginner-friendly flows.

---

## **2. Core MVP Features**

### **2.1 Lists**

* Create new list (title only)
* View list contents
* Edit list title
* Delete list

### **2.2 Affirmations**

* Create affirmation title
* Record voice (M4A)
* Auto-generate mock transcript
* Edit transcript text
* Save affirmation into list
* If no list chosen → prompt to create or select list

### **2.3 Playback**

* Play affirmation audio
* Play entire list sequentially
* Basic play/pause UI

### **2.4 Drafts (Optional in v0.2)**

* Affirmations with no list are saved as drafts
* Drafts appear in Drafts section on Home screen
* User can "Promote" draft → select/create list

### **2.5 History (Optional in v0.2)**

* Save snapshot of transcript each time user saves
* Show last updated timestamp

---

## **3. User Flows**

### **3.1 Record-first Flow**

1. User taps “New Affirmation”
2. Enters title → goes to Editor
3. Records → transcript appears
4. Save → "Choose list" or "Create new list"

### **3.2 List-first Flow**

1. User taps "Create List"
2. Enters name
3. Inside list → "Add Affirmation"
4. Title screen → Editor → Save (stays in list)

### **3.3 Playback Flow**

1. Home → Play icon on list
2. Plays affirmations in order
3. Returns to screen after completion

---

## **4. Technical Requirements**

### **4.1 Platform**

* iOS (SwiftUI)
* Xcode project
* iOS 15+ target

### **4.2 Audio**

* AVAudioRecorder for recording
* AVAudioPlayer for playback
* Save `.m4a` files to app sandbox

### **4.3 Storage**

* Local storage first
* Cloud storage optional for later
* Lists & affirmations stored in local DB (Core Data or simple JSON for MVP)

### **4.4 Transcription**

* v0.1: mock text auto-filled
* v0.2: optional integration with Speech framework or API

---

## **5. Non-Functional Requirements**

* Calm design, large spacing
* Accessibility: large touch targets
* Stable performance on real device
* Data persists after app restarts

---

## **6. Out of Scope (for now)**

* Real audio-to-text transcription
* Sorting, tags, folders
* Social features
* Cloud sync

---

# PRD v1.0 complete.