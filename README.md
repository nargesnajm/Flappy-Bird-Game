# پرنده پرنده — Vue 3 + Vite + Tailwind

یک کلون ساده از Flappy Bird برای تمرین مفاهیم:
- گیم‌لوپ با `setInterval`
- برخورد (Collision Detection)
- رویدادهای کیبورد و ماوس/تاچ
- مدیریت امتیاز و ذخیره رکورد با `localStorage`
- UI زیبا با TailwindCSS

## اجرای سریع (همین پروژه)

1) پیش‌نیازها: [Node.js LTS](https://nodejs.org) نصب باشد.
2) داخل پوشه پروژه:
```bash
npm i
npm run dev
```
سپس آدرس لوکال که ترمینال می‌دهد را در مرورگر باز کنید.

برای نسخه تولید:
```bash
npm run build
npm run preview
```

## ساخت از صفر (Vue + Vite + Tailwind)

> اگر می‌خواهید خودتان از صفر بسازید:

```bash
# 1) ایجاد پروژه
npm create vite@latest flappy-bird-vue-tailwind -- --template vue
cd flappy-bird-vue-tailwind

# 2) نصب Tailwind
npm i -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# 3) تنظیم tailwind.config.js
# content را به این مقدار تغییر دهید:
#  content: ['./index.html', './src/**/*.{vue,js,ts}']

# 4) استایل‌ها
# فایل src/styles.css بسازید و این‌ها را بگذارید:
#  @tailwind base;
#  @tailwind components;
#  @tailwind utilities;

# 5) در src/main.js فایل styles.css را ایمپورت کنید
#  import './styles.css'

# 6) اجرا
npm i
npm run dev
```

## کنترل‌ها
- Space یا کلیک: پرش
- عبور از هر لوله: +1 امتیاز
- با هر 10 امتیاز سرعت افزایش می‌یابد
- رنگ لوله‌ها تصادفی تغییر می‌کند
- دکمه Restart در پایان بازی
- بهترین رکورد در `localStorage` ذخیره می‌شود

## ساختار پوشه‌ها
```
.
├── index.html
├── package.json
├── postcss.config.js
├── tailwind.config.js
├── vite.config.js
└── src
    ├── App.vue
    ├── main.js
    ├── styles.css
    └── components
        ├── GameCanvas.vue
        ├── GameOverModal.vue
        ├── ScoreBoard.vue
        └── UiButton.vue
```

موفق باشید و لذت ببرید! 🎮