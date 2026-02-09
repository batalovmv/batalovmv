# Привет, я Михаил Баталов
### Fullstack Developer (React · Node.js · TypeScript · Python)

📍 Москва
📧 Email: batalov94@gmail.com
📱 Telegram: [@batalovmv](https://t.me/batalovmv)

---

## 🚀 О себе

Fullstack-разработчик с коммерческим опытом и фокусом на React + TypeScript + Node.js.
Строю real-time платформы, интеграции с AI-провайдерами и production-ready веб-приложения.
Самостоятельно проектирую архитектуру, настраиваю CI/CD и довожу проекты до продакшена.

---

## 🛠 Технический стек

### Frontend
React, TypeScript, Redux Toolkit, Zustand, React Query, React Router, Tailwind CSS, CSS Modules, Vite, framer-motion, Socket.IO client, PWA, i18next, React Hook Form

### Backend
Node.js, Express, TypeScript, Socket.IO, PostgreSQL, Prisma, Redis, BullMQ, Firebase (Auth / Firestore / Storage / Cloud Functions), JWT, Passport (OAuth), S3, Nginx

### Python / AI
Python, aiohttp, Pydantic, OpenAI API, Anthropic Claude API, Google Gemini API, edge-tts, ElevenLabs, faster-whisper, ChromaDB (RAG), OBS WebSocket

### DevOps & Tools
Docker, GitHub Actions (CI/CD), PM2, Sentry, OpenTelemetry, pnpm monorepo, Git

### Боты
Telegram (grammY), Twitch, YouTube Live, VK Video Live

---

## 📂 Проекты

### MemeLab — платформа для активации мемов на стримах
> [GitHub](https://github.com/batalovmv/memalerts) · [memelab.ru](https://memelab.ru/)

Платформа для активации мемов на стримах через channel points и другие механики. Зрители запускают мемы за баллы/монеты, стример управляет каталогом и настройками через дашборд. OBS overlay для отображения алертов на стриме.

**Архитектура:** pnpm monorepo (`apps/backend`, `apps/frontend`, `packages/api-contracts`)

- **Frontend:** React SPA (Vite) + Tailwind CSS, Redux Toolkit, Zustand, React Query, React Router, framer-motion, i18next, Socket.IO client, Sentry
- **Backend:** Express + TypeScript, Socket.IO (real-time), PostgreSQL (Prisma), Redis, BullMQ (очереди), Twitch OAuth (Passport), S3, Sentry, OpenTelemetry
- **Боты:** Twitch, YouTube Live, VK Video — чтение чата и активация мемов через channel points
- **Инфраструктура:** GitHub Actions CI/CD, beta/production среды, PM2, Nginx
- **Подход:** contract-first API (Zod schemas), layered architecture (handler → service → repository → prisma), runtime validation

**Стек:** React, TypeScript, Redux Toolkit, Zustand, React Query, Tailwind CSS, Vite, Express, Socket.IO, PostgreSQL, Prisma, Redis, BullMQ, S3, Sentry, Docker

---

### MemeLab Neiro — AI-компаньон для стримов
> [GitHub](https://github.com/batalovmv/memlab-neiro) · [neiro-api.memelab.ru](https://neiro-api.memelab.ru)

AI-ассистент, который смотрит стрим вместе со зрителями — читает чат, анализирует происходящее на экране и комментирует как реальный зритель. Учится на реакциях чата и улучшается со временем.

- **Multi-provider LLM:** OpenAI (routine), Claude (сложный юмор), Gemini Flash (vision) — двухуровневая маршрутизация с контролем бюджета
- **Stream Vision:** захват экрана через OBS WebSocket + анализ скриншотов через LLM
- **Self-learning:** адаптивная настройка стиля, частоты ответов и длины на основе реакций чата
- **TTS/STT:** Edge TTS + ElevenLabs (с failover), faster-whisper (распознавание речи)
- **RAG:** векторная БД (ChromaDB) для хранения и переиспользования удачных ответов
- **Чат-платформы:** Twitch, YouTube Live, VK Video Live
- **Десктоп:** GUI-лаунчер для Windows (.exe), OBS Dock (веб-панель)
- **Инфраструктура:** Docker, GitHub Actions CI/CD, автообновление через GitHub Releases

**Стек:** Python, aiohttp, OpenAI API, Anthropic Claude API, Google Gemini API, edge-tts, ElevenLabs, faster-whisper, ChromaDB, OBS WebSocket, SQLite, Docker

---

### Alla Cosmetology — сайт косметолога + админ-панель + Telegram-бот
> [GitHub](https://github.com/batalovmv/alla) · [batalovmv.github.io/alla](https://batalovmv.github.io/alla/)

Сайт-визитка с каталогом процедур, формой записи и полноценной админ-панелью. Telegram-бот для уведомлений и управления записями.

- **Публичная часть:** каталог процедур (фильтры, бесконечный скролл), страница процедуры, отзывы, контакты с формой записи
- **Админ-панель:** CRUD процедур, отзывов, контактов; модерация; загрузка изображений; управление клиентами
- **UX:** per-route Suspense + Skeleton, scroll reveal (IntersectionObserver), prefetch страниц (hover/idle), PWA
- **SEO:** мета-теги, OG/Twitter, Schema.org, robots.txt, sitemap.xml
- **Telegram-бот:** grammY, бронирование процедур, уведомления, админ-функции, расписание
- **Деплой:** GitHub Pages (frontend), VPS (бот), Firebase Cloud Functions

**Стек:** React, TypeScript, Redux Toolkit, React Hook Form, CSS Modules, Vite, Firebase (Auth / Firestore / Storage), Sentry, recharts, grammY, PWA, GitHub Actions

---

## 💼 Опыт работы

### Junior JavaScript Developer — «Трудовой Ресурс»
*Август 2022 – Февраль 2023*

Разработка веб-приложения для автоматизации внутренних процессов компании.

- Реализовал полный жизненный цикл заказов (создание → модерация → исполнение → завершение)
- Сверстал ~70% интерфейсов по макетам Figma
- Рефакторинг ~40% legacy-кода → улучшил читаемость и снизил число ошибок
- Настроил авторизацию на JWT и подключил MySQL / MS SQL Server
- Контейнеризировал проект в Docker

**Стек:** TypeScript, React, Redux, SCSS, AntD, MUI, Vite, Node.js, MS SQL Server, JWT, Docker

---

## 🎓 Образование

**Бакалавр мировой экономики и торговли**
Zhejiang University of Finance and Economics (2017–2022)

### Дополнительное обучение
- Курсы «JavaScript Fullstack Developer» (2022)
- Интенсив по React (2024)
- Самостоятельное изучение ML/AI (2024 — н.в.)

---

## 🌍 Языки
- Русский — родной
- Английский — B2
- Китайский — A2
