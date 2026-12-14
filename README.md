# 🐘 Learn & Play – Class 2 (ICSE)

A playful, interactive learning website for a Class 2 child. It's one HTML file with no build step and no server, so you can put it on **GitHub Pages** for free.

## What's inside

| Subject | Activities |
|---|---|
| 📖 English | Naming words, action words, describing words, opposites, one & many, a/an, rhyming words, is/am/are, he/she/it/they, spelling game |
| 🔢 Maths | Counting, before/after/between, place value (H T O), < > =, number names, addition & subtraction (carry/borrow), times tables, sharing equally, patterns, odd/even, story sums, telling time, money (₹), days & months, shapes, measuring |
| 🌍 EVS | My body, healthy vs junk food, living vs non-living, plants, animal homes, baby animals, transport, community helpers, water/air/weather, good habits & safety, festivals |
| 🪷 Hindi | स्वर, व्यंजन (letter cards + game), picture words, numbers 1–10, colours, opposites (विलोम), family |
| 💛 Kannada | ಸ್ವರಗಳು, ವ್ಯಂಜನಗಳು, picture words, numbers 1–10, Kannada numerals, colours, family |
| 💻 Computer | Parts of a computer, computer quiz, lab rules, find-the-key game |
| 🧠 GK | National symbols, Karnataka & Bengaluru, riddles, sports |
| 🎨 Art & Fun | Drawing board (save your picture), memory game, colour mixing |

**Features:** a 🔊 read-aloud button on every question, stars ⭐ and badges, confetti, gentle "try again" for wrong answers, maths questions that never run out (new ones are made every time), and it works on phones and tablets. Progress is saved in the browser.

## 🚀 Put it on GitHub Pages (5 minutes)

1. Sign in to <https://github.com> and click **New repository**. Give it a name like `learn-and-play` and make it **Public**.
2. Click **"uploading an existing file"** and drag in **all** the files from this folder (`index.html`, `README.md`, `.nojekyll`). Click **Commit changes**.
   - Using the command line instead:
     ```bash
     git init
     git add .
     git commit -m "Learn & Play website"
     git branch -M main
     git remote add origin https://github.com/<your-username>/learn-and-play.git
     git push -u origin main
     ```
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source = Deploy from a branch**, **Branch = `main`**, folder **`/ (root)`**, then click **Save**.
5. Wait 1–2 minutes. Your site will be live at
   `https://<your-username>.github.io/learn-and-play/`

Tip: on a tablet or phone, open the link and choose **Add to Home Screen** so it works like an app.

## ✏️ Match it to the school's books

Open `index.html` and find the block marked **CONTENT**. Each subject has a list of `topics`. Quiz questions look like this:

```js
['We see with our ___', 'eyes', ['ears','nose','hands'], '👀'],
//  question             answer  wrong options              picture
```

- Add or change rows to match the lessons in your child's English, EVS or GK book.
- Spelling words: `['CAT','🐈']`
- Match pairs: `['hot','cold']`
- Save the file, upload it again (or `git push`), and the site updates in about a minute.

## Notes
- Read-aloud uses the device's built-in voices. English works everywhere. Hindi and Kannada voices depend on the device (Android and Chrome usually have them).
- No ads, no tracking, no login. Everything stays on the device.
