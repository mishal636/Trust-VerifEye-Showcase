<div align="center">

<img src="images/banner.jpg" alt="Trust VerifEye. Know before you type." width="100%">

[![Chrome Web Store](https://img.shields.io/chrome-web-store/v/gkmjnnoefnmigpjpgkmbhagibnjaodao?label=Chrome%20Web%20Store&color=34d399&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/Trust%20VerifEye/gkmjnnoefnmigpjpgkmbhagibnjaodao)
![Manifest V3](https://img.shields.io/badge/Manifest-V3-4285F4?logo=googlechrome&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-3FE8C5)

</div>

**Trust VerifEye** is a Chrome extension that checks every website you visit and warns you about scams, fake shops and phishing pages before you type anything. The checks run on your device. A second opinion from Google Gemini is optional and uses your own key.

This page describes version 2. The badge above shows the version that is live in the store.

**Official website: [trustverifeye.com](https://trustverifeye.com)**

[Version 1 and 2 compared](#version-1-and-version-2) · [How it works](#how-it-works) · [Privacy](#privacy) · [Architecture](ARCHITECTURE.md)

---

## Version 1 and version 2

Both versions were opened on the same pages for these pictures. Parcelmoth is an invented company, added to both brand lists for the demo, and its addresses are invented too.

### The same scam page

Version 1 scored this page 60 and showed a bar at the top. Version 2 scores it 45, because imitating a brand now costs more, and stops the page.

| Version 1 | Version 2 |
|:---:|:---:|
| <img src="images/v1-page-scam.jpg" alt="Version 1: a yellow bar above the scam page, score 60 of 100"> | <img src="images/v2-page-scam.jpg" alt="Version 2: a full warning over the scam page, score 45 of 100"> |

### The full-page warning

Version 1 covered the page with technical data, some of it placeholder text. Version 2 names the brand being imitated, gives its reasons in plain words, and shows only what was checked.

| Version 1 | Version 2 |
|:---:|:---:|
| <img src="images/v1-page-http.jpg" alt="Version 1: dark full-page warning reading Access Restricted, with a technical data table"> | <img src="images/v2-page-http.jpg" alt="Version 2: glass warning reading This may be a fake Parcelmoth site, with three reasons"> |

### At the card field

On a risky site, version 2 also warns next to password, code and card fields at the moment you use them. It looks at how a field is described, never at what you type.

| Version 1 | Version 2 |
|:---:|:---:|
| <img src="images/v1-page-caution.jpg" alt="Version 1: a bar at the top of the page only"> | <img src="images/v2-page-caution.jpg" alt="Version 2: a floating bar and a warning beside the card number field"> |

### The popup

The verdict now comes first, as a sentence. The colour says the same thing.

| | Fake site | Be careful | No warning signs | Official site |
|:---:|:---:|:---:|:---:|:---:|
| **1** | <img src="images/v1-popup-scam.jpg" width="190" alt="Version 1 popup, 60 of 100, caution"> | <img src="images/v1-popup-caution.jpg" width="190" alt="Version 1 popup, 75 of 100, caution"> | <img src="images/v1-popup-safe.jpg" width="190" alt="Version 1 popup, 100 of 100, verified"> | <img src="images/v1-popup-official.jpg" width="190" alt="Version 1 popup, 100 of 100, verified website"> |
| **2** | <img src="images/v2-popup-scam.jpg" width="190" alt="Version 2 popup, 45 of 100, this may be a fake Parcelmoth site"> | <img src="images/v2-popup-caution.jpg" width="190" alt="Version 2 popup, 75 of 100, be careful on this site"> | <img src="images/v2-popup-safe.jpg" width="190" alt="Version 2 popup, 100 of 100, no warning signs found"> | <img src="images/v2-popup-official.jpg" width="190" alt="Version 2 popup, a seal, this is a known official site"> |

Version 1 called any site with a clean address "verified". Version 2 says "No warning signs found", and keeps the seal for sites on its official list.

### Reasons, stats and settings

| Reasons (version 2) | Stats, version 1 | Stats, version 2 |
|:---:|:---:|:---:|
| <img src="images/v2-popup-scam-why.jpg" width="240" alt="Version 2 reasons, each with the points it cost"> | <img src="images/v1-stats.jpg" width="240" alt="Version 1 stats"> | <img src="images/v2-stats.jpg" width="240" alt="Version 2 stats"> |

The numbers in the stats pictures are sample data.

| Settings, version 1 | Settings, version 2 |
|:---:|:---:|
| <img src="images/v1-settings.jpg" alt="Version 1 settings: an API key form"> | <img src="images/v2-settings.jpg" alt="Version 2 settings: AI key, trusted sites, paused warnings and appearance"> |

### What changed

| | Version 1 | Version 2 |
|---|---|---|
| Brand look-alikes | Costs 15 points. Brands come from Gemini, so the check needs a key | Costs 30 points. 55 brands and their official addresses are built in |
| Misspelled brands (`paypa1`) | Not caught | Caught |
| Ordinary words (`pineapple`) | Matched "apple" | Not matched |
| Who can make a site official | The built-in list, or Gemini | The built-in list only |
| AI review | Could turn a flagged site to "safe" | Advice only. It can never clear a look-alike |
| Password, code and card fields | No warning | Warning beside the field |
| Warnings inside the page | The page's own code could reach them | Kept out of the page's reach, and put back if removed |
| Score | A number and a list of flags | Each reason shows its points, and they add up to the score |
| Settings | API key | API key, trusted sites, paused warnings, reduced transparency |
| Permissions | Storage, navigation, all sites | Storage, all sites |

---

## How it works

Every site starts at 100 points. Each warning sign takes points away.

| Warning sign | Points |
|---|:---:|
| A raw number address instead of a name | −100 |
| Plain HTTP, so the connection is not encrypted | −35 |
| A known brand name on an address the brand does not own | −30 |
| An ending scam sites use often, such as `.xyz` or `.top` | −25 |
| A messy address: many dashes, many subdomains or look-alike letters | −15 |
| Free shared hosting, where anyone can publish a page | −10 |

| Score | What you see |
|---|---|
| 80 to 100 | Nothing on the page |
| 50 to 79 | A bar at the top of the page |
| Below 50 | A full-page warning |

Plain HTTP on its own shows the bar only if the page asks for a password, code or card.

**Optional AI review.** With your own Gemini key, flagged sites also get a short second opinion. Answers are kept for 24 hours, so the same site is not sent again and again.

Trust VerifEye reads addresses, not page content. It cannot catch every scam, and a clean score is not a guarantee.

**Built with** plain JavaScript, HTML and CSS on Manifest V3, with no dependencies. Fonts are bundled, and the glass is drawn with CSS and SVG filters.

---

## Privacy

- Checks, history, stats and settings stay in your browser. There is no VerifEye server, and the developer receives nothing.
- The addresses you visit are checked on your device. The only thing it always fetches is two public lists of reported phishing sites, about twice a day; those downloads send nothing about you or your browsing.
- With the optional site age check on (off by default), a site's domain name is sent once to the registry that runs it, to read its registration date.
- With a key, Google receives the domain name and warning signs of sites that are flagged or that you ask about. About once a week, and when it changes, it also receives the city from your time zone, to suggest local brands to watch for.

Read the full [privacy policy](PRIVACY.md) and [terms](TERMS.md).

---

*© 2026 Mishal. All rights reserved, see [LICENSE](LICENSE). The source code is private to protect the detection logic. [Version 1 of this page](https://github.com/mishal636/Trust-VerifEye-Showcase/tree/8d23332) is still available.*
