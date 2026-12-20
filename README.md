# Lead Tracker CRM

A simple sales pipeline for small service businesses in Oman and the UAE: every enquiry from New to Won, with follow-up reminders and one-tap WhatsApp.

![Lead Tracker, dark mode](docs/screenshot.jpg)

## Features

- **Pipeline:** New → Contacted → Meeting booked → Proposal sent → Won / Lost
- **Board and list views:** drag cards between stages, or search and sort in a list
- **Each lead:** contact, business, phone, email, country, service wanted, source, deal value, next follow-up, notes and an activity log (stage changes are logged automatically)
- **Follow up today:** overdue and due-today leads at the top
- **Figures:** open leads, open pipeline, won value, win rate
- **WhatsApp:** a button for each lead's number
- **OMR or AED** display, **CSV export**
- **Light and dark mode**

![Lead Tracker, light mode](docs/screenshot-light.jpg)

The leads in the screenshots are sample data.

## Run

One static file, no build step.

```bash
git clone https://github.com/itsmefaijas/lead-tracker-crm.git
cd lead-tracker-crm
python3 -m http.server 8000   # or open index.html directly
```

Outside claude.ai, leads are saved in the browser's localStorage. When run as a claude.ai page, leads are shared with everyone you give edit access.

## Test checklist

- [ ] Add a lead with only a name: it saves; without a name it does not
- [ ] Drag a card to another stage: the activity log records the move
- [ ] Set a follow-up for yesterday: it shows as overdue at the top
- [ ] Mark leads Won and Lost: win rate and won value update
- [ ] Search by phone number; filter by service
- [ ] WhatsApp button opens `wa.me` with the right number
- [ ] Export CSV and open it in Excel or Google Sheets
- [ ] Reload: leads are still there
- [ ] Phone width (390px): board scrolls sideways inside its area, page does not
- [ ] Light and dark mode

## Security notes

- No API keys, no backend calls, no tracking.
- Every field is escaped before it is drawn, so pasted HTML cannot run.
- Leads are personal data of your customers. Don't commit exported CSV files to this public repo.

## Roadmap

- Reminders by WhatsApp or email
- Import leads from CSV
- Mobile app version (Expo)

## Credits

Made by Faijas · [AutoTechServe](https://autotechserve.com/)

## License

[MIT](LICENSE)
