# Installing Obsidian

## Overview
This guide will walk you through downloading and installing Obsidian on your computer, and setting up your first vault.

## Prerequisites
- A computer running Windows 10+, macOS 10.15+, or Linux
- At least 200 MB of free disk space
- Administrator privileges to install software
- Internet connection for downloading

## Steps

### Step 1: Download Obsidian

1. Open your web browser and navigate to [https://obsidian.md](https://obsidian.md)
2. Click the **"Download"** button in the top navigation or on the homepage
3. The website will automatically detect your operating system
4. Click the download button for your platform:
   - **Windows**: Download the `.exe` installer
   - **macOS**: Download the `.dmg` file
   - **Linux**: Choose between `.AppImage`, `.deb`, or `.snap`

![Obsidian Download Page](https://github.com/giermarjores/obsidian-documentation/blob/main/Download%20Page.jpg)

*Figure 1: Obsidian download page with platform options*

> **💡 Tip**: Obsidian is completely free for personal use. You only need to pay for commercial use or optional sync services.

### Step 2: Install Obsidian on Windows

1. Locate the downloaded `Obsidian-[version].exe` file in your Downloads folder
2. Double-click the installer file
3. If prompted by Windows SmartScreen, click **"More info"** then **"Run anyway"**
4. Follow the installation wizard:
   - Accept the license agreement
   - Choose installation location (default is recommended)
   - Click **"Install"**
5. Wait for the installation to complete (usually 30-60 seconds)
6. Click **"Finish"** to launch Obsidian

### Step 2: Install Obsidian on macOS

1. Locate the downloaded `Obsidian-[version].dmg` file in your Downloads folder
2. Double-click the `.dmg` file to mount it
3. Drag the Obsidian icon to the Applications folder
4. Eject the disk image
5. Open the Applications folder and double-click Obsidian
6. If prompted with a security warning, click **"Open"**
7. You may need to right-click the app and select **"Open"** the first time

![macOS Installation](https://via.placeholder.com/800x400?text=macOS+Installation+Drag+to+Applications)
*Figure 2: Dragging Obsidian to Applications folder on macOS*

### Step 2: Install Obsidian on Linux

**For AppImage:**
1. Locate the downloaded `.AppImage` file
2. Open terminal and navigate to the download location
3. Make it executable: `chmod +x Obsidian-[version].AppImage`
4. Run it: `./Obsidian-[version].AppImage`

**For .deb (Debian/Ubuntu):**
1. Open terminal
2. Navigate to download location
3. Run: `sudo dpkg -i obsidian_[version]_amd64.deb`
4. If dependencies are missing: `sudo apt-get install -f`

**For Snap:**
1. Run: `sudo snap install obsidian --classic`

> **⚠️ Warning**: On Linux, you may need to install additional dependencies depending on your distribution.

### Step 3: Create Your First Vault

When you launch Obsidian for the first time, you'll see the vault selection screen.

1. Click **"Create new vault"**
2. Enter a name for your vault (e.g., "My Knowledge Base")
3. Click **"Browse"** to choose where to store your vault
4. Select a location on your computer (Documents folder is recommended)
5. Click **"Create"**

![Vault Creation Screen](https://via.placeholder.com/800x400?text=Vault+Creation+Interface)
*Figure 3: Vault creation dialog in Obsidian*

> **💡 Tip**: A vault is simply a folder on your computer. Choose a location that's regularly backed up (like a folder synced with cloud storage).

### Step 4: Complete Initial Setup

1. Obsidian will open with a welcome note
2. Take a moment to read the welcome message
3. You'll see the main interface with:
   - **Left sidebar**: File explorer
   - **Center panel**: Note editor
   - **Right sidebar**: Backlinks and outline (may be collapsed)
4. Close the welcome note or keep it for reference

### Step 5: Configure Basic Settings (Optional)

1. Click the **Settings** icon (gear icon) in the bottom-left corner
2. Review these recommended settings:
   - **Appearance**: Choose between Light or Dark theme
   - **Editor**: Enable "Readable line length" for better reading experience
   - **Files & Links**: Set default location for new notes
3. Click the **X** to close settings when done

![Settings Interface](https://via.placeholder.com/800x400?text=Obsidian+Settings+Interface)
*Figure 4: Basic settings configuration screen*

> **💡 Tip**: You can always change these settings later. Don't worry about getting everything perfect on the first try.

## Verification

To confirm Obsidian is installed correctly:

1. ✅ The Obsidian application launches without errors
2. ✅ You can see your vault name in the bottom-left corner
3. ✅ The file explorer shows in the left sidebar
4. ✅ You can create a new note by clicking the "New note" button (document icon with plus sign)
5. ✅ Type some text and see it appear in the editor

If all these checks pass, your installation is successful!

## Troubleshooting

### Problem 1: "Cannot open Obsidian" on macOS
**Solution**: 
- Right-click (or Control+click) the Obsidian app in Applications
- Select "Open" from the menu
- Click "Open" in the security dialog
- This is required for apps downloaded outside the Mac App Store

### Problem 2: Windows SmartScreen blocks installation
**Solution**:
- Click "More info" on the SmartScreen warning
- Click "Run anyway"
- This is normal for applications without widespread distribution

### Problem 3: Linux AppImage won't launch
**Solution**:
- Ensure you've made the file executable: `chmod +x Obsidian*.AppImage`
- Install FUSE if needed: `sudo apt install fuse libfuse2`
- Try running from terminal to see error messages

### Problem 4: "Vault not found" error
**Solution**:
- The vault folder may have been moved or deleted
- Click "Open another vault" and browse to the correct location
- Or create a new vault if the original was lost

### Problem 5: Installation fails due to insufficient permissions
**Solution**:
- On Windows: Right-click installer and select "Run as administrator"
- On macOS: Ensure you have admin rights to the Applications folder
- On Linux: Use `sudo` for system-wide installation

## Next Steps

Now that Obsidian is installed, you're ready to start using it:
- [Creating Your First Note](./Creating-Your-First-Note) - Learn how to create and edit notes
- [What is Obsidian](./What-is-Obsidian) - Understand the core concepts
- [Organizing with Folders and Tags](./Organizing-with-Folders-and-Tags) - Structure your vault

## Related Topics
- [What is Obsidian](./What-is-Obsidian)
- [Creating Your First Note](./Creating-Your-First-Note)
- [Settings and Preferences](./Settings-and-Preferences)