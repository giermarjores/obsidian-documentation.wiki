# Installing and Configuring Plugins

## Overview
Extend Obsidian's functionality by installing community-made plugins. This guide covers how to safely browse, install, and manage these powerful additions.

## Prerequisites
- Obsidian is installed.
- An active internet connection.

## Steps

### Step 1: Turn Off Safe Mode

By default, Obsidian prevents third-party plugins from running to ensure security. You must disable this "Safe Mode" to install community plugins.

1.  Go to **Settings** (gear icon in the bottom-left).
2.  Select the **"Community plugins"** tab.
3.  Click **"Turn on community plugins"**.
4.  Read the security warning and click **"Turn on community plugins"** to confirm.

> **⚠️ Warning**: Only install plugins from authors you trust. Community plugins are not officially vetted and could potentially be malicious.

### Step 2: Browse for Community Plugins

Once Safe Mode is off, you can browse the official plugin marketplace from within Obsidian.

1.  In the **"Community plugins"** settings tab, click the **"Browse"** button.
2.  A new window will open, listing hundreds of available plugins.
3.  You can use the search bar to find plugins by name or functionality (e.g., "Calendar", "Kanban", "Checklist").
4.  Click on any plugin to read its description, see its popularity, and view its GitHub repository for more details.

![Community Plugins Browser](https://via.placeholder.com/800x400?text=Obsidian+Community+Plugins+Browser)
*Figure 1: Browsing for new plugins within Obsidian.*

### Step 3: Install a Plugin

Let's install the popular "Calendar" plugin as an example.

1.  In the community plugins browser, search for "Calendar".
2.  Click on the "Calendar" plugin in the search results.
3.  Click the **"Install"** button.
4.  Wait for the installation to complete. The button will now say "Uninstall".

### Step 4: Enable the Plugin

Installing a plugin does not automatically activate it.

1.  Close the plugin browser window.
2.  You will be back on the "Community plugins" settings page.
3.  You will see "Calendar" listed under "Installed plugins".
4.  Click the toggle switch next to "Calendar" to enable it.

![Enabling a Plugin](https://via.placeholder.com/800x400?text=Toggling+a+Plugin+On)
*Figure 2: Newly installed plugins must be enabled before they can be used.*

### Step 5: Configure Plugin Settings

Most plugins have their own set of options.

1.  Once a plugin is enabled, an "Options" icon (gear) may appear next to it.
2.  Alternatively, a new settings tab for the plugin will appear on the left side of the Settings window (e.g., "Calendar").
3.  Click on the plugin's settings tab to configure its behavior. For the Calendar plugin, you can set the date format, start week on Monday, etc.

## Verification
-   You have successfully turned off Safe Mode.
-   You can browse, install, and enable a community plugin.
-   The plugin's functionality is now available. For the Calendar plugin, a calendar view should appear in the right sidebar.

## Troubleshooting

### Problem: The "Browse" button is greyed out.
**Solution**: You have not turned off Safe Mode yet. Follow Step 1.

### Problem: "Failed to load plugin."
**Solution**: This usually happens if a plugin is not compatible with your current version of Obsidian. Go back to the Community Plugins browser and click **"Check for updates"** for all your installed plugins. If the problem persists, the plugin may be outdated or contain a bug.

## Next Steps
-   Explore the plugin browser to find tools that fit your workflow.
-   Read plugin documentation on GitHub to learn about advanced features.

## Related Topics
- [Settings and Preferences](./Settings-and-Preferences)
- [Swagger API Documentation](./Obsidian-Plugin-API) (for developers)