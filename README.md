![FAA HOME](./faa-home-readme-hero.svg)

<h1 align="center">FAA HOME</h1>


<h2 align="center"> ⤷ ゛Your browser, but actually useful. ˎˊ˗ </h2>

FAA HOME is a customizable New Tab replacement built to turn an empty browser tab into a clean personal workspace.

No feeds.
No ads.
No unnecessary noise.

Just your places, your tools, your layout.
![Views](https://api.visitorbadge.io/api/VisitorHit?user=faares01&repo=FAA-HOME&label=VIEWS&countColor=%237B1E7A)
---

## ✦ What is FAA HOME?

FAA HOME replaces the default New Tab page with a minimal personal dashboard designed around one idea:

**Get where you need to go without wasting time.**

You can keep your favorite websites, browser activity, downloads, bookmarks, tasks, notes, search tools, and shortcuts in one place — while controlling almost every part of the interface yourself.

It is designed to feel more like a small desktop workspace than a traditional browser homepage.

---

## ✦ Features

### Your Places

Keep your most-used websites directly on the homepage.

You can:

* Add unlimited shortcuts
* Rename them
* Change their URLs
* Use custom icons
* Automatically use the website favicon
* Show or hide shortcuts from the main screen
* Drag shortcuts to reorder them
* Scroll smoothly when the list gets large

New installations start with:

* [faa2.com](https://faa2.com)
* [faaa.space](https://faaa.space)

---

### Import Browser Bookmarks

Already have a browser full of bookmarks?

Open:

**Settings → Import Bookmarks → YOUR PLACES**

FAA HOME can automatically turn your existing browser bookmarks into homepage shortcuts.

It:

* Imports bookmarked websites
* Keeps their names
* Uses their website icons
* Ignores bookmark folders
* Ignores bookmarklets
* Avoids duplicate URLs

So you do not need to rebuild your setup manually.

---

## ✦ Fully Customizable

FAA HOME is not built around one fixed layout.

You decide how it looks.

From **Settings**, you can change:

* Home name
* Your display name
* Shortcut section title
* Font size
* Card size
* Icon size
* Page width
* Accent color
* Corner radius
* Number of shortcut columns
* Search engine
* 12 / 24-hour clock
* Auto-refresh interval

Everything updates instantly.

---

## ✦ Arrange Everything

Sections can be reordered.

Enter **Arrange Mode** and drag them into the layout you prefer.

Available homepage sections include:

* Greeting + Search
* Clock
* Your Places
* Quick Info

Sections can also be completely hidden.

Your homepage does not have to look like anyone else's.

---

## ✦ Quick Bar

The small actions below search are customizable too.

Default actions include:

* YouTube
* GitHub
* Maps
* FAA Store

But none of them are permanent.

From:

**Settings → Quick Bar**

you can:

* Rename buttons
* Change their command
* Change their URL
* Reorder them
* Hide them
* Delete them
* Add new ones

---

## ✦ Smart Search

The main search bar supports normal web searches, direct URLs, shortcuts, and commands.

Examples:

```text
youtube.com
```

```text
yt dark ambient music
```

```text
gh electron
```

```text
maps Riyadh
```

You can choose between:

* Google
* DuckDuckGo
* Bing

---

## ✦ Command Palette

Press:

```text
Ctrl + K
```

to open the Command Palette.

It lets you quickly search through your shortcuts and actions without touching the mouse.

### Keyboard Layout Support

The shortcut is based on the **physical K key**, not the character produced by your keyboard layout.

That means it continues working when switching languages.

For example, with an Arabic keyboard layout, the same physical key may display:

```text
Ctrl + ن
```

and still opens the same Command Palette.

The visible shortcut can automatically adapt to the active keyboard layout when supported by the browser.

---

## ✦ Browser Workspace

Click one of the homepage information cards to open the built-in workspace.

The workspace contains:

### Browser

See:

* Open tabs
* Recently closed tabs

### Downloads

View recent downloaded files.

### Bookmarks

See recently saved browser bookmarks.

### Tasks

A tiny local task list for things you do not want to forget.

### Notes

A quick scratchpad stored locally in the extension.

### All Links

View every shortcut you have added, including shortcuts hidden from the main homepage.

---

## ✦ Website Icons

FAA HOME uses browser favicon information whenever available.

For open tabs, it uses the actual icon associated with that browser tab.

For saved shortcuts and websites, it uses Chromium's favicon system with fallback behavior when required.

The result is much closer to the icon you normally see beside a website's title in your browser tab.

---

## ✦ Large Shortcut Libraries

Have a lot of bookmarks?

That is fine.

`YOUR PLACES` automatically becomes scrollable when the number of shortcuts becomes large.

Instead of making the entire homepage infinitely long:

* The section keeps a controlled height
* Shortcuts scroll inside it
* Cards become slightly more compact for large collections
* The scrollbar stays subtle
* A small fade indicates when more items are available

Drag-and-drop still works.

---

## ✦ Clean Scrolling

FAA HOME intentionally avoids traditional browser-looking scrollbars.

Scrollable areas use:

* Transparent tracks
* Small rounded handles
* Accent-aware styling
* Hidden horizontal navigation scrollbars
* Smooth scrolling
* Subtle edge fades

The interface stays visually consistent even when content grows.

---

## ✦ Personal Greetings

FAA HOME can greet you based on the current time.

Examples:

```text
good morning, faa.
```

```text
good afternoon, faa.
```

```text
good evening, faa.
```

Your name can be changed from Settings.

---

## ✦ Random Home Messages

Each new tab can display a different message.

Example:

```text
same internet. better entrance.
the useful stuff is already here.
```

You can:

* Enable random messages
* Disable them
* Write your own
* Set one permanent message
* Edit the smaller subtitle independently

Example format:

```text
back again? | everything is where you left it.
home, apparently. | somehow this became useful.
you know the drill. | search it and move on.
```

---

## ✦ Export & Import

Spent time perfecting your homepage?

Export the entire setup to a JSON file.

The export includes things such as:

* Settings
* Layout
* Shortcuts
* Quick Bar actions
* Tasks
* Notes

You can later import it again and restore your setup.

---

## ✦ Privacy

FAA HOME is designed primarily as a local browser extension.

Your personal customization, shortcuts, tasks, and notes are stored using browser extension storage.

It does not require an account to use the core features.

There is no social feed, analytics dashboard, or advertising system built into FAA HOME.

---

# Installation

FAA HOME is currently distributed as an unpacked browser extension.

## Opera

1. Download or clone this repository.
2. Open:

```text
opera://extensions
```

3. Enable **Developer Mode**.
4. Click **Load unpacked**.
5. Select the FAA HOME extension folder.
6. Open a new tab.

FAA HOME also includes fallback behavior for Opera's Speed Dial handling.

---

## Google Chrome

1. Download or clone this repository.
2. Open:

```text
chrome://extensions
```

3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Select the FAA HOME extension folder.
6. Open a new tab.

---

## Microsoft Edge

1. Download or clone this repository.
2. Open:

```text
edge://extensions
```

3. Enable **Developer mode**.
4. Choose **Load unpacked**.
5. Select the extension folder.

---

## Other Chromium Browsers

FAA HOME is built as a Chromium extension and may also work on browsers such as Brave and Vivaldi.

Behavior may differ depending on how each browser handles New Tab replacement.

---

# Permissions

FAA HOME uses browser permissions for features that appear directly inside the dashboard.

These include access to:

```text
storage
tabs
sessions
downloads
bookmarks
favicon
```

They are used for features such as:

* Saving your customization
* Showing open tabs
* Showing recently closed tabs
* Showing recent downloads
* Importing bookmarks
* Displaying website favicons

---

# Project Philosophy

FAA HOME is intentionally not trying to become another productivity dashboard filled with charts, notifications, widgets, and distractions.

The goal is simpler:

> open a tab.
> see what matters.
> go where you need to go.

Everything else should stay out of the way.

---

## Built by FAA

Personal site:

**https://faaa.space**

MY STORE:

**https://faa2.com**

---

<p align="center">
  <b>FAA HOME</b><br>
  same internet. better entrance.
</p>
