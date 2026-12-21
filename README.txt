DOMAN SARKAR — LIQUID GLASS PROFILE
=====================================

OVERVIEW
--------
A responsive personal profile page in one self-contained index.html file. It has no build step or external dependencies.

FILES
-----
index.html  The webpage, with inline CSS and JavaScript.
README.txt  This guide, the feature list, and the copy-paste Codex prompt.

FEATURES
--------
- Liquid-glass cards with frosted blur, translucent fills, subtle borders, reflections, and soft depth.
- Dark mode by default and a light-purple light mode. The selected mode is saved in this browser.
- Responsive layout for desktop and mobile, semantic sections, keyboard focus styles, and reduced-motion support.
- Profile information and three featured skills: C#, React, and JavaScript.
- A fixed bottom skills ticker that displays the resume-derived skill list.
- Local profile data updates: choose a JSON file from the “Update profile data” button. The site validates it, updates the visible profile and skills, and stores the data in localStorage on this device. “Reset to resume defaults” restores the built-in profile. The JSON file is never uploaded or sent anywhere.
- A small reflection follows the pointer along the nearest glass border. There is no custom cursor or large glow.
- A draped, multicolor Christmas light strand and gentle falling snow.
- Snow caps grow gradually on the glass cards over time, approaching about 18 pixels after a few minutes.
- Contact composer styled like a rounded search bar. The + button reveals an optional reply-email field. Submit opens a prefilled email draft to domansarkar@gmail.com and includes the optional reply email only when one is entered.
- Contact messages are not sent or stored by the page. The page opens the visitor’s email app; the app may include the sender address, so this is not truly anonymous.

EASTER EGGS
------------
1. BRAT THEME
   In a text, email, or message field, enter exactly the lowercase value brat. The page switches to a bright brat-green palette. Clear or change that field to restore the regular theme.

2. GOD MODE
   On a mouse or trackpad, make a fast back-and-forth wiggle: about 300 pixels of total movement with at least two direction reversals within roughly 460 milliseconds. God Mode switches the page to red neon, shakes it briefly, and shows “GOD MODE UNLOCKED.” Wiggle again to turn it off. While it is active, a small floating panel beside the pointer shows a safely escaped, formatted, truncated HTML snippet for the element below the pointer.

3. GLASS EDGE REFLECTION
   Move the pointer near a glass card. A small highlight follows the nearest edge.

OPEN THE PAGE
-------------
1. Open this folder in File Explorer:
   C:/Users/doman/OneDrive/Documents/ChatGPT/AveFold-Assignment 2
2. Double-click index.html, or right-click it and choose Open with > Microsoft Edge or Google Chrome.
3. The page works locally without a server. The contact button needs an email app configured on the device.

UPDATE PROFILE DATA WITH JSON
-----------------------------
Use the “JSON format and example” disclosure in the page for a ready-to-copy example. The JSON file must contain these fields:

{
  "name": "Doman Sarkar",
  "role": "Full-Stack Engineer",
  "location": "Bengaluru, India",
  "introduction": "I turn ideas into working products.",
  "featuredSkills": [
    { "name": "C#", "symbol": "C#", "description": "Backend and application development" },
    { "name": "React", "symbol": "R", "description": "Interfaces for the web" },
    { "name": "JavaScript", "symbol": "JS", "description": "Bringing ideas to life in the browser" }
  ],
  "skills": ["C#", ".NET", "React", "JavaScript"]
}

Keep exactly three featured skills, in the order C#, React, JavaScript. The ticker can contain 1 to 60 skill names. Select the JSON file with “Update profile data.” It stays in the browser; it is not sent to a server. To undo the imported data, choose “Reset to resume defaults.” The webpage does not parse PDF files at runtime.

USE THE PROMPT IN CODEX
----------------------
1. Open Codex and open the project folder shown above.
2. Start a chat for this project.
3. Attach the resume PDF to that chat. The resume is a separate attachment; the prompt below tells Codex to use it as the source for profile details.
4. Copy the prompt between the BEGIN and END lines below and paste it into Codex.
5. Ask Codex to update index.html in this workspace. Review the proposed changes and save them.
6. Open index.html in a browser to preview it. For later profile changes, create a JSON file in the format above and import it in the page.

----- COPY-PASTE PROMPT BEGIN -----

Create a polished, responsive personal profile webpage for Doman Sarkar in one self-contained index.html file. Put all CSS and JavaScript inline. Do not use external libraries, assets, APIs, or build tools.

Use the attached resume as the source for personal details. Extract accurate profile information from it; do not invent credentials, employers, projects, or skills. Use these explicitly provided details: Full-Stack Engineer, Bengaluru, India, and the three featured skills C#, React, and JavaScript. If resume details conflict with those specifics, use the specifics above.

Make the content data-driven. Put the profile content in one clearly labeled JavaScript profileData object and render the profile, skills, and bottom skills ticker from that data. Include an accessible “Update profile data” control that imports a local JSON file, validates its fields, updates the page, and saves the data in localStorage. Include a reset option that restores the resume-based defaults. The JSON import must stay local in the browser; do not upload or transmit the file. Do not claim the webpage can parse PDF resumes at runtime.

Visual design:
- Maintain a consistent liquid-glass look with translucent frosted surfaces, blur, subtle borders, reflections, and soft depth.
- Use purple, white, and black in the normal theme.
- Start in dark mode. Add a working light/dark toggle, remember the choice, and give light mode a clearly light-purple background.
- Make the layout responsive on desktop and mobile. Use semantic HTML, accessible labels, visible keyboard focus styles, and reduced-motion support.
- Keep the profile introduction concise and say that I turn ideas into working products.
- Show exactly three featured skill cards: C#, React, and JavaScript.
- Add a fixed bottom ticker occupying about 5% of the viewport height that scrolls through the skills extracted from the resume. Keep the main content clear of the ticker.

Pointer and theme behavior:
- Do not create a custom cursor or broad cursor glow. Show only a small, noticeable reflection along the nearest glass border, following the pointer.
- Typing the exact lowercase string “brat” in a text or email field switches the full site to a bright brat-green theme. Restore the normal theme when “brat” is removed. Keep this check case-sensitive.
- A fast mouse wiggle toggles God Mode. Use about 300px total movement, at least two direction reversals within roughly 460ms, and a short cooldown.
- When God Mode turns on, switch to a cyberpunk red-neon theme, shake the page briefly, and show “GOD MODE UNLOCKED.” The next qualifying wiggle turns it off and restores the prior normal or brat theme.
- While God Mode is on, show a small floating source panel beside the pointer. Update it with a formatted, truncated HTML snippet for the element under the pointer. Insert the snippet as text so markup is safely escaped. Keep the panel from blocking pointer interaction.

Holiday effects:
- Hang a draped strand of softly twinkling multicolor Christmas lights across the top.
- Add gentle falling snow and snow caps on glass cards. Let the caps grow with time spent on the page, approaching about 18px over a few minutes.
- With reduced motion enabled, keep the lights and layout visible but stop light twinkling, snowfall, and page shaking.

Contact:
- At the bottom, add a rounded message composer styled like a search bar.
- Put a + button above the composer. It reveals an optional reply-email field.
- Submitting should open a prefilled mailto draft addressed to domansarkar@gmail.com. Include the reply email in the message only if the visitor entered one.
- Explain clearly that this static page does not send or store messages itself, opens the visitor’s email app, and cannot provide truly anonymous delivery because the email app may include the sender’s address.

Keep everything in index.html, including the initial resume-derived data. Make the JSON format for updating profile data clear and easy to use. At the end, briefly explain how to open the file locally and how to prepare a JSON file for later profile updates.

----- COPY-PASTE PROMPT END -----

