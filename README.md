# HUHS Patient Portal — Clinical Modern

An unofficial desktop UserCSS theme for the Harvard University Health Services patient portal. It modernizes the login page and authenticated portal with clearer navigation, improved spacing, and accessible Harvard-inspired styling.

> [!WARNING]
> **Use this userstyle at your own risk.** It is provided as-is without any guarantee that portal content will always display correctly. Portal updates may cause messages, notices, appointments, medical information, or other content to be hidden, misplaced, or harder to notice.
>
> **You are responsible for checking the portal and disabling this style if you experience any issue or uncertainty.** The author and contributors are not responsible for missed messages, missed information, delayed actions, or any resulting consequences. Disable the style and use the portal's default appearance whenever something does not look or work as expected.

This project is not affiliated with or endorsed by Harvard University or Harvard University Health Services.

## Preview

![HUHS Patient Portal Clinical Modern desktop preview using sample account data](assets/preview.png)

The preview uses sample account information and contains no real patient data.

## Features

- Modern two-column login page with both login options in a focused action panel
- Harvard-inspired crimson header and clinical visual system
- Fixed desktop navigation with clearer active states
- Refined cards, tables, forms, alerts, tabs, and page spacing
- Visible keyboard focus indicators and reduced-motion support
- Existing portal logo, links, content, and controls remain unchanged
- No external fonts, scripts, analytics, images, or other assets

## Requirements

- A desktop browser with the [Stylus extension](https://github.com/openstyles/stylus)
- A viewport at least 1024 pixels wide
- Access to the [HUHS Patient Portal](https://patient.huhs.harvard.edu/)

The custom layout intentionally does not activate below 1024 pixels.

## Install

1. Install the Stylus browser extension.
2. Open the direct [`huhs-modern.user.css`](https://raw.githubusercontent.com/roybotbot/huhs-patient-portal-clinical-modern/main/huhs-modern.user.css) file.
3. Review the source shown by Stylus.
4. Leave **Check for updates** enabled, then select **Install style**.
5. Open the HUHS Patient Portal and refresh the page.

The installation URL ends in `.user.css` and serves plain text, allowing Stylus to open its UserCSS installer. If the file opens as plain text instead, confirm that Stylus is enabled and that its **Open installer when navigating to a UserCSS URL** option is allowed.

### Manual installation fallback

1. Download `huhs-modern.user.css` from this repository.
2. Open Stylus Manager and enable the **as UserCSS** checkbox.
3. Select **Write new style**.
4. Paste the complete file, including its metadata and `@-moz-document` block.
5. Save the style and refresh the portal.

Manual copies do not reliably retain automatic updates. Installing from the direct URL is preferred.

## Updates

Stylus uses the file's `@updateURL` and semantic `@version` metadata to check for releases. When it finds a higher version, it installs it on its next scheduled check.

To update right away:

1. Open the Stylus extension and select **Manage**.
2. Select **Check all styles for updates**.
3. Refresh the portal.

If you edited the style inside Stylus, it counts as customized and Stylus does not overwrite it automatically. Confirm the update when Stylus asks, or put your changes in a companion style (see below) so updates keep working.

Review the portal after every update. If an update causes uncertainty, disable the style and verify the page using the default portal appearance.

## Disable the style

1. Open the Stylus extension from the browser toolbar.
2. Turn off **HUHS Portal — Clinical Modern** for `patient.huhs.harvard.edu`.
3. Refresh the portal and confirm the information using its default appearance.

Disable the style immediately if content appears missing, controls stop working, the layout overlaps, or you are unsure whether the page is showing complete information.

## Technical scope

- Format: UserCSS with a complete `/* ==UserStyle== */` metadata block
- URL matching: `url-prefix("https://patient.huhs.harvard.edu/")`
- Layout activation: `@media (min-width: 1024px)`
- Overrides: specific selectors, with `!important` limited to declarations that must beat portal or vendor rules
- Assets: the portal's existing logo remains in place; the style does not replace images or load remote resources

The strict HTTPS URL prefix prevents the stylesheet from becoming a global style or affecting unrelated Harvard sites.

## Customization

Do not edit the installed original if you want to keep automatic updates. Create a separate companion style and scope it to the same portal URL:

```css
@-moz-document url-prefix("https://patient.huhs.harvard.edu/") {
  /* Add personal overrides here. Use specific selectors. */
}
```

Load the companion style after this one. Increase selector specificity or add `!important` only when a portal rule cannot otherwise be overridden.

## Privacy

The stylesheet only changes presentation in your browser. It does not submit forms, read or transmit portal data, load external assets, or include credentials, account details, or medical information.

## Changelog

### 1.2.0

- Fixed most styles not applying after the portal renamed its main content container from `#mainbody` to `#oc-mainbody`, including the login page layout
- Fixed the home page welcome card, which stopped matching after a portal markup change
- Narrowed the sidebar and gave the content area matching gutters on both sides, with a maximum width on large screens
- Limited running text to a readable line length
- Made page titles the same size on every page and evened out the oversized welcome and appointment text
- Restyled the portal's red-outlined notices as tinted callouts
- Hid empty boxes on the message compose, Referrals, Consent Forms, and Letters pages
- Made the inbox header row span the full table width
- Switched remaining blue tabs, links, and pagination to crimson
- Used sentence-case table headers with more cell padding
- Enlarged checkboxes and radio buttons
- Let long text wrap in the Referrals table so it fits at 1024 pixels
- Kept the footer's Site Map and Language links on one line
- Added spacing between icons and text on the login buttons

### 1.1.1

- Added canonical homepage, support, update, author, and license metadata
- Restricted matching to the portal's exact HTTPS origin
- Added automatic-update, manual-installation, technical-scope, and companion-style guidance
- Added a public preview image using sample account data
- Added the MIT License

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

## License

Licensed under the [MIT License](LICENSE).
