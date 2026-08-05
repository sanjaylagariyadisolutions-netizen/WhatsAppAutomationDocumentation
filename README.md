# Team Inbox — module guide

> **[← Back to the main product guide](PRODUCT_GUIDE.md)** ·
> Industry mapping lives in [Industries and use cases](PRODUCT_GUIDE.md#industries-and-use-cases).

---

## What it is

A **shared WhatsApp workspace for a whole company**. One official WhatsApp
Business number, one screen, and as many agents as the business employs — all
answering the same stream of customer conversations without passing a phone
around or sharing a login.

It is the module a business lives in all day. Everything else either *feeds* the
inbox (campaigns, automations, commerce, integrations) or *reports on* it
(analytics). If a prospect adopts only one part of the platform, it is this one.

**The three problems it removes on day one:**

- **The personal-phone problem** — conversations sit on one salesperson's private
  phone. Nobody else sees them, and nothing survives that person leaving.
- **The "who's handling this?" problem** — several people reply to the same
  customer, or nobody does, because there is no ownership and no status.
- **The invisible-work problem** — management can't see how many chats came in,
  how fast they were answered, or which were dropped.

**On screen**, left to right: the **channels and filters sidebar**, the
**conversation list**, the open **conversation** (with its own header, tabs,
thread and composer), and the **contact panel**. A floating **call card** appears
over the top when a call is live, so calls never take over the screen. On a phone
the columns stack.

---

## Contents

Each section below is named after what a prospect actually sees on screen, so the
guide can be read alongside a live demo.

| # | On screen | Covers |
| --- | --- | --- |
| 1 | [Sidebar and conversation list](#1-sidebar-and-conversation-list) | Finding the right conversation |
| 2 | [Messaging window](#2-messaging-window) | WhatsApp's 24-hour rule |
| 3 | [Messages tab](#3-messages-tab) | Reading a conversation |
| 4 | [Composer](#4-composer) | Replying and sending |
| 5 | [Chat header](#5-chat-header) | Assignee, teams and status |
| 6 | [Contact panel](#6-contact-panel) | The customer record beside the chat |
| 7 | [Conversation Summary, AI agent and Knowledge Base](#7-conversation-summary-ai-agent-and-knowledge-base) | AI in the inbox |
| 8 | [WhatsApp Calls channel](#8-whatsapp-calls-channel) | Voice calls on the business number |
| 9 | [Inbox Automations tab](#9-inbox-automations-tab) | Bots, rules and handover |
| 10 | [New chat, notifications, shortcuts and settings](#10-new-chat-notifications-shortcuts-and-settings) | The rest of the Team Inbox |
| 11 | [What this unlocks](#11-what-this-unlocks) | Business outcomes, by industry |
| 12 | [Related modules](#12-related-modules) | Where this connects |

---

## 1. Sidebar and conversation list

*Finding the right conversation*

**[↑ Contents](#contents)**

The inbox can hold every conversation the business has ever had, so the left side
of the screen exists to cut that to what an agent should look at now. Agents can
filter by **channel** (chats or calls), by **who owns the chat** (mine,
unassigned, all), by **workflow status** (open, pending, solved, unread), by
**WhatsApp's reply window**, and by a few extras such as favourites, recent
activity and blocked contacts. The filters stack, and there's a live search by
name or number.

Each row in the list is built to make triage possible without opening anything:
contact name, who owns it (an agent's name, or **Bot** when an automation is
handling it), a preview of the last message, an unread count, a colour-coded
status badge, and a countdown showing how long is left to reply freely. System
events show up in the preview line too — *"Assigned to Priya"*, *"Missed call"*,
*"Status set to solved"* — so the queue tells the story before you click.

Older conversations load automatically as you scroll, and filters reset to a
clean default when the inbox is opened fresh, so an agent never inherits
yesterday's filter and quietly misses half their queue.

---

## 2. Messaging window

*WhatsApp's 24-hour rule — a filter in the sidebar, a countdown on every chat*

**[↑ Contents](#contents)**

This is WhatsApp's rule, not the product's, and it's the single most
misunderstood thing in the category — worth knowing cold.

**The rule:** when a customer messages a business, WhatsApp opens a **24-hour
window**. Inside it, the business can reply with anything. Once 24 hours pass
with no new message from the customer, the business can only reach them with a
**pre-approved template message**, which is paid. Any reply from the customer
opens a fresh 24 hours. A WhatsApp *call* opens the window too.

**Three states, and what each allows:**

| State | Meaning | You can send |
| --- | --- | --- |
| **Replyable** | Customer messaged within 24 hours | Anything |
| **Expired** | They messaged, but over 24 hours ago | Templates only |
| **No reply** | They have never replied — you messaged first | Templates only |

That last state catches businesses out constantly. An imported contact, or one
reached by a campaign, has *never* opened a window.

**How the inbox handles it:** a live countdown on the row and in the chat header;
and when the window is closed the message box is **physically replaced** by an
explanation and a single *Send Template* button. It is not possible to
accidentally send a free-form message into a closed window. The wording differs
by reason — "the window has closed" versus "waiting for their first reply" —
because the fix differs.

Worth stating plainly in a demo: **the workflow status and the messaging window
are two separate things.** A solved chat can still be replyable; an open chat can
be expired. The product keeps them on separate controls for exactly this reason.

---

## 3. Messages tab

*Reading a conversation*

**[↑ Contents](#contents)**

**Every message type WhatsApp supports renders properly** — text with WhatsApp
formatting, photos, videos, documents, voice notes with a real inline player,
stickers, locations, shared contact cards, interactive list and button messages,
product and catalog cards, template messages as the customer saw them, and
multi-image albums grouped into one bubble.

**The thread is also an audit trail.** Alongside real messages it records call
cards with duration, call-permission outcomes, assignment changes and status
changes — so you can see who took the chat, when it was solved, and who called.

**Automated and human replies are colour-coded differently.** A chatbot, AI or
template reply is visually distinct from a message a teammate typed by hand, so a
manager can tell at a glance what the machines handled and what the people did.
Outgoing messages carry delivery ticks (sent / delivered / read), and a failed
message offers a one-click retry.

Beyond that, the thread supports the interactions people expect from WhatsApp:
**reactions**, **quoted replies** that jump to the original, **pinning** any
message type for a chosen duration, and a full-screen **media viewer** with zoom,
download and navigation through every image in the chat. Right-clicking any
message gives copy, reply, pin, mark-as-unread and *Add to Knowledge Base*.

Two details that matter in practice: opening a chat with unread messages puts a
separator where you left off and **scrolls you to the first unread message**
rather than the bottom; and the whole conversation can be **downloaded** for
disputes or compliance requests.

---

## 4. Composer

*The message box at the bottom of a chat — replying and sending*

**[↑ Contents](#contents)**

The composer groups its actions by intent — write it yourself, pull in saved
content, or hand it to AI.

**Write it yourself.** Text with an emoji picker, **media attachments** (images,
video, documents, audio and stickers, several files at once with captions and
clear size/type errors), and **voice notes** recorded directly in the composer.

**Pull in saved content.**

- **Quick replies** — type `/` and a filtered picker opens; arrow keys navigate,
  Enter inserts, Ctrl+Enter inserts and sends. This is the biggest single speed
  lever for a support team: the ten answers they type forty times a day become
  two keystrokes.
- **Templates** — a searchable picker of every approved WhatsApp template.
  Templates with variables prompt for each value before sending. This is also the
  only send path offered when the 24-hour window is closed.
- **Knowledge Base answers** — see
  [Conversation Summary, AI agent and Knowledge Base](#7-conversation-summary-ai-agent-and-knowledge-base).

**Hand it to AI.** Trigger a chatbot flow, start the AI agent, or ask AI to
**draft a reply into the box** for the agent to review and send. There's also
AI image generation from a text description, inside the media dialog.

**When you can't send freely** the composer explains why and offers the fix in one
click — send a template (window closed), reopen the chat (solved), or unblock the
contact (blocked).

Optionally, customers can see a **real WhatsApp typing indicator** while an agent
types, and outgoing messages can be **prefixed with the agent's name** so the
customer knows who they're talking to. Both are per-agent settings.

---

## 5. Chat header

*Assignee, teams, status and routing — who owns the conversation*

**[↑ Contents](#contents)**

**An individual owns the chat.** Conversations are assigned to a user (or to the
Bot, which is the default for new chats, or left unassigned). The list row shows
the owner by name, and every assignment change is written into the thread as a
permanent record.

**A team owns it too.** Separately from the individual, a conversation belongs to
one or more teams — Sales, Support, Billing, a region, a branch. Two rules keep
this reliable: a conversation always belongs to **at least one team**, and there
is always **exactly one default team** that unrouted conversations land in, so
nothing falls into a gap. Administrators are members of every team automatically.

**Status drives the workflow.** Open, Pending, Solved — set from the header, from
the keyboard, or automatically by a rule, and recorded in the thread. Solved chats
show a reopen prompt, and reopening does not affect the messaging window.

**Routing is configurable, and chats and calls follow the same logic** — so a
customer doesn't get one agent by chat and a different one by phone. Routing can
keep the **contact owner and the chat assignee in sync**, so whoever owns the
customer relationship keeps getting their conversations; round-robin distribution
is available inside chatbot flows.

Agents can also heart a chat into a private **favourites** shortlist.

---

## 6. Contact panel

*Contact Info, Sales Attributes, Contact Attributes, Tags and Notes*

**[↑ Contents](#contents)**

This is where a WhatsApp inbox stops being a chat app and starts being a CRM.
Beside the conversation sits the customer's record: **profile details**, **custom
attributes**, **tags** and **private internal notes** the customer never sees —
all editable mid-conversation.

The part worth demoing is the **sales fields**. Alongside a "sales user" (which
member of staff owns the customer), the panel renders a dropdown for every custom
attribute an administrator has defined with options — a *Lead Stage* with your own
stages, a *Budget band*, a *Preferred branch*. **The fields are the customer's
own, not ours**: a real-estate agency, a hospital and a driving school each see a
different set.

Two knock-on effects to lead with:

- **The CRM fills itself.** Tags and attributes are captured by the agent already
  talking to the customer — the only moment that data is ever accurate — and then
  drive segments, campaigns and automations downstream.
- **Notes are the handover mechanism.** *"Wants delivery after the 15th, don't
  call before 10am"* survives shift changes and staff turnover.

---

## 7. Conversation Summary, AI agent and Knowledge Base

*AI in the inbox — a tab, a header badge and a composer action*

**[↑ Contents](#contents)**

AI appears at **three levels of autonomy**, which is how it should be pitched —
the buyer chooses how much control to give up.

1. **AI Summary — read faster.** A one-click recap of a whole conversation with
   an overview, a **sentiment** reading (positive / neutral / negative), key
   points and action items. A supervisor picking up a 200-message thread, or an
   agent inheriting a chat at shift change, reads this instead of the transcript.
   Sentiment is the tell for which chats need a manager.
2. **Suggest a reply — write faster, human sends.** Drafts into the composer.
   Nothing reaches the customer unreviewed.
3. **AI agent — it answers on its own.** Grounded in your knowledge base, so it
   answers from your documented material rather than inventing things. Started by
   an agent or automatically by a rule. While it runs, the header shows an **AI
   agent** badge and **one click takes the conversation back** — the human
   takeover is always visible and always one control away. That reassurance is
   what buyers who've been burned by chatbots are actually buying.

**The Knowledge Base** is both an answer library for agents and the ground truth
the AI answers from. Businesses can keep several knowledge bases with folders,
save entries **straight out of a real chat** (one message or several at once),
search and edit them in a manager, and pull an entry into a reply from the
composer.

The workflow that creates is the selling point: **your best agent's real answers
become the library, and the library becomes the AI.** Nobody has to sit down and
write documentation from scratch.

---

## 8. WhatsApp Calls channel

*Voice calls on the business number, plus the Call records tab*

**[↑ Contents](#contents)**

Voice calls **on the same business number the chats run on**, inside the same
screen — not a phone system bolted on the side.

Agents can **receive** customer calls and **place** calls from a chat in one
click. WhatsApp requires consent before a business calls a customer, so the
product sends a **permission request** in your chosen language and records the
outcome in the thread. Calls appear as a **floating card** that can be dragged and
minimised, so an agent keeps reading the conversation while talking, with normal
mute / speaker / hang-up controls and honest connection states. **Multiple calls
are handled at once** — an active call plus a waiting queue — rather than the
second caller being dropped.

There's a dedicated **calls channel** with its own list and all / missed /
incoming tabs, **per-contact call records** with timelines and durations, and
calling analytics in the Analytics module.

**Two details that make it work in a real team:**

- **The phone rings one person.** An incoming call rings the agent assigned to
  that chat. Calls on unassigned or bot-handled chats ring a **designated
  administrator** (configurable), falling back to alerting everyone if nobody's
  online. Answering never reassigns the conversation.
- **Incoming calls are free**, outgoing are charged at a low rate, and a call
  **opens the 24-hour messaging window** — so calling is also a way to reopen a
  conversation.

Calling is off by default and enabled in settings.

---

## 9. Inbox Automations tab

*Bots, rules and handover between machine and human*

**[↑ Contents](#contents)**

The inbox is where automation becomes visible rather than a separate world.

New chats **default to the Bot**, and the list shows "Bot" as the owner while an
automation holds a chat — so a supervisor can see the automated-versus-human split
instantly. Any agent can **hand a live conversation to a chatbot** from the
composer, and can **take any chat back** from a bot or the AI agent at any moment.
Automated and manual replies are colour-coded in the thread, so nobody has to
guess what a machine told the customer.

Rules act on inbox events — status changes, assignment, tagging, auto-follow-up on
silent customers, lead qualification — and each conversation has a tab that links
straight into building them, with starter templates. **Working hours** govern
automated behaviour, so the bot's out-of-hours reply and the team's real
availability agree.

---

## 10. New chat, notifications, shortcuts and settings

*The rest of the Team Inbox*

**[↑ Contents](#contents)**

**Starting a conversation.** Agents can start a chat from the inbox or from the
Contacts module. Because the customer hasn't written first, the new chat correctly
opens in the *template only* state — the product enforces WhatsApp's rule rather
than letting an agent send something that would be rejected.

**Empty states do real work.** With no number connected, the inbox explains how to
connect one. Connected but empty, it offers the business's own **wa.me chat link
and QR code** — shareable, printable, put on a shopfront or an ad — plus routes to
a first conversation. With nothing open, it shows a live console: *"7 chats are
waiting on a reply"*, tiles for unread / past-24-hours / all chats, and a preview
queue. That last screen is a supervisor dashboard hiding inside the inbox.

**Staying on top.** Messages, status changes and assignments update live for
everyone without refreshing. There's an unread badge on the navigation, a
notification bell, **browser push notifications** for when the tab isn't focused,
and a full notifications page with filtering and bulk actions.

**Speed.** A complete keyboard shortcut set covering status changes, assignment,
notes, templates, new chat, search and moving between chats — with a help dialog
on Ctrl/Cmd+K. For a high-volume desk this is a throughput feature, not a nicety.

**Safety.** Contacts can be blocked as spam, with a clear banner, a one-click
unblock and a dedicated blocked-chats filter so they stay reviewable rather than
invisible. Customer phone numbers can be **masked** from agents where a business
needs that.

**On a phone.** Fully usable, not merely shrunk — the panels become stacked views
with back navigation, the list becomes cards, filters become a drawer, and
controls that don't fit collapse into menus rather than disappearing. Field sales,
delivery staff and clinic front desks are realistically covered.

**Settings.** Per-agent toggles for showing the agent's name and the typing
indicator; calling on/off with its permission language and call-routing
administrator. Teams, users and roles, working hours, routing, quick replies, and
the tags and attributes that populate the sales fields all live in Settings too.

---

## 11. What this unlocks

**[↑ Contents](#contents)**

**One business number, many people, nothing lost.** Conversations become a company
asset instead of an employee's private phone; when someone leaves, the history
stays.
→ [Real estate](PRODUCT_GUIDE.md#real-estate) ·
[Professional services and agencies](PRODUCT_GUIDE.md#professional-services-and-agencies) ·
[Automotive](PRODUCT_GUIDE.md#automotive)

**Measurably faster first response.** Ownership, status, unread counts, the
"waiting on you" queue, quick replies and keyboard triage all attack the same
number — how long a customer waits.
→ [Healthcare and clinics](PRODUCT_GUIDE.md#healthcare-and-clinics) ·
[Travel and hospitality](PRODUCT_GUIDE.md#travel-and-hospitality) ·
[Retail and D2C e-commerce](PRODUCT_GUIDE.md#retail-and-d2c-e-commerce)

**No dropped conversations.** Status workflow, an unassigned queue, a default
team, mark-as-unread and follow-up rules mean a chat has to be actively closed
rather than silently forgotten.
→ [Banking, insurance and financial services](PRODUCT_GUIDE.md#banking-insurance-and-financial-services) ·
[Education and coaching](PRODUCT_GUIDE.md#education-and-coaching)

**Automation you can watch and interrupt.** Bots and AI handle the volume; the
split is visible in the thread and takeover is one click.
→ [Retail and D2C e-commerce](PRODUCT_GUIDE.md#retail-and-d2c-e-commerce) ·
[Logistics and delivery](PRODUCT_GUIDE.md#logistics-and-delivery) ·
[SaaS and technology](PRODUCT_GUIDE.md#saas-and-technology)

**A CRM that fills itself.** Tags and attributes captured mid-conversation, then
spent on segments, campaigns and automations.
→ [Real estate](PRODUCT_GUIDE.md#real-estate) ·
[Automotive](PRODUCT_GUIDE.md#automotive) ·
[Education and coaching](PRODUCT_GUIDE.md#education-and-coaching)

**Calls and chats on one number, one routing rule.** The customer gets the same
person whether they type or call, and every call is logged against the contact.
→ [Healthcare and clinics](PRODUCT_GUIDE.md#healthcare-and-clinics) ·
[Real estate](PRODUCT_GUIDE.md#real-estate) ·
[Travel and hospitality](PRODUCT_GUIDE.md#travel-and-hospitality)

**Institutional knowledge that compounds.** Good answers get saved from real
chats, reused by every agent, and become the material the AI answers from.
→ [SaaS and technology](PRODUCT_GUIDE.md#saas-and-technology) ·
[Banking, insurance and financial services](PRODUCT_GUIDE.md#banking-insurance-and-financial-services)

**Accountability by default.** Assignment, status and call events are written into
the thread, chats can be exported, notes stay private, numbers can be masked.
→ [Banking, insurance and financial services](PRODUCT_GUIDE.md#banking-insurance-and-financial-services) ·
[Healthcare and clinics](PRODUCT_GUIDE.md#healthcare-and-clinics)

---

## 12. Related modules

**[↑ Contents](#contents)**

| Module | How it connects |
| --- | --- |
| **[Contacts](PRODUCT_GUIDE.md#contacts)** | The customer record behind every chat — attributes, tags and segments edited in the inbox live here |
| **[Campaigns and templates](PRODUCT_GUIDE.md#campaigns-and-templates)** | Templates sent from the composer; campaigns create the chats that arrive |
| **[Automations](PRODUCT_GUIDE.md#automations)** | Rules, chatbots, sequences, the AI agent and working hours all act on inbox conversations |
| **[Commerce](PRODUCT_GUIDE.md#commerce)** | Product and catalog messages appear in the thread; orders and carts generate conversations |
| **[Analytics](PRODUCT_GUIDE.md#analytics)** | Inbox performance and WhatsApp calling reporting |
| **[Team and access](PRODUCT_GUIDE.md#team-and-access)** | Users, roles and teams decide who sees and owns which conversations |
| **[Settings and channel setup](PRODUCT_GUIDE.md#settings-and-channel-setup)** | Connecting the number, inbox behaviour, working hours, quick replies |

---

**[← Back to the main product guide](PRODUCT_GUIDE.md)** ·
**[↑ Contents](#contents)**
