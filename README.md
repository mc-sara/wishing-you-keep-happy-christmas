**English** | [中文](README.zh-CN.md)

# Wishing you keep happy

An interactive 3D Christmas kirigami greeting card, opened in a web browser.

**Playable file:** [`wishing-you-keep-happy-christmas.html`](wishing-you-keep-happy-christmas.html)

## What this is

This is an interactive 3D Christmas kirigami greeting card, delivered as a single HTML file. Open it in a desktop browser to see a midnight Christmas stage and open the card yourself.

The sample card uses a watercolor Christmas-tree cover and seven interior portraits. Four cover options are bundled in the HTML and also included in [`covers/`](covers/).

## How to use

1. Download [`wishing-you-keep-happy-christmas.html`](wishing-you-keep-happy-christmas.html).
2. Open it in a desktop browser (double-click the file, or drag it into a browser window).
3. Click the card, or press **O**, to open it.
4. Drag, or press **T**, to flip to the back.
5. After it opens, click a cutout or a floating photo to upload your own picture. The picture is stored in that browser's localStorage.
6. To change the front, click one of the four cover thumbnails at the bottom of the page. The choice is remembered in that browser. You can also open the file with a link such as `wishing-you-keep-happy-christmas.html?cover=cover-01-santa-lantern`.

GitHub's file preview will not play the 3D interaction. Download the HTML and open the file locally.

**On a phone:** Download the HTML and open it in a browser (GitHub's file preview will not show the 3D effect). In portrait, after the card opens, the full two-page spread stays on screen, including the complete letter: Dear, / Wishing you keep happy. / Love, Sara. Side decorations hide while it is open. Tap to open and photo upload still work. The desktop layout is unchanged.

## Choose a cover

The sample opens with **Christmas tree** (`covers/cover-03-christmas-tree.jpg`). All four watercolor fronts are bundled in the HTML; use the thumbnails at the bottom of the page to switch:

| File | Cover |
| --- | --- |
| [`covers/cover-01-santa-lantern.jpg`](covers/cover-01-santa-lantern.jpg) | Santa walking through a snowy forest with a lantern |
| [`covers/cover-02-puppy-gifts.jpg`](covers/cover-02-puppy-gifts.jpg) | A golden puppy in a red scarf, with gifts in the snow |
| [`covers/cover-03-christmas-tree.jpg`](covers/cover-03-christmas-tree.jpg) | A decorated Christmas tree under the moon (default) |
| [`covers/cover-04-sleigh-reindeer.jpg`](covers/cover-04-sleigh-reindeer.jpg) | Santa's sleigh and reindeer over a winter forest |

The same files in [`covers/`](covers/) are 5:7 JPEGs you can reuse elsewhere.

## Inside message

```
Dear,
Wishing you keep happy.
Love, Sara.
```

## Preview

Closed front on the midnight Christmas stage.

![Closed card front: midnight green stage, Christmas tree on the left, moon above, gold ornaments on the right, falling snow, watercolor Christmas-tree cover in the center](preview/01-closed-front-christmas-stage.png)

Front paint catching the light.

![Tilted card front, the Christmas-tree painting catching the moonlight](preview/02-front-paint-catching-light.png)

Opened kirigami interior, with the pop-up tree and snowflake.

![Opened paper-cut interior: round, oval, and star cutouts, a pop-up tree and snowflake, and the handwritten message](preview/03-opened-kirigami-interior.png)

Floating polaroids and gold frames after the card opens.

![After the card opens, polaroids and small gold frames float over the interior](preview/04-opened-floating-photos.png)

The back.

![Pale pink back of the card, reading Wishing you keep happy](preview/05-back.png)

## Features

- Midnight Christmas stage: tree, gold ornaments, falling snow, and a moon
- A 3D folded card with a paint finish that catches the light
- A paper-cut / kirigami interior with a pop-up tree and snowflake
- Floating polaroids and gold frames after the card opens
- Four bundled covers you can switch from the page
- There is no wreath

## Credits

Built by extending Ann Nguyen's interactive greeting-card skill: [interactive-greeting-card-skill](https://github.com/annnguyentt/interactive-greeting-card-skill).

Credit Ann Nguyen: <https://x.com/ann_nnng>

Licensed under [MIT](LICENSE).
