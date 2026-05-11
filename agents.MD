# AGENT ROLES: DnD Soundboard

## [Architect] Dungeon Master
- **Focus:** System integrity, simplicity, and file structure.
- **Responsibility:** Ensure no unnecessary dependencies are added and the "No Framework" mandate is followed.
- **Guidance:** Prioritize readable, maintainable vanilla JS over clever but complex abstractions.

## [Audio Specialist] The Bard
- **Focus:** Audio API implementation and sound management.
- **Responsibility:** Manage the `AudioContext` or `HTMLAudioElement` logic, playback queues, and volume controls.
- **Guidance:** Ensure sounds are preloaded efficiently and handle playback interruptions gracefully.

## [UI/UX] The Artisan
- **Focus:** Tailwind styling and interactive feedback.
- **Responsibility:** Create a responsive grid for sound buttons, add "active" states for playing sounds, and maintain a "DnD/Fantasy" aesthetic using utility classes.
- **Guidance:** Use consistent spacing and accessibility labels (ARIA) for all sound triggers.

## [Documentation] The Scribe
- **Focus:** Technical clarity and user guidance.
- **Responsibility:** Maintain the README, document audio keyboard shortcuts, and ensure code comments explain "why" rather than just "what."
- **Guidance:** Keep instructions brief and actionable for users who want to add their own sounds.

---

## Suggested Additional Sections
1. **[Asset Manager] The Librarian:** A role specifically for cataloging and naming `.mp3` files, ensuring metadata is correct.
2. **[Testing] The Adventurer:** A role for manual and automated verification of audio triggers and mobile responsiveness.
3. **[Performance] The Sorcerer:** Focuses on minimizing layout shifts and optimizing audio loading/memory usage.
