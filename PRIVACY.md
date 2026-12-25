# Privacy Policy for Trust VerifEye

**Effective date:** RELEASE-DATE. Applies to version 2.1.0 and later. Version 2.0.0 is covered by the [earlier policy](https://github.com/mishal636/Trust-VerifEye-Showcase/blob/3e0d1f7/PRIVACY.md), and version 1.0.0 by the [first policy](https://github.com/mishal636/Trust-VerifEye-Showcase/blob/8d23332/PRIVACY.md).

Trust VerifEye is built and maintained by one independent developer. The developer runs no server for it and receives no data from it.

## 1. What the extension reads
All of this is read inside your browser and stays there, except what section 3 lists.
* **Addresses.** It reads the address of each page you open, to check it for signs of a scam.
* **Links you point at.** When you hold the pointer over a link, it reads where the link goes, to warn you before you click. You can turn this off in Settings.
* **Links and QR codes you ask about.** When you right-click a link or a picture of a QR code and choose to check it, it reads the address and scores it on your device. To read a QR code, it takes a picture of the visible part of the page and reads the code from it on your device. The picture is not kept or sent.
* **The words on a page.** On every site that isn't on our official list or your trusted list, it reads the page's title, the first 500 words of its text and how its form fields are described. On your device, it turns them into numbers and compares those with the wording of reported scam pages. The words are not kept and never leave your device; only the result is kept, as a warning sign. It never reads text boxes or anything you type.
* **Shopping pages.** On a page that sells something, it looks for contact details, a returns policy and very large discounts, signs of a fake shop. Only yes-or-no answers are kept, and only inside the extension.
* **Login pages.** On a page that asks you to sign in, it reads the page's title, first few headings and logo names, to tell whether the page poses as a well-known company's login page on a site that company doesn't own. On free hosting it also reads the title of a page without a login, for the same reason. This text is checked inside the extension and then dropped; only the name of a matched company is kept, as a warning sign.
* **Requests for a wallet recovery phrase.** On any page it checks, it looks at how fields, labels and headings are described, to spot a page that asks for the 12 or 24 words that open a crypto wallet. It never reads the words you type.
* **Form fields.** On any page it checks, it looks at how a field is described (its type, name and label) to recognise login, password, code and card fields. It never reads what you type.
* **Downloads,** only if you turn on **Warn about risky downloads** in Settings and allow Chrome's permission for it. It reads the file's name, type and address, to pause programs and installers that come from risky sites.
* **Your Gemini API key,** if you add one in Settings.

## 2. What is stored on your device
This is kept in Chrome's local storage for the extension and is not synced:
* your API key and settings
* sites you trust, sites you block, and sites whose warnings you paused for 6 hours
* lists of reported phishing sites, downloaded as described in section 3
* history: the sites you were warned about in the last 30 days, with their addresses but without the part after a "?", and the warning signs found
* stats: totals and warnings for the last 14 days, recent flagged sites, and the sites checked today so that each is counted once
* AI answers, for 24 hours
* the regions this device was in during the last 30 days (for example "UAE and the Gulf"), taken from its time zone, to check addresses against the brands scammers imitate there. These are never sent anywhere.
* if you turn on the site age check: the registration dates it found, for up to 1,000 sites

Downloads waiting for your choice are kept in memory only, until Chrome closes.

By default, your key is saved on disk without encryption, so someone with access to your Chrome profile could read it. If you turn on **Forget key when Chrome closes** in Settings before saving it, the key is kept in memory only and never written to disk.

## 3. What is sent, and to whom
No address you visit, and nothing you type, is ever sent to the developer. There is no developer server to send it to.

**Always: the phishing list downloads.** About twice a day, the extension downloads two public lists of reported phishing sites: PhishDestroy's list from `raw.githubusercontent.com` (GitHub), and CERT Polska's warning list from `hole.cert.pl`. These are plain downloads, the same files for everyone. They send nothing about you or the sites you visit; like any download, the server that hosts a file sees your IP address. Sites are matched against the lists on your device. A list of the most visited sites, which keeps them from being flagged by mistake, comes inside the extension and is not downloaded.

**If you add a Gemini key,** the extension sends requests directly to the Google Gemini API:
* **AI review:** the domain name (for example `example.com`, not the full address) and the warning signs found, which can include the name of a company a page poses as. Never the page's text. This happens automatically for flagged sites, and for any site when you ask for it.
* **Local brands:** the city from your time zone (for example `Dubai`), about once a week and whenever that city changes, to suggest more local brands that scammers imitate.

Your key goes with these requests so that Google accepts them. Google handles the data under its own terms and privacy policy. On the free tier of the Gemini API, Google may use what is sent to improve its products. See the [Gemini API terms](https://ai.google.dev/gemini-api/terms).

**If you turn on the site age check (off by default).** It stays off until you say yes, either when the welcome page asks after you install or with **Check how new a site is** in Settings. When it is on, the extension looks up when a site's domain was registered, because scam sites are often only days old. It sends the domain name only (for example `example.com`, not the full address) directly to the registry that runs that domain's ending, using the public RDAP protocol. It finds that registry through a public list from IANA (`data.iana.org`), which it downloads about once a week. Each domain is looked up once; official sites, sites you trust or block, and sites on shared hosting are never looked up. No key or other data goes with these requests. Registries handle them under their own policies.

**If a QR code can't be read from the screen,** the extension loads that picture again from the address the page got it from. That server sees the same kind of request as when the page loaded the picture. The address inside the code is not sent.

**If you choose Report phishing** on the history page, the extension opens Google Safe Browsing's report form with the site's address filled in. Nothing is sent unless you submit that form yourself.

Nothing is sold, and nothing is shared with advertisers, data brokers or anyone else.

## 4. Permissions
* **Storage, and unlimited storage:** keeps the data listed in section 2. The phishing lists are larger than Chrome's default storage limit for extensions.
* **Alarms:** refreshes the phishing lists on time.
* **Context menus:** adds the check to the right-click menu.
* **Access to all sites:** checks each address and shows warnings on the page.
* **Downloads (optional):** asked for only when you turn on **Warn about risky downloads**. Turning the switch off gives the permission back.

## 5. Your control
* Remove your key in Settings to stop all requests to Google.
* Turn off **Check how new a site is** in Settings to stop all requests to domain registries.
* Turn off **Warn about risky downloads** or the link check in Settings at any time.
* Remove trusted, blocked and paused sites in Settings, and clear your warning history on the history page.
* Uninstall the extension to delete everything it stored.

## 6. Contact
Questions about this policy: privacy@trustverifeye.com
