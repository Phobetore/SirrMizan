# Changelog

What changed for you, newest first. Releases that only touch monitoring, tooling or internals are not listed here, which is why the numbers skip: the version badge in the README reads from [version.json](version.json) and always shows what is actually running.

## v1.11.0 · 2026-12-24

`/setcolor` on its own opens Discord's color palette, so your rolls can take any color instead of one of seven. The names still work, and `!setcolor` also takes a code like `#a24e33`. `/help` is a single card with sections you open when you need them, the die keeps its full size on a phone, and `/feedback` takes screenshots and can get you an answer in your direct messages.

## v1.10.0 · 2026-11-26

`/feedback` opens a window to send the developer a comment, a bug, an idea or a question, without leaving your server. You can call the bot by mentioning it, `@SirrDice r 1d20`, when you've forgotten the server's prefix, and `!R 1d20` works on a phone that capitalizes the first letter. A term can roll up to 100 dice, `1d20 + d4` rolls both dice, and `!r help` answers with the help. Slash commands show their descriptions in French, German and Spanish, and a reply only you can see comes in your language when the server hasn't set one.

## v1.9.0 · 2026-10-08

`1d20+5 adv` now rolls with advantage and `1d20+5 dis` with disadvantage, in all four languages. A roll the bot can't fully read is refused with the spelling that works, where it used to give a result that looked right and wasn't, and `/help` opens on what's new.

## v1.8.3 · 2026-09-29

Two rolls in the same second both go through, where the second one used to get a cooldown error. The rare roll that stalled for five seconds, or failed as a slash command, now waits about a second.

## v1.8.2 · 2026-09-25

`2d20kh` now rolls with advantage and `2d20kl` with disadvantage, no need for the 1. Percentages are written the way your language writes them, and a server that adds the bot is answered in the language its Discord is set to.

## v1.8.1 · 2026-09-21

`!prob 1d100 <= 5` now answers. The chances of a roll can be asked in either direction, and for an exact number: `>= 15`, `<= 5`, `= 20`.

## v1.8.0 · 2026-09-21

`!prob 4d6kh3` estimates what a roll usually comes to before you make it, `/roll` can keep a result to yourself with `hidden`, and `/settings` shows a server's configuration at a glance.

## v1.7.0 · 2026-09-20

save a roll under a name with `!alias perception 1d20+7` and roll it with `!r perception`, and make dice explode on their maximum with `3d6!`.

## v1.6.0 · 2026-09-20

you can now add SirrDice to your own account, and roll in any server, even one the bot was never added to.

## v1.5.17 · 2026-09-20

Rolls keep their die face while the bot's website is down, and in channels where the bot may not post links.

## v1.5.16 · 2026-09-13

In a channel where the bot may not show images, rolls now arrive as text with a note on how to get the full display back.

## v1.5.15 · 2026-09-07

Rolls now work in servers where the bot cannot attach images, and the die face stays visible in old rolls instead of disappearing after a day.

## v1.5.14 · 2026-08-31

Nothing you would notice; this one is about how releases are numbered.

## v1.5.10 · 2026-08-30

`defaultRoll` now answers when you call it with nothing: it tells you the roll your server uses, and how to change it. Before, it failed with an error, and there was no way to look the setting up at all.

## v1.5.4 · 2026-08-28

The help was four stacked code blocks that scrolled sideways on a phone. It reads as a page now: real headings, examples that wrap, and the link to the site next to the section it belongs to, in your own accent colour. The message a server gets when the bot joins follows the same shape.

## v1.5.3 · 2026-08-28

Compact results put the total on a line of its own, so it can be found when scrolling back through a session. The expression and the breakdown move to the line beneath it.

## v1.5.1 · 2026-08-28

Fixed the die face sitting on a grey square the first time it appeared on Android, which only cleared after restarting the app. The image travels with the message now, so there is nothing left for the client to resolve.

## v1.5.0 · 2026-08-27

Roll results rebuilt. The total is drawn as a die face, the dice and the modifiers are labelled apart, and the result reads across the message instead of stretching down the channel.

## v1.4.8 · 2026-08-08

Removed a DNS resolver workaround that had been shipped in v1.4.4. The underlying resolver issue was fixed at the infrastructure level, so the bot no longer needs to cap resolution timeouts itself.

## v1.4.7 · 2026-08-07

Reverted the version-in-presence experiment from v1.4.6. Discord shows a single activity per bot, and the "Playing /roll" hint matters more to new users than a version number.

## v1.4.6 · 2026-08-07

Showed the current version on the bot's profile. Withdrawn one release later, see v1.4.7.

## v1.4.5 · 2026-08-07

Dependency updates.

## v1.4.4 · 2026-08-06

Capped the DNS resolver timeout so slash commands stop failing when a resolver is slow. Discord gives a bot three seconds to answer; a five-second DNS timeout ate the whole budget.

## v1.4.3 · 2026-08-05

The bot posts its server count to discordbotlist.com.

## v1.4.2 · 2026-08-04

The bot posts its server count to top.gg.

## v1.4.1 · 2026-07-30

First steps of the welcome message shown when the bot joins a server.

## v1.4.0 · 2026-07-27

Reworked the help embed, added link buttons, cleaned up typography.

## v1.3.2 · 2026-06-25

Reused the HTTP session for status heartbeats and fixed the statistics aggregator.

## v1.3.1 · 2026-06-25

Accurate response-time reporting for the public status page.

## v1.3.0 · 2026-06-25

The privacy release: added `/forgetme`, stopped storing user IDs entirely, and started the Uptime Kuma heartbeat that feeds the public status page.

## v1.2.0 · 2026-06-14

Keep and drop dice (`kh`, `kl`, `dh`, `dl`), roll sets (`6#4d6kh3`), clearer help, and a presence hint that shows both the prefix and the slash command.

## v1.1.7 · 2026-06-09

The bot reports its real version instead of a placeholder, plus an internal refactor pass.

## v1.1.6 · 2026-06-08

Security hardening after an audit, and a signature gate on deployments.

## v1.1.5 · 2026-06-08

Dependency security fix (aiohttp CVE) and removal of a concurrency cap on `!roll`.

## v1.1.4 · 2026-05-23

`!roll` no longer deletes the message that invoked it.

## v1.1.3 · 2026-05-23

Release process codified: the version bump travels inside the release PR.

## v1.1.2 · 2026-05-18

New embed color, migration to a Proxmox LXC, and pull-based deployments.

## v1.1.1 · 2026-05-10

Health-check rollback and a tighter process watchdog.

## v1.1.0 · 2026-05-09

First tagged release of the current codebase.

---

Before tagged releases, the bot ran and evolved continuously. The Discord application itself dates back to November 2022.
