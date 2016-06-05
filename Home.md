![PICOWALL](http://www.axgig.com/images/13284039721878765185.jpg)
<br/><br/>
 With this plugin installed, you could resize images on the fly.
just define a size and the way that you want to resize then it's done.
it is perfect for wallpaper and stock photography websites.

#### Features
* support different image formats. (PNG, JPG, JPEG, GIF)
* Intelligent sizing - No image distortion!
* Resize by exact width/height. (exact)
* Auto determine - let the script determine how to handle it. (auto)
* Resize, then crop, with the exact size and no distortion. (crop)
* Automatic download after resize.
* Powerful shortcode.

#### Languages
1. English
2. Persian (Farsi)

#### Notes

Automatic download works with a wide range of devices and browsers.

You can expect it to work for the vast majority of your users, with some common-sense limits:

* Devices without file systems like iPhone, iPad, Wii, et al. have nowhere to save the file to, sorry.
* Android support starts at 4.2 for the built-in browser, though chrome 36+ and firefox 20+ on android 2.3+ work well.
* Devices without Blob support won't be able to download Blobs or TypedArrays
* Legacy devices a[download] support can only download a few hundred kilobytes of data, and can't give the file a custom name.
* Devices without window.URL support can only download a couple megabytes of data
* IE versions of 9 and before are NOT supported because they don't support a[download] or dataURL frame locations.



## Requirements:
* PHP >= 5.3 with GD extension
* WordPress >= 3.8

## Installation

[Download the latest developer version](https://github.com/iazami/picowall/archive/master.zip) from GitHub, copy & paste it (or clone the repository) to `wp-content/plugins/` directory. Then activate it through WordPress managment.

## Translations
Translations welcome! Translators name will be credited in WordPress repository page.

To translate the plugin:

1. Fork the repository
2. Translate strings with poEdit or any other software you want.
3. Send a pull request