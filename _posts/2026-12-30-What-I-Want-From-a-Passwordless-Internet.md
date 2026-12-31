---
title: "What I Want From a Passwordless Internet"
date: 2026-12-30 12:00:00 -0500
tags:
  - passkeys
  - webauthn
  - privacy
categories:
  - Security
  - Authentication
---

I think the first time a forum should ask me for my email address is when I check this box.

> ☐ Email me when someone replies to this thread.

Up until that point, what are you planning on emailing me?

Technically, a website can email me a link every time I want to log in and call it passwordless. I still have to go through my inbox to get into a completely unrelated website.

I'd like to be able to create an account on most websites and use it for years without ever giving them my email address.

## Signing up with a passkey

A while back, I wrote about [getting a Cisco Catalyst 2960G to boot](https://cfinigan.com/posts/Reviving-a-Cisco-Catalyst-2960G/) with a heat gun I picked up at Walmart. A few forum posts helped me narrow the issue down to a RAM chip.

Say I want to go back to one of those threads and post a picture of the chip so the next guy knows which one I'm talking about.

I'd like to pick a username, hit **Create a passkey**, approve it with Face ID and post my picture.

If I come back six months later to edit that post, the forum needs to know I'm the same guy who posted the picture. How much information does it actually take to do that?

## What gets sent back to the website?

When I create a [passkey](https://fidoalliance.org/passkeys/), my device generates a pair of keys for that site. The forum saves the public key with my account.

When I sign back in, the forum sends my browser a fresh, random challenge. I approve the request with Face ID, and my device uses the private key to [sign a response](https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API/Attestation_and_Assertion) tied to that challenge.

The forum can verify the signature using the public key it already has. My private key and my Face ID data never get sent to the forum.

What's really cool is I can forget my username, too. With a [discoverable credential](https://web.dev/articles/webauthn-discoverable-credentials), my browser can show me the accounts I have a passkey for on that site. I pick one, and the forum can look up my account using the credential ID.

The forum could still make me verify an email address before it lets me create that passkey. That's the part I'd like to see change.

## Why I care about the email field

I could sign up for ten forums with ten different usernames and ten unique passwords, then turn around and use the same email address on every one of them.

If two of those databases ever get leaked, figuring out which accounts belong to the same person could be as simple as matching the email addresses.

I get why a forum admin might verify email addresses to slow down spam. A passkey can tell you I'm the same guy who posted yesterday. It can't tell you whether I'm about to post 300 ads for cheap sunglasses.

I still think every piece of personal information a company decides to store is a liability.

I might spend five minutes on a website and forget it exists. Ten years later, is my email address still sitting in their database?

## What if I lose my phone?

I work in networking, so naturally my next question is whether I just made my phone a single point of failure.

Let me [register a second passkey](https://developers.google.com/identity/passkeys/ux/user-journeys) on a hardware security key I can leave at home. If losing access to all my passkeys would lock me out for good, tell me that while I'm setting up the account.

I'm fine with offering email recovery, too. Just give it its own checkbox. **Email me when someone replies** and **Let me reset my account through this email address** are two very different permissions.

The funny thing is, I'd probably check the first box. If somebody figures out how to get that 2960G to boot without a heat gun, I'd love to hear about it.

I just want to be able to uncheck it, remove my email address and still log in tomorrow.
