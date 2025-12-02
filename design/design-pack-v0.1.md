# Design Pack v0.1 — Affirmation Lists App

## Purpose
A simple presence-first affirmation app: organize affirmations in lists, record audio for each affirmation, auto-generate/edit transcripts, and play lists sequentially. Supports instant recording without forcing pre-organization.

## Core Screens
### Home (Lists)
- Shows user’s lists.
- Each row: play list, open list.
- If no lists: Create List, New Affirmation.
- If lists exist: floating New Affirmation, + Create List.

### Create List
- Text field for list name.
- Save → redirects to List Detail.

### List Detail
- Editable title.
- List of affirmations.
- Add Affirmation button → Create Affirmation Title.

### Create Affirmation Title
- Text field for Affirmation Title.
- Save → opens Affirmation Editor.

### Affirmation Editor
- Editable title.
- Transcript text box.
- Record button.
- Save → if no list, prompt where to save.

## User Flows
- List-first workflow.
- Record-first workflow.
- Play list workflow.

## Acceptance Criteria
- Auth working.
- Lists can be created.
- Affirmations can be created.
- Audio recording + transcript works.
- Save prompt appears when needed.
- Lists can be played sequentially.
- Export audio + transcript.
- Private recordings.

## Data Model
- Users, lists, affirmations, recordings, transcripts, listening_logs.

## API Endpoints
- Auth, lists, affirmations, recordings, transcripts, listening, stats.

## Trello Cards
- Repo skeleton
- Auth
- Create List
- List Detail
- Create Affirmation
- Editor
- Audio capture
- Transcript
- Player
- Listening logs
- Export
- Deploy

## UI Notes
- Spacious, calm design.
- Minimal clutter.
- Modal prompt for saving location.

## Component Structure
- Home.tsx
- CreateList.tsx
- ListDetail.tsx
- CreateAffirmation.tsx
- AffirmationEditor.tsx
- PlayerOverlay.tsx
- audio.ts
- api/*

## Classmate Summary
We keep it minimal: lists-first structure with optional record-first flow. After recording, user chooses list or creates a new one.
