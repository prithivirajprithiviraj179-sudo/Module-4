# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program
```
import math
class pen:
    @staticmethod
    def stationary(radius):
        area = math.pi*radius**2
        return area
radius = float(input())
pen_instance=pen()
area = pen_instance.stationary(radius)
print(f"Area of circle: {area:.2f}")
```

Add code here

## Output
<img width="867" height="230" alt="image" src="https://github.com/user-attachments/assets/b7ec0bc3-294d-4e8b-8c15-a57208d6301a" />


## Result
it is sucessfully verified
