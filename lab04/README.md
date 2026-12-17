# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | _Thiti Rakdamrongphorn_ |
| **Nickname** | _Kookku_ |
| **Student ID** | _692115022_ |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|---|---|
| `GET /api/hello` | 200, a welcome message |
| `GET /api/shop` | 200, the shop |
| `GET /api/menu` | 200, all 9 menu items |
| `GET /api/menu?category=drink` | 200, only the items in that category |
| `GET /api/menu/:id` | 200, one item · 404 if the id is unknown |
| `POST /api/orders` | 201, the new order · 400 if `itemId` is unknown or `qty` is not a whole number of at least 1 |
| `GET /api/orders` | 200, all orders (empty array at the start) |
| `DELETE /api/orders/:id` | 204, no body · 404 if the id is unknown |
| any other `/api` address | 404, `No route <method> <url>` |

## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._

![My Kad Café order page](screenshot.png)

## What I learned today

_A 400 error means the request contains invalid data, such as an unknown itemId or a qty below 1, while a 404 error means the address asks for something that doesn't exist, such as /api/menu/X99. My orders are gone after a restart because they are only stored in a variable in the server's memory, not in a file or database, so the list starts empty again each time._

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_
_i use Ai to explain task in app.js_
