---
layout: default
title: "Privacy policy: SafeScribe"
description: SafeScribe turns speech into text on your device. Your audio and your texts are not sent to us.
lang: en
page_key: privacy
---
{% assign app = site.data.app %}{% assign ships = app.ships %}{% capture mail %}[{{ site.support_email }}](mailto:{{ site.support_email }}){% endcapture %}
# Privacy policy

<p class="page-meta">Last updated: 31 December 2026</p>

<div class="callout" markdown="1">
**In short:** your recordings and texts are made and kept on your device. We run no server that receives them. There is no account, no advertising and no usage tracking. If you buy SafeScribe Pro, Google Play handles the payment.
</div>

## What we receive

**From the app: nothing.** Your recordings, your texts, how you use the app and crash reports are not sent to us. We do not ask for your name, email address or phone number.

**We learn something about you in only two cases:** when you buy SafeScribe Pro, and when you write to us. Both are explained below.

## Where your recordings and texts are kept

They are kept in the app's private storage on your device. The app leaves them out of the automatic backups of iOS and Android. On iOS, the system's own encryption (Data Protection) also covers them.

The app keeps the audio so you can listen while you read. You can turn this off in **Settings → Keep audio**, or delete the audio of a single recording.
{% if ships.backup %}
**Backup is your choice.** It is off until you turn it on. The app then makes an encrypted copy and saves it in the place you pick. If you pick a cloud service, the encrypted copy is stored with that company and its privacy policy applies. We do not receive the copy or the key.
{% endif %}{% if ships.voice_id %}
**Recognising people by voice is your choice.** It is off until you turn it on. The app then keeps a voice print of the people you name, only on your device, and you can delete it with one tap. A voice print can count as biometric data, so get the person's permission first.
{% endif %}
## Deleting

You can delete a single recording, or everything with **Settings → Delete all data**. Removing the app deletes its data too. We hold no copy.
{% if ships.recently_deleted %}
A deleted recording first moves to **Recently deleted** and is removed for good after 30 days. You can remove it from there right away.
{% endif %}
## When the app uses the internet

Turning speech into text, telling speakers apart and translating all work without a connection. Your audio and texts are not sent in any of these cases:

- **Downloading AI models.** The app downloads the models it needs from GitHub and Hugging Face. As with any download, that company sees your IP address, and its own privacy policy applies.
- **Downloading a file from a link you paste.** The app fetches that one file from that address. The site sees the request and your IP address. We do not receive the address, and the app does not keep it.
- **Google Play.** On Android, the Play Store on your device checks for updates and handles purchases. Google's payment library, which every app selling through Google Play has to include, may send technical data about how it is working to Google. It does not contain your recordings or texts.

## If you buy SafeScribe Pro

Google Play takes the payment. We do not see your card or bank details. Google shows us an order record, such as the order number, product, date, amount, and the buyer's country or region. We use it to provide the purchase, answer refund requests and keep the accounts the law requires, and we keep it for as long as tax law requires. What Google does with your data is explained in the [Google Privacy Policy](https://policies.google.com/privacy).

## If you write to us

We receive what you write and your email address, and use them only to answer you. We keep the message only as long as that takes and delete it earlier if you ask. The mailbox is provided by Google (Gmail), so messages may be stored outside your country.

**Settings → Report a problem** opens an email draft. You choose what goes into it, and nothing is sent until you send it. The report contains no audio and no transcript.

## Your rights

Your recordings and texts are on your device, so you use your rights over them there: **Settings → Export everything** gives you a copy, **Correct text** lets you fix a text, and **Delete all data** erases it.

For an order record or a message you sent us, you can ask to see it, correct it, delete it, limit its use or object to it. Write to {{ mail }} and we will answer within one month. We may have to keep a record that the law requires.

Because your recordings and texts never reach us, our assessment is that we are not the data controller for them. We are the controller for the order records we use and for support messages. This is our own assessment, not legal advice, and it does not limit your rights.

If you are not satisfied, you can complain to your data protection authority: in the EEA your national authority, in the UK the Information Commissioner's Office, in Türkiye the Personal Data Protection Authority (KVKK).

## Who we are

SafeScribe is made by an independent developer in Türkiye. The seller's legal name and address are shown on the app's Google Play page. The app is for adults (18+) and is offered worldwide, including the EEA and the United Kingdom.

If this policy changes, the date at the top changes too.

Contact: {{ mail }}
