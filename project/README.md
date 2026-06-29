# Bidirectional Rich Text Sync Across Iframes

A robust, conflict-free bidirectional rich text editor that syncs formatting and text updates in real-time between isolated `iframe` scopes using a central parent host window message broker via HTML5 `window.postMessage`.

## 🚀 Features Handled

### Core (Must Implement)
- **Isolated Frame Architecture:** Dual iframes rendering matching rich text engine environments independently.
- **Bidirectional Live Relay:** Real-time cross-frame propagation of structural states in either direction.
- **Infinite Loop Interception:** Uses explicit mutation comparisons (`editor.innerHTML === payload.html`) and state flags to completely stop bounce-back echoing loops.

### Nice to Have
- **Origin Validation:** Inbound transmission validation against authorized target origins.
- **Contextual Active Toolbar States:** Real-time toolbar activation flags that update based on active cursor positioning.
- **Visual Flash Indicators:** Smooth UI green badges and flash alerts whenever a sync event is handled.

### Bonus Challenges
- **Real-time Text Input Sync:** Syncs structural layout and individual keystrokes live as you type.
- **Cursor Position Preservation:** Saves and restores the active user selection boundaries/caret location perfectly across incoming mutations.
- **Live Action Log Board:** A live console stream at the base of the host page that tracks and details all `postMessage` exchanges.

---

## 📂 Repository Structure

```text
├── index.html       # Host Broker & Central Message Event Relay Board
└── editor.html      # Rich Text Editor Engine (rendered in both Iframes)