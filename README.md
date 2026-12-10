# Hi, I'm Michele Calgaro 👋

**Core developer, project owner & vice project manager — [Trinity Desktop Environment (TDE)](https://www.trinitydesktop.org)**

I'm one of the core developers and project owners of **TDE**, a fork of the classic KDE 3.5 series distributed as free software under **GPL-2.0+** for Linux, BSD and other systems. TDE is a niche but well-known desktop environment, used by a dedicated community and offered as a base desktop option on distributions such as **Q4OS**.

---

## About TDE

- **Code is self-hosted**, on our own Forgejo instance: [mirror.git.trinitydesktop.org/gitea/TDE](https://mirror.git.trinitydesktop.org/gitea/TDE) (not on GitHub).
- **Scale:** ~200 repositories, ~14 million lines of code and ~24 million lines of translations.
- **History:** first release in 2010; regular releases every six months since 2018.
- **Reach:** packaged for Debian, Ubuntu, Fedora, Arch, Gentoo, openSUSE, Slackware, Mageia, RHEL, Raspberry Pi OS, FreeBSD and DilOS, and a default desktop option on Q4OS and Exe GNU/Linux.

## What I do

- Core developer and project owner; **vice project manager**.
- Contribute **30–35 hours per week** to new features, bug fixes and roadmap definition.
- **Review and merge other developers' pull requests** across TDE's ~200 repositories — ranging from small renames and cleanups to features and bug fixes.
- Prepare the **release notes** and run the project's official **Mastodon channel**: [@tde@floss.social](https://floss.social/@tde).
- Contributing since **October 2013**; almost daily since **May 2018**; today one of the most active developers and reviewers.
- Public activity: [Gitea / MicheleC](https://mirror.git.trinitydesktop.org/gitea/MicheleC?tab=activity).

## Last 12 months activity (**December 2025 – December 2026**)

I combine hands-on **software development** with project-wide maintenance and **contribution review**, across all 188 TDE organization repositories, 

### Project maintenance

As a project owner and core maintainer, I review, evaluate and integrate contributions from developers across TDE.

During this period:
- **949 pull requests merged**.
- **767 pull requests reviewed or provided feedback on**.
- **53 issues closed**.
- **120 issues reviewed or provided feedback on**.

These activities involve maintaining code quality, guiding contributors and coordinating development across the TDE organization.

### Software development

Alongside my maintenance responsibilities, I remain actively involved in development:

- **691 commits across 182 repositories**.
- Contributions to components including Konsole, Kicker, Kate, Kuickshow, TQt and tdelibs.
- New features, bug fixes, modernization and compatibility improvements across the codebase.

*Statistics cover 9 December 2025 – 9 December 2026. Review and feedback figures may overlap with merged contributions.*

---

## Side project: Uncrustify

Contributor and co-admin of **[Uncrustify](https://github.com/uncrustify/uncrustify)**, a source-code beautifier for C, C++, C#, Objective-C, D, Java, Pawn and Vala (~3k stars, 600+ forks, used by projects such as Neovim). I contribute as [@micheleCTDE](https://github.com/micheleCTDE) and serve as co-admin under [@micheleCTDEAdmin](https://github.com/micheleCTDEAdmin) — both accounts are mine; the admin account is used only for project administration. I got involved because TDE wants to adopt Uncrustify as its code formatter.

## Projects

| Project | Role | What it is |
|---|---|---|
| [Trinity Desktop Environment](https://www.trinitydesktop.org) | Core developer, project owner, vice PM | GPL-2.0+ desktop environment (KDE 3.5 fork) |
| [Uncrustify](https://github.com/uncrustify/uncrustify) | Contributor, co-admin | Multi-language source-code beautifier |

## Selected recent work

**From the [R14.1.7](https://wiki.trinitydesktop.org/Release_Notes_For_R14.1.7) release (November 2026):**

- **Konsole** — added SGR 58/59 colored underline ([`4ff8e479`](https://mirror.git.trinitydesktop.org/gitea/TDE/tdebase/commit/4ff8e479a)) and colon-separated CSI/DCS sub-parameters ([`ea0e5434`](https://mirror.git.trinitydesktop.org/gitea/TDE/tdebase/commit/ea0e54341)), fixed OSC-sequence parsing and multiline scroll-up.
- **Kuickshow** — completed the migration from the discontinued **imlib1 to imlib2** ([`48958b0b`](https://mirror.git.trinitydesktop.org/gitea/TDE/tdegraphics/commit/48958b0b)), reworking image conversion and smooth-resizing, and fixing distortion, color-modifier and image-leak bugs.
- **Kicker** — added configurable mouse-wheel scrolling to the taskbar ([`d79c9d4b`](https://mirror.git.trinitydesktop.org/gitea/TDE/tdebase/commit/d79c9d4be)) and keyboard navigation of search results in the menu.
- **Kate** — unified cursor-positioning logic and fixed a crash when creating a session with session saving disabled.
- **tdelibs** — added OpenSSL 4 support and raised the minimum to OpenSSL 1.1, keeping TDE buildable on current distributions.

**Merged and waiting for the next release:**

- **Konsole** — DECCOLM 80/132-column support ([`c1e8adc55`](https://mirror.git.trinitydesktop.org/gitea/TDE/tdebase/commit/c1e8adc55)) and corrected Alt/NUL-byte encoding ([`64d18b4ec`](https://mirror.git.trinitydesktop.org/gitea/TDE/tdebase/commit/64d18b4ec)).
- **TQt** — the alt/meta modifier masks are now recalculated when the keyboard mapping changes ([`b5450de71`](https://mirror.git.trinitydesktop.org/gitea/TDE/tqt/commit/b5450de71)), the real root cause of the modifier bug; this allowed removing a 2014 Konsole workaround.
- **Twin** — global shortcuts for switching and moving windows between screens ([`0c914d19e`](https://mirror.git.trinitydesktop.org/gitea/TDE/tdebase/commit/0c914d19e)).

**In progress:**

- **Konsole** — implementing an explicit [DEC ANSI state machine](https://mirror.git.trinitydesktop.org/gitea/TDE/tdebase/issues/777) for escape sequence parsing and refactoring the codebase to improve compatibility with modern CLI and TUI tools.

## How I work with AI

Since April 2026 I've used free AI models to support my development, with a clear gain in productivity. I always credit the AI model as a **co-author in the commit message** when it helped generate code, and I review every change before I commit it.

## Accounts

All accounts below belong to the same person, me:

- **TDE Gitea:** [@MicheleC](https://mirror.git.trinitydesktop.org/gitea/MicheleC) — uses the same verified commit email as my contributor GitHub account.
- **GitHub (contributor, this account):** [@micheleCTDE](https://github.com/micheleCTDE) — my personal account, verified.
- **GitHub (Uncrustify co-admin):** [@micheleCTDEAdmin](https://github.com/micheleCTDEAdmin) — a separate login for Uncrustify administration only, with its own email address.

## Links

- 📍 Based in South Korea
- 🌐 TDE website: https://www.trinitydesktop.org
- 📖 TDE wiki: https://wiki.trinitydesktop.org
- 🐘 Mastodon: https://floss.social/@tde
- 🛠️ TDE code: https://mirror.git.trinitydesktop.org/gitea/TDE
- 🧹 Uncrustify: https://github.com/uncrustify/uncrustify
