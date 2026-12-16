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

At first i have converted the given key1 to bytes and then into integer by using int.from_byte() function
then got the key1 . As similar i have converted the key2 ^ key3 into integers and also flag^key1^key2^key3 too .Then i have performed the xor operation in between the flag xor and key1 and key2 xor key3 and finally got the output as required flag (property used is identity and self-inverse)
```
crypto{x0r_i5_ass0c1at1v3}
```
```
KEY1="a6c8b6733c9b22de7bc0253266a3867df55acde8635e19c73313"
KEY1_BYTES=bytes.fromhex(KEY1)
key1_int=int.from_bytes(KEY1_BYTES, byteorder='big')
KEY2_KEY3="c1545756687e7573db23aa1c3452a098b71a7fbf0fddddde5fc1"
KEY2_KEY3_BYTES=bytes.fromhex(KEY2_KEY3)
key2_key3_bytes=int.from_bytes(KEY2_KEY3_BYTES, byteorder='big')
FLAG_KEY1_KEY3_KEY2="04ee9855208a2cd59091d04767ae47963170d1660df7f56f5faf"
FLAG_KEY1_KEY3_KEY2_BYTES=bytes.fromhex(FLAG_KEY1_KEY3_KEY2)
flag_key1_key3_key2_bytes=int.from_bytes(FLAG_KEY1_KEY3_KEY2_BYTES, byteorder='big')
FLAG=flag_key1_key3_key2_bytes ^ key1_int^key2_key3_bytes
raw=FLAG.to_bytes((FLAG.bit_length() + 7) // 8, byteorder='big').decode()
print(raw)
```

## Favourite byte

At first i have stored given number in number variable then converted it into bytes . Then i have used the for loop to compare the key with number to get the required flag by xor operation  , decoded it into ascii and compared the output with the flag format using for if condition finally got the output .
```
crypto{0x10_15_my_f4v0ur173_by7e}
```
```
number="73626960647f6b206821204f21254f7d694f7624662065622127234f726927756d"
ciphertext = bytes.fromhex(number)

for key in range(256):
    for byte in ciphertext:
        decoded_bytes = bytes(byte ^ key)
        try:
            decoded_text = decoded_bytes.decode("ascii")
        except UnicodeDecodeError:
            continue

    if decoded_text.startswith("crypto{"):
        print(decoded_text)
        break
```

## You either know, XOR you don't

At first to find the key so i converted the given hex to bytes and compared it with the flag format "crypto{" by doing the xor operation for each of the element in the bytes data and flag format got the output as "myXORke" and added the letter y at the end .
Used the given key to get the output by performing the xor operations with the discovered key and given hexa number and got the output is required flag.
```
number="0e0b213f26041e480b26217f27342e175d0e070a3c5b103e2526217f27342e175d0e077e263451150104"
bytes_data=bytes.fromhex(number)

clue = "crypto{"
discovered_key = ""

for i in range(len(clue)):
    discovered_key += chr(bytes_data[i] ^ ord(clue[i]))

print(discovered_key) 

discovered_key = "myXORkey" 
decoded_text = ""

for index in range(len(bytes_data)):
    key_character = discovered_key[index % len(discovered_key)]
    decoded_text += chr(bytes_data[index] ^ ord(key_character))

print(decoded_text)
```
```
crypto{1f_y0u_Kn0w_En0uGH_y0u_Kn0w_1t_4ll}

```



