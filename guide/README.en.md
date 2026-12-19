[English](https://github.com/fayechi76-collab/Morning-Briefing-Releases/blob/main/guide/README.en.md)　·　[Deutsch](https://github.com/fayechi76-collab/Morning-Briefing-Releases/blob/main/guide/README.de.md)　·　[中文](https://github.com/fayechi76-collab/Morning-Briefing-Releases/blob/main/guide/README.zh.md)

# Morning Briefing

**Hear the weather, your schedule and important reminders before you reach for your phone.**

Set a time and let your Android phone or a connected Bluetooth speaker read out your day while you make breakfast. Find out whether to pack an umbrella, when your first meeting starts and what’s due tomorrow. You can also play the briefing on demand.

[Download the Android app · v0.4 test build](https://github.com/fayechi76-collab/Morning-Briefing-Releases/releases/download/v0.4/Morning-0.4.apk)

## What might you hear?

> Good morning. It’s Monday. In London, temperatures will range from 4 to 12 degrees Celsius. Take an umbrella. You have a medical statistics class at nine and a project meeting at two this afternoon. Your assignment is due tomorrow. Check your university messages for anything that needs a reply.

This example uses fictional events. What you hear depends on your city and the features you enable.

- **Weather.** Choose a city to hear temperatures, precipitation and clothing suggestions. No GPS permission or travel tracking. Official weather warnings are available only in Austria.
- **Calendar.** Hear events in order from visible calendars in Android’s calendar store, including synced Google and other calendars. Keywords in event titles flag possible deadlines today and tomorrow.
- **Email follow-up.** Add dated tasks for work, job applications, school or family. Optional keyword matching flags recruitment, university and other important notifications from the Gmail app. It doesn’t read email text aloud and may miss messages without notifications.
- **Languages.** Choose English, German, Mandarin, Mandarin with German, or Mandarin with English. Mixed modes use the second voice for Latin-script passages. Personal event titles and tasks are not translated.

## First use

1. Install the APK on Android 13 or later. Install an offline English voice in your phone’s speech settings.
2. Version 0.4 starts in Chinese. Tap **界面语言 / Sprache / Language**, choose **English**, then set **Speech language** to **English**. This changes the default Mandarin–German narration.
3. Choose your city and audio output. Try **Preview** and **Play today’s briefing** before enabling calendar or email reminders. Start with a fixed time and choose weekdays or weekends.

**Check who can hear your briefing.** If Bluetooth disconnects, the phone speaker may play private events. Experimental alarm following schedules playback three minutes after the expected alarm time. It cannot detect dismissal or snooze.

## Privacy and test status

No always-on computer is needed. Weather queries use the selected city’s center. Online searches send the place name only after confirmation. The phone’s optional speech recognizer may go online. Android notification access is broad, but the app classifies only Gmail notifications locally. Daily GitHub update checks can be disabled. This test build has not yet been verified on a physical Android device.
