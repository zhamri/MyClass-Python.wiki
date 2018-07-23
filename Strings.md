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

```py
print(len(myString))
```
> 8

```py
print(myString[0])
```
> M

```py
print(myString[0] + myString[3] + myString[5])
```
> Mas

```py
print(myString[-4])
```
> y

```py
print(myString[2:])
```
> laysia

```py
print(myString[::2])
```
> Mlyi

```py
print(myString[::-1])
```
> aisyalaM

---
### Example 2:

```py
myString = 'malaysia'
print(myString.upper())
```
> MALAYSIA

```py
myString = 'MALAYSIA'
print(myString.lower())
```
> malaysia

```py
myString = 'ini tanah airku'
print(myString.title())
```
> Ini Tanah Airku

---
### Example 3:

```py
myString = 'malaysia adalah tanah airku'
print(myString.split())
```
> ['malaysia', 'adalah', 'tanah', 'airku']

```py
myString = 'malaysia adalah tanah airku'
print(myString.split('a'))
```
> ['m', 'l', 'ysi', ' ', 'd', 'l', 'h t', 'n', 'h ', 'irku']

