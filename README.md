# Minimum Views Filter

**Stop being the algorithm's test audience.**

X and YouTube show new posts to a small group of people first to see how they
do, and your feed fills up with posts that have a few dozen views. Clicking
"Not interested" on each one just gives the platform more feedback to work with.

This extension hides posts and videos below a view count you pick (1,000 by
default). On X, it also filters low likes-to-views ratios and keeps posts with
high likes-, saves- and comments-to-views ratios all at once, even below your
view minimum — but only once a post has at least 100 views (adjustable), because
ratios on a handful of views are noise.
Filtering never sends feedback or requests counts. Hidden items become eligible
again when their displayed counts meet your rules.

X posts with high bookmarks/views (default **above 1%**), high likes/views
(default **above 2%**) and high replies/views (default **above 0.1%**) get a thin
amber edge on their left side ([example](#subtle-engagement-highlighting)); the
background behind the text is unchanged, with no animation or layout change. It
works in X's light, Dim, and Lights out themes, and can be hidden while
Statistics keeps recording those posts.

The toolbar popup opens separate **Settings** and **Statistics** pages. Statistics
shows hidden, kept-by-engagement, and highlighted posts with separate recent-link
lists, each with the X @handle or YouTube channel name, and exports them as CSV
or JSON. History stays in your browser; collection has its own off switch.

It filters X Home (For You and Following), YouTube Home, and the
recommendations next to a video you're watching. Search, profiles, channels,
and every other page stay unfiltered. X and YouTube each have their own minimum
and their own creator whitelist, and you can right-click a post to always show
that creator. Works in Chrome, Brave, and Firefox.

Hiding a post cannot guarantee that the site will not record it as seen. X still
decides whether to recommend it again after its counts rise. Once filtering is
active, both sites check affected posts and videos in each page-change callback,
without an additional batching delay. This reduces brief appearances before
hiding; it does not control X's seen-post list. Startup, navigation, missing
counts, and the site's own logging can still leave gaps.

## Install

Download version 1.16.0 from the [GitHub release](https://github.com/GerardWu100/minimum-views-filter/releases/tag/v1.16.0):

- [Chrome / Brave ZIP](https://github.com/GerardWu100/minimum-views-filter/releases/download/v1.16.0/minimum-views-filter-chrome-brave-1.16.0.zip)
- [Firefox XPI — Mozilla signed](https://github.com/GerardWu100/minimum-views-filter/releases/download/v1.16.0/minimum-views-filter-firefox-1.16.0.xpi)

Extract the Chrome / Brave ZIP before loading it. Keep the Firefox XPI intact.

### Chrome / Brave

1. Open `chrome://extensions` or `brave://extensions`.
2. Turn on **Developer mode**.
3. Click **Load unpacked** and select the extracted folder containing
   `manifest.json` (from source: `dist/chrome-brave`).
4. Pin **Minimum Views Filter** if desired, then reload existing X/YouTube tabs.
5. Open the popup → **Settings** to edit rules or switch features off.

Keep the unpacked directory in a permanent location. Chrome/Brave load its files
from that folder. Minimum Chromium version: 109.

The Git repository includes the unpacked extension in `dist/chrome-brave/`.
If you load that folder directly, `git pull` updates its files; then reload the
extension and X/YouTube tabs using the steps below.

### Updating an unpacked Chrome / Brave install

1. Replace the files in the existing extension folder with the new browser ZIP's contents.
2. Open `chrome://extensions` or `brave://extensions` and click **Reload** on
   **Minimum Views Filter**. Check that the displayed version matches the download.
3. Open **Settings** and check your preferences. Since 1.15.1 the extension puts
   its new page script into already open X and YouTube tabs by itself; reload a
   tab only if it still behaves like the old version.

**Upgrading from 1.4.0 or earlier resets your settings once.** Version 1.5.0 and later
stores settings in sync storage and gives the Chromium build a fixed extension ID
(`lbjagemindgbhajfhagehgodegndnnhi`), so the old saved values are not carried over.
Before updating, open the popup and write down both minimums and copy both
whitelists; re-enter them and click **Save** afterwards. If Chrome/Brave shows the
old and new entries side by side, remove the old one.

**Reloading only the website is insufficient after replacing extension files.**
Chromium can load the new popup while still injecting cached content scripts.
The popup and page filter can then disagree about the settings they understand.
[Chrome's reload requirements](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world#when_to_reload_the_extension)
require both an extension reload and a host-page reload for content-script changes.

Before 1.15.1, an X or YouTube tab left open across an extension reload kept
running the old page script cut off from the extension: it still hid posts with
the settings it had loaded, but it could not save statistics or see setting
changes. From 1.15.1 that old copy removes its marks and stops, and the
extension injects the current copy into open tabs (the `scripting` permission).
A discarded (sleeping) tab gets the current copy when you return to it.

If X still behaves as though the minimum is 1,000 after you save 10,000, perform
both reloads above before investigating count parsing. Check that X Home is
selected and the post author is not whitelisted.

### Firefox

1. Download the signed Firefox XPI above; do not extract it.
2. Open `about:addons`.
3. Click the gear menu, choose **Install Add-on From File**, and select the XPI.
4. Confirm **Add**, then reload existing X/YouTube tabs. Grant site access if asked.
5. Open the popup → **Settings** to edit rules or switch features off.

**This is a permanent installation that survives Firefox restarts.** Minimum
Firefox: 142. The release XPI is signed by Mozilla for self-distribution.
It has no public Mozilla Add-ons listing.

Updates are manual: download a newer signed XPI from the GitHub release and
install it with the same steps. The extension keeps the same ID, so Firefox
updates the existing installation and retains its settings. The package has no
automatic update URL. Do not disable signature verification.

If you previously loaded a temporary copy, first use **Copy settings to another
browser** in its settings to keep your preferences. Remove the temporary entry in
`about:debugging`, install the signed XPI, then use **Load pasted** and **Save**
to restore them. A temporary copy can mask the permanent installation until it
is removed.

If Firefox shows **Permission needed**, open `about:addons`, select **Minimum
Views Filter → Permissions and data**, and enable its X/Twitter and YouTube site
permissions. Then reload the feeds. Without site access, the popup can save
settings but the extension cannot filter the page.

Official instructions: [Chrome unpacked extensions](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world#load-unpacked),
[Firefox temporary installation](https://extensionworkshop.com/documentation/develop/temporary-installation-in-firefox/),
[Firefox signing](https://extensionworkshop.com/documentation/publish/signing-and-distribution-overview/).

## Behavior

| Item | Default behavior |
| --- | --- |
| Whitelisted creator | Kept by this extension, even with low/unknown views |
| X likes/views below 0.5% | Hidden unless whitelisted or rescued by a high ratio |
| X likes/views ≥ 2% AND saves/views ≥ 0.5% AND comments/views ≥ 0.1%, with ≥ 100 views | Kept, even below the view minimum or low-like threshold |
| Fewer than 100 X views, however high the ratios | Never kept or highlighted by ratios (2 likes on 10 views stays hidden) |
| 0–999 views, without an X ratio exception | Hidden |
| Exactly 1,000 or more | Kept unless the X low-like rule applies |
| Count missing, unsupported, or ambiguous | Kept |
| Counter hidden by another extension's CSS | Read from underlying text/accessibility labels |
| Count changes from 800 to 1,500 on the page | Restored if the X ratio rules also allow it |
| Same item appears later with qualifying counts | Kept; history never acts as an exclusion |

“Hide unknown view counts” is optional and off by default. Every behavior has an
off switch: each site's master switch, view minimum, whitelist, each X engagement
rule, the X engagement view minimum, X thread context, bookmark highlight detection and its feed edge,
unknown-count hiding, and statistics collection.
Switches preserve their thresholds and lists for later use. Disabling a view
minimum leaves the other rules active. For example, set **X to 10,000** and
**YouTube to 1,000**. Saving settings updates open supported pages automatically.

X scope: **Home only** (For You/Following). Search, profiles, Lists, opened
conversations, notifications, messages, and all other pages stay unfiltered.

In the 1.17.0 build, **Open X profiles on All** is on by default. When you open
a profile on **Posts**, the extension opens the English profile menu and selects
**All** once. X may load more posts. You can switch back to **Posts** or choose
another tab. To keep X’s default, turn off **Open X profiles on All** in
**Settings** and select **Save**. This works independently of the X Home filter.

YouTube scope: **Home and recommendations beside or below a video you are
watching**. Search, subscriptions, channel pages, history, playlists, the vertical
Shorts player, and all other pages stay unfiltered. The active video player is
never a filtering target. Recognized Shorts cards on Home/watch pages can be
filtered when they expose counts; known ad containers are excluded. Live
concurrent viewers are not interpreted as total views.

When you navigate away from Home or a YouTube watch page, this extension removes
its hiding, highlight, thread-line and divider marks from retained cards. Other extensions' hiding rules remain intact.

## X thread context

X Home sometimes shows a reply directly below the post it answers, joined by a
thin vertical thread line. When the reply passes the rules but the post above it
does not, **Show posts that a shown reply answers** (on by default) keeps that
post visible, so the reply never appears without its context. It works up a
longer thread too: a shown reply keeps every joined post above it. It never
reveals a hidden reply below a shown post. Posts kept this way are not counted
as hidden in Statistics, but one that meets the highlight thresholds is
highlighted. If the reply disappears, is replaced, or loses its thread line, the
post above it is checked again at once.

The extension recognizes the join only by X's thread line in the reply. If X
changes that layout, or a cell holds more than one post, the parent is filtered
on its own as before.

When the extension hides one post of a joined pair and shows the other, it also
hides the shown post's thread line. Otherwise the line would point at the next,
unrelated post and make the two look like a conversation. This happens with or
without the switch above. X draws no divider under a post joined to the reply
below it, so when that reply is hidden the extension draws a 1-pixel divider in
X's color for the current theme (Default, Dim or Lights out). Without it the
shown post would run into the next, unrelated post.

## X engagement rules

The Settings page has these independent filtering switches and thresholds. All
are on by default, including after an update:

| Setting | Default | Example |
| --- | --- | --- |
| Keep and highlight need enough views | 100 views | 2 likes / 10 views (20%) is not kept; 50 likes / 100 views can be |
| Minimum likes as % of views | 0.5% | 49 likes / 10,000 views is hidden; 50 meets the minimum |
| Keep: require likes at this % of views | 2% | 10 likes / 500 views meets it |
| Keep: require saves at this % of views | 0.5% | 3 bookmarks / 500 views meets it |
| Keep: require comments (X replies) at this % of views | 0.1% | 1 reply / 500 views meets it |

A low-view post is kept only when **every enabled keep rule passes at the same
time**: with the defaults, 10 likes, 3 bookmarks and 1 reply on 500 views keeps
the post, but the same post with 0 replies does not, nor does 10 likes and 2
bookmarks (0.4%), nor 500 bookmarks with 9 likes. Switch a keep rule off to drop
that condition; switch all three off to disable the exception.

**Why a minimum sample.** A ratio from a few views says almost nothing. With 10
views, one extra like moves likes/views by 10 percentage points, so 2 likes reads
as 20%, ten times the 2% keep threshold. With 100 views, one like moves it by 1
point. Below **Keep and highlight need enough views** (default 100), high ratios
can neither keep nor highlight a post, however high they are; the post is judged
by the view minimum alone. The low-like hiding rule still applies at any count,
so this setting can only hide more, never show more. Switch it off to let ratios
rescue posts at any view count.

The creator whitelist wins first. Then the high-engagement exception wins, if
the post has enough views.
Otherwise, the low-like rule or view minimum can hide the post. Equal-to-threshold
ratios qualify. If both hiding rules fail, history reports the low-like reason.
YouTube uses only its view-count rules.

With unknown or zero views, ratios are undefined and the view-count policy
applies. Unknown likes skip the low-like rule; unknown likes, saves or replies
cannot satisfy a keep rule.
The extension reads only the post's own counts already in page text/accessibility
labels, even when CSS hides them. It ignores quoted-post metrics and prefers
exact accessibility counts to rounded ones. Saves means X bookmarks. The feature
cannot use a bookmark count that X does not expose in the current card; it never
opens posts to retrieve one. See [X's bookmark-count explanation](https://help.x.com/en/using-x/bookmark-counts).

These are editable screening defaults, not evidence of quality. Ratios from small
view counts still swing more than ratios from large ones, even above the 100-view
minimum.

## Subtle engagement highlighting

Settings → **Highlight** has these switches:

| Switch | Effect |
|---|---|
| **Detect high bookmarks/views** | Finds visible X Home posts whose bookmarks divided by views is **strictly above** the percentage (default 1%), for Statistics and the feed edge |
| **Also require high likes/views** | The post must also have likes divided by views **strictly above** its percentage (default 2%) |
| **Also require high replies/views** | The post must also have replies (comments) divided by views **strictly above** its percentage (default 0.1%) |
| **Show highlight in feed** | Draws a 3px amber edge on the post's left side, leaving the post background unchanged |

<img src="docs/images/x-highlight-example.png" alt="An X Home post with a thin amber edge on its left side and no background tint; it shows 329 replies, 4.4K likes and 158K views" width="520">

This example, worked through at the default thresholds:

| Condition | Displayed counts | Result | Default rule |
|---|---|---|---|
| Likes/views | 4.4K / 158K | about 2.8% | above 2% |
| Replies/views | 329 / 158K | about 0.21% | above 0.1% |
| Bookmarks/views | no number on the button | needs more than about 1,580 bookmarks | above 1% |

The extension reads exact counts from the post's accessibility labels when X
provides them, so a bookmark count can qualify a post even if the button shows
no number.

Every enabled condition must hold. For example, with 1,000 views, 11 bookmarks,
21 likes and 2 replies highlights; the same with 1 reply (exactly 0.1%) or 20 likes
does not, and neither do 10 bookmarks and 500 likes. Unknown likes or replies
cannot satisfy their condition; switch it off to drop that condition. Turn
**Show highlight in feed** off to keep the feed unchanged while Statistics keeps
recording qualifying posts under **Highlighted**. The mid-tone amber reads on
X's white, Dim, and Lights out backgrounds without detecting the theme. It adds no
animation, badges, background tint, or layout shift, and leaves the outline free for X's keyboard focus ring. High-contrast (forced colors) mode
uses a system-colored outline instead.

Detection has its own switch and threshold. It does not keep an otherwise
hidden post visible; the filtering and keep rules decide that separately.
Whitelisted posts can highlight, and so can a post kept visible by a joined
reply ([X thread context](#x-thread-context)). Posts below the engagement view
minimum (default 100 views), zero/unknown views or unknown bookmarks cannot
highlight, nor can unknown likes while the likes condition is on, and quoted-post counts never qualify the containing post. Counts and
settings changes remove or apply the edge automatically. X's master switch
disables both filtering and highlighting. The feature operates on X Home only.

## Filtered items and statistics

Open **Statistics** from the toolbar popup or Settings page. Its cards show each
site's hide events split by reason, as a stacked bar with counts and shares:

| Reason | Meaning |
|---|---|
| Low views | Views below that site's minimum |
| Low likes/views | X likes are below the minimum likes-to-views percentage |
| Unknown views | No readable view count, with **Hide unknown view counts** on |

The page also shows **X kept by high engagement**: posts below your view minimum
or minimum likes/views that stayed visible because every enabled keep rule passed,
counted as **High engagement**. Counts recorded by 1.12.0 and earlier keep their
per-rule labels. Posts that
pass your rules anyway, and whitelisted creators, are not counted.

The **Hidden** tab lists the latest **1,000 identifiable items** across both sites.
Chips filter by site and reason. **Kept by high engagement** lists the latest 1,000
kept X posts separately, each labeled with the rule that would have hidden it.
**Highlighted** has its own total and latest 1,000 links, including posts detected
while **Show highlight in feed** is off. A post may be both kept
and highlighted, so these totals overlap and should not be added together.
Entries show a link, post snippet or video title (the title you see when a
title-replacing extension such as DeArrow hides the other one), the author (the X **@handle**
or the YouTube **channel name**, read from the card's own author line), the
reason, counts/ratios at the time of the event, and the last event time. Items saved in one write share
the same time, so several entries often show the identical second. Repeated URLs share one recent entry.
**Export CSV** saves one spreadsheet row per recent item from all three lists
(outcome, site, author, title, link, reason, counts, events, last seen in UTC).
**Export JSON** saves the totals and all three lists as stored. Both files are
built on your device; nothing is uploaded.
**Reset statistics** asks first: click **Confirm reset** to clear all hidden, kept,
and highlighted totals and lists, or **Cancel** (or press Esc) to keep them.
Current cards are not counted again merely because history was reset.

Totals count events since reset, not lifetime unique IDs or the number currently
hidden/highlighted. Repeated appearances, reloads, and disabling/re-enabling filters
can count again. Routine rescans of a continuously hidden item do not. Cards with
no usable link count toward totals but cannot appear in the linked list; if a link
arrives while the same card remains hidden, the entry is filled in without another
hide event. Recycled cards lacking stable links cannot always be distinguished.
The list is a snapshot, not a live feed of updated counts; opening a link is a
normal navigation you initiate.

**Collect local statistics** in Settings pauses new events without clearing existing
history or changing filtering/highlighting. Re-enabling collection counts the
current qualifying cards as new events. Statistics displays when collection is
paused.

The Statistics page pauses refreshes while its tab is hidden and catches up when
you return. Reset also cancels older pending snapshots, so a delayed refresh
cannot bring cleared entries back.

Statistics are best-effort: storage failures or an extreme burst beyond the
bounded queue can omit events. Page filtering continues independently.

History is stored only in extension **local storage**, never browser sync, settings
exports, a server, or the repository. Clearing it does not change filtering. Past
entries are never consulted to decide whether an item should be shown.

## Creator whitelists

**Right-click** a post or video on X or YouTube and choose **Always show this
creator**. The toolbar icon briefly shows ✓ (added or already listed), ? (no creator
found where you clicked) or ! (whitelist too long to sync, storage failed, or the
creator was saved while that site's whitelist switch is off; hover the icon for
which).
Inside a card this is always the card's author, never a mentioned or quoted
account. Outside cards, right-click a profile or channel link, such as the
channel name below a YouTube video. It works on every X/YouTube page, not only
filtered ones. Open X/YouTube tabs from before installation get the page script
automatically; if the menu does nothing there, reload the tab.

You can also edit the lists in Settings: open **X account whitelist** or
**YouTube channel whitelist**, enter one creator per line or separate entries
with commas, then click **Save**.

- X accepts `@NASA`, `NASA`, or `https://x.com/NASA`.
- YouTube accepts `@NASA`, `https://www.youtube.com/@NASA`, or a
  `https://www.youtube.com/channel/UC...` URL. Channel-page section links such
  as `/@NASA/videos` can also be pasted as full URLs.
- Matching creators bypass this extension's view-count, unknown-count, and X engagement rules.
  On X this means the post's author, not a quoted author or the account reposting it.
- Use the channel link attached to the video card. Handles and channel IDs are
  matched as distinct identifiers; both can be listed, but the extension never
  contacts YouTube to find the relationship between them. Display names and
  legacy `/c/` or `/user/` URLs are not matched.
- If creator metadata is missing or unrecognized, the ordinary filtering rules
  apply. A whitelist never overrides another extension's hiding rules.

Each whitelist must fit one browser sync item (8 KB): at least 450 X handles or
230 YouTube channel IDs. The Settings page and right-click menu refuse additions beyond that.

Handles are case-insensitive; YouTube channel IDs retain their exact case.
[YouTube's handle documentation](https://support.google.com/youtube/answer/11585688?hl=en)
distinguishes unique handles from display names and documents Unicode handles.

## Sync and copying settings

Settings are saved in the browser's extension **sync storage**:

| Browser | What happens |
| --- | --- |
| Chrome | Syncs between computers signed in to the same Google account with extension sync on |
| Firefox | Syncs through a Firefox account once the add-on is signed and installed on each computer |
| Brave | Saved on this computer only; Brave Sync does not sync extension data |

**Save** writes only the settings you changed. If another tab, the right-click
menu or sync changes a setting while Settings is open, untouched fields update;
fields you edited keep your edit, and Save applies it. Whitelist edits are saved
as additions and removals, so creators added elsewhere stay and creators you
deleted stay deleted. Two computers changing the same setting at the same moment
can still overwrite each other through browser sync.

To move settings anywhere, including between Brave and Firefox, open **Copy
settings to another browser** in Settings and click **Copy**. In the other
browser, paste the text into the same box, click **Load pasted**, check the
values, and click **Save**. Text copied from an earlier version loads too;
settings it does not contain use their defaults.

## Performance

Changed cards are reconsidered individually. Sidebar/player updates do not rescan
the feed, and hidden tabs pause observation and URL checks until you return.
Disabled sites and excluded pages do not observe DOM changes. The filter keeps
no long-lived collection of hidden page elements; pending work is bounded.
Creator metadata is checked only when a card would otherwise be hidden. Nested
YouTube author containers share one link scan; X author checks stop as soon as
conflicting identities rule out an exemption. Creator links are read fresh each time.
X engagement counters share one subtree query. If the low-like rule is disabled
or set to zero, and highlight detection is off (or both its feed edge and
statistics are off), cards meeting the view minimum skip engagement parsing.
Detection needs bookmark reads even on otherwise eligible posts; disabling statistics skips history metadata and reporting.
Local history also avoids reparsing links already in canonical form.
A batch that changes several posts of one X thread walks the thread once, so
thread checks grow with the number of changed posts, not its square. The
Statistics page keeps unchanged rows when only a total changes.

Adjacent statistics messages share a local-storage read/write without delaying
page filtering. Each message still checks the collection switch, and reads and
resets preserve arrival order. A four-video burst benchmark reduced history
writes from four to one with identical totals and entries. Per-card tracking
retains only the URL, releasing title/snippet text after reporting the event.

In a synthetic 200-card feed, 20 single-card count changes required **20 count
reads instead of 4,000**. Unrelated mutations required **zero instead of 4,000**.
Both X and YouTube produced the same results. These measure extension work in
jsdom, not total browser CPU or RAM. Hidden cards remain in the site's DOM; the
extension does not control YouTube/X's own memory use or media loading.

See [the measured workloads and reproduction command](docs/performance.md).

## Existing extensions

The filter uses its own `data-minimum-views-hidden`,
`data-minimum-views-highlighted` and `data-minimum-views-thread-cut`
attributes. It does not rewrite
existing styles/classes, reveal counters, replace titles/thumbnails, or change
keyboard shortcuts, audio, player controls, or network APIs. Turning it off removes only its own
hiding/highlight marks; a card hidden by another extension stays hidden.

On 2026-09-27, X's analytics label and YouTube's metadata labels were confirmed
present in the user's Brave page with the existing extension setup active.
Synthetic coexistence tests also cover CSS-hidden counters, removed metadata,
edited titles, and externally hidden cards. This is **not a guarantee across all
settings** of Control Panel for Twitter, Improve YouTube, DeArrow, Enhancer,
PocketTube, Stylus, uBlock Origin, or arbitrary Violentmonkey scripts. PocketTube
Deck/custom card layouts may fall outside recognized selectors.

See [compatibility evidence and references](docs/compatibility.md).

## Privacy and limitations

- The extension makes no platform requests and sends no analytics. Its background
  script handles the right-click menu and bounded local filtering history.
- Local history records item links (including IDs), short snippets/titles, counts,
  reasons, and timestamps. It is never uploaded or synced and can be reset.
- Thresholds, whitelists, and switches are in browser sync storage. **With Chrome
  or Firefox sync on, your browser's vendor stores them in your account**,
  including which creators you whitelisted. Brave keeps them on this computer.
- Permissions: X/Twitter and desktop YouTube pages, storage, and the right-click
  menu. It does not access other extensions' settings or private storage.
- A local filter cannot stop a site from logging a served card or learning from
  your other activity. “No feedback clicks” does not mean “no algorithm signals.”
- Counts come from the current page, sometimes rounded. This extension does not
  fetch fresh counts. A stale page may need a reload to obtain newer counts.
- English and French formats are supported. Unknown languages/formats remain
  visible by default.
- A brief flash is still possible during startup or navigation, or when a card's
  count loads after the card itself (it stays visible while unknown by default).
- Site markup changes, custom CSS priority, or removed/replaced metadata can
  reduce coverage.

## Develop

Requires Node.js 22 or newer and npm. All dependencies are development-only.

```sh
npm ci
npm test
npm run build
npm run lint:firefox
```

`npm run check` runs all three checks. Builds produce unpacked directories and
ZIPs in `dist/`. The unpacked `dist/chrome-brave/` and `dist/firefox/` directories
are committed alongside source changes. Rebuild before committing; do not edit
generated files directly. ZIPs, XPIs, signing state, and dependencies stay ignored.

For a temporary Firefox development install, open
`about:debugging#/runtime/this-firefox`, click **Load Temporary Add-on**, and select
`dist/firefox/manifest.json` after building. This unsigned source build is removed
when Firefox restarts; use the signed release XPI for normal installation.

For a manual Chrome, Brave, or Firefox fixture check, serve the project locally and open
`tests/browser-fixture.html`. It runs the production parser and controller with
synthetic cards and a test-only adapter/storage shim, without installing the
extension.
