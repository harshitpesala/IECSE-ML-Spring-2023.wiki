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

