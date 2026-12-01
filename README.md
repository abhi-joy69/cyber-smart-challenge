# 🛡️ Cyber Smart Challenge

A fun, single-file cyber security quiz for parents, made for a **Digital Awareness Exhibition**.
Parents answer 10 questions, earn a rank, leave a star review and receive a certificate they can open on their own phone with a QR code.

**Developed by Team Robotics**

---

## ✨ Features

- **10-question cyber safety quiz** (phishing, passwords, UPI safety, privacy, AI fakes, public Wi-Fi, 2FA, app permissions, cyberbullying, helpline 1930)
- **Fun facts** after every answer
- **Ranks:** Cyber Hero (90-100%), Cyber Guardian (70-80%), Cyber Learner (40-60%), Cyber Rookie (0-30%)
- **Star rating and review** with a party popper
- **Leaderboard** with name, rank, percentage and review
- **Review Centre** showing parents' reviews and star ratings
- **History** (password protected): total participants, each person's answers, review, certificate activity, Export CSV and Clear history
- **Certificate** with the parent's name, score and rank. Print, save as PDF or download as an image
- **QR code** so a parent can see their certificate on their phone
- Page-turn animation, floating background shapes, hover and ripple effects

---

## 📁 Files

| File | What it is |
|------|-----------|
| `index.html` | The whole quiz (one file, nothing else needed) |
| `README.md` | This guide |

The quiz works **offline** on the laptop. Only the parent's phone needs mobile data when scanning the QR.

---

## 🚀 Put it online (for the QR code)

1. Create a **public** repository on GitHub, for example `cyber-smart-challenge`.
2. Upload the quiz file as **`index.html`** (Add file → Upload files → Commit changes).
3. Go to **Settings → Pages**, choose branch **main** and folder **/ (root)**, then **Save**.
4. After 1 to 2 minutes your site is live at:
   `https://<your-username>.github.io/<repo-name>/`
5. Open that link on your phone to check it works.

### Set the QR link inside the quiz

Open `index.html` in Notepad, find the settings block near the top of the main script:

```js
const CFG={LINK:"https://<your-username>.github.io/<repo-name>/",PIN:"abhinandan",DATE:"05-12-2026"};
```

- `LINK` is your live website address (the QR opens this page).
- `PIN` is the History password (not case sensitive).
- `DATE` is the date printed on every certificate.

Save the file and upload it to GitHub again. Use the same updated file on the laptop.

---

## 💻 Exhibition day setup

1. Save `index.html` on the laptop and open it in **Chrome or Edge**. Press **F11** for full screen.
2. Always use the **same browser and the same file location**. Results are saved inside that browser.
3. Do **not** use private or incognito mode, and do not clear browsing data.
4. Keep the laptop charged and plugged in.
5. Before visitors arrive, take a test quiz, scan the QR with your phone, then open History and click **Clear history**.
6. At the end of the day, open **History** and click **Export CSV** to back up every result.

---

## 🔐 Using History

1. Click **History** in the top menu.
2. Enter the password (set in `PIN`, currently **abhinandan**).
3. Click any person to see their answers, review and certificate details.

**Clear leaderboard** hides everyone from the Leaderboard and Review Centre (History keeps the records).
**Clear history** permanently deletes everything.

---

## 🔒 Privacy

- Quiz results, names and reviews are stored **only in the browser on the laptop**. Nothing is sent to a server.
- The QR code contains only the parent's **name, score and rank**, so the certificate can open on their phone.

---

## 🛠️ Troubleshooting

| Problem | What to do |
|---------|------------|
| White page or "404" after scanning the QR | The file is not uploaded yet, the name is not `index.html`, or GitHub Pages is not turned on. Check the link on your phone first |
| QR opens the wrong page | `LINK` inside the file does not match your real website address. Fix it and upload again |
| Results missing on the laptop | A different browser, private mode, or a different file location was used |
| Certificate does not open on the phone | The phone has no mobile data. Print the certificate from the laptop instead |
| Changes do not appear online | Upload the new file again and wait 1 to 2 minutes |

---

## 📜 Credits

Cyber awareness content: helpline **1930** and **cybercrime.gov.in** (National Cyber Crime Reporting Portal).
Developed by **Team Robotics** for the Digital Awareness Exhibition.
