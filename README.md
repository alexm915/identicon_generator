# Random Identicon Generator
This is a local identicon generator based on Minidenticons.

A simple single-page web app for generating random Minidenticons avatars and downloading them as 512x512 PNG files.

The app automatically creates a unique avatar seed, randomizes avatar parameters, renders the avatar in the browser, and allows you to download the result as a PNG image.

## Features

- Generate a unique avatar seed using `crypto.randomUUID()`
- Track used seeds locally with `localStorage`
- Generate a Minidenticons avatar from the seed
- Randomize avatar parameters:
  - saturation
  - lightness
  - background color
- Preview the avatar in the browser
- Download the avatar as a 512x512 PNG file
- No backend required
- Single HTML file

## Demo Workflow

1. Open `random_avatar.html` in a browser.
2. A new avatar is generated automatically.
3. Click **Generate New Avatar** to create another avatar.
4. Click **Download 512x512 PNG** to save the avatar locally.
