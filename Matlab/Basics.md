### Summary of MATLAB Onramp

#### Basic Syntax

<table>
<thead><tr><th>Example</th><th>Description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><samp>x&nbsp;=&nbsp;pi</samp></td>
<td valign="top">Create variables and assign values with the equal sign (=).<br>The left side (x) is the variable name, and the right side (pi) is its value.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>y&nbsp;=&nbsp;sin(-5)</samp></td>
<td valign="top">Provide inputs to a function using parentheses.</td>
</tr>
</tbody>
</table>

#### Desktop Management

<table>
<thead><tr><th>Function</th><th>Example</th><th>Description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><samp>save</samp></td>
<td valign="top"><samp>save&nbsp;data.mat</samp></td>
<td valign="top">Save your current workspace to a MAT-file.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>load</samp></td>
<td valign="top"><samp>load&nbsp;data.mat</samp></td>
<td valign="top">Load the variables in a MAT-file to the workspace.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>clear</samp></td>
<td valign="top"><samp>clear</samp></td>
<td valign="top">Clear all variables from the workspace.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>clc</samp></td>
<td valign="top"><samp>clc</samp></td>
<td valign="top">Clear all text from the Command Window.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>format</samp></td>
<td valign="top"><samp>format&nbsp;long</samp></td>
<td valign="top">Change how numeric output appears in the Command Window.</td>
</tr>
</tbody>
</table>

#### Array Types

<table>
<thead><tr><th>Example</th><th>Description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><samp>4</samp></td>
<td valign="top">scalar</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>[3&nbsp;5]</samp></td>
<td valign="top">row vector</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>[1;3]</samp></td>
<td valign="top">column vector</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>[3&nbsp;4&nbsp;5;&nbsp;6&nbsp;7&nbsp;8]</samp></td>
<td valign="top">matrix</td>
</tr>
</tbody>
</table>

#### Evenly Spaced Vectors

<table>
<thead><tr><th>Example</th><th>Description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><samp>1:4</samp></td>
<td valign="top">Create a vector from 1 to 4, spaced by 1, using the colon operator (:).</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>1:0.5:4</samp></td>
<td valign="top">Create a vector from 1 to 4, spaced by 0.5.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>linspace(1,10,5)</samp></td>
<td valign="top">Create a vector with 5 elements. The values are evenly spaced from 1 to 10.</td>
</tr>
</tbody>
</table>

#### Matrix Creation

<table>
<thead><tr><th>Example</th><th>Description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><samp>rand(2)</samp></td>
<td valign="top">Create a square matrix with 2 rows and 2 columns.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>zeros(2,3)</samp></td>
<td valign="top">Create a rectangular matrix with 2 rows and 3 columns of 0s.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>ones(2,3)</samp></td>
<td valign="top">Create a rectangular matrix with 2 rows and 3 columns of 1s.</td>
</tr>
</tbody>
</table>

#### Array Indexing

<table>
<thead><tr><th>Example</th><th>Description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><samp>A(end,2)</samp></td>
<td valign="top">Access the element in the second column of the last row.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>A(2,:)</samp></td>
<td valign="top">Access the entire second row.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>A(1:3,:)</samp></td>
<td valign="top">Access all columns of the first three rows.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>A(2)&nbsp;=&nbsp;11</samp></td>
<td valign="top">Change the value of the second element of an array to 11.</td>
</tr>
</tbody>
</table>

#### Array Operations

<table>
<thead><tr><th>Example</th><th>Description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><samp>[1&nbsp;2;&nbsp;3&nbsp;4]&nbsp;+&nbsp;1<br>ans&nbsp;=<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5</samp></td>
<td valign="top">Perform array addition.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>[1&nbsp;1;&nbsp;1&nbsp;1]*[2&nbsp;2;&nbsp;2&nbsp;2]<br>ans&nbsp;=<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4</samp></td>
<td valign="top">Perform matrix multiplication.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>[1&nbsp;1;&nbsp;1&nbsp;1].*[2&nbsp;2;&nbsp;2&nbsp;2]<br>ans&nbsp;=<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2</samp></td>
<td valign="top">Perform element-wise multiplication.</td>
</tr>
</tbody>
</table>

#### Multiple Outputs

<table>
<thead><tr><th>Example</th><th>Description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><samp>[xrow,xcol]&nbsp;=&nbsp;size(x)</samp></td>
<td valign="top">Save the number of rows and columns in x to two different variables.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>[xMax,idx]&nbsp;=&nbsp;max(x)</samp></td>
<td valign="top">Calculate the maximum value of x and its corresponding index value.</td>
</tr>
</tbody>
</table>

#### Documentation

<table>
<thead><tr><th>Example</th><th>Description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><samp>doc&nbsp;randi</samp></td>
<td valign="top">Open the documentation page for the randi function.</td>
</tr>
</tbody>
</table>

#### Plots

<table>
<thead><tr><th>Example</th><th>Description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><samp>plot(x,y,"ro--",LineWidth=5)</samp></td>
<td valign="top">Plot a red (r) dashed (--) line with a circle (o) marker, with a heavy line width.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>hold&nbsp;on</samp></td>
<td valign="top">Add the next line to the existing plot.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>hold&nbsp;off</samp></td>
<td valign="top">Create new axes for the next plotted line.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>title("My&nbsp;Title")</samp></td>
<td valign="top">Add a title to a plot.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>xlabel("x")<br>ylabel("y")</samp></td>
<td valign="top">Add labels to axes.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>legend("a","b","c")</samp></td>
<td valign="top">Add a legend to a plot.</td>
</tr>
</tbody>
</table>

#### Tables

<table>
<thead><tr><th>Example</th><th>Description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><samp>data.HeightYards</samp></td>
<td valign="top">Extract the variable HeightYards from the table data.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>data.HeightMeters&nbsp;=&nbsp;data.HeightYards*0.9144</samp></td>
<td valign="top">Derive a table variable from existing data.</td>
</tr>
</tbody>
</table>

#### Logical Indexing

<table>
<thead><tr><th>Example</th><th>Description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><samp>[5&nbsp;10&nbsp;15]&nbsp;&gt;&nbsp;12</samp></td>
<td valign="top">Compare the elements of a vector to the value 12.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>v1(v1&nbsp;&gt;&nbsp;6)</samp></td>
<td valign="top">Extract all elements of v1 that are greater than 6.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>x(x==999)&nbsp;=&nbsp;1</samp></td>
<td valign="top">Replace all values in x that are equal to 999 with the value 1.</td>
</tr>
</tbody>
</table>

#### Programming

<table>
<thead><tr><th>Example</th><th>Description</th></tr></thead>
<tbody>
<tr>
<td valign="top"><samp>if&nbsp;x&nbsp;&gt;&nbsp;0.5<br>&nbsp;&nbsp;&nbsp;&nbsp;y&nbsp;=&nbsp;3<br>else<br>&nbsp;&nbsp;&nbsp;&nbsp;y&nbsp;=&nbsp;4<br>end</samp></td>
<td valign="top">If x is greater than 0.5, set y to 3.<br><br>Otherwise, set y to 4.</td>
</tr>
</tbody>
<tbody>
<tr>
<td valign="top"><samp>for&nbsp;c&nbsp;=&nbsp;1:3<br>&nbsp;&nbsp;&nbsp;&nbsp;disp(c)<br>end</samp></td>
<td valign="top">The loop counter (c) progresses through the values 1:3 (1, 2, and 3).<br><br>The loop body displays each value of c.</td>
</tr>
</tbody>
</table>
