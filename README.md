# Studio Lunela (Студио Лунела)

A one-page demo website for a hair and beauty salon. The page is in Macedonian, with an English switch.

The salon is invented. The phone number, opening hours and location are sample details.

## Features

- Cover video in an oval that opens to full screen on scroll, with a pause button
- Hair coloring section where visitors try six shades on drawn hair
- Photo cards for extensions, bridal hair and makeup, with colored powder on hover (tap on phones)
- Preparation tips for each service, with a background video
- Contact details and a map with an animated scissors pin
- Works on phones and computers, and turns motion off for visitors who ask their device for less motion

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page: text, styles and code |
| `cover.mp4` | Cover video |
| `cover.jpg` | Still picture shown before the video loads |
| `prepare.mp4` | Background video in the "Before your visit" section |
| `prepare.jpg` | Still picture shown before that video loads |
| `extensions.jpg` | Extensions photo |
| `bridal.jpg` | Bridal photo |
| `makeup.jpg` | Makeup photo |
| `map.jpg` | Map of central Skopje |

Keep all files in the same folder, because `index.html` loads them by name.

## View it on your computer

Download the files and open `index.html` in a browser. There is nothing to install or build. The fonts load from Google Fonts, so they need an internet connection.

## Put it online with GitHub Pages

1. Upload all the files to the main folder of your repository.
2. Open **Settings**, then **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder, then save.

GitHub shows the address of your site on the same page once it is ready.

## Change the details

**Phone and opening hours:** find `const SALON` near the end of `index.html`:

```js
const SALON={
  phone:'070 000 000',
  hours:{mk:'Пон – Саб, 09:00 – 20:00',en:'Mon – Sat, 09:00 – 20:00'}
};
```

The booking buttons call this phone number.

**Texts:** the Macedonian text is inside each element, and the English text is in its `data-en` attribute. Change both.

**Photos and video:** replace a file with a new one of the same name.

**Location:** `map.jpg` is a picture, so a new address needs a new map picture. Also change the address text and the two Google Maps links in `index.html`.

## Credits

- Extensions photo: [Yovanka Loria Salon](https://unsplash.com/photos/person-with-long-wavy-blonde-hair-_0acJIzFw-0) on Unsplash
- Bridal photo: [Ruvim Fomin](https://unsplash.com/photos/woman-in-white-wedding-dress-nKsev-cGRuA) on Unsplash
- Makeup photo: [Kate Laine](https://unsplash.com/photos/a-close-up-of-a-makeup-brush-on-a-black-background-6ZXJFyTCZ_w) on Unsplash
- Map: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Keep this credit visible on the map.
- Fonts: Forum and Manrope, from Google Fonts

The photos are used under the [Unsplash License](https://unsplash.com/license). The two videos were supplied by the site owner. Check their licenses before using the site for a real business.
