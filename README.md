# Juul van Orsouw — CV

Personal CV website built with HTML, Tailwind CSS, and vanilla JavaScript. Bilingual (English 🇬🇧 / Dutch 🇳🇱) with a language toggle.

## 🚀 Deploy to GitHub Pages

1. **Create a new GitHub repository** (e.g. `cv` or `juulvanorsouw.github.io`)
2. **Add your profile photo:** place your photo at `assets/img/profile.jpg`
3. **Push all files** to the `main` branch
4. Go to **Settings → Pages** in your repo
5. Under *Source*, select **Deploy from a branch → main → / (root)**
6. Your CV will be live at `https://yourusername.github.io/cv/`

## 📁 File structure

```
cv/
├── index.html          ← Main CV (English + Dutch toggle)
├── assets/
│   └── img/
│       └── profile.jpg ← Add your photo here!
└── README.md
```

## ✏️ Updating content

All content lives in `index.html`. Search for `translations` in the `<script>` section — two objects (`en` and `nl`) hold every text string.

## 🛠 Tech stack

- Tailwind CSS via CDN
- Font Awesome 6 for icons
- Google Fonts — Inter + Poppins
- Vanilla JavaScript (no build step needed)