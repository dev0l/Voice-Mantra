---

# ✅ **README.md (repo-ready)**

*(clean, calm, professional — paste into `README.md` in your repo)*

---

# **VoiceMantra — iOS MVP (SwiftUI)**

*A calm, presence-first affirmation app.*

VoiceMantra lets users create affirmation lists, record their own affirmations, edit transcripts, and play lists for daily practice.
This is the MVP v0.1 built for the iOS Development course.

---

## **Features (MVP v0.1)**

* Create lists of affirmations
* Add affirmation titles
* Record short voice affirmations (M4A)
* Auto-generate mock transcript
* Edit transcript text
* Save affirmation into a list
* Play affirmation audio
* Play entire list sequentially

---

## **Requirements**

* macOS
* Xcode (v15+ recommended)
* iOS device or simulator
* SwiftUI + AVFoundation

---

## **Project Structure**

```
ios/
    VoiceMantraApp.swift
    Screens/
        HomeView.swift
        CreateListView.swift
        ListDetailView.swift
        CreateAffirmationView.swift
        AffirmationEditorView.swift
    ViewModels/
    Models/
    Services/
        AudioService.swift
        StorageService.swift
        TranscriptService.swift
design/
    design-pack-v0.1.md
    design-pack-v0.2.md
notes/
    scrum-lightweight.md
    agile-manifesto.md
trello/
    board-structure.txt
```

---

## **Run the App**

1. Open the `ios/VoiceMantra.xcodeproj` or `.xcworkspace`
2. Select simulator or real device
3. Run (`⌘ + R`)
4. Speak into microphone when recording

---

## **Design Documents**

* **Design Pack v0.1** (MVP features, flows, screens)
* **Design Pack v0.2** (drafts, history, iOS specs)

---

## **Development Rhythm**

We follow a lightweight Agile/Scrum approach:

* Small tasks
* Clear acceptance criteria
* Review before Done
* Presence before speed

See `notes/scrum-lightweight.md` and `notes/agile-manifesto.md` for details.

---

## **License**

MIT (or your class requirement)
