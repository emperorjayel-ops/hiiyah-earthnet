# HIIYAH Calling + Messaging — Build Report (2026-12-11)

Per Jay's direction of 2026-12-11: calling is **app-to-app only** (the
Messenger model) — no regular-phone-number/PSTN calling, no SIP trunk.
An earlier PSTN draft from the same day was removed in full before
anything was published; nothing from it shipped.

## What was built (index.html)

### Calling — app-to-app, and it rings
- The existing Calls / Call pages (Jitsi Meet over meet.jit.si, profile,
  room codes, invite links) are unchanged in approach.
- **Dial pad on the Calls page** (the 320 Steppers pattern): dial any
  code, press Voice Call or Video Call — both sides dial the same code
  and land in the same room.
- **Ringing:** when you enter a room to call someone, the Call page says
  "Ringing — you are in the room, waiting for them to pick up" and plays
  a ring tone (WebAudio) until a second participant joins, when it stops
  and the status changes to "They picked up — you are talking."
- **"No answer? Leave a message"** button on the Call page routes to the
  Messages page with the room code pre-filled as the recipient.

### Messages page (`#/messages`, in the top nav and footer)
For people on the app, addressed by their HIIYAH room code:
- **Text message** — write and send.
- **Voice message** — record in the page (MediaRecorder), play it back,
  send.
- **Video message** — record in the page with camera preview, watch it
  back, send.
- **Picture** — attach from the device, with preview.
- **Video file** and **any file** — attach and send.
- **Send** hands the actual message (recording / picture / video / file)
  to the device's share sheet (Web Share API with files) so the sender
  picks how it reaches the person, and keeps a copy in an **outbox on
  this device** (IndexedDB) with playback/view, Share again, Download,
  and Delete.

### What is NOT live yet — stated plainly (also stated on the page)
HIIYAH runs no message server, so a message does not land inside the
other person's HIIYAH by itself: delivery today rides the sender's
device share sheet, and the outbox is on-device. An in-app mailbox that
receives messages while you are away is a server step — the same kind of
named backend step as the Muse voice bridge. In-call text chat exists
inside Jitsi rooms while both people are on the call.

## Verification (headless Chromium, local server, fake mic/camera)
20/20 functional checks passed, zero app JS errors:
app loads; Calls page routes; dial pad builds a code (478) and backspace
works; pad Voice Call opens `#/call?room=hiiyah-478&mode=voice`; Call
page shows the room and the Leave-a-message button; the button routes to
`#/messages?to=hiiyah-478` with the To field pre-filled; voice recording
starts, stops, and produces a playable preview; Send puts the message
(text + voice recording) in the outbox addressed to the room; picture
attach registers and its message lands in the outbox with the picture
shown; outbox Delete works; Messages is in the nav; no Phone page and
no PSTN configuration remain anywhere in the app.

**Environment boundary:** this sandbox's browser cannot reach
meet.jit.si (egress proxy), so the Jitsi iframe does not mount here —
the app's fallback panel appears instead, with the direct room link,
exactly as designed. The embed construction itself was verified with
the genuine Jitsi external_api.js in the 2026-12-06 comms build (6/6).
**Needs two real devices to confirm:** two-party audio/video, the ring
tone stopping on pickup with a real second participant, and Web Share
with files on the Galaxy S9 (headless Chromium has no share sheet; the
no-share fallback path is what was exercised here).

Shared by OPS' Broker
