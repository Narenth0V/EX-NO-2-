## EX. NO:2 IMPLEMENTATION OF PLAYFAIR CIPHER

 

## AIM:
 

 

To write a C program to implement the Playfair Substitution technique.

## DESCRIPTION:

The Playfair cipher starts with creating a key table. The key table is a 5×5 grid of letters that will act as the key for encrypting your plaintext. Each of the 25 letters must be unique and one letter of the alphabet is omitted from the table (as there are 25 spots and 26 letters in the alphabet).

To encrypt a message, one would break the message into digrams (groups of 2 letters) such that, for example, "HelloWorld" becomes "HE LL OW OR LD", and map them out on the key table. The two letters of the diagram are considered as the opposite corners of a rectangle in the key table. Note the relative position of the corners of this rectangle. Then apply the following 4 rules, in order, to each pair of letters in the plaintext:
1.	If both letters are the same (or only one letter is left), add an "X" after the first letter
2.	If the letters appear on the same row of your table, replace them with the letters to their immediate right respectively
3.	If the letters appear on the same column of your table, replace them with the letters immediately below respectively
4.	If the letters are not on the same row or column, replace them with the letters on the same row respectively but at the other pair of corners of the rectangle defined by the original pair.
## EXAMPLE:
![image](https://github.com/Hemamanigandan/EX-NO-2-/assets/149653568/e6858d4f-b122-42ba-acdb-db18ec2e9675)

 

## ALGORITHM:

STEP-1: Read the plain text from the user.
STEP-2: Read the keyword from the user.
STEP-3: Arrange the keyword without duplicates in a 5*5 matrix in the row order and fill the remaining cells with missed out letters in alphabetical order. Note that ‘i’ and ‘j’ takes the same cell.
STEP-4: Group the plain text in pairs and match the corresponding corner letters by forming a rectangular grid.
STEP-5: Display the obtained cipher text.




Program:
```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

#define SIZE 5

char keyMatrix[SIZE][SIZE];

/* Normalizes characters: converts to uppercase and maps 'J' to 'I'. */
char normalizeChar(char ch) {
    ch = toupper((unsigned char)ch);
    if (ch == 'J') {
        return 'I';
    }
    return ch;
}

/* Builds the 5x5 Playfair key matrix from the keyword and remaining alphabet. */
void generateKeyMatrix(const char *key) {
    int used[26] = {0};
    used['J' - 'A'] = 1; // 'J' shares the cell with 'I'

    int row = 0, col = 0;

    for (int i = 0; key[i] != '\0'; i++) {
        char ch = normalizeChar(key[i]);
        if (ch >= 'A' && ch <= 'Z' && !used[ch - 'A']) {
            keyMatrix[row][col++] = ch;
            used[ch - 'A'] = 1;
            if (col == SIZE) {
                col = 0;
                row++;
            }
        }
    }

    for (char ch = 'A'; ch <= 'Z'; ch++) {
        if (!used[ch - 'A']) {
            keyMatrix[row][col++] = ch;
            used[ch - 'A'] = 1;
            if (col == SIZE) {
                col = 0;
                row++;
            }
        }
    }
}

/* Finds the (row, col) position of a character in the 5x5 matrix. */
void findPosition(char ch, int *r, int *c) {
    ch = normalizeChar(ch);
    for (int i = 0; i < SIZE; i++) {
        for (int j = 0; j < SIZE; j++) {
            if (keyMatrix[i][j] == ch) {
                *r = i;
                *c = j;
                return;
            }
        }
    }
}

/* Prepares plaintext into valid digrams using 'X' for duplicate pairs or trailing single letter. */
void preparePlaintext(const char *input, char *prepared) {
    char filtered[1024];
    int n = 0;

    for (int i = 0; input[i] != '\0'; i++) {
        char ch = normalizeChar(input[i]);
        if (ch >= 'A' && ch <= 'Z') {
            filtered[n++] = ch;
        }
    }
    filtered[n] = '\0';

    int p = 0;
    int i = 0;
    while (i < n) {
        char a = filtered[i];
        if (i + 1 >= n) {
            // Odd trailing character: pad with 'X'
            prepared[p++] = a;
            prepared[p++] = 'X';
            i += 1;
        } else {
            char b = filtered[i + 1];
            if (a == b) {
                // Identical pair: insert 'X' after first letter
                prepared[p++] = a;
                prepared[p++] = 'X';
                i += 1;
            } else {
                prepared[p++] = a;
                prepared[p++] = b;
                i += 2;
            }
        }
    }
    prepared[p] = '\0';
}

/* Encrypts prepared digrams according to Playfair cipher rules. */
void encryptPlayfair(const char *prepared, char *cipher) {
    int len = (int)strlen(prepared);
    int k = 0;

    for (int i = 0; i < len; i += 2) {
        int r1, c1, r2, c2;
        findPosition(prepared[i], &r1, &c1);
        findPosition(prepared[i + 1], &r2, &c2);

        if (r1 == r2) {
            // Same row: shift right (wrap around modulo 5)
            cipher[k++] = keyMatrix[r1][(c1 + 1) % SIZE];
            cipher[k++] = keyMatrix[r2][(c2 + 1) % SIZE];
        } else if (c1 == c2) {
            // Same column: shift down (wrap around modulo 5)
            cipher[k++] = keyMatrix[(r1 + 1) % SIZE][c1];
            cipher[k++] = keyMatrix[(r2 + 1) % SIZE][c2];
        } else {
            // Rectangle rule: swap columns while keeping rows
            cipher[k++] = keyMatrix[r1][c2];
            cipher[k++] = keyMatrix[r2][c1];
        }
    }
    cipher[k] = '\0';
}

void printKeyMatrix(void) {
    printf("\n5x5 Playfair Key Matrix:\n");
    for (int i = 0; i < SIZE; i++) {
        for (int j = 0; j < SIZE; j++) {
            printf("%c ", keyMatrix[i][j]);
        }
        printf("\n");
    }
}

int main(void) {
    char key[256];
    char plaintext[512];
    char prepared[1024];
    char cipher[1024];

    printf("Enter the keyword: ");
    if (!fgets(key, sizeof(key), stdin)) {
        return 1;
    }
    key[strcspn(key, "\r\n")] = '\0';

    printf("Enter the plain text: ");
    if (!fgets(plaintext, sizeof(plaintext), stdin)) {
        return 1;
    }
    plaintext[strcspn(plaintext, "\r\n")] = '\0';

    generateKeyMatrix(key);
    preparePlaintext(plaintext, prepared);
    encryptPlayfair(prepared, cipher);

    printKeyMatrix();

    printf("\nPrepared Digraphs: ");
    for (int i = 0; prepared[i] != '\0'; i += 2) {
        printf("%c%c ", prepared[i], prepared[i + 1]);
    }

    printf("\nCipher Text: %s\n", cipher);

    return 0;
}
```





Output:
<img width="497" height="355" alt="image" src="https://github.com/user-attachments/assets/a9a22e0d-a377-419b-a01d-f790979e497c" />

Result:
This program executed successfully.
