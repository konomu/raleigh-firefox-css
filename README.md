# Raleigh Stylesheet for Firefox

Raleigh for Firefox is CSS designed to emulate the look of the Raleigh theme, the default theme for GTK 2. If you have a GTK-based desktop environment, it will look well with [gtk-theme-raleigh](https://github.com/thesquash/gtk-theme-raleigh/) (from GitHub user thesquash), a modern GTK system theme which is accurate to Raleigh as it originally looked. Most icons included with this style sheet are from that repo.

This CSS supports both light and dark mode, which can be configured in Firefox settings. It will change colors and icons based on your browser setting, so there is no need for separate user sheets.

Furthermore, there is styling for both vertical tab and horizontal tab users.

![light](./readme-images/light-horizontaltabs.png)

![dark](./readme-images/dark-verticaltabs.png)

## Installation

### 1. Enable userChrome customization

Enter `about:config` in the address bar. Search for `toolkit.legacyUserProfileCustomizations.stylesheets` and set it to true.

### 2. Locate and open your profile folder:

* Go to FF menu ➝ Help ➝ 'More Troubleshooting Information' or navigate to `about:support` in your address bar.

* Note: for Thunderbird, the menu choice is TB menu > Help > Troubleshooting Information.

* for Windows, under Application Basics click the 'Open Folder' button next to 'Profile folder'.

* for MacOS, under Application Basics click the 'Show in Finder' button' and click the highlighted profile folder.

* for *nix, near the bottom of Application Basics, click 'Profiles'  > about:profiles.  For the profile in use, click the 'Open Directory' button for the Root Directory

You should now see your profile folder open in your file manager.

### 3. Download the code in this repository.

You may clone the repository, or download raleigh-firefox-css-1.0.zip from [Releases](https://github.com/konomu/raleigh-firefox-css/releases/).

### 4. Copy the folder

Copy the chrome/ folder into your profile folder. Remember to back up your chrome/ folder if you have existing style sheets so you don't overwrite them.

### 5. Quit and Relaunch Firefox

The style sheet should now apply correctly. If you encounter any weird colors, try setting your Firefox theme to default.

## Firefox Settings and `about:config` Tweaks
Firefox has added a bunch of features over the years that look out-of-place in the design language of the era Raleigh is from. You can optionally disable many of these in the settings menu and advanced config menu.

### Customizing the Toolbar

* Right click on the toolbar, and select 'Customize the Toolbar.'

* Check 'Title Bar' in the lower left corner.

* Drag 'Search and Manage Tabs', 'Account', 'VPN' out of the toolbar. These buttons are not styled. Optionally, drag all 'Spacers' out of the toolbar.

* Add any other buttons you may want to the toolbar. Horizontal tabs works best with the 'New Tab' button at the end of the tab bar.

* Optionally, enable the Menubar by right clicking the toolbar and checking 'Menu Bar.'

### General Settings

* Check 'Block AI enhancements'

* Uncheck 'Recommend extensions as you browse'

* Uncheck 'Recommend features as you browse'

* Uncheck 'Suggestions from Firefox' in Firefox Suggest

### about:config tweaks

* browser.urlbar.formatting.enabled to false (Must be created)

* browser.urlbar.showSearchTerms.enabled to false

* browser.urlbar.trimURLs to false
