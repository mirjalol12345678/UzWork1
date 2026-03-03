# UZWORK

UZWORK freelance marketplace (`Node.js + Express + Vanilla JS + Socket.io`).

## Ishga tushirish

```bash
npm install
npm start
```

Server: `http://localhost:3000`
Health: `http://localhost:3000/api/health`
Readiness: `http://localhost:3000/api/ready`

## Yangi imkoniyatlar

- Real-time chat (`joinRoom`, `sendMessage`, `editMessage`, `deleteMessage`)
- Chat xabarini long-press / right-click bilan tahrirlash va o'chirish
- Telegram uslubidagi real user chat:
  - har profil uchun `Chat ID`
  - boshqa user `Chat ID` orqali private chat boshlash
- Gigga buyurtma berilganda freelancerga ilova ichida bildirishnoma yuborish
  - endpoint: `/api/notify/order-in-app`
  - legacy endpoint: `/api/notify/order-sms` (orqaga moslik uchun qoldirilgan)
- Profil sahifasida in-app bildirishnomalar ro'yxati va tozalash tugmasi
- Chatdan chiqish tugmasi qo'shilgan
- Botga oid frontend freelancer ma'lumotlari olib tashlangan

## Backend hardening (yangilandi)

- Request ID (`X-Request-Id`) va HTTP request log
- Security headerlar (`X-Frame-Options`, `nosniff`, `Referrer-Policy`, va boshqalar)
- CORS nazorati (env orqali origin whitelist)
- API body size limit (`API_BODY_LIMIT`, default `1mb`)
- API rate-limit:
  - global API limiter
  - auth endpoint limiter (`/api/auth`)
- Graceful shutdown (`SIGINT` / `SIGTERM`)
- `/api/health` va `/api/ready` monitoring endpointlari
- JSON DB uchun atomic write (tmp + rename)

## Chat barqarorligi (1000+ user uchun)

Serverda chat uchun quyidagilar yoqilgan:

- Socket reconnect konfiguratsiyasi (`websocket + polling`)
- DM (private room) uchun qatnashchi tekshiruvi
- Xabar yuborishga per-socket rate limit
- Room xotirasini tozalash (TTL + max room count pruning)
- Har bir user uchun alohida `user:<username>` room orqali kiruvchi DM xabarlari haqida instant signal

Kerak bo'lsa env orqali sozlashingiz mumkin:

- `CHAT_RATE_WINDOW_MS` (default: `10000`)
- `CHAT_RATE_LIMIT_MESSAGES` (default: `30`)
- `ROOM_TTL_MS` (default: `259200000`)
- `ROOM_MAX_COUNT` (default: `5000`)
- `ROOM_PRUNE_INTERVAL_MS` (default: `600000`)
- `API_RATE_LIMIT_MAX` (default: `300`)
- `AUTH_RATE_LIMIT_MAX` (default: `40`)
- `API_BODY_LIMIT` (default: `1mb`)
- `CORS_ORIGINS` (comma-separated; masalan: `http://127.0.0.1:5500,http://localhost:3000`)
- `JWT_SECRET` (production uchun majburiy tavsiya)

## Vercel deploy

`vercel.json` qo'shilgan. Deploy:

```bash
npm i -g vercel
vercel
vercel --prod
```

Vercel uchun muhim:

- Backend endi serverless rejimga mos (`server.js` Vercelda `listen` qilmaydi)
- `db.json` Vercelda write qilinmaydi, memory fallback ishlaydi (cold startdan keyin ma'lumot reset bo'ladi)
- `JWT_SECRET` ni Vercel Environment Variables ichida albatta qo'ying

Tavsiya:

- To'liq real-time va doimiy DB kerak bo'lsa backendni Render/Railway/Fly.io ga qo'ying
- Vercelda frontend + yengil API ishlaydi, lekin socket/DB persist uchun doimiy server yaxshiroq
