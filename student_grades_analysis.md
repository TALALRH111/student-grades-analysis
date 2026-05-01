## Project Idea The project analyzes student grades and shows:

- Average grade 
- Highest grade
- Lowest grade 
- Number of passed students
- Number of failed students
- Simple bar chart


```python
import pandas as pd
import matplotlib.pyplot as plt
```


```python
data = {
    "Student": ["Ahmed", "Sara", "Khalid", "Mona", "Fahad"],
    "Grade": [90, 85, 70, 95, 60]
}

df = pd.DataFrame(data)
print(df)
```

      Student  Grade
    0   Ahmed     90
    1    Sara     85
    2  Khalid     70
    3    Mona     95
    4   Fahad     60
    


```python
average_grade = df["Grade"].mean()
highest_grade = df["Grade"].max()
lowest_grade = df["Grade"].min()

print("Average Grade:", average_grade)
print("Highest Grade:", highest_grade)
print("Lowest Grade:", lowest_grade)
```

    Average Grade: 80.0
    Highest Grade: 95
    Lowest Grade: 60
    


```python
passed_students = df[df["Grade"] >= 60]
failed_students = df[df["Grade"] < 60]

print("Passed Students:", len(passed_students))
print("Failed Students:", len(failed_students))
```

    Passed Students: 5
    Failed Students: 0
    


```python
plt.bar(df["Student"], df["Grade"])
plt.title("Student Grades")
plt.xlabel("Student")
plt.ylabel("Grade")
plt.show()
```


    
![png](output_5_0.png)
    



```python

```
