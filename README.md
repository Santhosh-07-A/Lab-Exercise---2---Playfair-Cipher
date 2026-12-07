# Lab-Exercise---2---Playfair-Cipher
Aim 
Procedure
Output
Result
# Lab-Exercise---2---Playfair-Cipher
## AIM

To implement a program to encrypt a plain text and decrypt a cipher text using Playfair Cipher substitution technique.



## ALGORITHM

1.Start the program.



2.Get the keyword and plaintext from the user.



3.Convert the keyword into uppercase and replace J with I.



4.Generate a 5 × 5 key matrix using the keyword and remaining alphabets.



5.Divide the plaintext into pairs of two letters.



6.If both letters are the same, insert X after the first letter.



7.If only one letter is left, add X.



8.Apply the following rules:
  - Same row: Replace each letter with the letter immediately to its right.
   
  - Same column: Replace each letter with the letter immediately below it.
   
  - Rectangle rule: Replace each letter with the letter at the other corner of the rectangle.



9.Display the encrypted text.



10.Stop the program.


## PROGRAM

```

def generate_matrix(key):
    key = key.upper().replace("J", "I")
    alphabet = "ABCDEFGHIKLMNOPQRSTUVWXYZ"
    text = ""

    for ch in key + alphabet:
        if ch.isalpha() and ch not in text:
            text += ch

    return [list(text[i:i+5]) for i in range(0, 25, 5)]


def prepare_text(text):
    text = text.upper().replace("J", "I")
    text = ''.join(ch for ch in text if ch.isalpha())
    pairs = []
    i = 0

    while i < len(text):
        a = text[i]

        if i + 1 == len(text):
            b = 'X'
            i += 1
        elif text[i] == text[i + 1]:
            b = 'X'
            i += 1
        else:
            b = text[i + 1]
            i += 2

        pairs.append(a + b)

    return pairs


def playfair_encrypt(plaintext, key):
    matrix = generate_matrix(key)
    pairs = prepare_text(plaintext)
    ciphertext = ""

    def position(ch):
        for r in range(5):
            for c in range(5):
                if matrix[r][c] == ch:
                    return r, c

    for pair in pairs:
        r1, c1 = position(pair[0])
        r2, c2 = position(pair[1])

        if r1 == r2:
            ciphertext += matrix[r1][(c1 + 1) % 5]
            ciphertext += matrix[r2][(c2 + 1) % 5]

        elif c1 == c2:
            ciphertext += matrix[(r1 + 1) % 5][c1]
            ciphertext += matrix[(r2 + 1) % 5][c2]

        else:
            ciphertext += matrix[r1][c2]
            ciphertext += matrix[r2][c1]

    return matrix, pairs, ciphertext


key = input("Enter the key: ")
plaintext = input("Enter the plaintext: ")

matrix, pairs, encrypted = playfair_encrypt(plaintext, key)

print("\nKey Matrix:")
for row in matrix:
    print(' '.join(row))

print("\nPlaintext pairs:", ' '.join(pairs))
print("Encrypted text:", encrypted)

```


## OUTPUT

<img width="1698" height="1017" alt="image" src="https://github.com/user-attachments/assets/2b9c3c7c-39dc-4b89-acd7-0f19b31971c9" />


## RESULT

The Playfair Cipher program is executed successfully.
