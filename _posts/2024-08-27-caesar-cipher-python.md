---
title: "The Caesar Cipher in Python: Encrypt, Decrypt, and Break It"
date: 2024-08-27 10:09:24 -0400
categories: [Cybersecurity, Cryptography]
tags: [python, cryptography, caesar-cipher, brute-force, frequency-analysis]
description: A Python script that encrypts a text file with the Caesar cipher, then breaks the cipher with brute force and frequency analysis.
---

Julius Caesar reportedly used the Caesar cipher to send messages to his generals. He'd replace each letter with the one a few places further down the alphabet. It's simple enough to write in Python in one sitting, and simple enough to break just as fast.

I reran the script from my original post. A few parts didn't work the way I'd described, so I fixed those and listed the changes below.

> **Summary**
>
> - **What I built:** a Python script that reads a text file, encrypts it with a Caesar cipher, and decrypts it without the key.
> - **How it breaks the cipher:** brute force tries the possible shifts, and letter frequency gives a more educated guess.
> - **The lesson:** a small key space and visible patterns make this cipher useless for protecting real data.
{: .prompt-info }

> **Skills demonstrated in this homelab**
>
> - **Python:** wrote separate functions to read a text file, encrypt its contents, and decrypt them.
> - **Cryptography fundamentals:** implemented a substitution cipher with ASCII values and modular arithmetic.
> - **Cryptanalysis:** tried each possible shift and also guessed the shift from letter frequencies.
> - **Edge-case handling:** preserved uppercase letters, spaces, and punctuation, and supported shifts outside 0 to 25.
> - **Debugging:** fixed indentation and frequency-analysis bugs when I reran my original code.
{: .prompt-tip }

## Why this lab

This is an easy way to see why some encryption fails. You build the cipher first, then you attack your own message without using the key.

## What you'll learn

- Turning letters into numbers and back with `ord()` and `chr()`
- Wrapping around the alphabet with `%`
- Reading and processing a text file
- Breaking a weak cipher with brute force and letter frequencies

## Key concepts

### Caesar cipher and the shift

The **Caesar cipher** is a substitution cipher: every letter moves the same number of places through the alphabet. That number is the **shift**, and the shift is the **key**. The original message is the **plaintext**, and the result is the **ciphertext**.

### Encryption and decryption

To **encrypt**, move forward by the shift. To **decrypt**, move backward by the same amount. Here's a shift of 3:

```text
Plaintext:    H E L L O   W O R L D
Encrypt (+3): K H O O R   Z R U O G
Decrypt (-3): H E L L O   W O R L D
```

### Wrapping around with mod 26

After Z, you go back to A, the way a clock goes from 12 to 1. The modulo operator `%` handles that. It gives you the remainder after dividing, so `26 % 26` is 0 and `27 % 26` is 1.

If A is 0 and Z is 25:

```text
new position = (old position + shift) % 26
```

| Letter | Position | + 3 | Mod 26 | Result |
|---|---|---|---|---|
| A | 0 | 3 | 3 | D |
| W | 22 | 25 | 25 | Z |
| X | 23 | 26 | 0 | A |
| Y | 24 | 27 | 1 | B |
| Z | 25 | 28 | 2 | C |

A shift of 29 does the same thing as a shift of 3. You go around the alphabet once and then move three letters.

Here's the whole alphabet with a shift of 3. Each letter on the top row becomes the letter directly below it, and X, Y, and Z wrap around to A, B, and C.

```text
Plain:    A B C D E F G H I J K L M N O P Q R S T U V W X Y Z
Shift +3: D E F G H I J K L M N O P Q R S T U V W X Y Z A B C
```
{: .nolineno }

### ASCII, ord(), and chr()

Computers store characters as numbers. In ASCII, `a` is 97 through `z` at 122, and `A` is 65 through `Z` at 90. `ord()` gives you the number for a character, and `chr()` gives you the character back:

```console
user@lab:~$ python3 -q
>>> ord('h')
104
>>> ord('h') - ord('a')
7
>>> chr(107)
'k'
```
{: .nolineno }

Subtracting the value of `a` turns the ASCII number into a position from 0 to 25, which is what the formula above needs.

### Brute force and frequency analysis

There are only 26 possible shifts, and a shift of 0 leaves the message unchanged. That leaves 25 useful keys. **Brute force** means trying all of them, and a computer does it in a fraction of a second.

**Frequency analysis** takes another route. The same letter always turns into the same replacement, so the pattern of common and rare letters survives encryption. E is usually the most common letter in English. If a long ciphertext has a lot of H's, there's a good chance the shift was 3. Short messages can fool you, though, because their most common letter may not be E.

## Lab

All you need is Python 3. Add the functions to one file, `caesar.py`, as you go. Each step includes a terminal test you can run right after adding that step's code.

### 1. Read the message from a file

**Why we're doing this:** The script encrypts a whole text file, so it needs to load the file first.

1. Create `message.txt` next to `caesar.py`.
    - Add a few lines like the ones below. The longer sentence will help with frequency analysis.
2. Add the reading function to `caesar.py`.

```python
def read_file(data):
    with open(data) as f:
        lst = []
        for line in f:
            lst.append(line.strip())
        return lst
```
{: file="caesar.py" }

- `with open(...)` closes the file for you when it's done.
- `strip()` removes whitespace and newlines from both ends of each line.

3. Check that Python reads the file correctly.

```console
user@lab:~$ cat message.txt
Hello, World!
xyz
the secret is hidden in the letter that appears the most
user@lab:~$ python3 -q
>>> from caesar import read_file
>>> read_file('message.txt')
['Hello, World!', 'xyz', 'the secret is hidden in the letter that appears the most']
```
{: .nolineno }

The `-q` option just hides Python's startup banner.

**What you learned:** You can read a file into a list and work on one line at a time.

### 2. Encrypt and decrypt

**Why we're doing this:** These two functions are the cipher. Encryption adds the shift, and decryption subtracts it.

1. Add `encrypt()` and `decrypt()`.

```python
def encrypt(string, offset):
    result = ''

    for ch in string:
        value = ord(ch)
        value += offset

        if 'a' <= ch <= 'z' or 'A' <= ch <= 'Z':
            start = ord('a') if 'a' <= ch <= 'z' else ord('A')
            value = (value - start) % 26 + start
            new_ch = chr(value)
            result += new_ch

        else:
            result += ch

    return result
```
{: file="caesar.py" }

```python
def decrypt(strings,offset):
    new_list = []

    for string in strings:
        result = ''
        for ch in string:
            value = ord(ch)
            value -= offset  # decrypt is subtracted

            if 'a' <= ch <= 'z' or 'A' <= ch <= 'Z':
                start = ord('a') if 'a' <= ch <= 'z' else ord('A')
                value = (value - start) % 26 + start
                new_ch = chr(value)
                result += new_ch

            else:
                result += ch
        new_list.append(result)

    return new_list
```
{: file="caesar.py" }

2. Note that `encrypt()` takes one string, while `decrypt()` takes a list of strings and returns a list.
    - To test it, write `decrypt(["KHOOR"], 3)`, with the square brackets.

The first version of my script only checked against `z` and `a`, so it really only worked with lowercase letters. `HELLO WORLD` encrypted fine with a shift of 3, but decrypting it gave `b_ffi qilf^`. It also shifted punctuation. The version here handles uppercase and lowercase separately and leaves everything else alone.

3. Encrypt the file, then decrypt the result.

```console
user@lab:~$ python3 -q
>>> from caesar import *
>>> cipher = [encrypt(line, 3) for line in read_file('message.txt')]
>>> cipher
['Khoor, Zruog!', 'abc', 'wkh vhfuhw lv klgghq lq wkh ohwwhu wkdw dsshduv wkh prvw']
>>> decrypt(cipher, 3)
['Hello, World!', 'xyz', 'the secret is hidden in the letter that appears the most']
```
{: .nolineno }

**What you learned:** A cipher test isn't complete until you decrypt the result and check that it matches the original.

### 3. Count letters and sort them

**Why we're doing this:** To try frequency analysis, I need to know which letter shows up most often.

1. Add `char_count()`, which returns a list of pairs like `['a', 0]` and `['b', 2]`.

```python
def char_count(strings):
    index_offset = ord('a')
    new_string = ''
    for char in strings:
        new_string += "".join(char.strip().lower().split(" "))

    lst = []
    for i in range(ord('a'), ord('z') +1):
        lst += [[chr(i), 0]]

    for ch in new_string:
        if 'a' <= ch <= 'z':
            lst[ord(ch) - index_offset][1] += 1

    return lst
```
{: file="caesar.py" }

2. Add the sorting functions. `quick_sort()` uses `partition()` to split the list, and puts the highest counts first.

```python
def partition(pivot, lst):
    (less, same, more) = ([], [], [])
    for e in lst:
        if e[1] < pivot:
            less.append(e)
        elif e[1] > pivot:
            more.append(e)
        else:
            same.append(e)
    return (less, same, more)
```
{: file="caesar.py" }

```python
def quick_sort(lst):
    if lst == []:
        return []
    else:
        pivot = lst[0][1]
        (less, same, more) = partition(pivot, lst)
        return quick_sort(more) + same + quick_sort(less)
```
{: file="caesar.py" }

For example, `['a', 1]` and `['e', 5]` come back as `['e', 5]` and `['a', 1]`, because both functions compare the second item in each pair. Normally I'd use Python's `sorted()`, but writing quicksort shows how the sorting works.

3. Add `educated_brute()`. It guesses that the most common letter stands for `e`, works out the shift from that, and decrypts once.

```python
def educated_brute(strings):
    sorted_strings_list = quick_sort(char_count(strings))
    max_char, max_count = sorted_strings_list[0]

    if max_count == 0:
        return []

    offset = (ord(max_char) - ord('e')) % 26
    result = decrypt(strings, offset)
    return result
```
{: file="caesar.py" }

4. Count the letters in an encrypted copy and try the frequency guess.

```console
user@lab:~$ python3 -q
>>> from caesar import *
>>> plain = read_file('message.txt')
>>> cipher = [encrypt(line, 5) for line in plain]
>>> char_count(cipher)
[['a', 0], ['b', 1], ['c', 1], ['d', 1], ['e', 1], ['f', 3], ['g', 0],
...
 ['v', 0], ['w', 4], ['x', 4], ['y', 9], ['z', 0]]
>>> quick_sort(char_count(cipher))[:5]
[['j', 10], ['y', 9], ['m', 6], ['q', 4], ['w', 4]]
>>> educated_brute(cipher)
['Hello, World!', 'xyz', 'the secret is hidden in the letter that appears the most']
```
{: .nolineno }

The most common ciphertext letter is `j`, which is `e` shifted by 5.

**What you learned:** Frequency analysis can recover a message in one try if the message is long enough.

### 4. Break the cipher with brute force

**Why we're doing this:** Frequency analysis is a guess. Brute force is guaranteed to include the right answer because it tries everything.

1. Add `brute()`.

```python
def brute(string):

    result = []
    for i in range(0,26): # 0.....25
        d = decrypt(string, i)
        result += [d]
    return result
```
{: file="caesar.py" }

2. Try it on `KHOOR ZRUOG`. Run `python3` in the folder with your script and type:

```console
user@lab:~$ python3 -q
>>> from caesar import brute
>>> for shift, text in enumerate(brute(["KHOOR ZRUOG"])):
...     print(shift, text[0])
...
0 KHOOR ZRUOG
1 JGNNQ YQTNF
2 IFMMP XPSME
3 HELLO WORLD
4 GDKKN VNQKC
...
25 LIPPS ASVPH
```
{: .nolineno }

The script doesn't know which line is English. It prints all 26 attempts, and you pick out the readable one.

**What you learned:** With only 25 keys, hiding the key doesn't help much.

### 5. Put it together

**Why we're doing this:** `main()` connects the pieces so you can run the whole lab from the terminal.

1. Add this to the bottom of `caesar.py`.

```python
def main():

    input_encrypt = input("Encrypting file: ")

    datafile = read_file(input_encrypt)

    input_offset = int(input("Using the offset to encrypt: "))

    x = datafile

    result = []
    for line in x:
        b = encrypt(line, input_offset)
        result.append(b)

    counter = 0

    for i in brute(result):

        for j in i:
            print(j)

        print('\n')
        answer = input("Does this look right? (Y/N)").upper()
        if answer == "Y":
            print("The offset was: ", counter)
            break
        counter += 1
```
{: file="caesar.py" }

```python
if __name__ == "__main__":
    main()
```
{: file="caesar.py" }

2. Run the script with `python3 caesar.py`. On Windows, you may need `python caesar.py`.
    - Enter `message.txt` as the file name.
    - Enter `3` as the offset.
    - Answer `N` to each attempt until the text is readable, then answer `Y`.
3. Check the output.
    - The first attempt is shift 0, which shows the encrypted text as is.
    - When you answer `Y` at shift 3, it prints `The offset was:  3`.

The `if __name__ == "__main__":` line means `main()` only runs when you start the file directly. That's why the interactive tests can import the functions without being asked for a file.

```console
user@lab:~$ python3 caesar.py
Encrypting file: message.txt
Using the offset to encrypt: 3
Khoor, Zruog!
abc
wkh vhfuhw lv klgghq lq wkh ohwwhu wkdw dsshduv wkh prvw

Does this look right? (Y/N)N
...
Hello, World!
xyz
the secret is hidden in the letter that appears the most

Does this look right? (Y/N)Y
The offset was:  3
```
{: .nolineno }

**What you learned:** Small functions are easier to test separately before connecting them in `main()`.

## Under the hood

Here's `encrypt()` followed through for the letter `y` with an offset of 3:

- `result = ''` starts with an empty string. Each character gets added to it.
- `for ch in string:` goes through the message one character at a time.
- `value = ord(ch)` turns `y` into 121.
- `value += offset` adds 3, giving 124, which is past `z` (122).
- `if 'a' <= ch <= 'z' or 'A' <= ch <= 'Z':` checks that the original character is an English letter. Spaces, digits, and punctuation go to the `else` branch unchanged.
- `start = ...` picks 97 for lowercase or 65 for uppercase.
- `(value - start)` turns 124 into a position: 124 - 97 = 27.
- `% 26` wraps that position back into the alphabet: 27 % 26 = 1.
- `+ start` turns position 1 back into an ASCII value: 1 + 97 = 98.
- `chr(value)` makes 98 into `b`, and `result += new_ch` adds it to the output.
- `return result` sends back the finished string after the loop.

Decryption uses the same math in reverse. When `a` moves back 3 places, the position is -3. Python's `%` still gives a result from 0 to 25, so `-3 % 26` is 23, which is `x`.

In `educated_brute()`, the sorted list puts the most common letter first. If that letter is `h` (104), then `(104 - ord('e')) % 26` is `3`. The function decrypts with that shift. If the input has no letters, it returns an empty list.

### What I fixed from the original

- The published `char_count()` was cut off, and `main()` had lost its indentation. I restored `char_count()` from [my GitHub repo](https://github.com/abelkiros/Caesar-Cipher/tree/main/caesar) and fixed the indentation in `main()`.
- Encryption and decryption now handle uppercase letters, punctuation, and shifts outside 0 to 25.
- `char_count()` used to crash on uppercase letters or punctuation. It now lowercases letters and skips everything else.
- `educated_brute()` always returned an empty list. It now returns its best guess.
- The end of `main()` replaced the `decrypt` function's name with a hardcoded list and never decrypted that list. I removed those lines and added the `__main__` guard.

## How this connects to modern crypto and security work

Modern ciphers like AES are public too. Anyone can read how the algorithm works; only the key is secret. The difference is how many keys there are. AES-128 has 2 to the power of 128 possible keys, far too many to try one by one. A good cipher also hides patterns in the original message, so counting characters won't get you anywhere.

For real data, use a well-tested library instead of writing your own cipher. The other half of this lab carries over to security work: brute force is why teams watch for lots of failed logins, and patterns are part of why weak passwords get guessed so quickly. I saw automated guessing attempts in my [Azure Sentinel honeypot lab](/posts/azure-sentinel-honeypot/).

## Key takeaways / skills demonstrated

- **Python:** functions, loops, lists, file input, and recursion
- **Character encoding:** converting between ASCII values and characters
- **Cryptography basics:** substitution ciphers, modular arithmetic, and key space
- **Cryptanalysis:** brute force and frequency analysis
- **Testing and debugging:** checking encrypt-then-decrypt results and fixing edge cases

## Troubleshooting

| Problem | Fix |
|---|---|
| `FileNotFoundError` | Run the script from the folder containing `message.txt`, or enter the full path. |
| `ValueError: invalid literal for int()` | The offset has to be a whole number, like `3`. |
| The ciphertext still has spaces or punctuation | That's expected. Only English letters are shifted, and they keep their original case. |
| `AttributeError` when counting letters | Pass `char_count()` a list, like `char_count(["hello"])`. |
| `educated_brute()` returns gibberish | The message is probably too short. Use a longer paragraph or try `brute()`. |
| `IndentationError` | Use four spaces per level and don't mix tabs and spaces. |

## Sources

- My original post: [The Caesar Cipher Using Python](https://medium.com/@abelkiros/the-caesar-cipher-using-python-416e66803d0c)
- Original code: [abelkiros/Caesar-Cipher on GitHub](https://github.com/abelkiros/Caesar-Cipher/tree/main/caesar)
- Python docs: [ord()](https://docs.python.org/3/library/functions.html#ord) and [chr()](https://docs.python.org/3/library/functions.html#chr)
- Python docs: [Reading and writing files](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files)
- [Caesar cipher on Wikipedia](https://en.wikipedia.org/wiki/Caesar_cipher)
- [Frequency analysis on Wikipedia](https://en.wikipedia.org/wiki/Frequency_analysis)
- NIST: [FIPS 197, Advanced Encryption Standard](https://csrc.nist.gov/pubs/fips/197/final)
