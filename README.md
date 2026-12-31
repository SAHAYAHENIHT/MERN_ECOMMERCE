# MERN E-commerce (study copy)

**The original project is [MERN_Ecommerce by StevenSriram](https://github.com/StevenSriram/MERN_Ecommerce), and the application code is theirs.** I keep this copy to study how a full MERN store fits together. It is not my own work.

## What the app covers

- Product listing, search, cart, addresses, orders and reviews
- Admin pages for products and orders
- JWT sign-in, Cloudinary image upload and PayPal checkout

Built with React, Redux Toolkit, Express and MongoDB.

## My changes

- The contact form key now comes from the `VITE_WEB3FORMS_KEY` environment variable instead of being written in the code.

## Run it

```bash
git clone https://github.com/SAHAYAHENIHT/MERN_ECOMMERCE.git
cd MERN_ECOMMERCE
npm install
npm install --prefix Frontend
```

Copy the settings listed in `demo.env.txt` into a `.env` file with your own values, and add `VITE_WEB3FORMS_KEY=<your key>` to `Frontend/.env`. Then run `npm run start` for the server and `npm run dev` inside `Frontend` for the site.
