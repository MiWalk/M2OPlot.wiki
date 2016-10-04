# Applying your own style

To ensure all graphs are created with your own formatting create the plotting object with a derived version of M2OPlot
```matlab
M2O = M2OPlot_YOURFORMAT();
M2O.PlotScatter([1 2 3 4],[2 4 6 8],'PlotName','green');
```

## Creating the dervied version

First copy the M2OPlot_YOURFORMAT.m file renaming it as appropriate.
Then open this new file and edit it.

## Applying your formatting

There are two ways in which you can enforce your style.
1. By setting the theme which should be applied to every graph
2. By editing the FormatGraph method. This is applied to  every graph just after it is plotted.

### Setting the Theme


### Using FormatGraph
