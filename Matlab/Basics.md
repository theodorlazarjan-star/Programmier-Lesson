# Summary of MATLAB Onramp

## Basic Syntax

<table>
<thead><tr><th align="left">Example</th><th align="left">Description</th></tr></thead>
<tbody>

<tr>
<td>

```matlab
x = pi
```

</td>
<td>Create variables and assign values with the equal sign (=).<br>The left side (x) is the variable name, and the right side (pi) is its value.</td>
</tr>
<tr>
<td>

```matlab
y = sin(-5)
```

</td>
<td>Provide inputs to a function using parentheses.</td>
</tr>
</tbody>
</table>

## Desktop Management

<table>
<thead><tr><th align="left">Function</th><th align="left">Example</th><th align="left">Description</th></tr></thead>
<tbody>

<tr>
<td><code>save</code></td>
<td>

```matlab
save data.mat
```

</td>
<td>Save your current workspace to a MAT-file.</td>
</tr>
<tr>
<td><code>load</code></td>
<td>

```matlab
load data.mat
```

</td>
<td>Load the variables in a MAT-file to the workspace.</td>
</tr>
<tr>
<td><code>clear</code></td>
<td>

```matlab
clear
```

</td>
<td>Clear all variables from the workspace.</td>
</tr>
<tr>
<td><code>clc</code></td>
<td>

```matlab
clc
```

</td>
<td>Clear all text from the Command Window.</td>
</tr>
<tr>
<td><code>format</code></td>
<td>

```matlab
format long
```

</td>
<td>Change how numeric output appears in the Command Window.</td>
</tr>
</tbody>
</table>

## Array Types

<table>
<thead><tr><th align="left">Example</th><th align="left">Description</th></tr></thead>
<tbody>

<tr>
<td>

```matlab
4
```

</td>
<td>scalar</td>
</tr>
<tr>
<td>

```matlab
[3 5]
```

</td>
<td>row vector</td>
</tr>
<tr>
<td>

```matlab
[1;3]
```

</td>
<td>column vector</td>
</tr>
<tr>
<td>

```matlab
[3 4 5; 6 7 8]
```

</td>
<td>matrix</td>
</tr>
</tbody>
</table>

## Evenly Spaced Vectors

<table>
<thead><tr><th align="left">Example</th><th align="left">Description</th></tr></thead>
<tbody>

<tr>
<td>

```matlab
1:4
```

</td>
<td>Create a vector from 1 to 4, spaced by 1, using the colon operator (:).</td>
</tr>
<tr>
<td>

```matlab
1:0.5:4
```

</td>
<td>Create a vector from 1 to 4, spaced by 0.5.</td>
</tr>
<tr>
<td>

```matlab
linspace(1,10,5)
```

</td>
<td>Create a vector with 5 elements. The values are evenly spaced from 1 to 10.</td>
</tr>
</tbody>
</table>

## Matrix Creation

<table>
<thead><tr><th align="left">Example</th><th align="left">Description</th></tr></thead>
<tbody>

<tr>
<td>

```matlab
rand(2)
```

</td>
<td>Create a square matrix with 2 rows and 2 columns.</td>
</tr>
<tr>
<td>

```matlab
zeros(2,3)
```

</td>
<td>Create a rectangular matrix with 2 rows and 3 columns of 0s.</td>
</tr>
<tr>
<td>

```matlab
ones(2,3)
```

</td>
<td>Create a rectangular matrix with 2 rows and 3 columns of 1s.</td>
</tr>
</tbody>
</table>

## Array Indexing

<table>
<thead><tr><th align="left">Example</th><th align="left">Description</th></tr></thead>
<tbody>

<tr>
<td>

```matlab
A(end,2)
```

</td>
<td>Access the element in the second column of the last row.</td>
</tr>
<tr>
<td>

```matlab
A(2,:)
```

</td>
<td>Access the entire second row.</td>
</tr>
<tr>
<td>

```matlab
A(1:3,:)
```

</td>
<td>Access all columns of the first three rows.</td>
</tr>
<tr>
<td>

```matlab
A(2) = 11
```

</td>
<td>Change the value of the second element of an array to 11.</td>
</tr>
</tbody>
</table>

## Array Operations

<table>
<thead><tr><th align="left">Example</th><th align="left">Description</th></tr></thead>
<tbody>

<tr>
<td>

```matlab
[1 2; 3 4] + 1
```

```text
ans =
     2     3
     4     5
```

</td>
<td>Perform array addition.</td>
</tr>
<tr>
<td>

```matlab
[1 1; 1 1]*[2 2; 2 2]
```

```text
ans =
     4     4
     4     4
```

</td>
<td>Perform matrix multiplication.</td>
</tr>
<tr>
<td>

```matlab
[1 1; 1 1].*[2 2; 2 2]
```

```text
ans =
     2     2
     2     2
```

</td>
<td>Perform element-wise multiplication.</td>
</tr>
</tbody>
</table>

## Multiple Outputs

<table>
<thead><tr><th align="left">Example</th><th align="left">Description</th></tr></thead>
<tbody>

<tr>
<td>

```matlab
[xrow,xcol] = size(x)
```

</td>
<td>Save the number of rows and columns in x to two different variables.</td>
</tr>
<tr>
<td>

```matlab
[xMax,idx] = max(x)
```

</td>
<td>Calculate the maximum value of x and its corresponding index value.</td>
</tr>
</tbody>
</table>

## Documentation

<table>
<thead><tr><th align="left">Example</th><th align="left">Description</th></tr></thead>
<tbody>

<tr>
<td>

```matlab
doc randi
```

</td>
<td>Open the documentation page for the randi function.</td>
</tr>
</tbody>
</table>

## Plots

<table>
<thead><tr><th align="left">Example</th><th align="left">Description</th></tr></thead>
<tbody>

<tr>
<td>

```matlab
plot(x,y,"ro--",LineWidth=5)
```

</td>
<td>Plot a red (r) dashed (--) line with a circle (o) marker, with a heavy line width.</td>
</tr>
<tr>
<td>

```matlab
hold on
```

</td>
<td>Add the next line to the existing plot.</td>
</tr>
<tr>
<td>

```matlab
hold off
```

</td>
<td>Create new axes for the next plotted line.</td>
</tr>
<tr>
<td>

```matlab
title("My Title")
```

</td>
<td>Add a title to a plot.</td>
</tr>
<tr>
<td>

```matlab
xlabel("x")
ylabel("y")
```

</td>
<td>Add labels to axes.</td>
</tr>
<tr>
<td>

```matlab
legend("a","b","c")
```

</td>
<td>Add a legend to a plot.</td>
</tr>
</tbody>
</table>

## Tables

<table>
<thead><tr><th align="left">Example</th><th align="left">Description</th></tr></thead>
<tbody>

<tr>
<td>

```matlab
data.HeightYards
```

</td>
<td>Extract the variable HeightYards from the table data.</td>
</tr>
<tr>
<td>

```matlab
data.HeightMeters = data.HeightYards*0.9144
```

</td>
<td>Derive a table variable from existing data.</td>
</tr>
</tbody>
</table>

## Logical Indexing

<table>
<thead><tr><th align="left">Example</th><th align="left">Description</th></tr></thead>
<tbody>

<tr>
<td>

```matlab
[5 10 15] > 12
```

</td>
<td>Compare the elements of a vector to the value 12.</td>
</tr>
<tr>
<td>

```matlab
v1(v1 > 6)
```

</td>
<td>Extract all elements of v1 that are greater than 6.</td>
</tr>
<tr>
<td>

```matlab
x(x==999) = 1
```

</td>
<td>Replace all values in x that are equal to 999 with the value 1.</td>
</tr>
</tbody>
</table>

## Programming

<table>
<thead><tr><th align="left">Example</th><th align="left">Description</th></tr></thead>
<tbody>

<tr>
<td>

```matlab
if x > 0.5
    y = 3
else
    y = 4
end
```

</td>
<td>If x is greater than 0.5, set y to 3.<br><br>Otherwise, set y to 4.</td>
</tr>
<tr>
<td>

```matlab
for c = 1:3
    disp(c)
end
```

</td>
<td>The loop counter (c) progresses through the values 1:3 (1, 2, and 3).<br><br>The loop body displays each value of c.</td>
</tr>
</tbody>
</table>
