```
Author: kausikp11
Branch: guessing_game_ex_3
Commit: ea29035155134702e79d782dcb66cf62d324f336
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 1 | Print hello world | Build binary | ✅ |
|  |  | Output is correct | ✅ |
| Homework 2 | Fortune teller | Build binary | ✅ |
|  |  | Fortune telling checks out for you in spring | ✅ |
|  |  | Fortune telling checks out for me in autumn | ✅ |
| Homework 3 | Guessing game | Build binary | ✅ |
|  |  | Guess 1 out of 1 numbers | ✅ |
|  |  | Guess after some searching | ❌ |

# Encountered errors

<details><summary><b>Homework 3 | Guessing game | Guess after some searching</b></summary>


**`Status code`** 13

**`Input`**
```
echo 1 1 0 2 1 | ./guessing_game
```

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -3,8 +3,6 @@

 Please provide the smallest number:
 Please provide the largest number:
 I've generated a number. Try to guess it!
-Please provide the next guess: Your number is too small.
-Try again!
-Please provide the next guess: Your number is too big.
-Try again!
+Please provide the next guess: Your number is too small. Try again!
+Please provide the next guess: Your number is too big. Try again!
 Please provide the next guess: You've done it! You guessed the number 1 in 3 guesses!

```

**`stdout`**
```
Welcome to the GUESSING GAME!
I will generate a number and you will guess it!
Please provide the smallest number:
Please provide the largest number:
I've generated a number. Try to guess it!
Please provide the next guess: Your number is too small.
Try again!
Please provide the next guess: Your number is too big.
Try again!
Please provide the next guess: You've done it! You guessed the number 1 in 3 guesses!

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
