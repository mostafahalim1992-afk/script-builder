# 45-Second Script Builder (أداة بناء سكريبت 45 ثانية)

A structured script builder for short videos. You put in the story, the number and the twist; it lays them out as a timed 45-second beat sheet - the line to say, the text on screen, the shot you need, and a word count for each beat.

What it does:

- Six fixed beats that add up to 45 seconds: hook (0-5s), the picture before (5-13s), the number (13-20s), the twist (20-32s), the last shot (32-41s) and the call to action (41-45s)
- You fill in the story in one line, the lead, the picture before the event, the number that settles it, the twist and the last shot. Every line in the output comes from what you typed
- Five hook styles - open question, shock number, correct the myth, start at the peak, countdown of 3 - plus a button that gives another wording of the same hook
- A word count for each beat against the speaking pace you choose (fast, normal, slow), and a total that says whether the script fits 45 seconds, runs short or runs long, with a hint on where to add detail or what to trim
- On-screen text and b-roll cues for every beat, so the output reads as a shooting plan and not only as words
- A caption and hashtags built from your inputs, with a copy button for the full script and another for the caption
- Arabic and English, switchable on the page, and a filled example you can load in one tap to see the shape of a finished script

Limits:

- It does not write for you. It arranges your material into the structure, and the page says so at the top: the stronger your story and twist, the stronger the script. When the counter says the script runs long, shorten the sentences rather than speed up the delivery
- The structure is fixed at 45 seconds. This is not an editor for other lengths
- Nothing is saved and nothing is sent anywhere: no network, no API, no account

Files: one `index.html` with its CSS and JavaScript inline. No build step and no dependencies - open the file in a browser, or serve the folder. It works offline.

Live site: https://mostafahalim1992-afk.github.io/script-builder/

Built for Mostafa (The Added Minute) with his AI assistants.
