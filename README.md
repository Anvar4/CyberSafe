# CyberSafe

Kiberxavfsizlikni oʻzbek tilida oʻrganish uchun veb-platforma: video darslar, qoʻllanmalar va testlar bir joyda.

Demo: [cyber-safe-tau.vercel.app](https://cyber-safe-tau.vercel.app)

## Imkoniyatlar

- **Video darslar**: mavzular boʻyicha 20 ta dars
- **Qoʻllanmalar**: PDF kitoblarni saytning oʻzida oʻqish
- **Testlar**: 90 dan ortiq savollik bankdan tasodifiy 25 tasi, 30 daqiqa vaqt, yakunda natija va xatolar tahlili
- **Hisob**: email va parol, Google yoki GitHub orqali kirish (Firebase Authentication)
- Koʻp beriladigan savollar vidjeti va tungi rejim

## Texnologiyalar

React 18, TypeScript, Vite, Tailwind CSS, Radix UI, Firebase, Zustand, React Hook Form, Zod

## Ishga tushirish

```bash
git clone https://github.com/Anvar4/CyberSafe.git
cd CyberSafe
npm install
```

Loyiha ildizida `.env` fayl yarating va Firebase Console'dagi (Project settings, Your apps) qiymatlarni yozing:

```env
VITE_API_KEY=
VITE_AUTH_DOMAIN=
VITE_PROJECT_ID=
VITE_STORAGE_BUCKET=
VITE_MESSAGING_SENDER_ID=
VITE_APP_ID=
```

Soʻng ishga tushiring:

```bash
npm run dev
```

`npm run build` loyihani `dist/` papkasiga yigʻadi, `npm run preview` esa yigʻilgan versiyani koʻrsatadi.

## Tuzilishi

```text
public/
|- data/lesson.json    # Video darslar roʻyxati
|- materials/          # PDF qoʻllanmalar
src/
|- components/         # auth, shared (testlar, navbar) va ui komponentlari
|- data/               # Test savollari (4 ta JSON fayl)
|- firebase/           # Firebase ulanishi
|- pages/              # Sahifalar
```

Yangi video dars uchun `public/data/lesson.json` ni, yangi savol uchun `src/data/` dagi fayllarni tahrirlang.
