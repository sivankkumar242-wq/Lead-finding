# Lead-finding

A personal, manual-first prospect workspace for offering video editing and graphic design services. The app helps you keep lead details together and prepare outreach drafts that you can review before opening a channel.

## Run it

Open `index.html` in a modern browser. No build step, dependencies, server, or account credentials are required.

## Current features

- Add local businesses, content creators, and other prospects, including contact details, public source URL, and personalization notes.
- Import and export CSV. Imports require a `business` header; optional headers are `person`, `category`, `service`, `email`, `instagram`, `whatsapp`, `location`, `source`, `notes`, `status`, `draft`, and `channel`.
- Search/filter prospects, track status, and create/edit an outreach draft for Gmail, Instagram, or WhatsApp.
- Draft approval is an explicit step. After approval, Gmail/WhatsApp open a prefilled compose link; Instagram opens the profile and you can copy the draft. You must review and send it yourself.

## Important limits

- This starter does not automatically discover or scrape leads, connect to Gmail/Instagram/WhatsApp APIs, or send messages. Add/import leads yourself. Instagram messaging APIs and Gmail/WhatsApp API access require separate provider setup and eligibility; no credentials are included here.
- Leads and drafts are stored in this browser's local storage, not in a secure shared database. Export CSV for backup and do not store sensitive information.
- Use public, appropriate lead sources, comply with local privacy/marketing laws and platform policies, personalize outreach, and honor opt-out requests.
