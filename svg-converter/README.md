# SVG Converter

SVG Converter is a browser app for making SVG logos and icons recolorable with CSS. It replaces supported fill and stroke colors with `currentColor`, which lets the artwork follow the CSS `color` of the surrounding text or component when used inline. You can convert individual SVG files or process a batch from a ZIP archive. File processing happens locally in your browser.

## Run locally

Install Node.js 22.12 or later and npm. From the repository root, run:

```sh
cd svg-converter
npm install
npm run dev
```

Open the URL shown in the terminal, usually `http://localhost:5173/`. Press **Ctrl+C** in the terminal to stop the server.

## Convert and download SVGs

1. Drag one or more `.svg` files or a `.zip` containing SVGs into **Add your files**. You can also click the drop area to choose files.
2. When conversion finishes, use **Logo color** in **Preview** to see how the artwork looks in different colors. The picker affects the preview only.
3. Inspect any result marked **Review recommended**. Gradients, patterns, filters, or references to external images may change the appearance of the converted artwork.
4. Use the download button on a result to save its `-currentcolor.svg` file, or choose **Download all** to save the batch as `currentcolor-logos.zip`.

The converter keeps `none` fills and strokes and renders recognized white or near-white paints as white. For SVGs with embedded raster artwork, it uses an alpha mask to recolor the artwork.

## Use a converted SVG on a website

Insert the downloaded SVG markup directly into your HTML and set the CSS `color` on the SVG or its parent. For example, give a wrapper the class `brand-logo` and place the SVG inside it.

```css
.brand-logo {
  color: #1d4ed8;
}
```

An SVG loaded through an `<img>` tag cannot inherit `color` from the surrounding page.

## Test and build

From the `svg-converter` directory, run:

```sh
npm test
npm run build
npm run preview
```

The build writes the production files to `svg-converter/dist/`. The preview command serves that build locally.
