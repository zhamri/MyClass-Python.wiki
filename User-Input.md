## Example:

```py
nama = input('Masukan nama anda: ')
print('Selamat Pagi', nama)
```
> Masukan nama anda: Ali  
> Selamat Pagi Ali

```py
nama = input('Masukan nama anda: ')
umur = input('Masukan umur anda: ')
print('Umur', nama, 'adalah', umur, 'tahun.')
```
> Masukan nama anda: Ahmad  
> Masukan umur anda: 25  
> Umur Ahmad adalah 25 tahun.  

```py
n1 = int(input('Masukan nombor pertama: '))
n2 = int(input('Masukan nombor kedua: '))
print(n1, n2)
print(n1 + n2)
```
> Masukan nombor pertama: 4  
> Masukan nombor kedua: 5  
> 4 5  
> 9 

```py
n1 = float(input('Masukan nombor pertama: '))
n2 = float(input('Masukan nombor kedua: '))
print(n1, n2)
print(n1 + n2)
```
> Masukan nombor pertama: 4.5  
> Masukan nombor kedua: 5.5  
> 4.5 5.5  
> 10.0  

```py
jawapan = "tidak_pasti"
while jawapan!= "Ipoh":
    jawapan = input('Apakah ibu negeri Perak? ')
    if jawapan == "Ipoh":
        print ('Tahniah!!!')
    else:
        print('SALAH!')
```
> Apakah ibu negeri Perak? Kuala Kangsar  
> SALAH!  
> Apakah ibu negeri Perak? Taiping  
> SALAH!  
> Apakah ibu negeri Perak? Ipoh  
> Tahniah!!!  

```py
max = 3
for i in range(max):
    jawapan = input('Apakah ibu negeri Perak? ')
    if jawapan == "Ipoh":
        print ('Tahniah!!!')
        break
    else:
        print('SALAH!, cuba lagi', (max-1)-i, 'kali')
```
> Apakah ibu negeri Perak? Taiping  
> SALAH!, cuba lagi 2 kali  
> Apakah ibu negeri Perak? Kangar  
> SALAH!, cuba lagi 1 kali  
> Apakah ibu negeri Perak? Alor Setar  
> SALAH!, cuba lagi 0 kali  