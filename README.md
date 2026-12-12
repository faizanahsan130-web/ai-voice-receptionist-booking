# AI Voice Receptionist with Appointment Booking

## Problem
Clinics, hotels and salons lose bookings when nobody picks up the phone, and callers who speak another language often cannot book at all.

## Solution
A multilingual AI voice receptionist (Retell AI) backed by this n8n workflow. It answers in English, Urdu, Arabic or Spanish, checks real Google Calendar availability, and books, reschedules or cancels appointments. Every booking is logged to Google Sheets and a confirmation email is sent. Messages are taken when staff are busy.

## Tools
Retell AI, n8n, Google Calendar, Google Sheets, Gmail.

## How it works
Retell custom tools (`check_availability`, `book_appointment`, `reschedule_appointment`, `cancel_appointment`, `take_message`) call one n8n webhook. The workflow verifies the Retell HMAC signature and a shared secret header, validates and sanitizes input, applies a per-phone rate limit, routes by tool name, then talks to Calendar/Sheets/Gmail and replies to Retell. Call events are acknowledged only.

## Setup
Import `workflow.json` into n8n, replace every `PASTE_YOUR_...` placeholder (Retell webhook API key, webhook secret, calendar ID, sheet ID, staff email, services, timezone), connect Google credentials in n8n, keep Raw Body ON on the webhook, and point the Retell tools at the production webhook URL with the `X-Agent-Secret` header.

## Test status
Tested end to end on 12 Dec 2026: a live test call checked availability and booked a Dental Checkup — calendar event created, Google Sheet row saved, confirmation email sent. Demo business data only; no client results claimed.


## Contact
Faizan Ahsan — Full Stack Developer, AI Automation and Web Developer
- Portfolio: https://faizanahsan.is-a.dev/
- LinkedIn: https://www.linkedin.com/in/faizan-ahsan-461680359/
- Email: ahsanfaizan170@gmail.com
