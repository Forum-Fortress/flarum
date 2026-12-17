# Forum Fortress anti-spam extension for Flarum

Block spam sign-ups, discussions and replies on Flarum. Install and enable
Forum Fortress and it connects automatically: no account, API key or payment
details needed.

**Free to keep using.** Eligible new forums get 30 days of Pro, then move to
Forever Free unless you choose a paid plan. Free covers one forum with up to
2,000 checks per month and 50 automatic blocks per day.
[Compare plans](https://forumfortress.com/pricing).

## What it catches

- Spam accounts, promotional posts and replies, and links added in later edits.
- Spam in supported profile fields.
- Repeat offenders, with optional suspensions through Flarum's moderation tools.

Checks run on the server through the hosted Forum Fortress service. The
extension adds no CAPTCHA or tracking scripts to your public forum pages.

Supports **Flarum 1.8.x and 2.x** (tested on **1.8.22** and **2.0.2**).

## Installation

Find **Forum Fortress - Spam Blocker** in Flarum's Extension Manager, or install with Composer:

`composer require forumfortress/flarum:"^1.4"`

Enable the extension in Flarum Admin. The [Flarum installation guide](https://forumfortress.com/docs/install/flarum/)
covers compatibility, configuration and troubleshooting. The [Flarum extension page](https://forumfortress.com/platforms/flarum/)
shows the current release and download options.

## Reverse proxies

With default settings, Forum Fortress uses the PHP connection address. For a
local or reserved address, it tries `X-Forwarded-For`, `Forwarded`,
`X-Real-IP`, `CF-Connecting-IP` and `True-Client-IP` in order and uses the
first usable client IP. If no header is usable, it keeps the PHP address.
See [reverse proxy settings](https://forumfortress.com/docs/install/flarum/#forums-behind-a-reverse-proxy)
for instructions on configuring trusted proxies.

## Help

- [Contact Forum Fortress](https://forumfortress.com/support/#contact)
- [Service status](https://status.forumfortress.com/)

## Open source

The extension is free and open source under **GPL-2.0-or-later**; see [LICENSE](LICENSE) and [NOTICE](NOTICE). The hosted Forum Fortress service is separate and governed by its service terms. Contributions use the same licence; contributors retain their copyright, with no CLA or assignment required.
