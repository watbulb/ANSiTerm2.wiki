# Getting Started
Hey | 😃 👋 | thanks for checking out *ANSiTerm2*!
- [About](#about)
- [Features](#features)
- [Dependencies](#dependencies)
- [Installation](#installation)
- [Installation via BBS](#installation-bbs)
- [Usage](#usage)
- [Upgrading](#upgrading)
- [Uninstallation](#uninstallation)
- [Developing ANSiTerm2](#developing-ansiterm2)

## About

Why *ANSiTerm2*? Because there's nothing else like it!

ANSiTerm2 was created to fill a somewhat recent gap in the lack of a free and useable BBS client on the latest
versions of macOS. This stems from the pitfalls and issues I encountered trying to run a BBS client on a brand new Mac. I've detailed some of the issues I experienced below:

- [SyncTERM](http://syncterm.bbsdev.net/) is [DOA](https://sourceforge.net/p/syncterm/feature-requests/10/). Due to [SIP](https://support.apple.com/en-us/HT204899) and a unmaintained code base, SyncTERM's frameworks are unsigned and filled with imminent crashes. This effectively curbs it's use on newer macOS machines.

- The standard *Terminal.app* and even the stock *iTerm.app* simply cannot handle the legacy standards of BBS systems. They can't handle the color-codes, fonts, widths, backspace, and fairly importantly; a modem client for file transfers. (I recommend you try though, just so you can experience how bad it really is)

- If I came across an client that was reported to work on macOS, it was always a [paid product](https://itunes.apple.com/ca/app/tinyterm/id461523194?mt=12) 😞.

- future rambling placeholder...

## Features
- Full emulation:
    - Full emulation of Amiga fonts (Topaz(Plus), P0T-NOoDLE, MicroKnight(Plus), mO_sOul).
    - Full emulation of ANSI color-codes.
    - Proper scaled terminal size.
    - Screen is rendered with GPU by default.
- Scrollback and clipboard support.
- Secure install and update:
    - Installation package is only served over HTTPS.
    - Installation package is verified via a SHA256 checksum.
    - Installation package is "Apple Developer" [codesigned](https://developer.apple.com/support/code-signing/), and this costs money.
        - I am doing this to show my commitment and intentions to support it.
- Totally hackable:
    - Every aspect of ANSiTerm2 can be changed through iTerms configuration menu's and shell scripts.
- Trigger interface:
    - At any point, if a regular expression you've specified in a trigger matches text rendered to the screen, a shell script can be run.
        - This is esentially how the modem transfer interface works, by hooking onto the zmodem begin marker.

## Dependencies

To use ANSiTerm2, you only need two things:
1. macOS (10.9+)
2. [brew](https://brew.sh/)

ANSiTerm2 has been tested on machines 10.9 up to 10.14.4.

## Installation

Installation of the latest ANSiTerm2 is simple (and plans to be EVEN simpler in the future once it's been submitted to brew after beta testing):

`brew cask install https://raw.githubusercontent.com/watbulb/ANSiTerm2/master/ansiterm2.rb`

This will install iTerm2 if it's not currently installed, then bootstrap ANSiTerm2 ontop of it.

### Installation via BBS archive <a name="installation-bbs"></a>

If you happened to come across this fantastic _warez_ among a ArakNET board, the steps are as follows:

1.  Unzip the archive
2.  Run the following within the root of the extracted archive: `make install_local`

## Usage

Using ANSiTerm2 is also simple:
1. Open iTerm2.
2. `CTRL+CMD+0` or Profiles->Dynamic->ANSiTerm2 (via top bar)
3. `telnet blackflag.acid.org` or any other fantastic BBS you have the address for.

## Upgrading

Since ANSiTerm2 is installed using brew, updates are provided automatically as they become available.
If you'd still like to manually update it, issue the following:

`brew cask upgrade ansiterm2`

## Uninstallation

`brew cask uninstall ansiterm2`

**Note:** ⚠️ This will delete all files in `~/.config/ansiterm2`

## Developing ANSiTerm2 <a name="developing-ansiterm2"></a>

Please refer to the [HACKING.md](/watbulb/ANSiTerm2/wiki/HACKING) guide.

