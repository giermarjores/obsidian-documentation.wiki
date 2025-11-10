# Organizing with Folders and Tags

## Overview
Learn two primary methods for organizing your notes in Obsidian: using folders for structural organization and tags for contextual organization.

## Prerequisites
- A vault with several notes.
- Familiarity with the Obsidian interface, especially the File Explorer.

## Steps

### Step 1: Create a Folder

Folders are ideal for creating a rigid, hierarchical structure for your notes, similar to how you organize files on a computer.

1.  In the File Explorer (left sidebar), click the **"New folder"** icon.
2.  A new folder will appear. Type a name for it (e.g., "Projects," "Meeting Notes") and press `Enter`.

![New Folder Icon](https://via.placeholder.com/800x400?text=Location+of+the+New+Folder+Icon)
*Figure 1: The "New folder" icon in the File Explorer.*

### Step 2: Move Notes into Folders

1.  **Drag and Drop**: Click and hold a note in the File Explorer, drag it over the desired folder, and release.
2.  **Right-Click Menu**: Right-click on a note, select **"Move file to..."**, and choose the destination folder from the list.

### Step 3: Add Tags to a Note

Tags are perfect for adding context, status, or keywords to notes, allowing you to group related ideas across different folders.

1.  Open any note.
2.  Type a hash symbol (`#`) followed by your tag name.
3.  The tag name cannot contain spaces. For multi-word tags, use `camelCase` or `kebab-case`.

**Examples:**
-   `#project`
-   `#meeting/client-A` (creates nested tags)
-   `#to-review`
-   `#ProjectAlpha` or `#project-alpha`

You can place tags anywhere in the note body or in a dedicated frontmatter section at the top.

### Step 4: Use the Tag Pane

The Tag Pane shows all tags used in your vault and how many notes use each tag.

1.  Ensure the Tag Pane core plugin is enabled: Go to **Settings > Core Plugins** and toggle on "Tag pane".
2.  Open the right sidebar.
3.  Click the **"Tags"** tab (it may be hidden behind the Backlinks tab).
4.  You will see a list of all your tags. Click any tag to see a list of all notes containing that tag in the search panel.

![Tag Pane](https://via.placeholder.com/800x400?text=The+Tag+Pane+in+the+Right+Sidebar)
*Figure 2: The Tag Pane provides a quick overview of all tags in your vault.*

### Step 5: Search Using Folders and Tags

Use Obsidian's powerful search to find notes based on their location or tags. Open search with `Ctrl+Shift+F` or `Cmd+Shift+F`.

-   **Search by Tag**: `tag:#project`
-   **Search by Folder Path**: `path:"Projects/Client A"`
-   **Combine Searches**: `path:"Meetings" tag:#urgent` (finds notes in the "Meetings" folder with the "#urgent" tag).

## Verification
-   You can successfully create a folder and move a note into it.
-   You can add a tag to a note, and it appears in the Tag Pane.
-   Clicking a tag in the Tag Pane reveals all notes associated with it.

## Troubleshooting

### Problem: My tag has a space and isn't working.
**Solution**: Tags cannot contain spaces. Rename `#project alpha` to `#ProjectAlpha` or `#project-alpha`.

### Problem: The Tag Pane is missing.
**Solution**: Go to **Settings > Core Plugins** and make sure "Tag pane" is enabled. Then, check the right sidebar and click the tab with the tag icon.

## Next Steps
-   **[Using the Graph View](./Using-the-Graph-View)**: See how tags and folders can be used to color-code your graph.
-   **[Markdown Syntax Reference](./Markdown-Syntax-Reference)**: Review other syntax for organizing content within a note.

## Related Topics
- [Linking Notes Together](./Linking-Notes-Together)
- [Settings and Preferences](./Settings-and-Preferences)