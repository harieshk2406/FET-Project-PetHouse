# 🐾 PetHouse

A single-page pet adoption website built with HTML, CSS and JavaScript.

## Features

- Browse dogs, cats and rabbits
- Filter by pet type and age
- Adoption request form with name and email validation
- "Adoption pending" status after a request
- Video player for each pet
- Responsive layout with light and dark mode

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/harieshk2406/FET-Project-PetHouse.git
   ```

2. Open `pethouse.html` in a web browser.

No installation or build step is needed.

## Adding Videos

Place these files in a `videos/` folder next to the HTML file:

`buddy.mp4`, `luna.mp4`, `biscuit.mp4`, `max.mp4`, `mittens.mp4`, `daisy.mp4`, `thumper.mp4`, `shadow.mp4`

## Customising

- **Pets:** edit the `pets` array in the script.
- **Colours:** edit the CSS variables at the top of the style block.
- **Photos:** pet pictures are emoji placeholders. To use real photos, change the image source in the `render()` function.

## Limitations

This is a front-end only demo. Adoption requests are not stored or emailed, and they reset when the page is reloaded.
