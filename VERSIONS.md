# Trust VerifEye: version by version

[Back to the main page](README.md) · [Every feature](FEATURES.md)

## Version 2.0 and version 2.1

| | Version 2.0 | Version 2.1 |
|---|---|---|
| What it reads | The address | The address, two public scam lists, and signs on the page itself |
| Reported phishing sites | Not checked | Matched on your device against lists from PhishDestroy and CERT Polska |
| Fake login pages | Caught only if the address names the brand | Also caught by what the page calls itself |
| Crypto wallets | No check | Full-page warning on pages that ask for a recovery phrase |
| Fake shops | No check | Looks for missing contact details, no returns policy and extreme discounts |
| Scam wording | No check | Two small models on your device, one for addresses and one for page text |
| Built-in brands | 55 | 136 worldwide, plus local lists for the Gulf, India, the UK, and the US and Canada |
| Look-alike letters | One-letter typos | Also `g00gle`, `rnicrosoft`, swapped letters and letters from other alphabets |
| Links | Checked after you open them | Checked when you point at them, or with a right-click |
| QR codes | No check | Right-click a picture to check its code |
| Downloads | No check | Optional pause for programs from risky sites |
| New addresses | No check | Optional check for sites registered in the last 30 days |
| Your own lists | Trusted sites | Trusted and blocked sites |
| History | Last three warnings | 30 days of warnings, with buttons to report a site or mark a false alarm |
| Stats | Daily average | Also a weekly recap, compared with the week before |
| Toolbar icon | Icon only | Shows the score in the verdict's colour |
| Permissions | Storage, all sites | Storage, right-click menu, all sites. Downloads only if you turn that check on |

---

## Version 1 and version 2.0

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
