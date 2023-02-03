# Matplotlib

Matplotlib is python's library for data visualization, After working on your entire dataset, you would obviously need some logical conclusion to it, here is where Matplotlib comes to play.

Matplotlib is easily the most used and the easiest to implement among all the libraries in python. Before we start,


> We suggest you follow up on the Numpy resources before moving ahead on this page

So Matplotlib can be divided into 3 sections (depending on its use and easy implementation):

1. Pylab interface (similar to MATLAB) – Pyplot tutorial.
2. Matplotlib frontend or API
3. Backends – drawing devices or renderers.
This wiki will be basically covering Pyplot. Best way to learn about this library is by implementing other stuffs and learning these libraries on the go.

> Advice: You are suggested to get accustomed to reading long documentations because well, you'll know soon enough...

Refer here for installation tutorial:
https://matplotlib.org/users/installing.html

Youtube:
https://www.youtube.com/watch?v=-llHYUMH9Dg

Lastly this video playlist is amazing for matplotlib, covers more than enough stuffs:
https://www.youtube.com/playlist?list=PLQVvvaa0QuDfefDfXb9Yf0la1fPDKluPF

# Pyplot Tutorial
Pyplot is an object of Matplotlib which has numerous amount of command style functions, making matplotlib implementation similar to that of Matlab.
> NOTE: Text in the bar if explanation of the code provided, it is upto the reader if they want to read it or not.

Lets start simple

```python
import matplotlib.pyplot as plt
fig,ax_list = plt.subplots(2,2)
fig.suptitle('Hello World')
plt.show()
```
![image](https://user-images.githubusercontent.com/96125778/216582713-7f120cc6-fe84-4b3c-9c8d-2c185c546c8c.png)

> The first line imports matplotlib package's module pyplot. This is the module that has various functions that make the function of matplotlib similar to that of Matlab.
> Instead of accessing each of the functions by writing matplotlib.pyplot.insert-function-name, we make it easier by using the 'as' keyword to give a smaller user-defined name such as 'plt'(convention). Hence now we can call every function as : plt.subplots(...) (Instead of matplotlib.pyplot.figure()).
> The figure keeps track of child Axes (Refer above Figure to understand Figure :P)
> Axes : This is what you think of as 'a plot', it is the region of the image with the data space. The axes consists of 2(2D) or 3(3D) child axis. A given figure can have multiple Axes.
> Axis : These are the number-line-like objects. They take care of setting the graph limits and generating the ticks (the marks on the axis) and ticklabels (strings labeling the ticks). The location of the ticks is determined by a Locator object and the ticklabel strings are formatted by a Formatter. The combination of the correct Locator and Formatter gives very fine control over the tick locations and labels.
> The second line indicates the subplots to the figure. Subplots basically divides the figure to multiple axes. Hence it returns, 1, the Figure itself in which it has made the subplots, and 2, it returns a list of the Axes. i.e. it has no axes. The 3rd line provides the title(SuperTitle) to the figure.

Each of these axes can be further referred to and made specific changes to. Here the number of axes are 4, i.e. the (2,2) represents 2 rows and 2 columns respectively.
> Each of these axes can be further referred to and made specific changes to. Here the number of axes are 4, i.e. the (2,2) represents 2 rows and 2 columns respectively.

## Using individual axes

```python
import matplotlib.pyplot as plt
plt.plot(1,2)
plt.show()
```
> Dont be shocked if you didn't get any output other than the axes on this one. Infact it is exactly the way it is supposed to be because the plot is actually showing a dot. Except that the color of the dot is exactly that of the screen. Add an attribute to the plot() function. Rewrite code with :
```python
plt.plot(1,2,'bo')
```
> The b in 'bo' indicates the color blue and the o indicates the shape of each point. Hence this code prints a blue colored 'o' shaped dot on the location 1,2(x,y).

## To make Coordinates and join them
```python
plt.plot([1,2,3],[3,4,5],'bo')
plt.show()
```
> We can also pass a list of x coordinates into the first argument and a list of y coordinates into the second argument to plot the points. To join these points to make a line, just dont specify the attribute 'bo'. By default the attribute is 'b-' which is a blue straight line.
> The subplot() command specifies numrows, numcols, fignum where fignum ranges from 1 to numrows*numcols.
> Observe that the coordinates in the above figure is (1,3),(2,4),(3,5).

## Working on Multiple figure and Axes(Subplots)
```python
import matplotlib.pyplot as plt


plt.figure(1)                # the first figure
plt.subplot(211)             # read as 2nd row 1st col 1st subplot
plt.plot([1, 2, 3],'bo')
plt.subplot(212)             # the second subplot in the first figure
plt.plot([4, 5, 6])


plt.figure(2)                # a second figure
plt.plot([4, 5, 6])          # creates a subplot(111) by default

plt.figure(1)                # figure 1 current; subplot(212) still current
plt.subplot(211)             # make subplot(211) in figure1 current
plt.title('Easy as 1, 2, 3') # subplot 211 title
```
> Observe how the figure is used to address the specific plot that you want to edit. This is one of the major use of having figure.
> When the Y axis is not specified, the coordinates are supposed to be stated as say in plt.plot([4,5,6]) gives the coordinates, (4,0) , (5,1) , (6,2).
> plt.subplot(211) can also be written as plt.subplot(2,1,1) which is plt.subplot(nrow,ncol,index) where the index is the position of the figure from left to right. NOTE: all the values in subplot must be < than 10.



