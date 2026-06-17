# Usage Guide

## Basic Usage

### Develop Tab

The Develop tab is your main workspace for organizing and managing your media collection.

- **Organizing Tree**: Use the directory tree on the left to seamlessly browse, move, and organize your video files.
- **Filtering**: Apply dynamic filters to quickly find specific videos based on names, tags, duration, or other metadata.

### Playback Tab

The Playback tab serves as your personal YouTube-style player.

- Watch your videos with a familiar, feature-rich interface.
- Navigate through video chapters, view associated tags in real-time as the video plays, and enjoy a seamless playback experience.

### Export Tabs

The Export tabs allow you to render and export your videos or specific customized clips with the applied edits, filters, and metadata.

---

## Tagging

Tagging is a powerful way to organize and index your media for easier searching and AI processing. Tags are organized into **tag groups**, and each tag can carry a **star rating** (1–5) to indicate relevance or quality in the context of that file.

### Tag Groups

Tags are organized into groups for logical categorization. You can create as many groups as you need (e.g., "Locations", "Events", "Themes"). Each group contains individual tags.

To manage tag definitions, open the **Edit tag definitions** dialog from your project settings. From there you can:

- Add new tag groups
- Add tags within each group
- Reorder groups and tags
- Delete groups or individual tags

### The "People" Tag Group

The **People** group is a special, built-in tag group with additional capabilities that make it central to face detection and AI features:

- **Cannot be deleted or renamed** — it is always present in every project.
- Each person tag has two extra properties:
  - **Gender** — Male, Female, or Undefined.
  - **Date of Birth** — a date field for the person's birth date.
- People tags are used by the **Face Detection** and **AI Object Detection** tools to identify and label individuals across your video collection.
- The AI analysis uses People tags in its prompts, so having well-defined person tags improves detection accuracy.

### Tag Ratings

Every tag assignment supports a **star rating** (1 to 5 stars). Ratings let you express how relevant or prominent a tag is for a particular file or chapter.

- When assigning a tag to a file or chapter, you can click the star icons to set a rating.
- Ratings appear as filled/empty stars wherever tags are displayed — in the Develop view, Playback view, Export view, and filter panels.
- You can filter by tag ratings to find, for example, only files where a particular person is rated 4 stars or higher.
- Ratings on chapter-level tags are independent of file-level ratings, so you can rate the same tag differently for different chapters within the same video.

### General Tag Usage

You can create general tags for locations (e.g., "Paris", "Beach"), events ("Birthday", "Wedding"), or themes to better categorize your videos.

---

## Chapters

Chapters are **time-bounded segments** within a video that let you bookmark, annotate, and export specific portions of your media. They are one of the core organizational features of the application.

### What a Chapter Contains

Each chapter has the following properties:

| Property | Description |
|----------|-------------|
| **Start / End time** | The time range (in seconds) that defines the chapter's boundaries on the video timeline. |
| **Tags** | Tags assigned to this specific chapter, each with its own star rating. These are independent of file-level tags. |
| **Notes** | A free-text label or description for the chapter. When set, the notes are used as the chapter's display name. |
| **Crop settings** | An optional crop region (position and dimensions) applied when exporting this chapter. |

### Creating and Editing Chapters

1. Select a video in the **Develop** tab.
2. Open the **Chapters** tab in the editor panel (third column).
3. Click **Add a new chapter** to create a blank chapter.
4. Use the dual-thumb slider or the start/end time inputs to set the time range.
5. Optionally add **notes** (double-click the notes area to enter text).
6. Assign **tags** and set **ratings** for each tag within the chapter.
7. Optionally set a **crop region** using the crop tool.

### Chapter Display Names

Chapters are displayed using the following priority:

1. **Notes** — if you have entered notes, they become the display name.
2. **Tag names + duration** — if no notes are set, the assigned tag names and duration are shown.
3. **Time range** — if neither notes nor tags are set, the raw time range is displayed (e.g., "0:15 to 1:30 - 1m 15s").
4. **"Empty chapter..."** — placeholder when nothing is configured yet.

### Using Chapters

- **Play only this moment** — preview a single chapter in the video player directly from the editor.
- **Chapter playback** — accessible from the app menu under **Others**, this plays all chapters across your filtered files as one continuous stream, like a playlist of highlights.
- **Export** — each chapter can be individually exported, or you can merge and export all chapters from a video together. Crop settings are applied during export.
- **Tag filtering** — the filter system supports **Tags Only**, **Chapters Only**, and **Tags & Chapters** search modes, so you can find files based on chapter-level tags.
- **YouTube-style player** — in the Playback tab, chapters appear as a horizontal strip of cards. Clicking a card seeks to that chapter's start time.

---

## Face Detection

Face detection scans your videos to find and identify faces, automatically associating them with the People tags you have defined. The workflow is designed in stages: detect, review, approve, and clean up.

### Prerequisites

1. Enable **Face Detection** in **Settings → AI Features → Face Detection**.
2. Set the **Face Detector Executable** path to the detector executable (found in the `dependencies` folder).
3. Create **People** tags for the individuals you want to identify.

### Running Face Detection

You can trigger face detection in several ways:

- **From the Develop view** — select one or more files, then use the control panel to **Detect faces of (N) files**.
- **From the context menu** — right-click a file and choose **Face Detection → Detect Faces**.
- **From the Face Detection Review** — use the dropdown at the top to run **Run Face Detection (All)** or **Run Face Detection (Missing only)** (skips files that already have results).

### Face Detection Review

The main review interface is accessible from the Develop view footer. It provides a multi-tab workflow:

#### Auto Detected

Shows faces that the detector automatically matched to existing People tags (resolved names). These are not yet approved.

- Review the matches to confirm they are correct.
- **Approve selected items** or **Approve all faces** for a specific person in bulk.

#### Manual Review

Shows face groups that could not be automatically identified (unresolved). For each unresolved group you can:

- **Select existing person** — assign the face group to an existing People tag.
- **Create new person tag and database** — create a new People tag and add the face images to the face database.
- **Add face to database** — add the face images to an existing person's database entry.
- **Set a name** — assign a virtual label without creating a formal person tag or database entry.
- **Ignore** — dismiss the face group.
- **Ignore Safe Items** — batch-dismiss low-occurrence or low-confidence face groups.

#### Clusters

After initial detection, you can run **Cluster Unresolved Faces** to group similar unidentified faces across multiple files. This helps you identify the same unknown person appearing in different videos and assign them all at once.

#### Pending

Shows a per-file breakdown of face groups that have a mix of approved and pending states. Each group can be individually approved, named, or ignored from this view.

#### Approved

Shows all fully approved face groups. Click on a person to review or modify their assignments.

#### Cleanup Needed

After approving face groups, the original face crop images may still exist on disk. This tab identifies those leftover files and lets you **Cleanup All** or clean up individual files to reclaim disk space.

### Face Mapper

The **Face Mapper** is a manual tool for adding face images to the face database without running automated detection. Access it from the file context menu under **Face Detection → Face Mapper**.

1. For videos: use **Capture Frame** to grab a still from the video, then crop the face.
2. For images: the image loads directly for cropping.
3. **Select Person** to choose which People tag this face belongs to.
4. **Save Face** to store the cropped image in the face database.

This is useful for seeding the face database with known reference images before running automated detection, which improves recognition accuracy.

---

## AI-Based Object Detection

> **Special Note:** AI-based object detection should always be performed **after** running face detection for the best contextual results.

Once Face Detection is complete and your AI vision models are properly configured:

1. Select the videos you want to analyze.
2. Run the AI Object Detection process.
3. The AI will scan the video to identify objects, scenes, and complex interactions, enriching your media's metadata with detailed, searchable tags.
