## Example:

```py
negeri = ['Kedah', 'Perlis', 'Perak']
for n in negeri:
    print(n)
```
> Kedah  
> Perlis  
> Perak

```py
nombor = [1,2,3]
for x in nombor:
    print(x)
    print('Hai Hai')
```
> 1  
> Hai Hai  
> 2  
> Hai Hai  
> 3  
> Hai Hai  

```py
nombor = [1,2,3,4,5,6,7,8,9,10]
for x in nombor:
    if x%2 == 0:
        print(x, end="")
```
> 246810

```py
nombor = [1,2,3,4,5,6,7,8,9,10]
jumlah = 0
for x in nombor:
    jumlah = jumlah + x
print(jumlah)
```
> 55

```py
for huruf in 'Megat Dewa':
    print(huruf)
```
> M  
> e  
> g  
> a  
> t  
>   
> D  
> e  
> w  
> a  

```py
for _ in 'Kedah':
    print('Saya suka python')
```
> Saya suka python  
> Saya suka python  
> Saya suka python  
> Saya suka python  
> Saya suka python  

```py
for x in range(3):
    print('hello')
```
> hello  
> hello  
> hello

```py
for i in range(3,9):
    print(i)
```
> 3  
> 4  
> 5  
> 6  
> 7  
> 8  

```py
for i in range(3,9,2):
    print(i)
```
> 3  
> 5   
> 7  