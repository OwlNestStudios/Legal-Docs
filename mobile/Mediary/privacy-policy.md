# Mediary — Privacy Policy

**Last updated: November 29, 2026**

Mediary is a diary of what you watch, read, play and listen to, made by OwlNest Studios ("we", "us"). This policy explains what the app stores, where it goes, and how to delete it. Mediary has no ads, no advertising IDs and no analytics or crash-reporting tools of its own, and we never sell your data or share it for marketing.

Some of what's described here (movie and game search, sign-in and cloud backup) arrives with app updates. A part your version doesn't have collects nothing.

## What Mediary stores on your phone

Your diary is one data file on your phone:

- **Entries:** the title, type, year and creator of what you log, its source and the source's ID, a link to its page at the source (or the link you added it from), the cover's address and a colour sampled from it, totals such as episodes or pages, status, dates, your rating, your take, where you watched or read it, who with, tags and format, and your progress with its history.
- **Settings:** your app and reminder settings.

Covers are also cached on your phone (up to about 200 MB). Mediary doesn't ask for your name, contacts, location, photos or advertising ID.

## Looking things up

To find a title, Mediary has to ask the services that know about it. Only what the lookup needs is sent. Like any internet request, it also shows the receiving service your IP address.

**Straight from your phone:**

- The words you type in search (or as a title when you add something yourself), and the IDs of titles you pick, go to [TVmaze](https://www.tvmaze.com/site/privacy) (TV), [Open Library](https://archive.org/about/terms.php) (books), [AniList](https://anilist.co/terms) (anime and manga) and [Apple's iTunes Search](https://www.apple.com/legal/privacy/) (podcasts and audiobooks). The app may also ask these services for what's popular right now.
- Requests to Open Library carry a label naming the app, its version and our contact address, as Open Library asks. The label says nothing about you.
- Cover images load from each source's image servers (including [TMDB](https://www.themoviedb.org/privacy-policy)'s and IGDB's for movies and games).
- **A link you paste:** your phone opens that page and reads its title, cover and year. The site sees the request, as it would if you opened the link. Mediary keeps only those details and the link.

**Through our server:**

- Movie searches and popular movies go to [TMDB](https://www.themoviedb.org/privacy-policy). Game searches go to IGDB, a service of Twitch ([Twitch Privacy Notice](https://www.twitch.tv/p/legal/privacy-notice/)).
- If your phone can't read a pasted link (for example, the site refuses it), our server opens the page and sends back its title, cover address, description and year.

## Our server

Our server runs on Unity Cloud Code. It exists so that our keys for TMDB and IGDB are never inside the app.

**What it receives:** your search words or the pasted link, the app's version, and a sign-in token that shows the request comes from the app. The token carries your Unity player ID (see below).

**What it passes on:** TMDB and IGDB get your search words from our server, with our key, not your player ID. A site you linked to gets a request for that page from our server, without your player ID.

**What it keeps:**

- Answers are kept in memory for a short time so the same question isn't asked twice: searches and pasted links for about 10 minutes, popular movies for about an hour. They are stored by what was asked (the search words or the link), not by who asked.
- A count of recent requests per player ID, in memory, to limit abuse. It covers the last minute.
- Our own log lines record which function ran, whether it worked and how long it took, never your search words or link. Unity's logging may attach your player ID to a line, as part of running the server.

We don't keep a search history for you. Unity runs the server and may process technical data of its own, as described in its policy.

The server reads our own settings (limits and an off switch) from Unity Remote Config.

## Your account and backup

- **An anonymous player ID.** When Mediary first needs our server (for movie or game search, popular movies, which can load on the first screen, or a blocked link) or when you sign in, [Unity Authentication](https://unity.com/legal/privacy-policy) gives the app an anonymous player ID and an installation ID. This needs no name, email or sign-in, and your diary isn't uploaded because of it.
- **Signing in** is optional. You sign in with a Unity Player Account on Unity's sign-in page, which may offer Google. Unity receives the details needed to run the account, such as your email address. Mediary may read that email to show which account you're signed in with. It isn't put in your backup file, and our server isn't sent it. The sign-in keeps a token on your phone.
- **Cloud backup.** While you're signed in, Mediary uploads a compressed copy of your entries and settings to Unity Cloud Save, stored under your player account, and downloads it to restore your diary after a reinstall or on a new phone. It syncs when the app starts or comes back, shortly after you make changes, and when you ask it to.

Unity processes this data under the [Unity Privacy Policy](https://unity.com/legal/privacy-policy). Questions about Unity Player Accounts can also go to Unity at [unity-player-login-privacy@unity3d.com](mailto:unity-player-login-privacy@unity3d.com). Unity may also process basic technical data (such as your device type and app version) as part of running its services.

We can see the data held under your player in Unity's dashboard. We don't read your diary except when you ask us for help with it or when the law requires it.

Connections from the app to our server, to Unity and to the services above use HTTPS.

## Things that stay on your phone

- **Reminders** are notifications scheduled on your phone. Some include the title of something you logged. Mediary asks for the notification permission when you turn reminders on. Nothing about them is sent anywhere.
- **Export** writes a JSON or CSV file of your diary to the app's temporary storage and hands it to the app you pick, which then handles it under its own policy. The temporary file stays until your next export, or until the phone clears it or you uninstall.

## Your phone's own backups

Mediary turns off Android's automatic backup and device-to-device transfer, so your phone's system backup (such as Android backup to your Google account) does not include your diary. The only backup is the account backup described above, or a file you export yourself.

## Keeping and deleting your data

Your diary is kept for as long as you keep it. Nothing in it is deleted automatically.

- **Deleting an entry** hides it, but the entry, with everything in it, stays in the data file on your phone and, if you're signed in, in your cloud backup, so the deletion can sync. It goes when that data is deleted (below).
- **Uninstalling** Mediary removes the data from your phone. It doesn't delete your cloud backup or your Unity player.
- **Delete account and backup:** if your Mediary has **Delete account and backup** in Settings ▸ Account & sync, use it to delete your backup and your account.
- **Otherwise,** or if you can't use the app, see [Delete your account and data](delete-account.md).
- **Your Unity Player Account** (the sign-in itself) can be deleted at [player-account.unity.com/delete-account](https://player-account.unity.com/delete-account). Ask us for your backup too.

For data held by the other services above, see their policies.

## Your choices and rights

You can see and take your data with Export, change or delete entries in the app, and ask us about or ask us to delete what is held under your account. Depending on where you live, you may have more rights over your data; write to us and we'll help.

## Children

Mediary is not directed to children under 13, and we don't knowingly collect personal information from children under 13. In the European Economic Area and the United Kingdom the age is 16: a younger player needs a parent's consent. If we learn that we hold such data, we delete it. Parents can contact us at OwlNestStudios@gmail.com.

## Changes to this policy

If this policy changes, we'll update it here and change the "Last updated" date above. If the app ever collects anything new, this policy will say so first.

## Contact

Questions or requests about your data: OwlNestStudios@gmail.com

OwlNest Studios
