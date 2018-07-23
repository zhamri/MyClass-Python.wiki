## String Manipulation:

### Example 1: 
```py
myString = 'MALAYSIA'
```
### Logically
|               | 1 | 2  | 3  | 4  | 5  | 6  | 7  | 8  |
|---------------|---|----|----|----|----|----|----|----|
| Characters    | M | A  | L  | A  | Y  | S  | I  | A  |
| Index         | 0 | 1  | 2  | 3  | 4  | 5  | 6  | 7  |
| Reverse Index | 0 | -7 | -6 | -5 | -4 | -3 | -2 | -1 |

#### Test 1:
```py
print(len(myString))
```
> 8

#### Test 2:
```py
print(myString[0])
```
> M

#### Test 3:
```py
print(myString[0] + myString[3] + myString[5])
```
> Mas

#### Test 4:
```py
print(myString[-4])
```
> y

#### Test 5:
```py
print(myString[2:])
```
> laysia

#### Test 6:
```py
print(myString[::2])
```
> Mlyi

#### Test 7:
```py
print(myString[::-1])
```
> aisyalaM

---
### Example 2:
#### Test 1:
```py
myString = 'malaysia'
print(myString.upper())
```
> MALAYSIA

#### Test 2:
```py
myString = 'MALAYSIA'
print(myString.lower())
```
> malaysia

#### Test 3:
```py
myString = 'ini tanah airku'
print(myString.title())
```
> Ini Tanah Airku

### Example 3:
#### Test 1:
```py
myString = 'malaysia adalah tanah airku'
print(myString.split())
```
> ['malaysia', 'adalah', 'tanah', 'airku']

#### Test 2:
```py
myString = 'malaysia adalah tanah airku'
print(myString.split('a'))
```
> ['m', 'l', 'ysi', ' ', 'd', 'l', 'h t', 'n', 'h ', 'irku']

