\# Learning Diary



A record of what I'm learning on my path into IT support and cybersecurity: notes, small projects and the reasoning behind them.



\## Contents



| Item | Description |

|------|-------------|

| \[caesar-cipher](caesar-cipher/) | Interactive Caesar cipher tool in Python (encrypt and decrypt) |

| \[helpdesk-learning-diary.docx](helpdesk-learning-diary.docx) | My learning diary from helpdesk work: \[one line on what it covers] |



\---



\## Project: Caesar Cipher Tool



A command-line tool that encrypts and decrypts text by shifting each letter a fixed number of places in the alphabet.



\### Features



\- Encrypts and decrypts with any shift key, including negative numbers

\- Keeps uppercase and lowercase letters in their own case

\- Leaves spaces, numbers and punctuation unchanged

\- Runs in a loop until you choose to quit

\- Falls back to a default shift of 4 if the key is invalid, instead of crashing



\### Usage



```bash

python caesar-cipher/caesar\_cipher.py

```



```

=== Continuous Caesar Cipher Tool ===

Type 'E' to encrypt, 'D' to decrypt, or 'Q' to quit:

```



\### How it works



\*\*1. The cipher function.\*\* `caesar\_cipher(text, shift, mode='encrypt')` loops through the message one character at a time:



```python

if mode == 'decrypt':

&#x20;   shift = -shift



for char in text:

&#x20;   if char.isupper():

&#x20;       result.append(chr((ord(char) - 65 + shift) % 26 + 65))

&#x20;   elif char.islower():

&#x20;       result.append(chr((ord(char) - 97 + shift) % 26 + 97))

&#x20;   else:

&#x20;       result.append(char)

```



| Step | What it does |

|------|--------------|

| `ord(char)` | Converts the letter to its ASCII number (`A` = 65, `a` = 97) |

| `- 65` / `- 97` | Maps the letter to a 0-25 position in the alphabet |

| `+ shift` | Moves it forward (or backward for decrypt) |

| `% 26` | Wraps around, so `Z` + 1 becomes `A` |

| `+ 65` / `+ 97` | Maps it back to the ASCII range |

| `chr(...)` | Converts the number back into a letter |



Decrypting just flips the sign of the shift, so the same formula runs in reverse.



\*\*2. The menu loop.\*\* A `while True` loop shows the menu and reads your choice with `.strip().upper()`, so stray spaces and lowercase input still work.

\- `Q` exits the loop with `break`.

\- Any invalid choice prints a warning and uses `continue` to ask again.

\- The shift key is checked before converting it to an integer.



The menu only runs when the file is executed directly, thanks to `if \_\_name\_\_ == "\_\_main\_\_":`.



\### What I learned



\- Defining reusable functions with default parameters

\- ASCII values with `ord()` and `chr()`

\- Modulo arithmetic for wrap-around

\- Input validation and loop control (`break` / `continue`)

\- Why classical ciphers like Caesar are easy to break (only 25 possible keys)



