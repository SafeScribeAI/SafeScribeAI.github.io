---
layout: default
title: "Support: SafeScribe"
description: Get help with SafeScribe, and answers to common questions.
lang: en
page_key: support
---
{% assign app = site.data.app %}{% assign ships = app.ships %}{% capture mail %}[{{ site.support_email }}](mailto:{{ site.support_email }}){% endcapture %}
# Support

<div class="callout" markdown="1">
**Write to us:** {{ mail }}

English or Turkish is fine. Tell us what you did, what happened, and whether it happens every time. **Settings → Report a problem** in the app prepares an email with your app version; it contains no audio and no transcript.
</div>

## Buying and paying

### What is free?

Your first {{ app.free_recordings }} recordings, with every feature. After that, recordings of up to {{ app.free_minutes }} minute stay free. For longer ones you buy SafeScribe Pro once. There is no subscription.

### I bought Pro, but the app does not show it.

Check that the Play Store is signed in with the account you bought it with, then restore the purchase in the app. If that does not help, send us your order number. It starts with GPA and is in the email from Google Play.

### How do I get a refund?

Within 48 hours, use the [Google Play refund page](https://support.google.com/googleplay/answer/15574897). After that, write to us with your order number.

## Using the app

### Is my audio sent anywhere?

No. The work happens on your device. Once the AI models are downloaded, you can switch on airplane mode and try it.

### Why does it download something first?

The app needs AI models to understand speech. It shows the size before it starts, and the models stay on your device. Use Wi-Fi if you can.

### The download stopped.

Open **Settings → AI models** and start it again. It continues where it left off. If it keeps failing, check your free space.

### The text has mistakes.

Put the device closer to the speaker, avoid background noise, and try not to talk at the same time. Choosing the spoken language yourself also helps. You can fix the text in the app with **Correct text**.

### Which languages can it write?

Turkish, English, German, French, Spanish and many more. The app shows the full list.

### How do I move to a new phone?

{% if ships.backup %}Make a backup in **Settings** on the old phone and restore it on the new one.{% else %}Your recordings are not in the phone's automatic backup. On the old phone, use **Settings → Export everything** and keep the files. They open as normal text and audio files; the app cannot load them back as recordings.{% endif %} Your purchase moves with your Google account.

### How do I delete my data?

Delete a single recording from the list, or everything with **Settings → Delete all data**. {% if ships.recently_deleted %}Deleted recordings stay in **Recently deleted** for 30 days unless you remove them there.{% else %}This cannot be undone.{% endif %}
