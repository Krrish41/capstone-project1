# Capstone Project 1

A personal page that shows one day in the mountains, from dawn to night, while you scroll. It is made of HTML and CSS only.

Open it: https://krrish41.github.io/capstone-project1/

![Dawn: a small cabin between forest and snowy mountains, above it "I'm Krrish. a programmer."](.github/dawn.jpg)

![Night: a man at his computer behind the lit window of the cabin](.github/night.jpg)

This was my first capstone project, in May 2025: a name on a lavender sky, two clouds, and a drawing of a man at a computer. In January 2027 the sky got a landscape, and the man got a house.

Some things can be touched: a cloud, five cans on a fence, and at the cabin the lamp, the coffee, the screens and fifteen logs to shoot at.

## How the page does it without JavaScript

- The day is a set of CSS animations that follow the scroll bar instead of a clock (`animation-timeline: scroll()`). Almost all of them change only `transform`, `scale` and `opacity`, which browsers can move without painting everything anew.
- The depth is one line of arithmetic. Every layer has a distance, `--depth`, and when the camera has walked the part `w` of the way, the layer is `depth / (depth - w)` times as large. See `@keyframes walk` in `css/world.css`.
- Cloud, cans, logs and lamp are checkboxes. `:has()` sees when all five cans are down or all fifteen logs are hit, a CSS counter counts the hits, and the buttons that put them back are ordinary form resets.
- The sip of coffee is one number, `--sip`, that a transition moves from 0 to 1, and with the next click back to 0. Cup, arm and head work out their place from it with `calc()`, and the cup is at the mouth half way, so both directions look the same.
- The screens are three radio buttons. Each label lies over the screens, and only the one that comes next can be clicked.
- Mountains and trees are `clip-path` polygons in `css/shapes.css`. A small script scattered their points once, and it isn't needed any more.

The page also tells the browser to refuse scripts (`script-src 'none'`).

## Run it

```bash
git clone https://github.com/Krrish41/capstone-project1.git
```

Open `index.html` in a browser. There is nothing to install.

## Limits

Scrolling through the day needs a browser with scroll timelines: Chrome or Edge 115, Safari 26, Firefox 159, or newer. Older ones show the morning and the same text. If your system asks for less motion, the light still changes, but nothing moves by itself and the walk to the cabin becomes a cut.

## License

My code is under the [MIT License](LICENSE). The fonts Sacramento and Montserrat have their own, the SIL Open Font License, in `fonts/`.
