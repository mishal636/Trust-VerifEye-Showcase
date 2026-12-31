<div align="center">

<img src="images/banner.jpg" alt="Trust VerifEye. Know before you type." width="100%">

[![Chrome Web Store](https://img.shields.io/chrome-web-store/v/gkmjnnoefnmigpjpgkmbhagibnjaodao?label=Chrome%20Web%20Store&color=34d399&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/Trust%20VerifEye/gkmjnnoefnmigpjpgkmbhagibnjaodao)
![Manifest V3](https://img.shields.io/badge/Manifest-V3-4285F4?logo=googlechrome&logoColor=white)

</div>

**Trust VerifEye** is a free Chrome extension that checks every website you visit and warns you about scams, fake shops and phishing pages before you type anything. The checks run on your device, and you don't need an account.

This page describes version 2.1. The badge above shows the version that is live in the store.

**Official website: [trustverifeye.com](https://trustverifeye.com)**, with free checkers for links, messages, emails and QR codes.

[See it work](#see-it-work) · [New in 2.1](#new-in-version-21) · [How it works](#how-it-works) · [Website and Telegram bot](#website-and-telegram-bot) · [Privacy](#privacy)

**More:** [every feature](FEATURES.md) · [versions compared](VERSIONS.md) · [architecture](ARCHITECTURE.md)

---

## See it work

These pictures come from the real extension, opened on demo pages. Parcelmoth and Moffenby are invented companies, and Parcelmoth was added to the brand list for the demo.

### It stops you at a fake login page

The address looks harmless, but the page calls itself Parcelmoth and the site isn't Parcelmoth's.

<img src="images/v21-page-login.jpg" alt="Full-page warning over a login page: This may be a fake Parcelmoth site, score 30 of 100, with two reasons">

### It spots a fake shop

Prices cut by 70% or more, no contact details and no returns policy.

<img src="images/v21-page-shop.jpg" alt="Full-page warning over a shop: This shop looks fake, score 10 of 100, with five reasons">

### Before you click, and before you pay

| Point at a link | Click into a card field |
|:---:|:---:|
| <img src="images/v21-link.jpg" alt="A card under a link in an email: the link text says parcelmoth.com, but it goes to parcelmoth-redelivery.xyz"> | <img src="images/v21-card.jpg" alt="A warning beside the card number field: Don't enter your card details here"> |
| The link says one address and opens another. | It looks at how a field is described, never at what you type. |

### The colour is the verdict

| High risk | The reasons | No warning signs | Your week |
|:---:|:---:|:---:|:---:|
| <img src="images/v21-popup-login.jpg" width="190" alt="Popup, 30 of 100, this may be a fake Parcelmoth site"> | <img src="images/v21-popup-why.jpg" width="190" alt="Popup reasons, each with the points it cost"> | <img src="images/v21-popup-safe.jpg" width="190" alt="Popup, 100 of 100, no warning signs found"> | <img src="images/v21-stats.jpg" width="190" alt="Weekly recap: sites checked, warnings and the most common reasons"> |

### Settings and history

| Settings | Warning history |
|:---:|:---:|
| <img src="images/v21-settings.jpg" alt="Settings on one screen: extra checks, your sites and what is always checked"> | <img src="images/v21-history.jpg" alt="Warning history for the last 30 days, with buttons to report phishing or mark a false alarm"> |

The numbers in the stats and settings pictures are sample data.

---

## New in version 2.1

- **Known scam sites.** Two public lists of reported phishing sites, refreshed about twice a day and matched on your device.
- **Fake login pages.** Warns when a page poses as a well-known company on a site that company doesn't own.
- **Wallet protection.** Stops you at pages that ask for a crypto wallet's recovery phrase.
- **Fake shop signs.** Extreme discounts, no returns policy, no contact details.
- **Scam wording.** Two small models, trained on reported scams, compare the address and the page's words with known scams. Both run on your device.
- **Link and QR checks.** Point at a link, or right-click a link or a QR code.
- **More brands.** 136 often-copied brands, plus local ones for the Gulf, India, the UK, and the US and Canada.
- **30 days of history.** Report a site to Google or mark a false alarm. In the popup, you can copy a warning for your family.
- **Your own block list,** a weekly recap, and the score on the toolbar icon.
- **Fewer false alarms** on real sites.

Two more checks are off until you turn them on: pausing program downloads from risky sites, and checking whether an address was registered in the last 30 days.

See the [release notes](https://trustverifeye.com/whats-new), [every feature](FEATURES.md) or [how 2.1 differs from 2.0 and 1.0](VERSIONS.md).

---

## How it works

Every site starts at 100 points. Each warning sign takes points away.

| Sign in the address | Points |
|---|:---:|
| On a list of reported phishing sites | −100 |
| A raw number address instead of a name | −100 |
| A link that shows one name before an `@` and opens another site | −50 |
| Plain HTTP, so the connection is not encrypted | −35 |
| A known brand name on an address the brand does not own | −30 |
| An ending scam sites use often, such as `.xyz` or `.top` | −25 |
| Worded like reported scam addresses | −15 or −25 |
| Registered in the last 30 days (optional check) | −20 |
| A messy address: many dashes, many subdomains or look-alike letters | −15 |
| Free hosting, or a service where anyone can publish a page | −10 |

| Sign on the page | Points |
|---|:---:|
| Asks for a crypto wallet's recovery phrase | −55 |
| A login page that poses as a known brand | −45 |
| Words like those on reported scam pages | −15 or −30 |
| Page and address together look like a scam | −25 |
| Named after a brand, on free hosting | −25 |
| A shop with implausible discounts | −20 |
| A shop with no contact details | −15 |
| A shop with no returns policy | −15 |
| A checkout on a site that already has warning signs | −15 |

| Score | What you see |
|---|---|
| 80 to 100 | Nothing on the page |
| 50 to 79 | A bar at the top of the page |
| Below 50 | A full-page warning |

Plain HTTP on its own shows the bar only if the page asks for a password, code or card.

**Optional AI review.** With your own Gemini key, flagged sites also get a short second opinion. Answers are kept for 24 hours, so the same site is not sent again and again. The AI only advises: it can never clear a site that imitates a brand or is on a scam list.

Trust VerifEye cannot catch every scam, and a clean score is not a guarantee.

**Built with** plain JavaScript, HTML and CSS on Manifest V3. There is no framework, and all of its code comes inside the package. One small library, jsQR, reads QR codes. The whole package is about 1.1 MB.

---

## Website and Telegram bot

[trustverifeye.com](https://trustverifeye.com) works in any browser, in English and Arabic. The checkers run in your browser and send nothing away.

| Tool | What it does |
|---|---|
| [Link checker](https://trustverifeye.com/check) | Scores a link without opening it |
| [Message checker](https://trustverifeye.com/message) | Marks the scam signs in a text, email or chat |
| [Email checker](https://trustverifeye.com/email) | Shows who really sent a saved email, and what it links to |
| [QR and screenshot checker](https://trustverifeye.com/picture) | Reads the codes and words in a picture |
| [Practice game](https://trustverifeye.com/practice) | Pretend chats: spot the scam |
| [Scam report writer](https://trustverifeye.com/scam-report) | Turns your answers into a statement for the bank or police |
| [Online safety](https://trustverifeye.com/online-safety) | A quick check and nine short lessons |
| [Latest warnings](https://trustverifeye.com/alerts) and [common scams](https://trustverifeye.com/scams) | Dated warnings with sources, and 17 guides |

If you have already paid or shared something, start with [Been scammed?](https://trustverifeye.com/been-scammed)

On Telegram, forward a message, link, picture or file to [@TrustVerifEyeBot](https://t.me/TrustVerifEyeBot) and it tells you what looks wrong. It saves nothing and uses no AI company.

---

## Privacy

This part is about the extension. The website and bot are covered in the [website's privacy policy](https://trustverifeye.com/privacy).

- Checks, history, stats and settings stay in your browser. There is no VerifEye server, and the developer receives nothing.
- The addresses you visit are checked on your device. The only thing it always fetches is two public lists of reported phishing sites, about twice a day; those downloads send nothing about you or your browsing.
- With the optional site age check on (off by default), a site's domain name is sent once to the registry that runs it, to read its registration date.
- With a key, Google receives the domain name and warning signs of sites that are flagged or that you ask about. About once a week, and when it changes, it also receives the city from your time zone, to suggest local brands to watch for.

Read the full [privacy policy](PRIVACY.md) and [terms](TERMS.md).

---

*© 2026 Mishal. All rights reserved, see [LICENSE](LICENSE). The source code is private to protect the detection logic. [Version 1 of this page](https://github.com/mishal636/Trust-VerifEye-Showcase/tree/8d23332) is still available.*
