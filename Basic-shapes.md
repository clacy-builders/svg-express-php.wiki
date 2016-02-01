## The `rect` element
```php
$svg->rect([25, 25], 120, 100);
$svg->rect([155, 25], 120, 100, 20, 20);
```

The generated markup:

```svg
<svg width="100%" height="8em" viewbox="0 0 300 150">
    <rect x="25" y="25" width="120" height="100"/>
    <rect x="155" y="25" width="120" height="100" rx="20" ry="20"/>
</svg>
```

… should look like this:

<svg width="100%" height="8em" viewbox="0 0 300 150">
	<rect x="25" y="25" width="120" height="100"/>
	<rect x="155" y="25" width="120" height="100" rx="20" ry="20"/>
</svg>

## The `circle` element
```php
$svg->circle([150, 75], 60);
```

The generated markup:

```svg
<svg width="100%" height="8em" viewbox="0 0 300 150">
    <circle cx="150" cy="75" r="60"/>
</svg>
```

… should look like this:

<svg width="100%" height="8em" viewbox="0 0 300 150">
	<circle cx="150" cy="75" r="60"/>
</svg>

## The `ellipse` element
```php
$svg->ellipse([150, 75], 80, 60);
```

The generated markup:

```svg
<svg width="100%" height="8em" viewbox="0 0 300 150">
    <ellipse cx="150" cy="75" rx="80" ry="60"/>
</svg>
```

… should look like this:

<svg width="100%" height="8em" viewbox="0 0 300 150">
	<ellipse cx="150" cy="75" rx="80" ry="60"/>
</svg>

## The `line` element
```php
$svg->line([10, 102], [290, 48])->setStyle(array(
        'stroke' => '#690',
        'stroke-width' => 10,
        'stroke-dasharray' => '20,15,10,15',
        'stroke-linecap' => 'round'));
```

The generated markup:

```svg
<svg width="100%" height="8em" viewbox="0 0 300 150">
    <line x1="10" y1="102" x2="290" y2="48" style="stroke: #690;stroke-width: 10;stroke-dasharray: 20,15,10,15;stroke-linecap: round"/>
</svg>
```

… should look like this:

<svg width="100%" height="8em" viewbox="0 0 300 150">
	<line x1="10" y1="102" x2="290" y2="48" style="stroke: #690;stroke-width: 10;stroke-dasharray: 20,15,10,15;stroke-linecap: round"/>
</svg>

## The `polyline` element
```php
$points = [[25, 130], [75, 66], [125, 104], [175, 56], [225, 20], [275, 43]];
$svg->polyline($points)->setStyle(array(
        'fill' => 'none',
        'stroke' => '#690',
        'stroke-width' => 5,
        'stroke-dasharray' => '10,5'));

```

The generated markup:

```svg
<svg width="100%" height="8em" viewbox="0 0 300 150">
    <polyline points="25,130 75,66 125,104 175,56 225,20 275,43" style="fill: none;stroke: #690;stroke-width: 5;stroke-dasharray: 10,5"/>
</svg>
```

… should look like this:

<svg width="100%" height="8em" viewbox="0 0 300 150">
	<polyline points="25,130 75,66 125,104 175,56 225,20 275,43" style="fill: none;stroke: #690;stroke-width: 5;stroke-dasharray: 10,5"/>
</svg>

## The `polygon` element
```php
$points = '150,25 179.39,115.45 102.45,59.55 197.55,59.55 120.61,115.45';
$svg->polygon($points)->setStyle('fill-rule: evenodd');
```

The generated markup:

```svg
<svg width="100%" height="8em" viewbox="0 0 300 150">
    <polygon points="150,25 179.39,115.45 102.45,59.55 197.55,59.55 120.61,115.45" style="fill-rule: evenodd"/>
</svg>
```

… should look like this:

<svg width="100%" height="8em" viewbox="0 0 300 150">
	<polygon points="150,25 179.39,115.45 102.45,59.55 197.55,59.55 120.61,115.45" style="fill-rule: evenodd"/>
</svg>

### The `star()` method
This method calculates the points for a regular star polygon and appends a `polygon` element with
a corresponding `point` attribute.
```php
$svg->star([50, 75], 5, 50);
$svg->star([150, 75], 5, 50, 19);
$svg->star([250, 75], 5, 50, [21, 35]);
```

The generated markup:

```svg
<svg width="100%" height="8em" viewbox="0 0 300 150">
    <polygon points="50,25 97.552825814758,59.549150281253 79.389262614624,115.45084971875 20.610737385376,115.45084971875 2.4471741852423,59.549150281253"/>
    <polygon points="150,25 161.16791979356,59.628677106876 197.55282581476,59.549150281253 168.07007380961,80.871322893124 179.38926261462,115.45084971875 150,94 120.61073738538,115.45084971875 131.92992619039,80.871322893124 102.44717418524,59.549150281253 138.83208020644,59.628677106876"/>
    <polygon points="250,25 258.54146950459,55.815545389505 276.01006889171,51.58042877744 297.55282581476,59.549150281253 270.88495980273,77.195097728621 280.31088913246,92.5 279.38926261462,115.45084971875 254.36614550717,95.54109961541 242.72309082138,109.23516602568 220.61073738538,115.45084971875 231.81346652053,85.5 215.19173366211,78.658496214368 202.44717418524,59.549150281253 234.39395866497,60.948257266464 235.76421749235,43.025908982509"/>
</svg>
```

… should look like this:

<svg width="100%" height="8em" viewbox="0 0 300 150">
	<polygon points="50,25 97.552825814758,59.549150281253 79.389262614624,115.45084971875 20.610737385376,115.45084971875 2.4471741852423,59.549150281253"/>
	<polygon points="150,25 161.16791979356,59.628677106876 197.55282581476,59.549150281253 168.07007380961,80.871322893124 179.38926261462,115.45084971875 150,94 120.61073738538,115.45084971875 131.92992619039,80.871322893124 102.44717418524,59.549150281253 138.83208020644,59.628677106876"/>
	<polygon points="250,25 258.54146950459,55.815545389505 276.01006889171,51.58042877744 297.55282581476,59.549150281253 270.88495980273,77.195097728621 280.31088913246,92.5 279.38926261462,115.45084971875 254.36614550717,95.54109961541 242.72309082138,109.23516602568 220.61073738538,115.45084971875 231.81346652053,85.5 215.19173366211,78.658496214368 202.44717418524,59.549150281253 234.39395866497,60.948257266464 235.76421749235,43.025908982509"/>
</svg>