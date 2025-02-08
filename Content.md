The goal of this week's lab is to learn how to plot different type of graphs.
In this week's lab, we started to learn what % do in Python.  This can show the remainder of the derivative of two numbers.
```python
print(10 % 2)
print(9 % 2)
0
1
```
We learned to plot different types of graphs.
We start with how to input data from a file.
While plotting the graph, we also learn how to set the scale of the x and y axis.
```python
plt.xlim(0, 13000)
plt.ylim(-5, 20)
```
how to set the color, shape, and size of the label.
```python
plt.plot(temp,mag,'b*',alpha=.2)
```
The first plot we did was a scatter plot
```python
 # open a figure
plt.figure(figsize=(7,6))

# use the plt.plot command to plot magnitude versus temperature
# plot the points using blue stars
# set alpha=.2 so you can see the points better
plt.plot(temp,mag,'b*',alpha=.2)

# limit the x range uto (0,13000) using plt.xlim()
plt.xlim(0, 13000)

# limit the x range uto (-5,20) using plt.ylim()
plt.ylim(-5, 20)

# invert the x axis so that high lumonisities are on the left
ax = plt.gca()
ax.invert_xaxis()

# invert the y axis because magnitudes are weird in that
# brighter objects have lower magnitudes
ax.invert_yaxis()

# label your x and y axis
plt.xlabel("Temperature (K)")
plt.ylabel("Magnitude")

# the sequence in the lower left is white dwarfs

# add a text label to show where the white dwarfs are
# using plt.text()  (use help(plt.text) to learn how to use it.)
plt.text(8000, 15, "White Dwarfs", fontsize=12)

# the sequence around T=5000 and magnitude=0 are giants
# add a label to show where the giants are using plt.text()
plt.text(5000, 0, "Giants", fontsize=12)
plt.show()
```
Thus, our final result is:
![Untitled](https://github.com/user-attachments/assets/51da3e11-7bde-46e5-acb3-ff9bc91c8d51)

The next type of plot is the polar plot, which can help us to plot some polar mathematical equations
```python
# create an array of radial values, r, that range from 0 to 2 with 200 steps
r = np.linspace(0, 2, 200)
# create an array of angles, theta, that is 2*np.pi*r
theta = 2 * np.pi * r


# The main plotting commands are in place below
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  # Less radial ticks
ax.set_rlabel_position(-22.5)  # Move radial labels away from plotted line
ax.grid(True)

ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()
```
![Untitled](https://github.com/user-attachments/assets/82bddc30-1858-4d0a-ac36-1e3e2eb51285)

The next assignment is to learn how a display a picture with Python. The first thing we need to do is to select and upload the image, then display it.
```python
 # code to plot your second image here
from google.colab import files
uploaded = files.upload()
myimage = image.imread("boeing 747.jpeg")
plt.imshow(myimage)   
```
![Untitled](https://github.com/user-attachments/assets/1b35250d-bfae-42c6-9e73-6670254b3b6e)
The next plot is how to fit a straight line into the data.  The code to fit a line into the graph is "np.polyfit"
```python
datafile = np.loadtxt('http://www-personal.umich.edu/~mejn/cp/data/millikan.txt')
frequency = datafile[:,0]
voltage = datafile[:,1]
c = np.polyfit(frequency,voltage,1)
xline = np.linspace(min(frequency),max(frequency),100)
yline = np.polyval(c,xline)
plt.plot(xline,yline)
plt.scatter(frequency,voltage)
plt.xlabel("Frequency (Hz)")
plt.ylabel("Voltage (V)")
```
![Untitled](https://github.com/user-attachments/assets/f6d6a79c-80a4-4c7b-aa2b-cda5bd270c69)

While plotting histogram, we need to remember replace plt.plot into plt.hist.  Also how to make a line to indicate the mean and a standard deviation away from the mean from both directions in the plot. 
```python
plt.figure(figsize=(8,6))
gauss_values = np.random.normal(size=100)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))
plt.axvline(np.mean(gauss_values),color='red')
plt.axvline(np.mean(gauss_values)+np.std(gauss_values),color='green',linestyle='dashed')
plt.axvline(np.mean(gauss_values)-np.std(gauss_values),color='gold',linestyle='dashed')
```
![Untitled-1](https://github.com/user-attachments/assets/8f74ca33-66a6-48c6-9fd5-81f95cb05a8f)
The next practice is to learn how to plot multiple graphs together.  The important code is plt.subplot(a,b,c), where a is the number of rows, b is the number of columns, and c is the order number of the graph.
```python
# Your code here
plt.figure(figsize=(8,6))
plt.subplot(2,2,1)
theta = np.linspace(0,2*np.pi,100)
plt.plot(theta,np.sin(theta))
plt.subplot(2,2,2)
plt.plot(theta,np.cos(theta))
plt.subplot(2,2,3)
plt.plot(theta,np.tan(theta))
```
![Untitled](https://github.com/user-attachments/assets/0732fb1d-15fc-433b-977a-fc56293df5fc)

Then we learned how to plot a 3D praph.
```Python
fig = plt.figure()

# keeping the projection = 3d
# ctreates the 3d plot
ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)

# add your title here!
ax.set_title('3D Plot')
```
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          