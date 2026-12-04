# Moxie Sites — template pack

Two folders, two jobs.

## `showcase/` — for showing, not shipping

Finished demonstration sites built around invented businesses. Use these when you are sitting with a customer and want them to see what a real one looks like. Do not copy these into a client build: they contain fake company names, fake phone numbers and invented copy that has to be stripped out first.

- **A — Craft** (electrical). Multi-page, top nav, service tiles.
  `moxie-sites.pages.dev/sample-electric/`
- **B — Dispatch** (HVAC). Sidebar nav, split hero, pricing page, mobile call bar.
  `moxie-sites.pages.dev/template-b-dispatch/`
- **C — Visual** (tint and wrap). Photo-led, gallery slots, dark palette.
  `moxie-sites.pages.dev/template-c-visual/`

## `shells/` — for building client sites

Clean starting points. Every business detail is a `[BRACKETED PLACEHOLDER]`, so there is nothing to forget to delete and no risk of launching a client site with another company's phone number still in the footer.

- `shells/a-craft/`
- `shells/b-dispatch/`
- `shells/c-visual/`

Each shell has `index.html` and `assets/site.css`. Open the HTML, replace every bracketed value, then work through the build notes at the bottom of the file.

## Which template for which trade

| Template | Use when the customer is buying | Trades |
|---|---|---|
| **A — Craft** | Workmanship. "Are they good, and will they show up." | Electrical, roofing, HVAC install, landscaping, plumbing install, general contracting |
| **B — Dispatch** | Urgency. "I need someone today." | HVAC repair, plumbing service, electrical service, auto repair, pest control, locksmiths, water damage |
| **C — Visual** | The look of the work. "Show me what you did." | Window tint, vinyl wrap, paint protection, detailing, body shops, landscape design |

If a trade fits two of them, pick by what the customer is actually worried about. A plumber doing emergency callouts is B. The same plumber selling bathroom remodels is A.

## Before any client site goes live

1. Replace every `[BRACKETED]` value, including the page title and meta description in the head.
2. Connect the quote form to something that actually delivers. All forms here are inert.
3. Get the client's own photographs and permission to use them. Template C expects them.
4. Check the licence number and phone number against the state registry.
5. Remove the build-notes block from the footer. It is there for you, not for them.

## Known gaps

- Templates carry no photographs. C ships with labelled frames on purpose.
- No form backend. Every form is a mockup and says so.
- No analytics, no cookie banner, no sitemap. Add per client if the job warrants it.
