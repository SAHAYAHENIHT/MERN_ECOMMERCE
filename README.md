# MERN E-commerce

A full-stack online store with a customer shop and an admin area, built with React, Redux Toolkit, Express and MongoDB.

## What the app covers

- Product listing, search, cart, addresses, orders and reviews
- Admin pages for products and orders
- JWT sign-in, Cloudinary image upload and PayPal checkout

## Run it

```bash
git clone https://github.com/SAHAYAHENIHT/MERN_ECOMMERCE.git
cd MERN_ECOMMERCE
npm install
npm install --prefix Frontend
```

Copy the settings listed in `demo.env.txt` into a `.env` file with your own values, and add `VITE_WEB3FORMS_KEY=<your key>` to `Frontend/.env`. Then run `npm run start` for the server and `npm run dev` inside `Frontend` for the site.
