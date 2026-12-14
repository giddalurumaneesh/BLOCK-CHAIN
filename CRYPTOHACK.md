# INTRODUCTION TO CYPTOHACK

### Finding Flags

first have pasted the given flag format ,then i got the access to next level.
```
crypto{y0ur_f1rst_fl4g}

```

### Great Snakes

At first i have donwloaded the give file great_snakes.py and runed it in vs code and the output is the required flag.
```
crypto{z3n_0f_pyth0n}
```
### ASCII

First i have saved the given array in variable named numbers , created the empty string with name flag.
Used the for loop , in it converted the numbers to ASCII formate and added it to the empty string flag
and print it and the output is flag.
```
crypto{ASCII_pr1nt4bl3}
```
```
numbers = [99, 114, 121, 112, 116, 111, 123, 65, 83, 67, 73, 73, 95, 112, 114, 49, 110, 116, 52, 98, 108, 51, 125]
flag =""
for num in numbers:
    flag = flag+chr(num)
print(flag)
```

### Hex

First i have saved the given hexadecimal number in a variable named number. Then i used the bytes.fromhex()
function and .decode() to get the output and the output is the flag.
```
crypto{You_will_be_working_with_hex_strings_a_lot}
```
```
numbers = [99, 114, 121, 112, 116, 111, 123, 65, 83, 67, 73, 73, 95, 112, 114, 49, 110, 116, 52, 98, 108, 51, 125]
flag =""
for num in numbers:
    flag = flag+chr(num)
print(flag)
```

### Bytes and Big Integers



```
import base64
number="72bca9b68fc16ac7beeb8f849dca1d8a783e8acf9679bf9269f7bf"
bytes_data=bytes.fromhex(number)
base_64=base64.b64encode(bytes_data).decode()
print(base_64)
```







