# BuyFlow — Профессиональный сервис байерских закупок

Веб-платформа для индивидуального байера, помогающая клиентам из Казахстана покупать товары в зарубежных интернет-магазинах с доставкой.

## Стек
- Next.js 14 (App Router)
- Tailwind CSS
- TypeScript
- Vercel

## Запуск локально

```powershell
npm install
npm run dev
```

Сайт будет доступен по адресу `http://localhost:3000`.

## Развёртывание на Vercel

1. Залейте код в репозиторий на GitHub.
2. Подключите репозиторий в [Vercel Dashboard](https://vercel.com).
3. Добавьте переменную окружения `DATABASE_URL` (строка подключения к PostgreSQL).
4. Нажмите **Deploy**.

## Структура

```
src/
  app/          # Маршруты Next.js
  components/   # UI-компоненты (button, card, input, badge)
```
