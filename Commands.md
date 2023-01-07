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
| `derivative` | calculates the derivative of the data <br /> <br /> **Options:** <br /> `-order` integer following specifies the order of the derivative. In other words, how many times dy/dx is calculated. Defaults to 1. |