# Kite

> **Kite is a personal vocabulary-learning workspace for collecting English words, organizing them into folders and packs, building sentence context, and practicing through varied quiz formats.**
>
> This README documents the application delivered in **`index.html`**. It is based on a static inspection of the HTML, CSS, and JavaScript source. Features that depend on host-provided services are identified as integrations and have not been represented as independently verified live services.

![Kite architecture overview](kite-assets/architecture.svg)

## 1. Product overview

Kite is a single-page vocabulary application designed to help learners build and maintain a personal English vocabulary library. A word can be stored with multiple translations, part of speech, synonyms, antonyms, definitions, example sentences, verb forms, and an optional image. Words can be grouped into folders and packs, then reviewed through different quiz formats.

Kite goes beyond a conventional flashcard tool. Its source includes several connected learning areas:

- A searchable vocabulary library with detailed word records.
- Folder and pack organization.
- A sentence library and sentence-focused practice area.
- A visual thought-cloud workspace for connecting related words.
- A quiz engine with 16 question formats.
- Word-level learning indicators and performance statistics.
- Browser-based pronunciation.
- Light, dark, and system theme options.
- Optional AI, asset-storage, download, and cloud-sync integrations through the host environment.

### Core learning loop

![Kite learning loop](kite-assets/learning-loop.svg)

The intended workflow is to add and enrich vocabulary, organize it, encounter it in context, actively retrieve it through quizzes, and use performance feedback to decide what to review again.

## 2. Information architecture and main screens

### 2.1 Vocabulary workspace

The desktop interface is structured around three primary areas:

1. **Navigation sidebar** — access to the vocabulary library, personal words, folders, basket, starred words, and learning tools.
2. **Word list** — the words in the current scope, with search and selection controls.
3. **Word detail panel** — the selected word's information, or the form used to create and edit a record.

The layout adapts to viewport width. The source contains desktop layout breakpoints around 1101 px and additional responsive behavior below 760 px. On smaller screens, navigation changes to a bottom navigation bar and menu-based interactions. A swipe gesture is also provided for returning from a word detail view.

### 2.2 Folder and pack navigation

The **Path / folder** area presents folders as cards. The cards can show word counts and learning progress. Folders can contain packs, allowing vocabulary to be organized at two levels:

- **Folder:** the primary category.
- **Pack:** a subdivision within a folder.

Folder records can also carry presentation metadata such as an icon and color. Folder detail views expose the words and packs belonging to that folder.

### 2.3 Word detail view

The source supports the following word fields and relationships:

| Field | Purpose |
|---|---|
| English headword | Main vocabulary item |
| Turkish meanings | One or more translations; the first meaning is treated as the primary meaning in relevant views |
| Part of speech (POS) | Grammatical category, such as noun, verb, or adjective |
| Synonyms | Related words, with optional usage/profile markers |
| Antonyms | Words with an opposite meaning |
| English and Turkish definitions | Definition content; also used by definition-based quiz modes |
| Example sentences | One or more contextual examples |
| Verb forms | V2, V3, and V-ing fields for verbs |
| Image | Optional visual associated with the word |
| Folder and pack | Organizational placement |
| Date added | Record date metadata |
| Learning level | Word-level progress derived from quiz performance |

The detail view also provides actions such as pronunciation, starring, adding to the basket, editing, and deleting. Automatically generated synonym records can be converted into user-owned vocabulary records.

## 3. Vocabulary creation and organization

### 3.1 Word editor

The word editor covers the headword, Turkish meaning or meanings, part of speech, folder, pack, synonyms, antonyms, definitions, example sentences, image, date, and verb forms. Multiple meanings and example sentences can be stored. Synonyms and antonyms are managed as removable chips/tags.

When the selected part of speech is a verb, the V2, V3, and V-ing fields are displayed. The source also contains an attempt to populate verb forms using an AI integration exposed through `window.claude`; this depends on that host API being available.

### 3.2 Automatic folder suggestion

When a word is added, Kite can attempt to classify it automatically:

- The word and its Turkish meanings are sent to the configured AI service.
- The service is asked to choose the most suitable existing folder.
- If no existing folder fits, it can suggest a short category name.
- A suggested folder can be created when needed.
- If the AI service is unavailable, the source includes a fallback that saves the word into an available/default folder and informs the user.

This is an integration-dependent workflow, not a guarantee that AI classification works in every browser or static hosting environment.

### 3.3 Synonym-derived records

When a word is saved, synonyms that do not already exist in the library can be created as related automatic records. These records carry an `auto` marker and can inherit relevant meaning and folder information from the original word. The **My Words** filter excludes automatically generated records. A user can convert an automatic record into a regular personal word from its detail view.

### 3.4 Verb forms and word families

Verb forms are stored as V2, V3, and V-ing. The data model also uses `parentId` to represent parent/child word relationships. The list logic can display related forms hierarchically, which can be used for verb forms or other derived vocabulary.

### 3.5 Folders, packs, and bulk actions

- Folders act as the main vocabulary categories.
- Each folder can contain packs.
- A word can be assigned to a folder and a pack.
- Folder cards summarize vocabulary count and progress.
- Multi-select actions support operations such as moving words and assigning them to packs.

## 4. Quiz engine

The quiz engine defines its question formats in a `TYPES` list. The inspected source contains **16 question types**:

| Quiz type | Data requirements / behavior |
|---|---|
| Multiple choice | Select the correct meaning from four options |
| Type the answer | Enter the answer; Turkish-character differences are normalized for comparison |
| Flashcards | Flip a card and mark whether the answer is known |
| Find the synonym | Requires words with synonym data |
| Find the antonym | Requires words with antonym data |
| Fill in the blank | Uses records with example sentences containing the target word |
| Verb forms | Enter V2, V3, or V-ing |
| Listen and type | Listen to browser-generated speech and type the word |
| Identify the word from an image | Select the word associated with an image |
| Type the word from an image | Enter the word represented by an image |
| Unscramble letters | Arrange shuffled letters into the correct word |
| Image matching | Match words with images in a grouped exercise |
| Word–meaning matching | Match English words with Turkish meanings |
| True or false | Judge whether a word–meaning pair is correct |
| Guess from definition | Select the word described by an English or Turkish definition |
| Everyday equivalent | Identify a synonym used in everyday language |

### 4.1 Quiz scopes

The source supports multiple quiz scopes, including:

- The current view or folder.
- Words in the basket.
- Starred words.
- User-selected words.
- A specific folder or pack.
- Words classified as weak, medium, or strong.
- Words that have not yet been asked.

### 4.2 Direction and quiz length

Where supported by a question type, the quiz can run English-to-Turkish, Turkish-to-English, or in mixed direction. Available quiz lengths include 5, 10, 20, all available words, and an infinite/repeating mode. Question types are enabled or disabled according to whether the selected word set contains the data required by that type.

### 4.3 Word-level learning progress

Each word stores correct and incorrect answer counters (`ok` and `ko`). The application uses quiz performance to display word-level learning indicators, including named/color-coded levels. Statistics use these counters and related word metadata. The exact level thresholds are implemented in the source; this README does not invent or redefine them.

## 5. Sentence Mode and Thought Cloud

### 5.1 Sentence library / Sentence Mode

Sentence Mode works with separate sentence records. The source includes topic relationships through fields such as `gtopics` and `topics`, along with logic for associating sentence content with vocabulary records. It can search sentence text for word forms and verb forms to link sentences with relevant words.

This supports contextual learning: learners can revisit vocabulary as it appears in sentences rather than studying each word only as an isolated item. The source also includes sentence-list, topic-selection, and selected-sentence workflows.

### 5.2 Thought Cloud

Thought Cloud is a separate visual workspace for representing relationships between words. Its data includes cloud records (`clouds`), main words, and child nodes (`kids`). Nodes can be added, moved, associated, and edited. Word selection and the cloud view are connected.

## 6. Additional learning and navigation tools

- **Search:** searches across English words, Turkish meanings, synonyms, antonyms, example sentences, and definitions.
- **Starred words:** provides a dedicated filter for important vocabulary.
- **Basket:** collects selected words into a temporary study or quiz scope.
- **Selection mode:** enables multi-select and bulk operations.
- **Mask mode:** blurs word and meaning content to support self-testing; hidden content can be revealed through interaction.
- **Pronunciation:** uses the browser's `speechSynthesis` and `SpeechSynthesisUtterance` APIs.
- **Everyday-use marker:** allows everyday-language synonyms to be identified among synonym entries.

## 7. Statistics

The statistics area uses word-level correct/incorrect counts, learning levels, and date metadata. The source includes functions for date stamping, daily summaries, and rendering the statistics view. The statistics panel can be opened and closed, and is refreshed when relevant data changes.

These metrics are generated from the application's stored vocabulary and quiz activity. The source does not establish that Kite uses an externally validated learning-analytics model.

## 8. Images and speech

### 8.1 Word images

The image workflow expects an `image/*` file. The image is read in the browser, resized so its longest edge is no more than 900 px, drawn onto a white background, and encoded as JPEG at approximately 0.85 quality. The application then attempts to upload it through the host-provided `assets` service. The word record stores the resulting asset identifier, and the image URL is built in the form `/_blob/{id}`.

Consequently, image upload is not guaranteed to work when `index.html` is opened as a standalone local file or hosted on a generic static site. It requires the expected `window.claude.use("assets")` service.

### 8.2 Pronunciation and speech settings

Pronunciation uses the browser's Web Speech API. The source sets `en-US` as the default language and `0.9` as the default speech rate. The settings interface includes voice selection, rate, and automatic-reading options. Available voices and pronunciation quality depend on the browser, operating system, and installed speech voices.

## 9. Themes, responsive layout, and visual system

- Light, dark, and automatic theme modes are present.
- CSS custom properties centralize background, card, text, accent, and border colors.
- The interface uses soft radial gradients and blur/backdrop-filter effects.
- Rounded panels, subtle borders, and a system-font stack create a desktop-oriented, macOS-inspired visual style.
- `prefers-color-scheme: dark` is used for system theme preference; the active user theme is applied through `data-theme`.
- Mobile navigation uses bottom tabs and menu-based navigation, with additional swipe behavior.

## 10. Data model and persistence

The main in-memory data object is named `S` in the JavaScript source. Its initial structure includes folders and words, while a normalization function fills in missing fields and collections.

| Data group | Source field | Purpose |
|---|---|---|
| Words | `words` | Vocabulary records and learning counters |
| Folders | `folders` | Categories and their pack organization |
| Sentences | `sents` | Sentence text and topic associations |
| Topics | `gtopics` | Sentence topics/headings |
| Thought clouds | `clouds` | Cloud records and child-node relationships |
| Basket | `basket` | Temporary study scope |
| Settings | `settings` | Theme, masking, and text-to-speech preferences |
| Statistics | `stats` | Aggregate correct/incorrect counters |

The local storage key is **`kelime-kutuphanesi`**. Data is serialized as JSON into browser `localStorage`. The `save()` flow stamps dates, updates the local record, and schedules cloud synchronization when that integration is enabled.

### 10.1 Cross-device synchronization

The source contains optional cloud-sync integration. It obtains database and user services through `window.claude.use("db")` and `window.claude.use("user")`. Data is stored under a user-specific record path, with metadata, word records, and sentence records. Changes are batched with an approximately 900 ms delay, and live subscriptions are used to receive remote updates.

The interface can display synchronization states such as local, connecting, pending, syncing, up to date, and error. If the expected services are unavailable, the application remains in local mode. This code does not imply that a Firebase project or arbitrary cloud database is configured automatically. The integration depends on the hosting environment implementing the expected `claude.use` service contract.

## 11. Backup and bulk operations

The source includes backup and bulk vocabulary workflows accessible from the settings area. It also contains operations for listing selected words, moving them in bulk, and assigning folders or packs. The backup/download flow may use the host-provided download service through `window.claude.use("downloads")`.

**Operational recommendation:** create a backup before deleting folders or performing large bulk operations. The exact export format and restore behavior should be tested in the target deployment environment before relying on it for long-term data protection.

## 12. Technical architecture

### Technology stack

| Layer | Implementation |
|---|---|
| Document | Single HTML file (`index.html`) |
| Styling | CSS embedded in the HTML document |
| Application logic | Vanilla JavaScript |
| Runtime state | In-memory `S` object |
| Local persistence | Browser `localStorage` |
| Speech | Web Speech API |
| Image processing | FileReader, Image, Canvas, and `toBlob` |
| Optional AI | `window.claude.use("sample")` and AI JSON calls |
| Optional cloud sync | `window.claude.use("db")` and `user` |
| Optional asset/download services | `assets` and `downloads` |

### Startup and data normalization

1. The application initializes `S` with a default data object.
2. It reads saved data through `localStorage.getItem("kelime-kutuphanesi")`.
3. `normalizeData()` fills missing collections and fields and handles selected legacy-data migration flags.
4. The interface is drawn through `render()` and related module render functions.
5. User changes are persisted through the `save()` workflow.

### Source organization

The application is implemented in a single HTML document with embedded CSS and a single script containing function groups separated by comments. No separate JavaScript modules, package manager, or build step are evident in the inspected source. This makes the application straightforward to distribute as a static file, but can make testing, maintenance, debugging, and dependency management harder as the codebase grows.

## 13. Installation and deployment

### Local use

1. Keep the application file named **`index.html`**.
2. Open it in a modern browser such as Chrome, Edge, Safari, or Firefox.
3. Add vocabulary and test the features that do not require host-provided services.
4. Avoid clearing browser data unless you have exported a backup; `localStorage` is scoped to the browser profile and origin.

### GitHub Pages / static hosting

For a GitHub repository, place `index.html` in the repository root if the application is intended to be served as the site entry point. Keep the `kite-assets` directory alongside the README so the architecture diagrams render on GitHub. A static host can serve the HTML and SVG documentation assets, but it does not automatically provide the custom `window.claude` APIs.

### Host API dependency notes

The application checks for a host environment exposed through `window.claude`. If that API is not present:

- Local vocabulary persistence may continue through `localStorage`.
- AI-powered folder suggestions and verb-form completion may be unavailable; fallback behavior is present in the source.
- Image upload requires the `assets` service.
- Backup/download features may require the `downloads` service.
- Cross-device synchronization requires the `db` and `user` services.

**Serving `index.html` as a static website does not guarantee that every integrated feature will work.** In particular, cloud sync and remote image storage depend on the original host-service contract or an equivalent implementation.

## 14. Strengths

1. **Rich vocabulary records:** meanings, POS, examples, definitions, images, and verb forms can live together.
2. **Multiple retrieval methods:** quiz variety supports active recall beyond passive review.
3. **Flexible study scopes:** folders, packs, basket, starred words, and learning levels can shape a session.
4. **Contextual learning:** Sentence Mode and Thought Cloud add relationships and context around vocabulary.
5. **Local-first persistence:** `localStorage` provides a simple and fast foundation for personal use.
6. **Responsive interaction patterns:** desktop and mobile layouts use different navigation behaviors.
7. **Optional integrations:** AI, asset storage, downloads, and cloud synchronization are separated behind host services.

## 15. Limitations and considerations

- **Single-file architecture:** the application logic is concentrated in one script, which makes isolated testing and long-term maintenance more difficult.
- **Host runtime dependency:** some features depend on `window.claude` and may be unavailable on ordinary static hosting.
- **Browser-scoped data:** `localStorage` is not automatically shared across devices or browser profiles.
- **Storage limits:** a large vocabulary library and associated metadata can increase local storage usage. Image binaries are designed to be uploaded through the separate asset service.
- **Sync conflict handling:** the implementation uses timestamps, change batching, and subscriptions; simultaneous edits across multiple devices should be tested carefully.
- **Device-dependent speech:** pronunciation quality and available voices vary by platform.
- **Quiz data requirements:** quiz modes that rely on images, definitions, synonyms, antonyms, verb forms, or example sentences require those fields to be populated.
- **Accessibility and automated testing:** some ARIA labels, keyboard interactions, and mobile behaviors are present, but a comprehensive automated accessibility or test suite is not evident in the inspected source.

## 16. Recommended development roadmap

### Priority 1 — Data integrity and reliability

- Document and test the backup/restore format.
- Surface `localStorage` write failures and handle quota-exceeded errors.
- Add a `schemaVersion` field and versioned data migrations.
- Test deletion, concurrent editing, and offline-change scenarios in cloud sync.

### Priority 2 — Architecture and maintainability

- Split the script into logical modules such as `storage`, `words`, `folders`, `quiz`, `sentences`, `thought-cloud`, `stats`, `sync`, and `ui`.
- Separate application state from DOM rendering.
- Isolate quiz question generation and answer validation behind testable functions.
- Wrap AI and cloud services in adapters with clear unavailable/error states.

### Priority 3 — Learning experience

- Add a personalized daily review queue and spaced-repetition scheduling.
- Track last-reviewed date, review frequency, and retention trends per word.
- Automatically add missed answers to a review queue after a quiz.
- Add date-range, folder, and question-type filters to statistics.
- Highlight target vocabulary in sentence context and consider optional user-recorded pronunciation.

### Priority 4 — Product readiness

- Add PWA/offline support, application icons, and installation guidance.
- Add visual regression checks for desktop and mobile layouts.
- Test full keyboard navigation and screen-reader behavior.
- Explain where user data is stored and when synchronization is active in a dedicated privacy/data page.

## 17. Test checklist

- [ ] Create, edit, and delete a word.
- [ ] Save multiple meanings, synonyms, and antonyms.
- [ ] Add and remove example sentences and verify word associations.
- [ ] Display V2/V3/V-ing fields for verbs and test verb-form quizzes.
- [ ] Create, rename, and delete folders/packs; assign words to them.
- [ ] Test starring, basket, and mask modes.
- [ ] Test all 16 quiz formats, including their data requirements and answer validation.
- [ ] Verify quiz counters and learning-level updates.
- [ ] Add, move, associate, and delete Thought Cloud nodes.
- [ ] Verify Sentence Mode topics and word associations.
- [ ] Test light, dark, and automatic themes.
- [ ] Test text-to-speech voices and settings across browsers.
- [ ] Test image upload, display, and deletion with the required host service.
- [ ] Test backup and restore.
- [ ] Verify offline behavior and persistence after restarting the browser.
- [ ] Test synchronization across two devices and simultaneous edits.
- [ ] Test mobile layouts below 760 px and desktop layouts at wider sizes.

## 18. Documentation assets and video

This repository documentation includes two explanatory SVG diagrams derived from the source structure:

- `kite-assets/architecture.svg` — overview of the application modules and data layers.
- `kite-assets/learning-loop.svg` — conceptual vocabulary-learning workflow.

These are explanatory diagrams, **not screenshots of the running application**. The supplied source consisted of an HTML file and did not include a demo video or video URL. A genuine walkthrough video or UI screenshots should be captured from the deployed application, especially if host-dependent services are part of the demonstration.

## 19. Application source

- **`index.html`** — Kite's single-file application containing the HTML structure, embedded CSS, and JavaScript logic.

---

**Analysis scope:** The source was reviewed statically. Features that require external `window.claude` services were not validated end-to-end against a live service environment. This README describes behavior and integrations visible in the source; it does not claim that those external services are currently configured or available.
