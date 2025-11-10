# Using the Graph View

## Overview
This guide explains how to use Obsidian's Graph View to visualize the connections between your notes, discover relationships, and navigate your knowledge base.

## Prerequisites
- A vault with multiple notes that are interlinked.
- Understanding of how to create links between notes.

## Steps

### Step 1: Open the Global Graph View

The Global Graph shows every note in your vault and how they connect.

1.  Click the **"Open graph view"** icon (a network of dots) in the left-hand ribbon menu.
2.  Alternatively, use the Command Palette (`Ctrl/Cmd+P`) and search for "Open graph view".

You will see a visualization where each dot (node) is a note and each line (edge) is a link.

![Global Graph View](https://via.placeholder.com/800x400?text=Global+Graph+View+of+an+Entire+Vault)
*Figure 1: The Global Graph View showing all notes and their connections.*

### Step 2: Open the Local Graph View

The Local Graph is more focused, showing only the current note and its direct connections.

1.  Open any note.
2.  Click the "More options" menu (three dots) in the top-right of the note pane.
3.  Select **"Open local graph"**.
4.  A new pane will open showing the current note at the center and its linked notes around it.

> **💡 Tip**: The Local Graph is excellent for exploring the immediate context of a single idea without the noise of the entire vault.

### Step 3: Interact with the Graph

-   **Navigate**: Click any node in the graph to instantly jump to that note.
-   **Zoom**: Use your mouse scroll wheel to zoom in and out.
-   **Pan**: Click and drag on an empty area of the graph to move the view.
-   **Rearrange**: Click and drag individual nodes to reposition them.

### Step 4: Use Graph Filters

Filters allow you to highlight or hide nodes based on certain criteria.

1.  In the Graph View, click the **"Filters"** tab in the settings panel (gear icon).
2.  You can filter by:
    -   **Tags**: `tag:#project` will show only notes with that tag.
    -   **Folders**: `path:Meetings` will show only notes in that folder.
    -   **Text**: Enter any text to find notes containing that word.
    -   **Attachments**: Toggle to show or hide attachments like images.
    -   **Orphans**: Toggle to show or hide notes that have no links.

![Graph Filters](https://via.placeholder.com/800x400?text=Graph+View+Filter+Options)
*Figure 2: The filter panel helps you isolate specific information in your graph.*

### Step 5: Create Groups for Color-Coding

Groups allow you to color-code your graph nodes based on search queries.

1.  In the Graph View settings, click the **"Groups"** tab.
2.  Click **"New group"**.
3.  Enter a query (e.g., `tag:#project`) and choose a color.
4.  All notes matching that query will now appear in the selected color. This is a powerful way to visually distinguish different types of notes.

## Verification
-   You can open both the Global and Local Graph Views.
-   Clicking a node in the graph successfully navigates to that note.
-   You can apply a filter (e.g., by tag) and see the graph update accordingly.

## Troubleshooting

### Problem: The graph is too cluttered and slow.
**Solution**: This can happen with very large vaults. Use the Local Graph for a more focused view. In the Global Graph, use filters to reduce the number of visible nodes. You can also adjust the "Forces" in the graph settings to spread nodes apart.

### Problem: I don't see any connections.
**Solution**: The graph only visualizes internal `[[wikilinks]]`. Make sure your notes are linked together. See the [Linking Notes Together](./Linking-Notes-Together) guide.

## Next Steps
-   **[Linking Notes Together](./Linking-Notes-Together)**: Create more connections to make your graph more meaningful.
-   **[Organizing with Folders and Tags](./Organizing-with-Folders-and-Tags)**: Use tags to create colored groups in your graph.

## Related Topics
- [What is Obsidian](./What-is-Obsidian)
- [Linking Notes Together](./Linking-Notes-Together)
