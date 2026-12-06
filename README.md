# EXNO-5-DS-DATA VISUALIZATION USING MATPLOT LIBRARY
# NAME:MADHUSHRI

# REG NO: 212224040178

# Aim:
  To Perform Data Visualization using matplot python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
 ````
import matplotlib.pyplot as plt

marks=[13,45,63,78] 
student=['AZB', 'AK', 'KUM', 'QWE'] 
plt.plot(marks,student)
plt.xlabel('Marks') 
plt.ylabel('Student name') 
plt.show()

student=['A','B','C','D'] 
attendence=[89, 47, 100, 77] 
plt.plot(attendence,student) 
plt.xlabel('Attendence') 
plt.ylabel('Student name') 
plt.show()

````
<img width="722" height="460" alt="image" src="https://github.com/user-attachments/assets/f120674c-dcbe-4244-a216-fee83f30753e" />
<img width="607" height="477" alt="image" src="https://github.com/user-attachments/assets/373d5131-5d18-42d9-bf31-568d6107af43" />


````
x=[10,20,30,40,50]
y=[100,200,300,400,500] 
plt.scatter(x,y,label='stars',color='green',marker='*',s=30) 
plt.show()

import numpy as np
x=np.arange(0,15)
y=np.arange(0,15)
x
y
plt.scatter(x,y,c='b')
plt.xlabel('X axis')
plt.ylabel('y axis')
plt.title('Scatter plot')
plt.show()

````
<img width="742" height="457" alt="image" src="https://github.com/user-attachments/assets/8069047d-cc61-476f-ace7-8faa6637cc59" />


<img width="677" height="485" alt="image" src="https://github.com/user-attachments/assets/250bd466-7c6f-44a3-ab70-8a447972ee34" />

`````

act=['eat','sleep','work','play']
slices=[5, 8, 9, 4] 
color=['y','r','b','g'] 
plt.pie(slices,labels=act,colors=color,startangle=90,shadow=True,explode=(0.1,0.1,0.1,0.1),radius=1.2,autopct='%1.1f%%') 
plt.legend()
plt.show() 

`````

<img width="532" height="428" alt="image" src="https://github.com/user-attachments/assets/7ad74c6b-b449-4a2d-a1e3-2c9a81521f0f" />


````
feedback=['Good','excellent','Perfect','Ok'] 
slices=[7, 9, 10, 4] 
color=['y','r','b','g'] 
plt.pie(slices,labels=feedback,colors=color,startangle=90,shadow=True,explode=(0.1,0.1,0.1,0.1),radius=1.2,autopct='%1.1f%%')
plt.legend() 
plt.show()

````

<img width="572" height="430" alt="image" src="https://github.com/user-attachments/assets/3a3b045b-139b-4064-bfa9-41d5413b7976" />


````
x = [1, 2, 3, 4, 5] 
y1 = [10, 12, 14, 16, 18]
y2 = [5, 7, 9, 11, 13]

plt.fill_between(x, y1, color='blue')
plt.fill_between(x, y2, color='yellow') 
plt.plot(x, y1, color='red') 
plt.plot(x, y2, color='black') 
plt.legend(['y1','y2']) 
plt.show()

````
<img width="651" height="446" alt="image" src="https://github.com/user-attachments/assets/9de5c417-9e11-4151-8ed0-ea1e6bb07c83" />


````
height = [10, 24, 36, 40, 5]
names = ['one', 'two', 'three', 'four', 'five'] 
c1=['yellow' , 'orange'] 
c2=['b', 'g'] 
plt.bar (names, height, width=0.8, color=c1) 
plt.xlabel('x - axis') 
plt.ylabel('y - axis') 
plt.title('BAR CHART')
plt.show()

````
<img width="687" height="497" alt="image" src="https://github.com/user-attachments/assets/6f95eaef-bc4c-4c08-be99-41b5c38804b2" />



````
x = [2,1,6,4,2,4,8,9,4,2,4,10,6,4,5,7,7,3,2,7,5,3,5,9,2,1] 
plt.hist(x, bins = 10, color='blue', alpha=0.2)
plt.show()

````

<img width="655" height="452" alt="image" src="https://github.com/user-attachments/assets/b87a4377-1402-4616-95ba-765c25e68d08" />

````

np.random.seed(0) 
data=np.random.normal(loc=0, scale=1, size=100)
data

````
<img width="720" height="375" alt="image" src="https://github.com/user-attachments/assets/0281a40f-a3b8-4035-8e3e-ae57e6cba895" />

````
plt.boxplot(data) 
plt.xlabel('Data') 
plt.ylabel('Values') 
plt.title('Box Plot')
````

<img width="710" height="517" alt="image" src="https://github.com/user-attachments/assets/a5dae48c-4afb-40b9-80ad-5eea47431e2d" />

# SUMMARY:

1. Imported the Matplotlib and NumPy libraries.

2. Created line plots to visualize student marks and attendance.

3. Used scatter plots to represent the relationship between two variables.

4. Created pie charts to display data proportions.

5. Used fill_between() to visualize the area between two curves.

6. Created bar charts to compare different values.

7. Used histograms to represent the frequency distribution of data.

8. Generated random data using NumPy.

9. Created box plots to identify data distribution and outliers.

10. Learned different data visualization techniques using Matplotlib.

# Result:
 Thus, all the data visualization techniques of matplotlib has been implemented.

