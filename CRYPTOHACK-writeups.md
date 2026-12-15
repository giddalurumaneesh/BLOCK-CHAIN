# INTRODUCTION TO CYPTOHACK

### Finding Flags

First i have pasted the given flag format ,then i got the access to next level.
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
number="63727970746f7b596f755f77696c6c5f62655f776f726b696e675f776974685f6865785f737472696e67735f615f6c6f747d"
print(bytes.fromhex(number).decode())
```

### Base64

At first I have imported the base64 library ,then i stored the given data in variable called number.Then converted the hexadecimal given data to raw binary , then converted the raw binary to base64 using base64.b64encode and simultaneously decoded to normal string form and the output is the required flag.

```
crypto/Base+64+Encoding+is+Web+Safe/
```
```
import base64
number="72bca9b68fc16ac7beeb8f849dca1d8a783e8acf9679bf9269f7bf"
bytes_data=bytes.fromhex(number)
base_64=base64.b64encode(bytes_data).decode()
print(base_64)
```

## Bytes and Big Integers

At first i have imported the crypto.Until.number and long_to_bytes . Then i stored the given number in a variable called number , then i converted it to bytes using long_to_bytes as it only accepts integer so i use int before number . Then converted it to noraml string using decode and got the output that is flag.
```
crypto{3nc0d1n6_4ll_7h3_w4y_d0wn}
```
```
from Crypto.Util.number import long_to_bytes
number="11515195063862318899931685488813747395775516287289682636499965282714637259206269"
bytes_data=long_to_bytes(int(number))
raw=bytes_data.decode()
print(raw)
```

## XOR Starter

At first i have stored the given string in the variable named string_1 then converted it into the ASCII format then performed the XOR gate operations then converted into the normal string and the new string is aloha . Used the output string in the flag format.
```
crypto{aloha}
```
```
string_1="label"
ASCII=[]
for num in string_1:
    ASCII.append(ord(num))
print(ASCII)
xor_data=[]
for num2 in ASCII:
    xor_data.append(num2^13)
print(xor_data)
raw=""
for num3 in xor_data:
    raw = raw + chr(num3)
print(raw)
```

## XOR Properties





