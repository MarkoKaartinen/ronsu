### 0.3.4: 2026-12-21

* Catppuccin themes: Latte as a light theme and Frappé, Macchiato and Mocha as dark themes
* Update the dependencies (Lucide, Playwright, Vite, DOMPurify and the TypeScript config) and the browser test image of the CI to Playwright 1.65.1
* Update the npm packages (Svelte, Vite, Vitest, Playwright, DOMPurify, Lucide and the fonts) and `actions/setup-node` in the CI
* The browser tests serve the build with `vite preview` instead of `python3`, which the newer Playwright image does not have
* Fix a browser test of the keyboard shortcuts that sometimes failed on a slow machine; the boost, favorite and bookmark buttons say `aria-busy` while their request is on its way

### 0.3.3: 2026-11-08

* Keyboard shortcuts for reading on a computer, with Mastodon's keys as the starting point: next and previous post, reply, boost, favorite, bookmark, quote, open the post, its author and its pictures, a new post, back, going to a view and loading more
* Load the new posts and the older posts by key, whichever order the posts are in; `?` lists the shortcuts
* Change or switch off every shortcut in the settings
* More space between the hashtags under a post and the action buttons, so the hover of a button does not touch them

### 0.3.2: 2026-10-29

* The hashtags under a post show one row when they take more, and a chevron opens the rest and closes them again
* The hover of the action buttons is visible in a boost and on every theme
* Fix a hashtag with accents, such as `#pyöräily`, showing twice under a post; the hashtags under a post and the view of a hashtag are written as the author wrote them

### 0.3.1: 2026-10-27

* A profile has tabs for the posts, the posts and replies and the media
* The pinned posts of a profile are first on its posts tab
* A hashtag in a post opens its own view with the posts that have it
* Follow and unfollow a hashtag from its view
* The hashtags that end a post are shown as a row of links under the post, after its pictures and link preview, as on Mastodon's own web interface

### 0.3.0: 2026-10-26

* Add a menu to a post to open the original page, copy its link, mute its conversation, mute or block its author and block the author's server
* Muting asks how long and whether to hide the notifications, and blocking asks for a confirmation
* Mute and block an account from the menu on its profile; log in again for the new `write:mutes` and `write:blocks` permissions
* Update dependencies (`@lucide/svelte`, `vite`, `svelte-check`) and fix the `npm audit` findings in `fast-uri` and `serialize-javascript`
* The browser tests use Playwright's own Chromium instead of Google Chrome, so they also run on ARM64 and in CI without a preinstalled browser
* The checks on GitHub run in Playwright's own container image, so a slow package mirror no longer holds them up
* Vote in polls, with one option or several
* Refresh a poll to see the votes of others while it is open
* See the results of a poll without voting and go back to voting, with refresh and vote buttons in the style of Mastodon
* A poll of your own shows the results and not a vote button, because the server does not take a vote in it
* Write a poll in the post form, with options, a duration and a style within the limits of your server, also together with pictures
* Delete a post of your own from its menu, after a confirmation
* Open your own profile from the sidebar and the menu
* Mark an edited post with the time of the edit
* Edit a post of your own from its menu, with its text, content warning, pictures and alt texts, and poll
* Open the version history of an edited post from its mark
* The arrow of a selection list has room from the edge

### 0.2.0: 2026-10-22

* Add the bookmarks and the favorites as lists, in the sidebar and in a menu drawer that a new menu button in the bottom bar opens; log in again for the new `read:bookmarks` and `read:favourites` permissions
* On a wide screen the account and settings page opens in the middle column, beside the sidebar and the notifications, and it is a page of its own (`#/settings`)
* Show more and Show less open the whole post being answered in the post form
* Fix an old reading position overwriting a newer one from another device when the app is left or opened from a notification
* A post that is a private mention says so
* Fix the feed showing "token revoked" after logging in again until the page was reloaded
* Add private mentions (conversations) in the sidebar and the bottom bar, with a mark when one is unread; log in again for the new `write:conversations` permission
* The plus in the bottom bar has no fill, and the notice about new permissions is in the feed column
* On a wide screen the navigation moves to a sidebar with the account at the bottom, beside the feed and the notifications
* On a phone the top and bottom bars stay in place, are slimmer, and the new post button in the bottom bar is a plus
* Show a preview of the link in a post: provider, title, description and picture
* Honor the server's keyword filters: filtered posts are hidden, covered with a warning or have their media blurred
* Add the MIT license
* Fix an occasionally failing login browser test

### 0.1.3: 2026-10-20

* Add installation and update instructions to the README
* Add an emoji picker to the post form: frequently used, the server's custom emoji, then Unicode emoji by category with search
* Update dependencies (`dompurify`, `@lucide/svelte`, `vitest`, `@playwright/test`)

### 0.1.2: 2026-10-18

* Typing `@` in the post form suggests accounts to mention

### 0.1.1: 2026-10-18

* Favorite and boost on the post a reply answers (shown above it) update at once

### 0.1.0: 2026-10-18

* First release
* Home timeline in reading order with a saved reading position that follows you between devices
* Several accounts, threads, profiles, posting and replying with content warnings, visibility and language
* Favorite, boost, quote and bookmark, follow and unfollow
* Image viewer with swipe, zoom and keyboard support, and blurred sensitive media
* Push notifications with a switch per type and a mark on the bell and the app icon
* Nord and Dracula themes in light and dark, English and Finnish, and a choice of fonts
* Installable as a PWA that works offline for the app shell
