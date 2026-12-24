# 953261 Lab 5 — Kad Café Website (EJS)

| | |
|---|---|
| **Name** | _Thiti Rakdamrongphorn_ |
| **Nickname** | _Kookku_ |
| **Student ID** | _692115022_ |
| **Section** | 701 |

## How to run

```bash
cd lab05
npm install      # once, after git clone: downloads Express and EJS into node_modules
npm test         # Tasks 1–6
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My pages

| Address | Template | Data it gets |
|---|---|---|
| `/` | `home.ejs` | `title`, `shop` |
| `/menu` (also `?category=drink`) | `menu.ejs` | `title`, `items` |
| `/menu/:id` | `item.ejs` | `title`, `item` |
| `/menu/:id` with an unknown id (status 404) | `404.ejs` | `title` |
| `/about` | `about.ejs` | `title`, `shop` |
| any other address (status 404) | `404.ejs` | `title` |
## Screenshot

_Take a screenshot of your /menu page: save it as `screenshot.png` in lab05 and it shows here._

![My Kad Café menu page](screenshot.png)

## What I learned today

_<% %> runs JavaScript, such as a loop or an if, without printing anything. <%= %> prints a value and escapes HTML, so it's safe for data, while <%- %> prints HTML as it is, so we use it for include. We use partials to write shared parts like the header and footer once, so one change updates every page that includes them._

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_
I use Ai to explain error and learn from it in app.js
