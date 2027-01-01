# Contact Form — Frontend Mentor

A static contact-form page built as a solution to the
[Frontend Mentor](https://www.frontendmentor.io) "Contact form" challenge.
It practises form layout and hand-written JavaScript validation with inline
error messages — there is no backend and nothing is sent anywhere.

## What it does

- Renders a "Contact Us" form with first name, last name, email address,
  a query-type choice (General Enquiry / Support Request), a message
  textarea, and a consent checkbox.
- Shows inline error text and a red border when required fields are empty
  on focus or on submit, and clears those messages after a few seconds.
- Checks the message length while typing (it asks for at least
  60 characters).
- Checks that the consent checkbox is ticked and that a query type is
  selected before accepting a submit attempt.
- Prevents the default form submission, so the page never navigates away.
- Lays the two name fields and the two radio options side by side on
  viewports at least 768px wide, and stacks them on smaller screens.

## How it works

```mermaid
flowchart TD
    A["index.html<br/>form fields + error spans"] --> B["index.js<br/>getElementById lookups"]
    B --> C{"focus / input /<br/>submit events"}
    C -->|empty or too short| D["Write error text<br/>+ red border"]
    C -->|looks fine| E["Clear error text<br/>+ border"]
    D --> F["setTimeout clears<br/>the message"]
    A --> G["style.css<br/>custom properties + 768px breakpoint"]
```

All validation lives in `index.js`: it grabs each input and its matching
error `<span>` by id, attaches `focus`, `input`, and `click` listeners, and
writes messages directly into the DOM. Styling is plain CSS built on custom
properties for the green/grey/red palette from the challenge style guide.

## Tech stack

| Layer | Choice |
| --- | --- |
| Markup | Semantic HTML form (`novalidate`, labels, radio group, checkbox) |
| Styling | Hand-written CSS, custom properties, one media query |
| Behaviour | Vanilla JavaScript DOM events, no libraries |
| Build step | None |

## Project structure

```text
.
├── index.html          # the form and attribution footer
├── style.css           # layout, colours, responsive breakpoint
├── index.js            # validation listeners and error messages
├── style-guide.md      # colours/typography from the challenge brief
└── README-template.md  # original Frontend Mentor template (kept for reference)
```

## Run it locally

No dependencies and no build step. Either open `index.html` directly in a
browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Known limitations

This is an early learning exercise, and a few things are unfinished:

- The email check compares the input value against the regex object itself
  instead of testing it, so the "Enter a valid email" message appears even
  for well-formed addresses.
- The script looks up the support radio by an id that does not match the
  markup, and the two radios use different `name` attributes, so query-type
  validation does not behave as intended.
- There is no success toast or confirmation state after a valid submit,
  and label `for` attributes do not all match their input ids.

Fixing those three items is the natural next step for this repo.

## What was practised

- Building a multi-field form with labels, radios, and a checkbox.
- Wiring DOM events (`focus`, `input`, `click`) to per-field error output.
- Using CSS custom properties to keep a palette consistent.
- A first responsive breakpoint that switches stacked fields to two columns.

## Attribution

Challenge by [Frontend Mentor](https://www.frontendmentor.io?ref=challenge).
Coded by Lupo Oluwatobi.
