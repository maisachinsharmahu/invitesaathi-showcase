<p align="center">
  <a href="https://invitesaathi.com"><img src="screenshots/logo.png" width="110" alt="Invitesaathi logo" /></a>
</p>

<h1 align="center">Invitesaathi</h1>

<p align="center"><b>One wedding. A personal invite for every family.</b><br/>
<a href="https://invitesaathi.com">Wedding invitation websites for Indian weddings</a>, with RSVP for every function, made in India.</p>

<p align="center">
  <a href="https://invitesaathi.com"><img src="https://img.shields.io/badge/Live-invitesaathi.com-8C1537?style=for-the-badge" alt="Live website" /></a>
  <a href="https://invitesaathi.com/designs"><img src="https://img.shields.io/badge/Designs-175-E8336D?style=for-the-badge" alt="175 designs" /></a>
  <a href="https://claude.ai/directory/invitesaathi"><img src="https://img.shields.io/badge/Listed-Claude_directory-D97757?style=for-the-badge" alt="In the Claude directory" /></a>
  <a href="https://invitesaathi.com/connect"><img src="https://img.shields.io/badge/Works_with-Claude_%26_ChatGPT-1F1F1F?style=for-the-badge" alt="Works with Claude and ChatGPT" /></a>
</p>

> **Showcase repository: screenshots and product overview only. The source code is closed.**

![Invitesaathi home page](screenshots/home.jpg)

## Why it exists

An Indian wedding is not one event with one guest list. Nani comes for everything. Office friends come for the reception. One uncle is invited to the haldi and nothing else. A single PDF card sent to everyone cannot handle that.

Invitesaathi turns the card into a small website. It opens with its own moment on the phone, shows each family only their functions, and collects their reply. No app to install.

## Features

| | |
|---|---|
| **Invites with an opening moment** | Doors swing open, envelopes unseal, a wedding "call" rings. 175 designs in the [design gallery](https://invitesaathi.com/designs), opening one by one |
| **Live editor** | Type names, dates and venues and watch the invite change. Tap text on the invite to edit it |
| **A personal link per family** | Each family is greeted by name and sees only the functions they are invited to |
| **RSVP per function** | Yes, no or maybe, with headcount and food choice |
| **Who opened, who replied** | Replace any link that travels too far |
| **Bride side and groom side** | Two websites for one wedding, one shared guest book |
| **Family can help** | Invite people to manage the wedding with you |
| **Your photos and music** | Make it sound and look like your story |
| **Wishes wall and QR card** | Blessings in one place, and a QR for the printed card |
| **Free to try** | Build and preview for free. [One-time pricing](https://invitesaathi.com/pricing), no yearly fee |

## Screenshots

### The editor
![Editing a wedding invitation with a live preview](screenshots/editor.jpg)

### On the phone
<table>
<tr>
<td width="33%"><img src="screenshots/phone-invite.jpg" alt="A wedding invitation that rings like a phone call" /><br/><sub>The invite a guest opens</sub></td>
<td width="33%"><img src="screenshots/phone-editor.jpg" alt="Editing the invitation on a phone" /><br/><sub>Editing on a phone</sub></td>
<td width="33%"><img src="screenshots/phone-home.jpg" alt="Invitesaathi on mobile" /><br/><sub>Home on mobile</sub></td>
</tr>
</table>

### Gallery, WhatsApp sharing and pricing
<table>
<tr>
<td width="33%"><img src="screenshots/designs.jpg" alt="Wedding invitation website designs" /><br/><sub><a href="https://invitesaathi.com/designs">Designs</a></sub></td>
<td width="33%"><img src="screenshots/whatsapp.jpg" alt="WhatsApp wedding invitation with a link per family" /><br/><sub><a href="https://invitesaathi.com/whatsapp-wedding-invitation">WhatsApp wedding invitation</a></sub></td>
<td width="33%"><img src="screenshots/pricing.jpg" alt="Wedding invitation website price" /><br/><sub><a href="https://invitesaathi.com/pricing">Price</a></sub></td>
</tr>
</table>

## Make an invite by just asking

Invitesaathi is an [AI wedding invitation maker](https://invitesaathi.com/ai-wedding-invitation-maker) you can use from inside Claude or ChatGPT:

> *"Make a wedding invite for Priya and Rahul on 14 February 2027 at Jaipur."*

You get a link to a filled invitation. Check it, change anything, and publish only when you are happy.

Find it in the [Claude directory](https://claude.ai/directory/invitesaathi), or follow the [setup for Claude, ChatGPT and coding tools](https://invitesaathi.com/connect). There are also [wedding invitation prompts to copy](https://invitesaathi.com/wedding-invitation-prompts). The connector address is `https://invitesaathi.com/mcp`.

![Using Invitesaathi from Claude and ChatGPT](screenshots/assistant.jpg)

## The big picture

```mermaid
flowchart LR
    C([Couple]) -->|picks and edits| E[Live editor]
    A([Claude or ChatGPT]) -->|filled draft| E
    E -->|goes live| W[(Wedding website)]
    W --> L1[Link for Nani: every function]
    W --> L2[Link for office: reception]
    W --> L3[Link for uncle: haldi]
    L1 & L2 & L3 -->|RSVP and wishes| D[Couple's guest list]
```

```mermaid
journey
    title From idea to replies
    section Create
      Pick a design: 5: Couple
      Add names, dates, venues: 4: Couple
    section Share
      Publish: 5: Couple
      Send each family their link: 5: Couple
    section Celebrate
      Open on the phone: 5: Guests
      Reply per function: 4: Guests
```

## Also free to use

The [free wedding invitation website](https://invitesaathi.com/free-wedding-invitation-website) page shows what you get without paying, and [categories](https://invitesaathi.com/categories) lets you browse by style. For WhatsApp text, copy from these [Indian wedding invitation messages](https://github.com/maisachinsharmahu/indian-wedding-invitation-messages).

## About

Built by [Sachin Sharma](https://github.com/maisachinsharmahu). This repository shares what the product does. The implementation lives in a private repository.

**All rights reserved.** The name, designs, screenshots and application are proprietary.

<p align="center"><a href="https://invitesaathi.com"><b>Make your wedding invitation on invitesaathi.com</b></a></p>
