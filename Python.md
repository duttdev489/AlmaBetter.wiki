
# Python Sets
* Unique Elements
* created by s=set()
* Unordered collection
* Doesn't support Indexing 

# Slicing 
* Extracting small portion 
* element[start: stop: step] ; start is inclusive, end is excluded, step size is for selection

# Identity Operator
* Identity operators in Python are used to compare the memory addresses of two objects to check if they refer to the same object. These operators evaluate to True or False based on whether the two objects are the same or not. 

is 👥: Returns True if the two objects are the same, i.e., they have the same memory address.

is not 🚫: Returns True if the two objects are not the same, i.e., they have different memory addresses.

Identity operators are often used in Python to compare objects for equality. Since Python objects are created dynamically and stored in memory, identity operators provide a way to compare objects based on their memory address rather than their value. This is particularly useful when working with mutable objects, such as lists and dictionaries, where two objects may have the same value but different memory addresses

# List using +

lst = [1,2,3]

lst2 = [4,5,6]

lst + lst2 

[ 1,2,3,4,5,6]

# List using *
lst = [1,2,3]

lst2 = lst *2

[1,2,3,1,2,3]

# Shallow Copy
* the original object is not affected if the changes are made to the shallow copy

dic = { 'name' : 'Devil' , 'dept': 'Harsa', 'grade' : 'D'}

dic_copy = dic.copy()

del dic_copy['grade'] 

dic will be same however grade will be removed from dic_copy 


` dic_copy = dic`

in this case changes made to dic_copy will be reflected in original dictionary.