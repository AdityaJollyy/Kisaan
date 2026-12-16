# Kisaan 🌾

A farm-to-table marketplace where farmers sell straight to consumers, with a voice-first AI assistant and an interface in 13 Indian languages.

**Live demo:** [kisaan.vercel.app](https://kisaan.vercel.app)

## Why

Small farmers usually sell through middlemen and rarely have tools built for them. Kisaan lets a farmer list produce, take orders and chat with buyers in their own language, and lets them run their stock by simply talking to the app. Buyers get a direct line to verified local farmers.

## Features

### For consumers

- Browse products and farmers. Search products by name, filter by category, and sort by newest or price.
- See each farmer's profile, farm description, farming practices, business hours and verified badge.
- Add items to a cart (kept in the browser) and check out with **pickup** or **delivery**. Payment is cash.
- Track and cancel orders. Delivery addresses are saved for next time.
- Message farmers, with a **Translate** button on chat messages and voice input for typing.

### For farmers

- **Product management.** Add, edit and remove products with up to 5 photos each (stored on Cloudinary), price, unit, stock, organic flag, harvest date, available-until date and pickup or delivery options.
- **Orders.** Accept or reject new orders and confirm the delivery date. Stock is taken off when you accept an order and put back if it is rejected or cancelled.
- **Business hours.** Set opening hours per day of the week for pickups.
- **Farm profile.** Farm name, description, location, farming practices, social links and farm photos.
- **Verification.** Enter your mobile number and the last 4 digits of your Aadhaar. The app matches them against a mock government dataset, then sends a one-time code by SMS through Twilio Verify. Once confirmed, your profile shows a verified badge. Manual review requests are also supported.
- **AI assistant (Google Gemini 2.0 Flash).**
  - Ask farming questions by voice or text and hear the answer read back.
  - Check stock by voice, for example "how much tomato do I have?".
  - Update stock by voice, for example "add 20 kg potatoes" or "tomato 50 kilo kar do". It understands increase, decrease and set, number words in Hindi and Hinglish, and asks which product you mean when a name matches more than one.
  - Replies come back in your chosen language.
  - Speech recognition and speech output run in the browser through the Web Speech API, with adjustable voice settings.

### For admins

- Dashboard with order and farmer verification stats.
- Manage users, product categories and all orders.

### Across the app

- **13 languages:** English, Hindi, Bengali, Telugu, Marathi, Tamil, Gujarati, Kannada, Malayalam, Punjabi, Odia, Assamese and Urdu. A language picker opens on first visit, and the choice is saved to your account.
- **Location detection.** The browser's location is turned into an address through OpenStreetMap's Nominatim service, called from the API.
- **Notifications** for order events, shown in a bell menu.
- **Roles.** Consumer, farmer and admin, each with protected routes.

## Tech stack

| Area | Tools |
| --- | --- |
| Client | React 18, Vite 6, Redux Toolkit, React Router 7, Tailwind CSS 3, i18next, React Toastify, React Icons |
| API | Node.js, Express 5, Mongoose 8 |
| Database | MongoDB |
| Auth | JWT bearer tokens, bcrypt password hashing |
| AI | Google Gemini (`@google/generative-ai`) for answers, intent detection, stock parsing and translation |
| Voice | Web Speech API (speech recognition and synthesis) in the browser |
| Media | Cloudinary with `multer-storage-cloudinary` |
| SMS | Twilio Verify |
| Maps | OpenStreetMap Nominatim reverse geocoding |
| Hosting | Vercel (client and API as separate projects) |

## Architecture

```mermaid
flowchart LR
    B[React client] -->|/api, JWT| A[Express API]
    A --> DB[(MongoDB)]
    A --> G[Google Gemini]
    A --> CL[Cloudinary]
    A --> T[Twilio Verify]
    A --> N[Nominatim]
    B -.->|speech in and out| W[Web Speech API]
```

In development, Vite proxies `/api` to `http://localhost:5000`. In production, `client/vercel.json` rewrites `/api/*` to the deployed API.

### How the AI assistant handles a request

1. The farmer speaks or types. The browser turns speech into text.
2. The API asks Gemini to classify the request as a **stock question**, a **stock update** or a **farming question**, with a keyword check as a fallback.
3. Stock questions read the farmer's products. Stock updates are parsed into product, action and amount, then saved. Farming questions get a short Gemini answer.
4. The reply is translated into the farmer's language and read aloud in the browser.

### API overview

| Base route | What it covers |
| --- | --- |
| `/api/auth` | Register, log in with email or phone and password, current user |
| `/api/users` | Farmer list and profiles, own profile, business hours, language, saved addresses, admin user list |
| `/api/products` | Public listing and details, farmer create, update and delete, "my products" |
| `/api/orders` | Place, list, cancel, update status, finalize delivery, admin view |
| `/api/messages` | Send, conversations, one conversation, mark read |
| `/api/categories` | List, admin create, update and delete |
| `/api/ai` | Ask, supported languages, sample questions, speech helpers |
| `/api/translate` | Translate text between the 13 languages |
| `/api/notifications` | List, mark read |
| `/api/upload` | Product, profile and farm images |
| `/api/location` | Reverse geocoding |
| `/api/verification` | Start verification, verify or resend the code, status, manual review, admin stats |
| `/api/reviews` | Ratings from 1 to 5, one per order (API only, no review screen in the client yet) |

## Project structure

```
Kisaan/
├── api/
│   ├── controllers/      # auth, users, products, orders, messages, AI, verification, ...
│   ├── db/               # MongoDB connection
│   ├── models/           # User, FarmerProfile, Product, Order, Review, Message, Notification, OTP, ...
│   ├── routes/
│   ├── utils/            # JWT middleware, Cloudinary upload, Twilio service
│   ├── seedMockData.js   # Loads mock government records used for farmer verification
│   └── index.js
├── client/
│   └── src/
│       ├── components/   # Navbar, cards, language picker, location detector, notification bell, ...
│       ├── hooks/
│       ├── i18n/         # i18next setup and 13 translation files
│       ├── pages/        # Public, consumer, farmer/ and admin/ pages
│       ├── redux/        # Store and slices
│       └── utils/
└── docs/                 # Setup, MongoDB, Twilio and mock data guides
```

## Run it locally

You need Node.js 18 or newer, MongoDB (local or Atlas), a Google Gemini API key, a Cloudinary account and, for farmer verification, a Twilio account with a Verify service.

**1. Get the code**

```bash
git clone https://github.com/AdityaJollyy/Kisaan.git
cd Kisaan
```

**2. Start the API**

```bash
cd api
npm install
cp .env.example .env      # then fill in the values
node seedMockData.js      # optional: loads mock government records for testing verification
npm run dev               # http://localhost:5000
```

**3. Start the client** (in a second terminal)

```bash
cd client
npm install
cp .env.example .env
npm run dev               # http://localhost:5173
```

More detail is in [`docs/setup-instructions.md`](docs/setup-instructions.md), [`docs/mongodb-setup-instructions.md`](docs/mongodb-setup-instructions.md), [`docs/twilio-setup-guide.md`](docs/twilio-setup-guide.md) and [`docs/mock-government-data.md`](docs/mock-government-data.md).

### Environment variables

**API (`api/.env`)**

| Name | What it is |
| --- | --- |
| `PORT` | API port, `5000` by default |
| `NODE_ENV` | `development` or `production` |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign login tokens |
| `JWT_EXPIRE` | How long a login token lasts, for example `30d` |
| `GEMINI_API_KEY` | Google Gemini API key for the assistant and translation |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `TWILIO_ACCOUNT_SID` | Twilio account SID |
| `TWILIO_AUTH_TOKEN` | Twilio auth token |
| `TWILIO_VERIFY_SERVICE_SID` | SID of your Twilio Verify service |
| `TWILIO_PHONE_NUMBER` | Twilio phone number |

**Client (`client/.env`)**

| Name | What it is |
| --- | --- |
| `VITE_API_URL` | URL of the API, `http://localhost:5000` in development |

### Scripts

| Where | Command | What it does |
| --- | --- | --- |
| `api` | `npm run dev` | API with nodemon |
| `api` | `npm start` | API with node |
| `client` | `npm run dev` | Vite dev server |
| `client` | `npm run build` | Production build |
| `client` | `npm run preview` | Preview the production build |
| `client` | `npm run lint` | Run ESLint |

## Contact

**Aditya Jolly**
Email: [adityajolly16@gmail.com](mailto:adityajolly16@gmail.com)
GitHub: [AdityaJollyy](https://github.com/AdityaJollyy)
