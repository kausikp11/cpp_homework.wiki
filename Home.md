```
Author: kausikp11
Branch: Fortune_teller_second_commit
Commit: 2ec6b6ded2c4742829d53a16ff8e7f9c234426c3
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
|  |  | Fortune telling checks out for me in autumn | ❌ |

# Encountered errors

<details><summary><b>Homework 2 | Fortune teller | Fortune telling checks out for me in autumn</b></summary>


**`Status code`** 13

**`Input`**
```
echo I autumn fearless clever | ./fortune_teller
```

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -6,4 +6,4 @@

 Please enter another adjective:
 
 Here is your description:
-I, the clever coding beast that eats UB for breakfast
+I, the clever coding beast that finds errors quicker than the compiler

```

**`stdout`**
```
Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:

Here is your description:
I, the clever coding beast that eats UB for breakfast

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
