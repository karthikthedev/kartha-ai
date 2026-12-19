# Product

What Kartha is for, who uses it, and how it behaves. Technical detail is in [ARCHITECTURE.md](ARCHITECTURE.md); what is
built, mocked or planned is in the [README](../README.md#implementation-status) and [ROADMAP.md](../ROADMAP.md).

## The problem

Small Indian clinics take most bookings over the phone. The person at the front desk is also checking patients in, so
calls go unanswered, and patients without a smartphone, data or comfort in English can't use an app. A phone booking
also has to respect each doctor's hours, holidays and daily token limit, and must never give two patients the same slot.

## Users and what they need

| User | Needs | Where in Kartha |
| --- | --- | --- |
| **Patient** (any phone) | Book a doctor's next token without an app, in English, Kannada or Hindi, and know it worked | Phone keypad menu, then a confirmation SMS if the clinic has switched it on |
| **Clinic owner / front desk** | See and change the schedule, add walk-in and phone bookings, block holidays and leave, confirm or cancel, know whether a patient was texted | Clinic dashboard (`/app`) |
| **Kartha operator** | Set up a clinic (number, reception line, booking limits), invite its owner, switch features on per clinic, help with account recovery | Operator dashboard (`/admin`) and a few CLI scripts |
| **Website visitor** | Ask a clinic a question outside phone hours and leave an enquiry | Chat receptionist (`/chat`) |

## The caller's experience

Calls are answered by a fixed keypad menu, not by an AI. A simulated call (`npm run call:sim`) shows it end to end:

1. **Language.** "For English, press 1", then the same in Kannada (2) and Hindi (3).
2. **Doctor.** Each active doctor has a key (1, 2, …); **9** goes to the clinic's reception.
3. **Token.** The caller hears the doctor's next free token with its day and time. **1** books it, **2** offers the next
   token, **3** picks a different doctor, **9** goes to the reception.
4. **Confirmation.** The token is booked in the database, read back twice, and the call ends. If the clinic has switched
   SMS on, a text follows after the call.

The caller never waits on a language model. Booking is a database transaction with a unique index as the last guard
against double booking. The menu is bounded: at most 20 steps per call; silence and keys that aren't on the menu are
counted, and past a limit, or when a doctor has no tokens, the call goes to the clinic's reception instead of looping.

## The clinic's experience

- **Doctors and hours.** Each doctor has weekly sessions and a slot length; the dashboard shows what a change would do to
  existing bookings before it is saved.
- **Holidays, leave and blocked times**, for the whole clinic or one doctor. The calendar and the phone menu don't offer
  them; bookings already made in them are kept, not silently cancelled.
- **Calendar** by month, week and day, with each token's state: available, pre-booked, booked, cancelled, unavailable.
- **Pre-booking.** The clinic can hold a slot for a patient and confirm it later; pre-bookings don't expire on their own.
- **Cancelling** always asks first, and the booking's history records who cancelled it.
- **Phone-booking settings** are set by Kartha's operator: the number callers ring, the reception number, how many days
  ahead callers can book, minimum notice, and a limit on bookings per caller per day.
- **Confirmation SMS** is off by default and enabled per clinic. Each phone booking shows the status of its confirmation
  SMS, and the overview says plainly when SMS is off for the clinic.

## How AI fits, and where it doesn't

- **Phone booking: no AI.** Fixed menus, database-driven tokens, synthesised voice prompts.
- **Web chat: AI with tight limits.** The model answers only from the information the business approved, can do two things
  (save an enquiry, ask for a person) and never books anything. Customer messages and model output are untrusted input.
- **One checked reply.** A reply is checked before the customer sees it and revised once if it corrects itself or breaks the
  rules, so the customer never sees a draft followed by a correction.
- **Honest status.** The product never states that a booking, message or hand-over happened unless the system confirmed it.

## Boundaries

- Clinics only today: the data model and prompts say "doctor". Other industries are a design direction, not built.
- Every clinic user is an owner; a narrower staff role is not built.
- English, Kannada and Hindi only. Kannada and Hindi prompts need Google Text-to-Speech.
- **No call recordings and no transcripts**, by design. Adding either would need a privacy review first.
- WhatsApp booking was planned and is paused. SMS is the only automated message to patients.
- No appointment reminders, calendar sync or payments.

## Open product questions

- Which second industry to support first, and what "doctor" becomes for it (stylist, technician).
- Written confirmation from the DLT operator of the SMS template category. **OPEN**: until then, SMS stays a per-clinic
  switch that is off by default.
