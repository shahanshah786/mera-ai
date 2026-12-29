# mera-ai
# Personal Assistant

Gemini AI par chalne wala chat assistant, jo mobile aur computer dono par khulta hai.

**Live:** https://shahanshah786.github.io/mera-ai/

## Features
- Type karke ya 🎤 bolkar sawal puchhiye
- ＋ se photo, camera, PDF ya text file bhejiye (10 MB se chhoti)
- Jawab live type hota dikhta hai
- Neela glowing theme

## Kaise kaam karta hai
`index.html` (GitHub Pages) → Cloudflare Worker → Gemini API

API key sirf Cloudflare Worker ke secret `GEMINI_KEY` mein rehti hai, code mein nahi.

## Setup
1. [Google AI Studio](https://aistudio.google.com) se API key banayein.
2. Cloudflare Worker banakar usme `worker.js` ka code lagayein aur `SITE` mein apni GitHub site ka address likhein.
3. Worker mein `GEMINI_KEY` naam ka Secret add karein.
4. `index.html` mein `API` wali line mein apne Worker ka link likhein.
5. GitHub repo mein **Settings → Pages** se site on karein.

## API key badalna
Cloudflare → Workers & Pages → mera-ai → Settings → `GEMINI_KEY` edit karke **Deploy** karein.

## Dhyan dein
- Page refresh karne par chat mit jaati hai.
- Free tier ki limit hai. Private jaankari na bhejein.
- Site ka link jiske paas hoga, wo aapki limit use karega.
