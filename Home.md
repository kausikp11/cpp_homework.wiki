```
Author: kausikp11
Branch: revert-4-Fortune_teller_second_commit
Commit: b318afccd36b7e99cf1956641aa961f8b58da9e9
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 1 | Print hello world | Build binary | ✅ |
|  |  | Output is correct | ✅ |
| Homework 2 | Fortune teller | Build binary | ✅ |
|  |  | Fortune telling checks out for you in spring | ❌ |

# Encountered errors

<details><summary><b>Homework 2 | Fortune teller | Fortune telling checks out for you in spring</b></summary>


**`Status code`** 13

**`Input`**
```
echo You spring fearless clever | ./fortune_teller
```

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -4,4 +4,6 @@

 (pick from 'spring', 'summer', 'autumn', 'winter')
 Please enter an adjective:
 Please enter another adjective:
+
+Here is your description:
 You, the clever STL guru that eats UB for breakfast

```

**`stdout`**
```
Welcome to the fortune teller program!
Please enter your name:
Please enter the time of year when you were born:
(pick from 'spring', 'summer', 'autumn', 'winter')
Please enter an adjective:
Please enter another adjective:
You, the clever STL guru that eats UB for breakfast

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
