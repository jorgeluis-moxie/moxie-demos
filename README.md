# Moxie Sites — demo repository

Live demos: **moxie-sites.pages.dev**

## Templates

The three website templates live in two forms.

**Showcase** — finished demos with an invented business in them. Use these to show a customer what their money buys, in person or by link. Do not copy them into a client build: they contain fake names and fake phone numbers.

- `sample-electric/` — **A, Craft.** Electrical shop. Multi-page, top nav, service tiles.
  Live: moxie-sites.pages.dev/sample-electric/
- `template-b-dispatch/` — **B, Dispatch.** HVAC company. Sidebar nav, split hero, pricing page, mobile call bar.
  Live: moxie-sites.pages.dev/template-b-dispatch/
- `template-c-visual/` — **C, Visual.** Tint and wrap shop. Photo-led, gallery slots.
  Live: moxie-sites.pages.dev/template-c-visual/

**Shells** — clean starting points in `templates/shells/`. Every business detail is a `[BRACKETED PLACEHOLDER]`, so there is nothing to forget to delete.

- `templates/shells/a-craft/`
- `templates/shells/b-dispatch/`
- `templates/shells/c-visual/`

Build notes for the whole pack: `templates/README.md`

## Prospect demos

One folder per prospect, fifteen of them, all listed on the index page. These are the sites that go out in cold email.

## Which template for which trade

| Template | Use when the customer is buying | Trades |
|---|---|---|
| **A — Craft** | Workmanship | Electrical, roofing, HVAC install, landscaping, plumbing install |
| **B — Dispatch** | Urgency | HVAC repair, plumbing service, auto repair, pest control |
| **C — Visual** | The look of the work | Tint, wrap, paint protection, detailing, body shops |

Pick by what the customer is worried about, not by the trade label. A plumber doing emergency callouts is B. The same plumber selling bathroom remodels is A.

## Before any client site goes live

1. Replace every `[BRACKETED]` value, including the page title and meta description.
2. Connect the quote form to something that delivers. All forms here are inert.
3. Get the client's own photographs and permission to use them.
4. Check the licence and phone numbers against the state registry.
5. Remove the build-notes block from the footer.
