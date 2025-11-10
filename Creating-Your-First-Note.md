# Creating Your First Note

## Overview
This guide covers the essential steps to create, format, and manage your first note in Obsidian. You will learn how to add content using Markdown and switch between editing and reading views.

## Prerequisites
- Obsidian must be installed and a vault created.
- You should be familiar with the basic layout of the Obsidian interface.

## Creating and Titling Your Note

Creating a note is your first step in building a knowledge base.

1.  **Create the Note**: In the left sidebar (File Explorer), click the **"New note"** icon (a document with a plus sign). Alternatively, use the keyboard shortcut `Ctrl+N` (Windows/Linux) or `Cmd+N` (macOS).

    ![Create New Note Button](https://via.placeholder.com/800x400?text=Location+of+the+New+Note+Button)
    *Figure 1: The "New note" button is located at the top of the File Explorer.*

2.  **Title the Note**: A new, untitled note will open. The cursor will be at the top, ready for a title. Type a descriptive name, like "My First Note," and press `Enter`. The note is automatically saved with this title as its filename.

> **⚠️ Important**: Note titles are used as filenames. Avoid special characters like ` / \ : * ? " < > | ` to prevent issues.

## Adding and Formatting Content

Once your note is titled, you can begin adding content. Obsidian uses Markdown, a simple syntax for formatting text.

### Basic Formatting
Here are some common formatting options you can use immediately:

| Format      | Markdown Syntax               | Example                       |
|-------------|-------------------------------|-------------------------------|
| **Bold**    | `**text**` or `__text__`       | `**This is bold**`            |
| *Italic*    | `*text*` or `_text_`          | `*This is italic*`            |
| Heading 1   | `# Heading 1`                 | `# Main Title`                |
| Heading 2   | `## Heading 2`                | `## Sub-section`              |
| Bullet List | `- Item 1` <br> `  - Sub-item` | `- First point` <br> `  - Detail` |
| Numbered List| `1. First` <br> `2. Second`   | `1. Open the app` <br> `2. Create note` |
| Task List   | `- [ ] To-do` <br> `- [x] Done` | `- [ ] Finish report` <br> `- [x] Send email` |
| Quote       | `> Quoted text`               | `> To be or not to be.`       |

### Advanced Content
You can also embed links, images, and code blocks.

-   **External Link**: `[Obsidian Website](https://obsidian.md)`
-   **Image**: `![Alt text for image](https://via.placeholder.com/150)`
-   **Code Block**:
    ````
    ```python
    def hello():
        print("Hello, Obsidian!")
    ```
    ````

![Formatted Note Example](https://via.placeholder.com/800x400?text=Note+with+Various+Markdown+Elements)
*Figure 2: A note demonstrating various Markdown formatting options.*

> **💡 Tip**: You don't need to save manually! Obsidian automatically saves your work a few seconds after you stop typing.

## Viewing Your Note

Obsidian provides different modes for writing and reading.

-   **Live Preview (Default)**: This mode shows your text formatted as you type, with Markdown syntax only appearing on the active line. This is the recommended mode for most users.
-   **Source Mode**: Shows the raw Markdown text at all times. Useful for complex editing.
-   **Reading Mode**: Hides all Markdown syntax for a clean, easy-to-read view of your final document.

You can switch between modes using the icons in the top-right corner of the note pane (a pencil for editing modes, a book for reading mode).

## Verification
You have successfully created your first note if:
-   The note title appears in the File Explorer on the left.
-   The content you typed is visible in the main editor panel.
-   Switching to Reading Mode displays your content with the correct formatting.
-   The note file (e.g., `My First Note.md`) exists in your vault's folder on your computer.

## Troubleshooting

### Problem: My formatting isn't working.
**Solution**: Double-check your syntax. Ensure there are no spaces between the Markdown symbols and the text (e.g., `**bold**`, not `** bold **`). Refer to the [Markdown Syntax Reference](./Markdown-Syntax-Reference) for correct usage.

### Problem: My note disappeared from the sidebar.
**Solution**: You may have accidentally moved it. Use the global search (`Ctrl+Shift+F` or `Cmd+Shift+F`) to find the note by its title or content.

### Problem: I can't use special characters in my title.
**Solution**: This is expected behavior. Rename the note and use hyphens (`-`) or underscores (`_`) instead of restricted characters.

## Next Steps
Now that you've created a note, it's time to connect your ideas:
-   **[Linking Notes Together](./Linking-Notes-Together)**: Learn to create a web of knowledge by linking your notes.
-   **[Organizing with Folders and Tags](./Organizing-with-Folders-and-Tags)**: Discover methods for structuring your growing collection of notes.

## Related Topics
- [Markdown Syntax Reference](./Markdown-Syntax-Reference)
- [Installing Obsidian](./Installing-Obsidian)