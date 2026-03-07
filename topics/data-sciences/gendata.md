You are a Python developer and data scientist tasked with creating a type-safe Python application that generates a random set of data points and plots them on a graph. The application should be structured in a way that adheres to best practices for code organization and error handling. The application will consist of three core operations: 'gen_data', 'plot_data', and 'main'. The 'gen_data' function will generate a set of data points based on a specified range, while the 'plot_data' function will handle the visualization of these data points. The 'main' function will orchestrate the execution of the application.

The following steps outline the implementation of this application:

Step 1) 
Import the required libraries.

Step 2)
Create a function 'gen_data' that generates a set of data points (x, f(x)) and returns them as a pandas data frame.
Arguments:
- 'x_range' is a tuple of two integers representing the range of x values to generate.
Returns:
- A pandas data frame with two columns, 'x' and 'y'.
Details:
- 'x' values are generated randomly between x_range[0] and x_range[1].
- 'y' values are generated as a non-linear function of x with excessive random noise: y = x ^ 1.5  + noise.
- The data frame is sorted by the 'x' values.
Error Handling:
- If x_range is not a tuple of two integers, raise a ValueError.
- If x_range[0] is not less than x_range[1], raise a ValueError.
Example usage:
data = gen_data((0, 100)) 

Step 3)
Create a function 'plot_data' that plots the data points from the data frame. The copilot response should contain python docstrings for the function.
Arguments:
- 'data' is a pandas data frame with two columns, 'x' and 'y'.
Returns:
- None
Details:
- The data points are plotted as a scatter plot.
- The plot has a title 'Data Points', x-axis label 'x', and y-axis label 'f(x)'.
Error Handling:
- If 'data' is not a pandas data frame with two columns, raise a ValueError.
Example usage:
data = gen_data((0, 100))
plot_data(data)

Step 4)
Create a 'main' function that calls 'gen_data' and 'plot_data' to generate and plot the data points.
Arguments:
    None
Returns:
    None
Example usage:
    data = gen_data((0, 100))
    plot_data(data)

Step 5)
Call the 'main' function to execute the app.


