#### Example 1:

```py
list1 = [7, 2, 4, 1, 9]
print(type(list1))
print(len(list1))
```
> <class 'list'>  
> 5

```py
list1 = [7, 2, 4, 1, 9]
list1.sort()
print(list1)
list1.reverse()
print(list1)
```
> [1, 2, 4, 7, 9]  
> [9, 7, 4, 2, 1]

```py
list2 = ['Kedah', 'Perlis', 'Pulau Pinang']
print(len(list2))
print(list2[1])
```
> 3  
> Perlis

```py
list2 = ['Kedah', 'Perlis', 'Pulau Pinang']
list3 = ['Sabah', 'Sarawak']
list4 = list2 + list3
print(list4)
```
> ['Kedah', 'Perlis', 'Pulau Pinang', 'Sabah', 'Sarawak']

#### Example 2:
```py
list4[7] = "Kelantan"
print(list4)
```
> IndexError: list assignment index out of range

```py
list4[1] = 'Kelantan'
print(list4)
```
> ['Kedah', 'Kelantan', 'Pulau Pinang', 'Sabah', 'Sarawak']

```py
list4.append('Terengganu')
print(list4)
```
> ['Kedah', 'Kelantan', 'Pulau Pinang', 'Sabah', 'Sarawak', 'Terengganu']

#### Example 3:
```py
list4.pop()
print(list4)
```
> ['Kedah', 'Kelantan', 'Pulau Pinang', 'Sabah', 'Sarawak']

```py
list4.pop(2)
print(list4)
```
> ['Kedah', 'Kelantan', 'Sabah', 'Sarawak']