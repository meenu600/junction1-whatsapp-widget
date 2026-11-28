# Junction1 WhatsApp Chat Widget

A lightweight "Chat with us" widget for the Junction1 website (a signage and printing company).
Visitors click a floating button, see a greeting card, and tap **Start Chat** to open
WhatsApp with the company number and a pre-filled message.

## Features
- Floating button with a popup greeting card
- Styled to match the Junction1 brand (black and lime green)
- Responsive, works on phones
- Keyboard accessible (Esc closes the card) and respects reduced-motion settings
- Single self-contained file: HTML + CSS + JavaScript, no libraries
- Prefixed class names (`jx-wa-`) so it doesn't clash with the website's styles
- No ongoing cost: uses WhatsApp's click-to-chat link (`wa.me`)

## Tech
HTML, CSS, vanilla JavaScript, WordPress (Divi theme) integration

## Files
- `junction1_whatsapp_widget.html`: the final widget, ready to paste into a website
- `whatsapp_button.html`: an earlier demo page with the first version of the button

## How it was installed
Tested on a staging site first, then handed to the site team to add via
Divi > Theme Options > Integration > body code.

## Screenshots
![Widget closed](screehshots/widget-closed.png)
![Widget open](screehshots/widget-open.png)

## What I learned
Planning a client-facing feature, matching a brand, testing on a staging site before going
live, and writing install instructions for non-developers.
