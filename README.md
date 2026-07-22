# 🌟 Learn & Win! — Kids Educational Game

![Game Banner](https://img.shields.io/badge/Platform-HTML5-orange?style=for-the-badge&logo=html5)
![Age Group](https://img.shields.io/badge/Age-2--6%20Years-pink?style=for-the-badge)
![Languages](https://img.shields.io/badge/Languages-4-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-Free-green?style=for-the-badge)

> **"Learn & Win!"** — Nursery ra Play Group ka bachhaharu ko lagi banayeko ek interactive, colorful, animated educational game jo padhai lai fun banaauxa! 🎮

---

## 📖 Project Vivaran (Description)

Yo game 2 dekhi 6 barsha samsamma ka bachhaharu ko lagi design gariyeko xa. Yo game le bachhaharu lai **English alphabets**, **Numbers**, **Nepali barnamala** ra **Hindi barnamala** sikaaxa — khel kheldai! Sahi jawab dinumaa bachhaharu lai prize milxa, sound aaxa, ra screen ma confetti ra stars phutnxa.

---

## ✨ Features (Bisheshata)

### 🎯 Game Features
- **4 Subjects** — English, Math, Nepali, Hindi
- **Animated Big Letters/Numbers** — bounce garera screen ma aauxa
- **4 Picture Choices** — colorful emoji cards samet
- **Correct Answer Highlight** — golden glow ra star burst effect
- **Wrong Answer Feedback** — narm shake animation

### 🔊 Voice System (Web Speech API)
- Game suru hudaa **welcome voice** aaxa
- Har letter/number **aawaj ma boldinxa**
- Sahi answer ma → *"Wow! Great job!"*, *"Amazing! Well done!"* jastai 8 alag-alag khushi ko aawaz
- Galat answer ma → *"Oops! Try again!"* narm swor
- Winner screen ma → *"Congratulations! Tap the gift box!"*
- Prize reveal ma → *"You win a Chocolate! Hooray!"*

### 🎵 Sound Effects (Web Audio API)
| Event | Sound |
|-------|-------|
| ✅ Sahi Answer | Happy musical notes (C-E-G-C) |
| ❌ Galat Answer | Soft thump sound |
| 🏆 Winner | Victory melody |
| 🎁 Prize Reveal | Sparkle ascending notes |

### 🎁 Prize System
Har **5 sahi jawab** pछi Winner Screen aauxa:
- **🎁 Gift Box** — shake garera tapai lai invite garxa
- **👆 Tap to Open** — box animation samet phukaxa
- **12 alag-alag Prize** milna sakxa:

| Prize | Emoji |
|-------|-------|
| Chocolate | 🍫 |
| Candy | 🍭 |
| Ribbon Doll | 🎀 |
| Toy Car | 🚗 |
| Gold Star | ⭐ |
| Gift Box | 🎁 |
| Yo-Yo | 🪀 |
| Sweet Candy | 🍬 |
| Carousel Ride | 🎠 |
| Teddy Bear | 🧸 |
| Toy Dart | 🎯 |
| Golden Trophy | 🏆 |

### 🎨 Visual Effects
- **Rainbow animated background** — continuously color change hunchha
- **Floating stars** — background ma stars udirahanxa
- **Confetti explosion** — correct answer ra winner ma
- **Star burst** — sahi answer click garyo ki spot ma stars phutxa
- **Mascot character** — 3 sahi answer ma badlinchhha (🐣🦄🐼🦁🐸🦋)
- **Progress bar** — kati questions bhayo dekhaauxa

---

## 📚 Curriculum Content

### 🔤 English (A to Z)
| Letter | Word | Picture |
|--------|------|---------|
| A | Apple | 🍎 |
| B | Ball | ⚽ |
| C | Cat | 🐱 |
| D | Dog | 🐶 |
| E | Elephant | 🐘 |
| ... | ... | ... |
| Z | Zebra | 🦓 |

### 🔢 Math (1 to 50)
- 1 dekhi 50 samma numbers
- Number emoji samet (1️⃣ 2️⃣ ... 🔟)
- Random wrong choices generate hunxa

### 🇳🇵 Nepali Barnamala (क to ह)
| Akshar | Shabd | Emoji |
|--------|-------|-------|
| क | काक (Crow) | 🐦 |
| ख | खरायो (Rabbit) | 🐇 |
| ग | गाई (Cow) | 🐄 |
| ... | ... | ... |
| ह | हात (Hand) | ✋ |

### 🕉️ Hindi Barnamala (अ to ह)
| Akshar | Shabd | Emoji |
|--------|-------|-------|
| अ | अनार (Pomegranate) | 🍎 |
| आ | आम (Mango) | 🥭 |
| इ | इमली (Tamarind) | 🌿 |
| ... | ... | ... |
| ह | हाथी (Elephant) | 🐘 |

---

## 🛠️ Technical Details

### Tech Stack
```
Frontend:   Pure HTML5 + CSS3 + Vanilla JavaScript
Audio:      Web Speech API + Web Audio API
Animations: CSS Keyframes + JavaScript DOM
Fonts:      Comic Sans MS / Chalkboard SE (kids-friendly)
Icons:      Unicode Emoji (no external assets needed)
```

### File Structure
```
kids_learn_win_game.html    ← Sabai kura ek file ma (single file)
README.md                   ← Yo file
```

### Browser Support
| Browser | Support |
|---------|---------|
| Chrome (Android/Desktop) | ✅ Full |
| Firefox | ✅ Full |
| Safari (iOS) | ✅ Full |
| Edge | ✅ Full |
| Samsung Internet | ✅ Full |

---

## 📱 Mobile Ma Kasari Use Garnu

### Option 1: Direct Browser Ma Open Garnu (Sabai bhanda sajilo)
1. `kids_learn_win_game.html` file mobile ma copy garnu
2. File Manager bata open garnu → Chrome select garnu
3. Game suru!

### Option 2: PWA — Home Screen Ma App Jastai Install Garnu
1. Chrome ma HTML file open garnu
2. Menu (⋮) → **"Add to Home Screen"** click garnu
3. Icon naam deu → **Add** press garnu
4. Home screen ma game ko icon dekhinxa — app jastai!

### Option 3: GitHub Pages ma Host Garera APK Banaaunu
1. **GitHub.com** ma free account banau
2. New repository: `learn-win-game`
3. `kids_learn_win_game.html` → rename to `index.html` → upload
4. Settings → Pages → Branch: main → Save
5. Live URL milxa: `https://username.github.io/learn-win-game/`
6. **MIT App Inventor** (ai2.appinventor.mit.edu) ma:
   - WebViewer add garnu
   - HomeUrl: upako GitHub URL
   - Build → APK download!

---

## 🎮 Khelne Tarika (How to Play)

```
1. Subject choose garnu (English / Math / Nepali / Hindi)
2. Screen ma ek thulo Letter ya Number dekhinxa
3. Tala 4 vata picture cards dekhinxan
4. Sahi card ma CLICK/TAP garnu
5. ✅ Sahi = Stars + Sound + "Wow! Great!"
6. ❌ Galat = Gentle shake + "Try Again!"
7. Har 5 sahi jawab pachi 🎁 Gift Box aauxa
8. Gift box tap garnu → Prize reveal!
```

---

## 🔧 Customize Garnu Mildaina

### Naya Prize Thapne
`PRIZES` array ma thapnu:
```javascript
{emoji:'🎪', name:'Circus Ticket', voice:'a circus ticket'},
```

### Naya Letter/Word Thapne
Subject ko `items` array ma thapnu:
```javascript
{letter:'A', name:'Ant', emoji:'🐜',
  choices:[{e:'🐜',n:'Ant'},{e:'🌸',n:'Flower'},{e:'🚗',n:'Car'},{e:'🐟',n:'Fish'}]
}
```

### Winner Trigger Change Garnu
Default: har 5 sahi → Winner. Change garnu:
```javascript
if (state.score % 5 === 0) {  // 5 lai 3 ya 10 ma change garna milxa
```

---

## 🐛 Known Issues / Limitations

| Issue | Reason | Solution |
|-------|--------|---------|
| Voice kaam nagarne | Browser le block garchha | First tap pachi voice suru hunxa (browser policy) |
| APK ma kaam nagarne | WebView le APIs block garchha | GitHub Pages + MIT App Inventor use garnu |
| Hindi/Nepali voice accent | System voice depend garcha | Google TTS app install garnu |

---

## 📊 Game Statistics (Tracked In-Game)

- ⭐ **Current Score** — yो session ko score
- 🏆 **Best Score** — highest score
- ❤️ **Lives** — 3 lives (galat garyo ki ek kam hunxa)
- 🔥 **Streak** — lagai sahi answer ko count

---

## 👨‍💻 Developer Notes

- **Single file design** — kुनै external dependency chhaina, internet bina kaam garxa
- **Mobile-first** — clamp() CSS function use garera sabai screen ma fit hunxa
- **No localStorage** — browser compatibility ko lagi in-memory state use gariyeko
- **Emoji-based graphics** — kुनै image file download garna pardaina

---

## 📄 License

Yo project **free** xa — personal, educational, ra commercial use ko lagi freely use garna mildaina.

---

## 🙏 Credits

- **Game Design & Development:** Claude AI (Anthropic)
- **Concept:** Inventory Management App Developer
- **Target Users:** Nursery / Play Group Children (Age 2-6)
- **Speech:** Web Speech API (Browser Built-in)
- **Audio:** Web Audio API (Browser Built-in)

---

## 📞 Support

Kुनै problem aaayo bhaney ya naya feature chahiyo bhaney — game developer lai samparka garnu! 🎉

---

*Made with ❤️ for little learners everywhere!*
*सानो बच्चाहरूको लागि मायाले बनाइयो! 🌟*
