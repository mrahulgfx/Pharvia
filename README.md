# Pharvia

An online pharmacy storefront for India. Search medicines, set your delivery pincode on a 3D globe that zooms into a street map, and fill a cart.

**[Live demo](https://pharvia-med.vercel.app)**

![Pharvia home page with medicine search, popular medicines and shortcuts](docs/home.jpg)

This is a portfolio project, not a real pharmacy. No medicines are sold and no payments are taken.

## Features

- **Delivery location:** enter a 6-digit pincode and a globe turns to the spot, then hands over to a street map with a pin. It uses India Post and OpenStreetMap data.
- **Medicine search:** a `Ctrl K` search box, filters by form, sorting and eight categories.
- **Cart:** quantities, bill summary and PLUS member prices, saved across reloads.
- **Accounts:** sign up and log in from a dialog, with a password strength meter and inline errors.
- **Accessibility:** keyboard-friendly menus and dialogs, visible focus and reduced-motion support.

## What works today

| Area | Status |
|:--|:--|
| Storefront, search, cart, delivery map | Working |
| Sign up and log in | API included, using bcrypt and JWT |
| Product catalogue | 10 sample medicines stored in the frontend |
| Prescription upload | Screen only: checks and previews files, doesn't send them |
| Checkout, offer codes, PLUS membership | Screens only |

## Run it locally

You need Node.js 20 or later. Accounts and the cart also need a MongoDB database.

```bash
git clone https://github.com/mrahulgfx/Pharvia.git
cd Pharvia/Client
npm install
```

Create `Client/.env`:

```
VITE_BASE_URL=http://localhost:5000
VITE_BASE_REGISTER=http://localhost:5000
```

Then run `npm run dev` and open http://localhost:5173.

For accounts, start the API in a second terminal from the `Pharvia` folder:

```bash
cd Server
npm install
cp .env.example .env   # add MONGO_URI and JWT_SECRET
node server.js
```

## Built with

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS 4, Radix UI, Framer Motion, Leaflet, cobe
- **Backend:** Node.js, Express, MongoDB, JWT

## License

[MIT](LICENSE)
