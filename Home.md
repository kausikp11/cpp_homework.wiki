```
Author: kausikp11
Branch: homework_4_cmake_library
Commit: 8d1a7924e6e8b64ead3abc7865415583d82accf5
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
|  |  | Guess after some searching | ✅ |
| Homework 4 | Strings processing library | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ❌ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Split string | ✅ |
|  |  | Trim string | ❌ |

# Encountered errors

<details><summary><b>Homework 4 | Strings processing library | Run your tests</b></summary>


**`Status code`** 8

**`stderr`**
```css
Errors while running CTest

```

**`stdout`**
```
Internal ctest changing into directory: /tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/build
Test project /tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/build
    Start 1: TestTopic.HelloWorldSplit
    Start 2: TestTopic.RandomString
1/6 Test #1: TestTopic.HelloWorldSplit ........   Passed    0.00 sec
    Start 3: TestTopic.hellokLeft
2/6 Test #2: TestTopic.RandomString ...........***Failed    0.00 sec
Running main() from /tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = TestTopic.RandomString
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from TestTopic
[ RUN      ] TestTopic.RandomString
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_split_test.cpp:14: Failure
Expected equality of these values:
  no_strings_attached::Split("aaabaaba", "aa")
    Which is: { "", "", "ab", "aba" }
  assert_value
    Which is: { "", "ab", "ba" }
No a problem

[  FAILED  ] TestTopic.RandomString (0 ms)
[----------] 1 test from TestTopic (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] TestTopic.RandomString

 1 FAILED TEST

    Start 4: TestTopic.hellokRight
3/6 Test #3: TestTopic.hellokLeft .............   Passed    0.00 sec
    Start 5: TestTopic.hellokBoth
4/6 Test #4: TestTopic.hellokRight ............   Passed    0.00 sec
    Start 6: TestTopic.hellokLeftwithh
5/6 Test #5: TestTopic.hellokBoth .............***Failed    0.00 sec
Running main() from /tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = TestTopic.hellokBoth
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from TestTopic
[ RUN      ] TestTopic.hellokBoth
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_trim_test.cpp:18: Failure
Expected equality of these values:
  no_strings_attached::Trim(" hello ", ' ', no_strings_attached::Side::kBoth)
    Which is: "hello"
  assert_value
    Which is: " hello"
No a problem

[  FAILED  ] TestTopic.hellokBoth (0 ms)
[----------] 1 test from TestTopic (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] TestTopic.hellokBoth

 1 FAILED TEST

6/6 Test #6: TestTopic.hellokLeftwithh ........   Passed    0.00 sec

67% tests passed, 2 tests failed out of 6

Total Test time (real) =   0.03 sec

The following tests FAILED:
	  2 - TestTopic.RandomString (Failed)
	  5 - TestTopic.hellokBoth (Failed)

```


--------

</details>


<details><summary><b>Homework 4 | Strings processing binaries | Trim string</b></summary>


**`Status code`** 13

**`Input`**
```
echo "  hello world   " | ./build/examples/trim_strings
```

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -1,3 +1,3 @@

 Example program that trims strings.
 Please enter a string:
-Your trimmed string: ' hello world'
+Your trimmed string: 'hello world'

```

**`stdout`**
```
Example program that trims strings.
Please enter a string:
Your trimmed string: ' hello world'
```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
