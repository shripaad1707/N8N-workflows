# Appointment Booking

Books an appointment from a web request: saves it, puts it in the calendar, confirms it by email and sends a reminder.

```mermaid
flowchart LR
    A[Booking request] --> B[(Google Sheets)]
    B --> C[Google Calendar event]
    C --> D[Build the HTML email]
    D --> E[Confirmation email]
    E --> F[Answer the website]
    E --> G[Wait] --> H[Reminder email]
```

## How it works

1. A webhook receives name, contact, service, date and time.
2. The booking is saved to Google Sheets.
3. An event with the client's details is created in Google Calendar.
4. A designed confirmation email is sent, and the website gets a JSON answer it can show.
5. After a wait, a reminder email goes out.

## What you need

- Google Sheets, Google Calendar and Gmail (OAuth)

## Set it up

1. In n8n, open **Workflows → Import from file** and choose [`workflow.json`](workflow.json).
2. Connect the three Google credentials.
3. Pick your own sheet and calendar.
4. Send bookings from your website to the webhook as JSON.

## Try it

```json
{ "name": "Alexander", "email": "alex@example.com", "phone": "567897654", "service": "Project Planning", "date": "2026-03-25", "time": "10:30", "message": "First call" }
```

## Before you switch it on

The export is a working demo with test settings. Change these first:

- The event's **end time is fixed at 03:25** in the demo. Calculate it from the start time and the length of the service.
- The reminder comes after a short fixed wait. Use *Wait → At specified time* and set it to one day before the appointment.
- Check the calendar for clashes before confirming.

---

Part of [Automation Workflows](../../README.md) by [Shripaad Koduri](https://shripaad-portfolio17.vercel.app).
