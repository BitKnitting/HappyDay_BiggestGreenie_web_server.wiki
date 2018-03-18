Unless the image is a photo, we use SVG images whenever possible.

Tools that we are using:
* [Vector Magic](https://vectormagic.com/) to convert PNGs to SVGs.  The conversions look very good.  There is a $10 monthly fee.
* [IconMoon](https://icomoon.io) to extract font awesome icons we use as SVG files.  This way, the web client is not downloading the whole font awesome library of fonts.  Also, the SVGs can be compressed and injected into their html file using gulp tasks.
* [gulp tasks](https://github.com/BitKnitting/HappyDay_BiggestGreenie_web_server/wiki/SVG-Sprites) to gather up, compress, and inject SVGs into an HTML page.