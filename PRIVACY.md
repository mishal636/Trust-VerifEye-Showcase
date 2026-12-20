# Privacy Policy for Trust VerifEye

**Effective date:** 14/12/2026. Applies to version 2.0.0 and later. Version 1.0.0 is covered by the [earlier policy](https://github.com/mishal636/Trust-VerifEye-Showcase/blob/8d23332/PRIVACY.md).

Trust VerifEye is built and maintained by one independent developer. The developer runs no server for it and receives no data from it.

## 1. What the extension reads
* **Addresses.** It reads the address of each page you open, to check it for signs of a scam.
* **Form fields.** On a risky site, it looks at how a field is described (its type, name and label) to recognise password, code and card fields. It never reads what you type.
* **Your Gemini API key,** if you add one in Settings.

## 2. What is stored on your device
This is kept in Chrome's local storage for the extension and is not synced:
* your API key and settings
* sites you trust, and sites whose warnings you paused for 6 hours
* stats: daily totals, recent flagged sites, and the sites checked today so that each is counted once
* AI answers, for 24 hours
* if you turn on the site age check: the registration dates it found, for up to 1,000 sites

By default, your key is saved on disk without encryption, so someone with access to your Chrome profile could read it. If you turn on **Forget key when Chrome closes** in Settings before saving it, the key is kept in memory only and never written to disk.

## 3. What is sent, and to whom
**Without a Gemini key, and with the site age check off (the default), nothing leaves your device.**

With a key, the extension sends requests directly to the Google Gemini API:
* **AI review:** the domain name (for example `example.com`, not the full address) and the warning signs found. This happens automatically for flagged sites, and for any site when you ask for it.
* **Local brands:** your region, taken from your time zone (for example `Dubai`), about once a week, to suggest local brands that scammers imitate.

Your key goes with these requests so that Google accepts them. Google handles the data under its own terms and privacy policy. On the free tier of the Gemini API, Google may use what is sent to improve its products. See the [Gemini API terms](https://ai.google.dev/gemini-api/terms).

**Site age check (off by default).** If you turn on **Check how new a site is** in Settings, the extension looks up when a site's domain was registered, because scam sites are often only days old. It sends the domain name only (for example `example.com`, not the full address) directly to the registry that runs that domain's ending, using the public RDAP protocol. It finds that registry through a public list from IANA, which it downloads about once a week. Each domain is looked up once; official sites, sites you trust and sites on shared hosting are never looked up. No key or other data goes with these requests. Registries handle them under their own policies. Turn the switch off to stop them.

Nothing is sold, and nothing is shared with advertisers, data brokers or anyone else.

## 4. Permissions
* **Storage:** keeps the data listed in section 2.
* **Access to all sites:** checks each address and shows warnings on the page.

## 5. Your control
* Remove your key in Settings to stop all requests to Google.
* Turn off **Check how new a site is** to stop all requests to domain registries.
* Remove trusted sites and paused warnings in Settings.
* Uninstall the extension to delete everything it stored.

## 6. Contact
Questions about this policy: mishalmohammed3@gmail.com
