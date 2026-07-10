here i use tailwind css for framework and image source , i take ss from insomniac spiderman 2 game.

# InertiaCompare

InertiaCompare renders two stacked images — a "before" and an "after" — within a single container, revealing one over the other through a draggable vertical divider. The divider's position is updated continuously via `requestAnimationFrame`, easing toward the pointer's target position each frame rather than jumping instantly. This produces a fluid, physically inspired feel that distinguishes it from standard clip-path comparison sliders.

The component has no external dependencies and is implemented as a single self-contained HTML file, making it easy to drop into any project or use as a standalone demo.

## Preview
![Alt text](img.png)
## Features

- Before/after image comparison with a draggable divider
- Smooth, inertia-like motion via linear interpolation (lerp) and `requestAnimationFrame`
- Full mouse and touch input support
- Responsive full-viewport layout
- No external libraries or build steps required

## Tech Stack

- HTML5
- CSS3 (custom styling, `clip-path` for image reveal)
- Vanilla JavaScript (no frameworks or dependencies)

## Project Structure

```
InertiaCompare/
├── compare-slider.html   # Main component: markup, styling, and slider logic
├── before.jpg             # "Before" image sample
├── after.jpg               # "After" image sample
└── README.md
```

## How It Works

1. Two images are stacked absolutely within a container: `img-after` as the base layer and `img-before` on top, clipped with `clip-path` to reveal only a portion of it.
2. On pointer or touch interaction, a `targetPercent` value is updated to reflect the divider's intended position.
3. An animation loop continuously interpolates the current position (`currentPercent`) toward `targetPercent` using an easing factor, then applies the result to the `clip-path` of the "before" image and the divider's horizontal position.
4. This separation between the target position and the animated position is what produces the trailing, inertia-like effect.

## Getting Started

No build process or dependencies are required.

1. Clone or download this repository.
2. Replace `before.jpg` and `after.jpg` with your own image pair if desired (same dimensions recommended for best results).
3. Open `compare-slider.html` directly in a browser, or serve it via any static file server.

## Usage

- Click and drag the vertical divider (or touch and drag on mobile) to reveal more of the "before" or "after" image.
- The divider will ease smoothly toward the pointer position rather than jumping instantly.

## Customization

- **Easing speed**: adjust the interpolation factor (`0.15` by default) in the `animate()` function — lower values produce a slower, more pronounced trailing effect; higher values make the motion feel snappier.
- **Initial position**: adjust `targetPercent` and `currentPercent` initial values (default `0.5`, i.e. centered).
- **Divider styling**: modify the `.slider` and `.slider::before` CSS rules to change the handle's appearance.

## License

This project is free to use for learning and personal or commercial projects.
