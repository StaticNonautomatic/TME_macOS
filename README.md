<p align="center">
  <a href="https://tmelog.app"><img src="images/hero.webp" width="100%" alt="Tell Me Everything. Especially the part where it crashed. TME shows a log of 165,444 entries, and a red line leads to the fatal one: Database is damaged, the app can’t continue."></a>
</p>

<p align="center">
  <a href="https://apps.apple.com/app/id6758308661?mt=12"><img src="images/mac-app-store.svg" height="48" alt="Download on the Mac App Store"></a>
</p>

<p align="center">
  <img src="images/badge-macos.svg" alt="Needs macOS 26 or later">
  <img src="images/badge-price.svg" alt="Free">
  <a href="https://tmelog.app"><img src="images/badge-website.svg" alt="Website: tmelog.app"></a>
</p>

<p align="center">
  <b><a href="https://tmelog.app">Website</a></b> ·
  <b><a href="https://tmelog.app/help">Help</a></b> ·
  <b><a href="CHANGELOG.md">Versions</a></b> ·
  <b><a href="https://github.com/StaticNonautomatic/TME_macOS/discussions">Discussions</a></b> ·
  <b><a href="https://tmelog.app/uk/">Українською</a></b>
</p>

**TME (“Tell Me Everything”) is a native log viewer for Mac.** Give it a log file, and it turns a wall of text into a table you can search, filter and question. Because your logs *definitely* have something to say.

> [!NOTE]
> The App Store has **version 1.1.1** now. The pictures here show **2.0** and **3.0**, which are on their way. Every part below says which version it belongs to.

## Install

**From the App Store:** [get TME](https://apps.apple.com/app/id6758308661?mt=12). It’s free.

**From the terminal,** with [Homebrew](https://brew.sh) and [mas](https://github.com/mas-cli/mas), the command line tool for the Mac App Store:

```sh
brew install mas
mas get 6758308661
```

It’s the same app from the App Store, so sign in there first. macOS asks for your password.

<details>
<summary>Update, Brewfile, and opening a log from the terminal</summary>

<br>

```sh
mas update 6758308661     # update TME
open -a TME               # start it
open -a TME app.log       # open a log (from version 2.0 on)
```

In a `Brewfile`, to set up a new Mac:

```ruby
brew "mas"
mas "TME - Log Viewer", id: 6758308661
```

</details>

## In the App Store now: 1.1.1

- **A table instead of raw text:** time, level, tag, subsystem and message, with colored levels.
- **Any text format:** describe your log once with a regular expression, try it while you type, and save it as a profile.
- **Stack traces stay together** with the entry they belong to.
- **Search and filters** by level, tag and subsystem.
- **Sessions:** split a log into one part for each start of your app.

## Coming next: 2.0

A new design, with one main job: finding the error.

<table>
  <tr>
    <td width="50%"><img src="images/kinds.webp" alt="612 errors, 16 kinds. A list shows each kind of error once, with how often it happened."></td>
    <td width="50%"><img src="images/before.webp" alt="What happened just before? A list of the earlier entries with the same tag, and their time before the crash."></td>
  </tr>
  <tr>
    <td><img src="images/claude.webp" alt="Ask Claude why it broke. The Claude panel shows its steps, its finding, and the entries behind it."></td>
    <td><img src="images/private.webp" alt="You decide what it sees. TME replaces an email address with a stand-in before Claude reads the entry."></td>
  </tr>
</table>

- **Step from error to error** with <kbd>⌥</kbd><kbd>↓</kbd>, and see beside the log where they are.
- **Pin the entries that matter,** and compare two of them, with the differences marked.
- **JSON lines and logfmt** without a pattern, and ready-made profiles for common formats: Python, Spring Boot, Log4j, Logback, syslog, Android and Apple’s `log` command.
- **Big files stay smooth,** also when you scroll and filter 50 MB.
- **Ask [Claude Code](https://claude.com/claude-code) about the open log,** if you want to. It’s off until you turn it on, and you need your own account with Anthropic. What Claude reads goes to Anthropic. TME can hide private data that it recognizes, but it can’t recognize everything.

## And then: 3.0

<p align="center">
  <img src="images/side-by-side.webp" width="100%" alt="Your app, your server, one moment. Two logs next to each other: an error of the app is selected on the left, and the server’s entries within one second are marked on the right.">
</p>

<table>
  <tr>
    <td width="50%"><img src="images/live.webp" alt="Watch it live. New entries appear in TME while the app writes them."></td>
    <td width="50%"><img src="images/themes.webp" alt="Light, sand or dark. The same log in three themes."></td>
  </tr>
</table>

- **Go to Time:** type a time, or paste a line of a log, and TME takes you there.
- **Several texts in one search:** `timeout OR refused`.
- **Notes** on pinned entries, yours and Claude’s.
- **Compressed logs** such as `app.log.gz`, without unpacking them first.
- **Ukrainian,** next to English. 🇺🇦

**TME Pro** also arrives with 3.0: one purchase, no subscription, and 14 days to try everything. It has the live log, Side by Side, saved filters, and projects, which are one file with a log and everything you have found in it. Opening a project is free for everybody, and **all that is free in 2.0 stays free**.

## Teach it your log

A profile tells TME how to read a log. For this line:

```
2026-12-23 10:00:01,250 - shop - ERROR - Payment failed
```

this pattern fits, with the time format `yyyy-MM-dd HH:mm:ss,SSS`:

```regex
^(?<ts>\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2},\d{3}) - (?<tag>.+?) - (?<level>[A-Z]+) - (?<msg>.*)$
```

The named groups are `ts`, `level`, `tag`, `subsystem` and `msg`. Leave out those your log doesn’t have. A line that doesn’t fit, such as a line of a stack trace, belongs to the entry before it. There is more in the [help](https://tmelog.app/help).

## Your logs stay yours

TME reads your logs on your Mac, and the developer receives none of them. The details are in the [privacy policy](https://tmelog.app/privacy).

## Tell *me* everything

- **Something broke?** [Report it](https://github.com/StaticNonautomatic/TME_macOS/issues/new/choose). A few lines of the log help a lot, but take out private data first: everything here is public. Bonus points for dramatic storytelling.
- **An idea or a question?** Write it in the [Discussions](https://github.com/StaticNonautomatic/TME_macOS/discussions). I actually read them.
- **Like it?** A ⭐ here or a review in the App Store helps others find TME.

This repository is TME’s home for news, help and feedback. The source code of the app isn’t here.

<p align="center"><br><i>“It’s not a bug… it’s just unparsed.”</i></p>

<p align="center"><sub>© 2026 Pavlo Ivanov. TME isn’t made by Anthropic or Apple. Claude is a trademark of Anthropic. Mac, macOS and App Store are trademarks of Apple Inc. The logs in the pictures are invented.</sub></p>
