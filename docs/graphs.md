# From expression to picture.

Compare curves, explore a surface, and adjust the view without leaving the calculator.

<a id="plot"></a>

## Plot a pair of curves

Type this expression in the calculator. The live graph appears below the result and changes with the expression.

- Use bare x for the horizontal coordinate. Saved variables and custom function names still require $.
- The screenshot narrows the Y range so the sine and cosine curves are easy to compare.

```
plot(sin(x), cos(x))
```

> Use RAD for the usual sine and cosine curves in this example.

![Plot a pair of curves](images/plot-curves.png)

<a id="coordinates"></a>

## Use a coordinate inside a calculation

In 1.1.0 the two vectors below give a dot product of 22. The first line plots sin(22+x). The second evaluates it at x = 1 in radians. Use the second form inside a hash, which needs a fixed value.

```
sin(matmul([5,2,4],[2,2,2])+x)
sin(matmul([5,2,4],[2,2,2])+1)
```

[Browse calculator functions and examples](calculator-functions.md)

<a id="time"></a>

## Animate a graph with t

Use t for elapsed playback time in seconds, including fractions. All curves in a plot share the same clock. Try these expressions one at a time in RAD at 1× speed. In Settings → Calc, set Graph loop (seconds) to a whole number from 1 to 3600. By default, t counts from 0 up to 60 and then repeats. Set it to 1 for the fraction of each second. For a smooth loop, choose a duration that completes a whole number of cycles. For example, sin(x-pi*t) repeats every two seconds in RAD.

- `sin(x-2*pi*t)` — Move a sine wave to the right by one wavelength every second.
- `sin(x-pi*t)` — Move the wave at half speed, with a two-second cycle.
- `sin(x)*cos(t)` — Make a standing wave grow, flatten and invert.
- `sin(sqrt(x^2+y^2)-t)` — Send circular ripples outwards across a 3D surface.
- `mod(t,1)` — Repeat the fractional part of each second, from 0 up to but excluding 1.

> Pause freezes time. Play resumes it and Restart returns to zero. Choose a speed from 0.25× to 4×. Playback pauses while the graph is out of view. With reduced motion enabled, press Play to start. A saved $t and a parameter such as t in $wave(t) keep their own values.

<a id="view"></a>

## Give the graph room

Choose Open full graph to inspect it in a larger view. Drag to pan, use the graph’s zoom controls, or set explicit minimum and maximum ranges.

- Adjust X and Y ranges, then apply them.
- Enable separate colors when comparing curves.
- Reset the view if a pan or zoom takes you away from the interesting part.

<a id="custom"></a>

## Plot a custom function

Save a function with a $ prefix, then use the same name in a plot expression. Its parameter is local to the definition; x is the graph coordinate in the plot.

```
$wave(t) = sin(t)
plot($wave(x))
```

> Enter the definition first. Keep built-in sin and plot bare; include $ in both $wave(t) and $wave(x).

<a id="surfaces"></a>

## Explore 3D

Type a surface expression using bare x and y coordinates. The live 3D view updates as the expression changes.

- Left-drag to rotate the surface; right-drag to pan.
- Scroll to zoom. Adjust X and Y ranges, then choose Apply ranges.
- Use Reset view to return to the default view.

```
plot3d(sin(x) * cos(y))
```

![Explore 3D](images/plot-surface.png)

<a id="export"></a>

## Keep the result

Use the graph export controls to save an image. Workspace exports also preserve saved graph definitions, so the expression can be reused later.

> An exported image is a snapshot. Keep the graph definition when you want to edit the underlying expression again.
