# ClinicaOnline plugin for Claude

Lets Claude operate ClinicaOnline in the browser on the clinic user's behalf. The user signs in; Claude never handles passwords.

## Skills

| Skill | What it does |
|---|---|
| `clinica-core` | Sign-in handoff, navigation map, safety rules (confirm before saving or sending), popups |
| `find-customer` | Search by name/phone/chip/ID/customer no., open the customer file, answer questions from it |
| `appointments` | Read the calendar, find free slots, book / move / copy appointments, change status, cancel (= delete with confirmation), find a customer's appointments |
| `daily-summary` | Day/week summary: appointments per doctor, unconfirmed, open follow-ups (and mark done), staff tasks, overdue vaccines |
| `new-customer` | Register a new customer (duplicate check, clinic-specific required fields) and add pets |
| `vaccines-prescriptions` | Read/record vaccines (charge / no charge, auto next dose) and write prescriptions |
| `add-visit` | Record a new visit (reason, findings, diagnosis, treatment, vitals, follow-up); read past visits |

## Install

```
/plugin install clinicaonline --marketplace ClinicaOnline/claude-plugins
```

In the Claude app: add the marketplace `ClinicaOnline/claude-plugins` under Plugins, then install `clinicaonline`.

## Requirements

- Claude with a browser it can drive (Claude in Chrome, or the Claude desktop app's built-in browser).
- A ClinicaOnline staff user (manager, doctor or secretary).

## Example requests

- "מה יש מחר ביומן של ד"ר כהן?"
- "תמצא את הלקוח עם הטלפון 050-1234567"
- "תקבע תור לרקסי של משפחת לוי ביום שלישי ב-10:00 לחיסון"
- "תרשום ביקור לרקסי: הגיע עם צליעה ברגל ימין, משקל 24 ק"ג, טמפ' 38.6, אבחנה נקע, ניתן רימדיל"

## Maintainers

Add the other customer domains to `skills/clinica-core/references/navigation.md`.
