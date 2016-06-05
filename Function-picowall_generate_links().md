this function will return the result of [picowall()](https://github.com/iazami/picowall/wiki/Function-picowall()) as HTML.

## Usage

```PHP
<?php picowall_generate_links($size,$option,$sep,$id); ?>
```

### Parameters

* $size (Required) -  you should at least define a width and height but also you can define multiple sizes (width,height,option|width,height,option|... width,height,option).

* $option (Optional) (Default: auto) - define the way that you want to resize (auto|exact|crop) if you don't define this attribute then the script will automatically decide how to handle it. keep in mind that this attribute will make a global effect on each size block that you didn't define an option for it.

* $id (Optional) (Default: null) -  if you use this function outside the loop then you have to define the id of post that you want to fetch photo from.

## Example

resize then crop the first one and then for other ones just resize to exact width/height. then separate the results with a dash

```PHP
<?php picowall_generate_links("800,600,crop|1920,1080|150,150", "exact", "-"); ?>
```