

# Chromium Tribe

A simple informational website introducing the Chromium Tribe, explaining its membership rules, and providing an interactive tool to preview and copy a member name tag.

The website is bilingual (Arabic and English) and supports both right-to-left (RTL) and left-to-right (LTR) layouts.
Features
- Arabic and English interface: Switch languages using the controls in the page header.
- Live name preview: Enter your name and preferred membership tag to see the result instantly.
- Copy to clipboard: Copy the generated name and membership tag.
- Name validation: Names are checked against the selected language. Arabic mode accepts Arabic-script names, while English mode accepts Latin-letter names.
- Playful rejection messages: Names or tags containing fire or فاير trigger a rejection screen with a randomly selected message.
- Responsive design: Layout adapts to desktop and mobile screens.
- Animated transitions: Sections and list items use entrance animations, while respecting the system's reduced-motion preference.
- Accessibility support: Includes form labels, status messages, focus indicators, and semantic page elements.
How to Use
1. Open the website.
2. Select Arabic or English.
3. Enter your name in the name field.
4. Customize the membership tag if you want.
5. Review the live preview and click Copy Sample.
Run Locally
This is a static website. It does not require package installation or a backend server.

You can open index.html directly in your browser, or start a local server from the project directory:
python -m http.server 8000
Then visit:
http://localhost:8000
Project Structure
project/
├── index.html
├── chromium-icon.svg
└── fonts/
    ├── IBMPlexSansArabic-Regular.woff2
    ├── IBMPlexSansArabic-Medium.woff2
    ├── IBMPlexSansArabic-SemiBold.woff2
    ├── IBMPlexSansArabic-Bold.woff2
    ├── IBMPlexSans-Regular.woff2
    ├── IBMPlexSans-Medium.woff2
    ├── IBMPlexSans-SemiBold.woff2
    └── IBMPlexSans-Bold.woff2
The font files must be placed in the fonts/ directory using the filenames shown above for the custom typography to load correctly. If they are missing, the browser will use fallback fonts.

Technologies
- HTML5 — page structure.
- CSS3 — styling, responsive layout, and animations.
- Vanilla JavaScript — interactivity, name validation, language switching, and clipboard support.
- IBM Plex Sans / IBM Plex Sans Arabic — typography.
Notes
- The project does not use a JavaScript framework or build system.
- There is no database or backend; all interactions run in the browser.
- Clipboard functionality uses the Clipboard API, which may require a secure context such as localhost or HTTPS.
- The membership rules displayed on the page are website content and can be edited in index.html.
License
This project is licensed under the Apache License 2.0. See the LICENSE file for the full license text.
