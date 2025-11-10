# Linking Notes Together

## Overview
Learn how to create connections between notes using Obsidian's powerful internal linking system. This allows you to build a web of knowledge and navigate your ideas seamlessly.

## Prerequisites
- At least two notes created in your vault.
- Basic understanding of how to create and edit a note.

## Steps

### Step 1: Create a Basic Internal Link

An internal link, or "wikilink," connects one note in your vault to another.

1.  Open the note you want to add a link from.
2.  Type two opening square brackets: `[[`
3.  An autocomplete menu will appear, showing all notes in your vault.
4.  Start typing the name of the note you want to link to. The list will filter as you type.
5.  Select the desired note from the list using arrow keys and press `Enter`, or click on it.
6.  Close the link with two closing brackets: `]]`

**Example:**
To link to a note named "Project Goals", you would type: `See our [[Project Goals]].`

![Creating a Link](https://via.placeholder.com/800x400?text=Link+Autocomplete+Dropdown)
*Figure 1: The autocomplete menu helps you find and create links quickly.*

### Step 2: Create a Link to a New Note

You can create links to notes that don't exist yet, which is a great way to outline ideas.

1.  Type a link to a non-existent note: `I need to research [[Quantum Computing Concepts]].`
2.  The link will appear, but it will be visually distinct (often dimmed or a different color) to indicate the note hasn't been created yet.
3.  Click on this link. Obsidian will create a new, blank note with that title and open it for you.

> **💡 Tip**: This "link-first" approach allows you to create a structure for your thoughts on the fly without interrupting your writing flow.

### Step 3: Use Link Aliases for Cleaner Text

An alias lets you change the display text of a link without changing the note it points to.

**Syntax**: `[[Actual Note Name|Custom Display Text]]`

1.  Create a link as usual.
2.  Before the closing brackets, add a pipe character `|`.
3.  After the pipe, type the text you want to display.

**Example:**
`Our [[Project Goals|main objectives]] are outlined here.`
This displays as "Our main objectives" but still links to the "Project Goals" note.

### Step 4: Link to Specific Headings

You can create a link that jumps directly to a specific heading within another note.

**Syntax**: `[[Note Name#Heading Text]]`

1.  Type `[[Note Name#`.
2.  An autocomplete menu will appear, listing all headings in that note.
3.  Select the heading you want to link to.

**Example:**
`For installation details, see [[Installing Obsidian#Step 2: Install Obsidian on Windows]].`

### Step 5: View Backlinks

Backlinks are the cornerstone of bi-directional linking. They show you which notes link *to* the current note.

1.  Open any note.
2.  Open the right sidebar (if it's closed).
3.  Click on the **"Backlinks"** tab.
4.  Here, you'll see a list of "Linked mentions" (notes that directly link here) and "Unlinked mentions" (notes that mention this note's name but don't link to it).

![Backlinks Panel](https://via.placeholder.com/800x400?text=Backlinks+Panel+Display)
*Figure 2: The Backlinks panel reveals all incoming connections to a note.*

## Verification
-   You can create a clickable link between two notes.
-   Clicking a link to a non-existent note creates that note.
-   When viewing Note B, you can see Note A listed in the backlinks panel if Note A links to it.

## Troubleshooting

### Problem: My link is not clickable.
**Solution**: Ensure the syntax is exactly `[[Note Name]]`. There should be no spaces between the brackets and the note name.

### Problem: I linked to the wrong note.
**Solution**: Simply edit the text inside the brackets to point to the correct note name. The autocomplete menu will help you find the right one.

## Next Steps
-   **[Using the Graph View](./Using-the-Graph-View)**: Visualize the network of links you are creating.
-   **[Organizing with Folders and Tags](./Organizing-with-Folders-and-Tags)**: Add more layers of organization to your vault.

## Related Topics
- [Creating Your First Note](./Creating-Your-First-Note)
- [What is Obsidian](./What-is-Obsidian)
