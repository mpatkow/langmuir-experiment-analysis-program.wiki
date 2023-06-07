**Currently Disabled**

## Command Format

## Command List

| Command | Description |
|---|---|
| `explorer` | opens the system's file browser allowing the user to import file(s) to program |
| `delete` | removes the selected file(s) from the program |
| `zoom` | sets the graph to zoom mode |
| `pan` | sets the graph to pan mode |
| `save` | saves the raw graph data |
| `saveimage` | saves a snapshot of the graph |
| `settings` | opens the settings tab |
| `savgol` | performs a savgol filter on selected file(s) <br /> <br /> **Options:** <br /> `-polyorder` integer following specifies the polynomial order used to fit the data. Defaults to 3. <br /> `-winlen` integer following specifies the window length passed to savgol function. Defaults to 53. |
| `derivative` | calculates the derivative of the data <br /> <br /> **Options:** <br /> `-o` integer following specifies the order of the derivative. In other words, how many times dy/dx is calculated. Defaults to 1. |
| `power` | each y value is raised to specified power, defaulting to 2 <br /> <br /> **Options:** <br /> `-o` integer following specifies the order of the power. Defaults to 2. |
| `abs` | returns the absolute value of each element; (x,y) becomes (x, \|y\|) |
| `rescale` | rescales the graph as specified by the [button's documentation](https://github.com/Theallpro1/langmuir-experiment-analysis-program/wiki/Navigating-the-Graph#rescale)|
| `isat` | performs the same function as the basic isat button |
| `boxav` | calculates the box average of the selected data |
| `spline` | performs a spline on the data <br /> <br /> **Options:** <br /> `-p` integer following specifies number of points. Defaults to 1000. |
| `average` | averages the selected file(s) |
| `ln` | takes the natural logarithm of the selected file(s) |
| `trim` | trims the selected graph between the cursors |
| `hide` | toggles the selected graph(s) between visible and hidden |