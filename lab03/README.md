# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | _Thiti Rakdamrongphorn_ |
| **Nickname** | _Kookku_ |
| **Student ID** | _692115022_ |
| **Section** | 701 |

## How to run

```bash
cd lab03
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # Part D — open http://localhost:3000   (stop with Ctrl + C)
npm run slow     # the API waits 2 s → you should see "Loading menu…"
npm run broken   # the API returns 500 → you should see your error message
```

## Screenshot

_Add a screenshot of your page with the weather line: save it as `screenshot.png` in lab03 and it shows here._

![My Kad Café page](screenshot.png)

## What I learned today

_What i learned today is that fetch need await twice because the first waits for response to start arriving 
, And the second one , res.json(), waits for the body to be downloaded and parsed into Javascript data.
_

## AI-use statement

_I used Ai to help me by explaining the code in TODO 5 and Task 8 (weather), * I did not copy the generative code
and paste it in._
