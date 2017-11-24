How to create a Taylor diagram with modified axes and data point colors that show co-located points.

A ninth example of how to create a Taylor diagram given one set of reference observations and multiple model predictions for the quantity.

This example is a variation on the fifth example (taylor5) where now a legend is added, axes titles are suppressed, and four points are co-located (i.e. overly each other). Symbols with transparent faces are used so the co-located points can be seen. The list of points are checked for those that agree within 1% of each other and reported to the screen.

All functions in the Skill Metrics Toolbox are designed to only work with one-dimensional arrays, e.g. time series of observations at a selected location. The one-dimensional data are read in as data structures via a mat file. The latter are stored in data structures in the format: ref.data, pred1.data, pred2.dat, and pred3.dat. The plot is written to a file in Portable Network Graphics (PNG) format.

The reference data used in this example are cell concentrations of a phytoplankton collected from cruise surveys at selected locations and time. The model predictions are from three different simulations that have been space-time interpolated to the location and time of the sample collection. 
![](https://github.com/PeterRochford/SkillMetricsToolbox/blob/master/Examples/taylor9_example.png)