# Summary of MATLAB Onramp

## Basic Syntax

| Example | Description |
| --- | --- |
| <code>x = <a href="https://www.mathworks.com/help/matlab/ref/pi.html">pi</a></code> | Create variables and assign values with the equal sign (=).<br>The left side (x) is the variable name, and the right side (pi) is its value. |
| <code>y = <a href="https://www.mathworks.com/help/matlab/ref/sin.html">sin</a>(-5)</code> | Provide inputs to a function using parentheses. |

## Desktop Management

| Function | Example | Description |
| --- | --- | --- |
| <code><a href="https://www.mathworks.com/help/matlab/ref/save.html">save</a></code> | <code><a href="https://www.mathworks.com/help/matlab/ref/save.html">save</a> data.mat</code> | Save your current workspace to a MAT-file. |
| <code><a href="https://www.mathworks.com/help/matlab/ref/load.html">load</a></code> | <code><a href="https://www.mathworks.com/help/matlab/ref/load.html">load</a> data.mat</code> | Load the variables in a MAT-file to the workspace. |
| <code><a href="https://www.mathworks.com/help/matlab/ref/clear.html">clear</a></code> | <code><a href="https://www.mathworks.com/help/matlab/ref/clear.html">clear</a></code> | Clear all variables from the workspace. |
| <code><a href="https://www.mathworks.com/help/matlab/ref/clc.html">clc</a></code> | <code><a href="https://www.mathworks.com/help/matlab/ref/clc.html">clc</a></code> | Clear all text from the Command Window. |
| <code><a href="https://www.mathworks.com/help/matlab/ref/format.html">format</a></code> | <code><a href="https://www.mathworks.com/help/matlab/ref/format.html">format</a> long</code> | Change how numeric output appears in the Command Window. |

## Array Types

| Example | Description |
| --- | --- |
| `4` | scalar |
| `[3 5]` | row vector |
| `[1;3]` | column vector |
| `[3 4 5; 6 7 8]` | matrix |

## Evenly Spaced Vectors

| Example | Description |
| --- | --- |
| `1:4` | Create a vector from 1 to 4, spaced by 1, using the colon operator (:). |
| `1:0.5:4` | Create a vector from 1 to 4, spaced by 0.5. |
| <code><a href="https://www.mathworks.com/help/matlab/ref/double.linspace.html">linspace</a>(1,10,5)</code> | Create a vector with 5 elements. The values are evenly spaced from 1 to 10. |

## Matrix Creation

| Example | Description |
| --- | --- |
| <code><a href="https://www.mathworks.com/help/matlab/ref/double.rand.html">rand</a>(2)</code> | Create a square matrix with 2 rows and 2 columns. |
| <code><a href="https://www.mathworks.com/help/matlab/ref/zeros.html">zeros</a>(2,3)</code> | Create a rectangular matrix with 2 rows and 3 columns of 0s. |
| <code><a href="https://www.mathworks.com/help/matlab/ref/ones.html">ones</a>(2,3)</code> | Create a rectangular matrix with 2 rows and 3 columns of 1s. |

## Array Indexing

| Example | Description |
| --- | --- |
| <code>A(<a href="https://www.mathworks.com/help/matlab/ref/double.end.html">end</a>,2)</code> | Access the element in the second column of the last row. |
| `A(2,:)` | Access the entire second row. |
| `A(1:3,:)` | Access all columns of the first three rows. |
| `A(2) = 11` | Change the value of the second element of an array to 11. |

## Array Operations

| Example | Description |
| --- | --- |
| <code>[1&nbsp;2;&nbsp;3&nbsp;4]&nbsp;+&nbsp;1</code><br><code>ans&nbsp;=</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5</code> | Perform array addition. |
| <code>[1&nbsp;1;&nbsp;1&nbsp;1]*[2&nbsp;2;&nbsp;2&nbsp;2]</code><br><code>ans&nbsp;=</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4</code> | Perform matrix multiplication. |
| <code>[1&nbsp;1;&nbsp;1&nbsp;1].*[2&nbsp;2;&nbsp;2&nbsp;2]</code><br><code>ans&nbsp;=</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2</code> | Perform element-wise multiplication. |

## Multiple Outputs

| Example | Description |
| --- | --- |
| <code>[xrow,xcol] = <a href="https://www.mathworks.com/help/matlab/ref/double.size.html">size</a>(x)</code> | Save the number of rows and columns in x to two different variables. |
| <code>[xMax,idx] = <a href="https://www.mathworks.com/help/matlab/ref/double.max.html">max</a>(x)</code> | Calculate the maximum value of x and its corresponding index value. |

## Documentation

| Example | Description |
| --- | --- |
| <code><a href="https://www.mathworks.com/help/matlab/ref/doc.html">doc</a> <a href="https://www.mathworks.com/help/matlab/ref/randi.html">randi</a></code> | Open the documentation page for the randi function. |

## Plots

| Example | Description |
| --- | --- |
| <code><a href="https://www.mathworks.com/help/matlab/ref/plot.html">plot</a>(x,y,"ro--",LineWidth=5)</code> | Plot a red (r) dashed (--) line with a circle (o) marker, with a heavy line width. |
| <code><a href="https://www.mathworks.com/help/matlab/ref/hold.html">hold</a> on</code> | Add the next line to the existing plot. |
| <code><a href="https://www.mathworks.com/help/matlab/ref/hold.html">hold</a> off</code> | Create new axes for the next plotted line. |
| <code><a href="https://www.mathworks.com/help/matlab/ref/title.html">title</a>("My Title")</code> | Add a title to a plot. |
| <code><a href="https://www.mathworks.com/help/matlab/ref/xlabel.html">xlabel</a>("x")</code><br><code><a href="https://www.mathworks.com/help/matlab/ref/ylabel.html">ylabel</a>("y")</code> | Add labels to axes. |
| <code><a href="https://www.mathworks.com/help/matlab/ref/legend.html">legend</a>("a","b","c")</code> | Add a legend to a plot. |

## Tables

| Example | Description |
| --- | --- |
| `data.HeightYards` | Extract the variable HeightYards from the table data. |
| `data.HeightMeters = data.HeightYards*0.9144` | Derive a table variable from existing data. |

## Logical Indexing

| Example | Description |
| --- | --- |
| `[5 10 15] > 12` | Compare the elements of a vector to the value 12. |
| `v1(v1 > 6)` | Extract all elements of v1 that are greater than 6. |
| `x(x==999) = 1` | Replace all values in x that are equal to 999 with the value 1. |

## Programming

| Example | Description |
| --- | --- |
| <code><a href="https://www.mathworks.com/help/matlab/ref/if.html">if</a>&nbsp;x&nbsp;&gt;&nbsp;0.5</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;y&nbsp;=&nbsp;3</code><br><code><a href="https://www.mathworks.com/help/matlab/ref/else.html">else</a></code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;y&nbsp;=&nbsp;4</code><br><code><a href="https://www.mathworks.com/help/matlab/ref/end.html">end</a></code> | If x is greater than 0.5, set y to 3.<br><br>Otherwise, set y to 4. |
| <code><a href="https://www.mathworks.com/help/matlab/ref/for.html">for</a>&nbsp;c&nbsp;=&nbsp;1:3</code><br><code>&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://www.mathworks.com/help/matlab/ref/disp.html">disp</a>(c)</code><br><code><a href="https://www.mathworks.com/help/matlab/ref/end.html">end</a></code> | The loop counter (c) progresses through the values 1:3 (1, 2, and 3).<br><br>The loop body displays each value of c. |
