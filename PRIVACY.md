# KlinSQL Privacy Notice

Last updated: 31 December 2026
Applies to: KlinSQL for Windows, version 1.0.3, and the KlinSQL downloads repository.

KlinSQL is provided by its developer, s9ss (the copyright holder named in the LICENSE file), in Saudi Arabia. Contact: klinsql@proton.me.

## Summary

KlinSQL does not require an account. It contains no advertising, analytics, usage tracking or automatic crash reporting, and it does not automatically check for updates. The developer does not receive your databases, connections, passwords or queries through the app. KlinSQL does not sell personal data.

## Data stored on your computer

KlinSQL stores its profile in `%APPDATA%\KlinSQL`, shared by the installed and portable versions.

- The local profile holds saved connections (name, database type, host, port, database name, username, SQLite file path and SSL setting), saved passwords, up to 200 recent queries and their error messages, up to 200 saved queries, and settings such as safe mode, row limit and window size.
- The app's built-in browser storage keeps your theme, open query tabs and their text, and the last selected connection. The runtime also creates local caches in the same profile folder.
- Saved passwords are encrypted with Windows encryption when it is available. If encryption is unavailable, passwords are not written to disk and are requested at connect time.
- Connection details, saved queries and history are encrypted at rest. If encryption is unavailable, those records stay in memory for the session and are not written as plaintext.
- Your SQLite databases stay in the files you choose. CSV exports and copied data go where you save or paste them. If you copied data to the clipboard, Windows or other software you use may keep or sync it.

Data remains until you delete it. You can delete saved connections and saved queries or clear query history in the app. Uninstalling KlinSQL does **not** delete the profile. To remove the profile, close KlinSQL and delete `%APPDATA%\KlinSQL`, after backing up anything you need, including any database file you saved there. SQLite files stored elsewhere and exported CSV files must be deleted separately.

## Connections to databases

KlinSQL connects directly to the PostgreSQL or MySQL databases you choose and sends them the credentials, SQL statements and data needed to perform your actions. Those databases may be on your computer or on another server. Your database server receives your IP address and basic client identification (the KlinSQL or driver name and, for MySQL, the driver version). The server's operator, not KlinSQL, controls what it stores and logs. DNS and proxy settings on your computer may also be used to reach that server.

Remote connections encrypt traffic only if you enable SSL. When SSL is on, KlinSQL verifies the server certificate by default. You can supply a CA certificate file, or turn on the explicitly labelled insecure option that allows a self-signed or unverified certificate. SQLite works entirely with local files, unless you store those files in a synced or networked location.

## Downloads, email and public feedback

- **Downloads.** KlinSQL is downloaded from GitHub. GitHub processes technical information such as IP addresses under its own [Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). GitHub also shows the developer aggregate download counts.
- **Windows.** Your operating system may check downloaded files, for example through Windows SmartScreen, under Microsoft's own policies.
- **Email.** If you email KlinSQL, the developer keeps your email address and message to respond, handle permissions or privacy requests, and fix reported problems. Email is hosted by Proton Mail.
- **GitHub issues.** Issues are public. Do not include passwords, connection strings, database contents or personal information.
- **Outreach.** KlinSQL has contacted newsletter editors, reviewers, educators and training providers using contact details and professional information published by them, to suggest that they try or feature KlinSQL. The developer keeps their name or organization, contact address, the public source, the message sent and any response, only to manage that correspondence and avoid unwanted repeat contact. This correspondence is not sold or used for a subscription list. Recipients can ask to have their information deleted or to receive no further messages.

## Legal bases

Depending on where you live and which law applies, correspondence is handled because it is needed to respond to your request or provide support, because you consented, because the developer has a legitimate interest in responding to users and introducing KlinSQL, or to comply with legal obligations. You may object to promotional use of your information at any time.

## Retention

Emails and outreach records are kept only as long as needed for the purposes above and are deleted within 12 months after the last contact, unless a longer period is required by law or needed to resolve a dispute. A minimal record of an opt-out may be kept solely to make sure the person is not contacted again. Public GitHub posts can be removed on request, subject to GitHub's own retention and copies made by others.

## Service providers and international transfers

GitHub and Proton Mail process information for the developer and may store it outside Saudi Arabia, under their own terms. The developer does not otherwise share personal data unless required by law or with your permission.

## Your rights

Subject to applicable law, including the Saudi Personal Data Protection Law and, where they apply, the EU GDPR and UK GDPR, you can ask to know about, access, correct or delete the personal data the developer holds about you, withdraw consent, object to its use, or receive a copy of it. Email klinsql@proton.me. The developer will respond within the time required by applicable law, normally within 30 days. You may also complain to the Saudi Data and AI Authority (SDAIA) or to the data protection authority where you live.

KlinSQL cannot remotely access or delete data stored on your computer.

## Children

KlinSQL does not require users to create an account or provide personal information. Teachers and guardians should make sure that classroom use does not involve sending students' personal information to the developer.

## Changes

If KlinSQL changes how it handles data, this notice will be updated in the downloads repository before or when that change is released.
