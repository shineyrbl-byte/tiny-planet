# Tiny Planet

A planet so small that you can walk around it before your chai gets cold.

**Play it: https://shineyrbl-byte.github.io/tiny-planet/**

![Tiny Planet](screenshot.png)

## How to play

Walk with the arrow keys and jump with the space bar. On a phone, drag anywhere to walk. Five people have each lost something, and twelve stars have fallen down. You can carry one thing at a time. The compass button helps if you are lost.

## How it works

There is no 3D library. The ground is a ball of 1280 triangles drawn on a plain canvas, and every place is a direction from the middle of the planet. Walking turns that direction, so if you walk straight on, you come home. A test checks exactly that.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
