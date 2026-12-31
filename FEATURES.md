# Every feature

[Back to the main page](README.md) · [Versions compared](VERSIONS.md)

**[Chrome extension](#chrome-extension)** · **[Website](#website)** · **[Telegram bot](#telegram-bot)**

This page describes version 2.1 of the extension.

## Chrome extension

### Score and address checks

Every site starts at 100 and loses points for each warning sign.

| Feature | What it does | New in 2.1 |
|---|---|:---:|
| Automatic check | Checks every web page as it starts to load. | |
| Trust score | 80 or more is safe, 50 to 79 is a caution, below 50 is high risk. | |
| Raw number address | Flags a site that uses an IP address instead of a name (100 points). | |
| Brand on the wrong site | Flags a known brand's name on a site it doesn't own, including one-letter typos (30 points). | |
| No encryption | Flags pages without https (35 points). | |
| Risky endings | Flags .zip, .mov, .tk, .ga, .cf, .gq, .top and .xyz (25 points). | |
| Messy address | Flags long, tangled or look-alike-letter addresses (15 points). | |
| Free hosting | Flags sites on free shared hosting (10 points). | |
| Official sites | Well-known official sites get a seal instead of a score. | |
| User pages kept apart | A page someone made on a big platform doesn't get that platform's seal. | |
| Home devices skipped | Your router or printer page is not scored. | |
| More brands | 136 worldwide brands, up from 55. | ✓ |
| Local brands | Adds brands for where you are: UAE and the Gulf 37, India 24, UK 13, US and Canada 15. It uses the time zone, not your location, and keeps a region for 30 days after you travel. | ✓ |
| More risky endings | Adds .icu, .cfd, .sbs, .cyou, .click and .qpon. | ✓ |
| More free hosts | Recognises about 97 free hosting services. | ✓ |
| Better look-alike spotting | Catches app1e, g00gle, rnicrosoft, swapped letters and letters from other alphabets. | ✓ |
| Hidden real address | Catches "@" links that show one name and open another (50 points). | ✓ |
| "Anyone can publish here" | Explains that a page on GitHub, Google Docs, Notion or Canva may be from anyone. | ✓ |
| Site age check | Optional. Flags sites registered less than 30 days ago (20 points). Off until you turn it on. | ✓ |

### Scam lists and page checks

| Feature | What it does | New in 2.1 |
|---|---|:---:|
| Known scam lists | Uses two public phishing lists, PhishDestroy and CERT Polska. They refresh about every 12 hours and are checked on your device. | ✓ |
| Popular site protection | About 99,400 popular sites can't be flagged by the lists by mistake. | ✓ |
| Fake login page | Flags a sign-in page that names a brand on a site the brand doesn't own (45 points). | ✓ |
| Page posing as a brand | Flags a copied brand page on free hosting (25 points). | ✓ |
| Wallet recovery phrase | Flags pages asking for a crypto wallet's recovery words (55 points). | ✓ |
| Scam address model | A small model on your device that spots addresses worded like scams. | ✓ |
| Scam page model | A small model on your device that spots pages worded like scams. | ✓ |
| Fake shop signs | Looks for no contact details, no returns policy, huge discounts and a checkout on a risky site. | ✓ |
| Shop languages | The shop check reads English, German, French, Spanish, Italian, Dutch and Arabic. | ✓ |
| Fewer false alarms | Many real sites that were flagged by mistake are now clean, including crypto news sites. | ✓ |

### Warnings on the page

| Feature | What it does | New in 2.1 |
|---|---|:---:|
| Caution banner | A bar on doubtful sites, with "Hide for 6 hours". | |
| Quiet on plain pages | A site whose only fault is missing encryption shows the bar only if it has a password, code or card field. | |
| Full-page warning | Covers high-risk sites, lists the reasons and names the copied brand. | |
| Go back to safety | Leaves the risky site in one click. | |
| Continue anyway | Lets you in and pauses that site's warnings for 6 hours. | |
| Field warning | Warns beside password, code and card fields on risky sites, even while warnings are paused. | |
| Never reads typing | It looks at a field's label, never at what you type. | |
| Tamper protection | Warnings return if the page removes them, and ignore fake clicks from the page. | |
| Stronger full-page warning | Stays on top of everything and blocks typing behind it. | ✓ |
| Safer exit | Leaving opens a new tab, not the previous page, which may be risky too. | ✓ |
| Recovery phrase warning | The field warning covers wallet recovery words. | ✓ |
| Share this warning | Copies a warning to send to someone, with the address made unclickable. | ✓ |
| Works after updates | Warnings keep working on pages left open during an update. | ✓ |

### Links, QR codes and downloads

| Feature | What it does | New in 2.1 |
|---|---|:---:|
| Link check on hover | Rest on a link, or Tab to it, to see its verdict before you open it. Esc hides it and Settings can turn it off. | ✓ |
| Sees through redirects | Finds the real address behind Gmail, Google, Outlook, Facebook, Instagram, YouTube, LinkedIn, Slack, Bing, DuckDuckGo and Yahoo links. | ✓ |
| Mismatched links | Warns when a link's text names one site and opens another. | ✓ |
| Right-click "Check link" | Shows the full verdict and reasons without opening the link. | ✓ |
| Short links | Says when a short link, such as bit.ly, hides where it goes. | ✓ |
| Right-click "Check QR code" | Reads a QR code in a picture and checks its link. | ✓ |
| Other QR codes | Explains codes for Wi-Fi, calls, texts, email, payments, sign-ins, apps and plain text. | ✓ |
| Risky download pause | Optional. Pauses programs, scripts, Android apps, installers and disk images from risky sites. You choose "Delete download" or "Keep file". | ✓ |

### Popup and toolbar

| Feature | What it does | New in 2.1 |
|---|---|:---:|
| Verdict and score dial | A coloured title, the score and one plain sentence. | |
| Quick facts | Shows checks passed, encryption, and whether the site is official or trusted. | |
| "Why?" sheet | Lists each reason with its points, how the score adds up, and the checks that passed. | |
| Trust a site | "I know this site, trust it", with a second step to confirm. You can stop trusting it later. | |
| Leave this site | A button on high-risk sites. | |
| Browser pages | A neutral message on pages that can't be checked, and a loading state. | |
| Toolbar badge | Shows the score in the verdict's colour, a tick for official or trusted sites, and purple when AI softened it. | ✓ |
| Block a site | Block from the popup or by typing it in Settings. It covers subdomains and always shows the full-page warning. Unblock any time. | ✓ |

### AI second look

This part is optional and needs your own Google Gemini key.

| Feature | What it does | New in 2.1 |
|---|---|:---:|
| Automatic review | AI looks again at flagged sites. | |
| Ask AI for a second look | A button to ask for a review yourself. | |
| Limits on AI | AI can soften a caution but can't clear a brand look-alike. | |
| Explanations | AI explains each reason, with "Show more" and a button to copy the report. | |
| Saved answers | A review is kept for 24 hours, so the same site isn't sent again. | |
| Local brand ideas | About once a week, AI suggests local brands that scammers copy. | |
| Key problems explained | Clear messages and a retry button when a key fails. | |
| Newer keys and models | Accepts Google's newer keys and falls back to another model if one fails. | ✓ |
| Lists win | AI can't clear a site that is on a known scam list. | ✓ |

### Stats and history

| Feature | What it does | New in 2.1 |
|---|---|:---:|
| Counters | Checked sites, high risk, cautions and AI scans, counted once per site per day. | |
| Trust Quotient | The average safety of the sites you visit, with a trend and a legend. | |
| Top risk factors | The most common reasons for your warnings. | |
| Recent activity | Your last three warnings. | |
| 7-day trend | A chart of your daily average score. | |
| Weekly recap | Compares this week with last week. A small dot shows when there is a new one. | ✓ |
| Warning history | Keeps 30 days of warnings, up to 500, grouped by day. You can filter by high risk or caution. | ✓ |
| Report phishing | Opens Google's report form from the history page. | ✓ |
| This is a false alarm | Marks a warning as wrong, with Undo. | ✓ |
| Clear history | Deletes the whole history. Addresses are saved without the part after the "?". | ✓ |

### Settings and welcome

| Feature | What it does | New in 2.1 |
|---|---|:---:|
| Gemini key | Save or remove it, with steps for getting one. | |
| Forget key | Can forget the key each time Chrome closes. | |
| Trusted sites | See the list and remove any site. | |
| Paused warnings | See the time left and resume early. | |
| Reduce transparency | Makes the glass panels solid. | |
| One-screen Settings | All settings on one screen. | ✓ |
| List and region details | Shows the size and age of the scam lists, and the local brands in use. | ✓ |
| Search in lists | Appears when you have more than 10 trusted or blocked sites. | ✓ |
| Welcome page | Opens on a new install with three example verdicts, help to pin the icon and the main switches. | ✓ |

### Design, privacy and size

| Feature | What it does | New in 2.1 |
|---|---|:---:|
| Glass design | Panels take the verdict's colour and the light follows your pointer. | |
| Accessibility | Supports keyboard use, screen readers and reduced motion. | |
| Privacy | No account, no ads, no tracking. | |
| Permissions | Needs storage, access to all sites and, new in 2.1, the right-click menu. Downloads is asked for only if you turn that check on. | |
| Smaller package | About 1.1 MB, mostly from smaller fonts. | ✓ |
| Smoother popup | Fixes the panel that jumped on opening. | ✓ |
| Website links | The name in the extension opens trustverifeye.com. | ✓ |

## Website

[trustverifeye.com](https://trustverifeye.com) is in English and Arabic. The checkers run in your browser and send nothing away.

### Checkers

| Tool | What it does |
|---|---|
| [Link checker](https://trustverifeye.com/check) | Scores a pasted link with the extension's address rules and lists each reason. It never opens the link. |
| [Message checker](https://trustverifeye.com/message) | Marks the scam signs inside a pasted message and explains each one: brand names that don't match the link, requests for codes or gift cards, threats, prizes, fees, "new number" family messages and more. Reads English and Arabic. On Android, you can install it and share messages or pictures straight into it. |
| [Email checker](https://trustverifeye.com/email) | Opens a saved .eml or .msg file, or a pasted original. Shows the real sender, the reply address, the links and risky attachments. |
| [QR and screenshot checker](https://trustverifeye.com/picture) | Reads QR codes and words in a picture you choose, drop or paste. Warns about codes for sign-ins, payments and app downloads. |

### Practice and help

| Tool | What it does |
|---|---|
| [Scam practice game](https://trustverifeye.com/practice) | Nine pretend chats: six scams and three honest ones. You choose the replies, then see where the trap was. |
| [Scam report writer](https://trustverifeye.com/scam-report) | Turns your answers into a statement for the bank or police, in English or Arabic. Copy it, print it or save it as a PDF. |
| [Online safety check](https://trustverifeye.com/online-safety) | Six questions, then your top three fixes with links to the right phone settings. Nine short lessons go with it. |

### Advice

| Page | What it has |
|---|---|
| [Common scams](https://trustverifeye.com/scams) | 17 guides with sources, from parcel fees and fake jobs to romance scams and blackmail |
| [Latest warnings](https://trustverifeye.com/alerts) | Dated warnings, each with its source, and a page for each of 13 countries |
| [How to avoid scams](https://trustverifeye.com/avoid-scams) | Three habits, settings to change once, and a family plan |
| [Been scammed?](https://trustverifeye.com/been-scammed) | What to do first, by what they got, and who to call |
| [Clicked a phishing link?](https://trustverifeye.com/clicked-link) | What to do next |
| [A scammer has my details](https://trustverifeye.com/scammer-has-my-details) | What to do for each kind of detail |

Currency, warnings, and police and bank contacts match your country. 13 are covered: the UAE, Saudi Arabia, Qatar, Kuwait, Bahrain, Oman, India, Pakistan, Egypt, the US, the UK, Canada and Australia. The country comes from your time zone, and you can change it at the foot of each page.

The website sets no cookies, tracks no visitors and loads nothing from other companies.

## Telegram bot

[@TrustVerifEyeBot](https://t.me/TrustVerifEyeBot) works in private chats, in English and Arabic.

| Feature | What it does |
|---|---|
| Messages and links | Send or forward one and get a verdict with up to three reasons |
| Hidden links | Spots a link whose text shows one site and opens another |
| Pictures | Reads the words and QR codes in screenshots and photos |
| PDFs | Reads the first five pages, including links and QR codes |
| Files | Takes files up to 20 MB. Spots apps, programs, disguised names, fake login pages, Office macros and risky files inside a ZIP. It is not a virus scanner. |
| Questions | Answers with the website's own advice |
| Police contacts and warnings | Shows them for the country you pick |
| "Already paid?" | Opens the steps to take after a scam |
| Safe replies | Writes scam addresses so they can't be tapped, like `evil[.]com` |
| Privacy | Saves nothing and uses no AI company |

No tool catches every scam. A clean result is not a guarantee.
