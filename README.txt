PALOMITA ❤️ BAE — HTML + CSS + JAVASCRIPT

This is the vanilla web version of your anniversary website. It does not need Next.js, React, TypeScript, Tailwind, a backend, or a database.

FILES
- index.html: page structure
- style.css: black-and-gold design and responsive styling
- script.js: envelope opening, gallery/lightbox, letter typing, music player, countdown, hidden surprise
- config.js: central place to edit names, messages, photos, timeline, song, and anniversary date
- images/: personal photos included in your original project
- music/: add your own MP3 here

RUN LOCALLY
1. Extract the ZIP and open the folder in VS Code.
2. Install the Live Server extension if needed.
3. Right-click index.html → Open with Live Server.

PERSONALIZE
Edit config.js:
- herNickname, hisNickname, siteTitle
- opening text and hero title/tagline
- photos array: change file/caption/alt; add, remove, or reorder entries
- timeline array: replace blank dates and placeholder text with real moments
- letter: edit the full letter in one place
- song: set title, artist, and local audio file
- anniversary: set date as YYYY-MM-DD, time as HH:MM, utcOffset such as +03:00
- surprise and finale: edit messages and photo filenames

PHOTOS & MUSIC
Copy your photos into images/ and use their filenames in config.js. Photos stay local; the site does not upload them to a third party. Add your own MP3 at music/our-song.mp3. The music does not autoplay and the rest of the site works if no song is added.

ANNIVERSARY
The date is blank by default, so the site does not invent a date. Set the real date in config.js to show a live countdown or elapsed-time counter.

TEST ON ANDROID
Keep your computer and phone on the same Wi-Fi. Start Live Server, run `ipconfig` in Windows Command Prompt, then open `http://YOUR-COMPUTER-IP:5500` in Android Chrome (replace the IP; Live Server may use another port). Allow local network access in Windows Firewall if asked.

DEPLOY
This is a static site. Push the folder to GitHub, import the repository into Netlify, leave the build command blank, and set the publish directory to the folder containing index.html (usually `.`). Deploy and share the HTTPS URL. Anyone with the link may be able to see the photos and messages, so only include content you are comfortable sharing.

Accessibility: keyboard controls work in the gallery (Enter/Space, Esc, arrow keys), and reduced-motion preferences are respected.
