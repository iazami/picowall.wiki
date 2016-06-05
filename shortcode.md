if you're not familiar with programming. then use picowall shortcode to setup the script without programming knowledge.
## Usage
```
[picowall size="" option="" sep=""]
```

* size (required) - you should at least define a width and height but also you can define multiple sizes (width,height,option|width,height,option|... width,height,option).

* option (optional) (default:auto) - define the way that you want to resize (auto|exact|crop) if you don't define this attribute then the script will automatically decide how to handle it. keep in mind that this attribute will make a global effect on each size block that you didn't define an option for it.

* sep (optional) (default: non-breaking space)  - with this attribute you can define a character to separate output links from each other.

## examples
resize to exact width/height
```
[picowall size="800,600" option="exact"]
```

resize to exact width/height (multiple sizes)

```
[picowall size="800,600|1920,1080" option="exact"]
```

resize then crop the first one and then for other ones just resize to exact width/height and then separate the results with a dash (Advanced)

```
[picowall size="800,600,crop|1920,1080|150,150" option="exact" sep="-"]
```
### Note

you can see that I use a different syntax in the last example. that is a "sizing block". it means that you can define multiple sizes with different ways to resize. simply just define it like this:

with,height,option|width,height,option| .... width(n),height(n),option(n).

so use a vertical bar (|) to separate the sizing block.

keep in mind that if you don't define the option for a sizing block then the value of "option" attribute will effect on that block. and also if you don't define it there, then the script will automatically decide how to handle resizing.