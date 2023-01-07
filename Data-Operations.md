Data operations modify existing files. Unless otherwise specified, they leave the original data intact, and instead create a second file containing the results. The result file is automatically imported into the analysis program.

## Data Smoothing

The data smoothing operations are located under the "Smoothing" label in the upper right region of the program.

### Savgol Filter

The uppermost button, "S-G Filter", performs a savgol filter on the selected file(s). Multiple files may be selected.

Command: savgol

### Box Average

The following button, "box average", calculates the box average of the selected file(s). The box average is the average of each element and its neighbors. The first and last elements remain constant:

![equation](https://latex.codecogs.com/svg.image?y_i%20=%20%5Cfrac%7B1%7D%7B3%7D%5Csum%20%20(y_%7Bi-1%7D%20&plus;%20y_i%20&plus;%20y_%7Bi&plus;1%7D))

Command: boxav

## Math

### Derivative

The "f'" button, located under the math tab, calculates the derivative of the selected graph using ?. Multiple graphs may be selected.

### Square

The "f^2" button returns the square of the selected graph.

### Absolute Value

The "|f|" button returns the absolute value of the selected graph.

### Natural Logarithm

The "ln f" button returns the natural logarithm of the selected graph.

## Operations



## Miscellaneous