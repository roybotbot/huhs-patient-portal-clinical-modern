# HUHS Patient Portal — Clinical Modern

An unofficial desktop userstyle for the Harvard University Health Services patient portal. It modernizes the login page and authenticated portal with clearer navigation, improved spacing, and accessible Harvard-inspired styling.

> [!WARNING]
> **Use this userstyle at your own risk.** It is provided as-is without any guarantee that portal content will always display correctly. Portal updates may cause messages, notices, appointments, medical information, or other content to be hidden, misplaced, or harder to notice.
>
> **You are responsible for checking the portal and disabling this style if you experience any issue or uncertainty.** The author and contributors are not responsible for missed messages, missed information, delayed actions, or any resulting consequences. Disable the style and use the portal's default appearance whenever something does not look or work as expected.

This project is not affiliated with or endorsed by Harvard University or Harvard University Health Services.

## Features

- Modern two-column login page with both login options in a focused action panel
- Harvard-inspired crimson header and clinical visual system
- Fixed desktop navigation with clearer active states
- Refined cards, tables, forms, alerts, tabs, and page spacing
- Visible keyboard focus indicators and reduced-motion support
- Existing portal logo, links, content, and controls remain unchanged
- No external fonts, scripts, analytics, or assets

## Requirements

- A desktop browser with the [Stylus extension](https://github.com/openstyles/stylus)
- A viewport at least 1024 pixels wide
- Access to the [HUHS Patient Portal](https://patient.huhs.harvard.edu/)

The custom layout intentionally does not activate below 1024 pixels.

## Install

1. Install the Stylus browser extension.
2. Open [`huhs-modern.user.css`](https://raw.githubusercontent.com/roybotbot/huhs-patient-portal-clinical-modern/main/huhs-modern.user.css).
3. Select **Install style** when Stylus opens the UserCSS installation screen.
4. Open the HUHS Patient Portal and refresh the page.

If the raw file opens as plain text, open Stylus Manager, create a new style, copy the rules from inside the file's `@-moz-document` block, and apply them to URLs on the domain `patient.huhs.harvard.edu`.

## Disable the style

1. Open the Stylus extension from the browser toolbar.
2. Turn off **HUHS Portal — Clinical Modern** for `patient.huhs.harvard.edu`.
3. Refresh the portal and confirm the information using its default appearance.

Disable the style immediately if content appears missing, controls stop working, the layout overlaps, or you are unsure whether the page is showing complete information.

## Privacy

The stylesheet only changes presentation in your browser. It does not submit forms, read or transmit portal data, load external assets, or include credentials, account details, or medical information.

## Changelog

### 1.1.0

- Added a modern two-column login page
- Placed both login options in a narrower action column
- Added distinct HarvardKey and username button treatments
- Improved login-page spacing, footer, and focus states

### 1.0.3

- Added a 20-pixel gutter between the sidebar and main content
- Aligned the footer with the main content column

### 1.0.2

- Moved the footer beneath the main content instead of the sidebar

### 1.0.1

- Fixed content appearing below the initial viewport
- Improved list spacing, account focus styling, and footer sizing
