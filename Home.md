```
Author: kausikp11
Branch: homework_4_cmake_library
Commit: bcb1ab4c602f36c43093ff58e3d6de70eea7189d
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
|  |  | Run your tests | ✅ |
|  |  | Inject and build validation tests | ✅ |
|  |  | Run your and validation tests | ❌ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Split string | ✅ |
|  |  | Trim string | ❌ |

# Encountered errors

<details><summary><b>Homework 4 | Strings processing library | Run your and validation tests</b></summary>


**`Status code`** 8

**`stderr`**
```css
Errors while running CTest

```

**`stdout`**
```
Internal ctest changing into directory: /tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/build
Test project /tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/build
      Start  2: TestTopic.RandomString
      Start  1: TestTopic.HelloWorldSplit
 1/13 Test  #2: TestTopic.RandomString .......................   Passed    0.00 sec
      Start  4: TestTopic.hellokRight
 2/13 Test  #1: TestTopic.HelloWorldSplit ....................   Passed    0.00 sec
      Start  5: TestTopic.hellokBoth
 3/13 Test  #4: TestTopic.hellokRight ........................   Passed    0.00 sec
      Start  6: TestTopic.hellokLeftwithh
 4/13 Test  #5: TestTopic.hellokBoth .........................   Passed    0.00 sec
      Start  3: TestTopic.hellokLeft
 5/13 Test  #6: TestTopic.hellokLeftwithh ....................   Passed    0.00 sec
      Start  7: SplitValidationTest.SplitDelimeterNotFound
 6/13 Test  #3: TestTopic.hellokLeft .........................   Passed    0.00 sec
      Start  8: SplitValidationTest.SplitTwoWordsOnString
 7/13 Test  #7: SplitValidationTest.SplitDelimeterNotFound ...   Passed    0.00 sec
      Start  9: SplitValidationTest.SplitMoreWords
 8/13 Test  #8: SplitValidationTest.SplitTwoWordsOnString ....   Passed    0.00 sec
      Start 10: SplitValidationTest.RepeatedString
 9/13 Test  #9: SplitValidationTest.SplitMoreWords ...........   Passed    0.00 sec
      Start 11: TrimValidationTest.TrimEmpty
10/13 Test #10: SplitValidationTest.RepeatedString ...........   Passed    0.00 sec
      Start 12: TrimValidationTest.TrimTrivial
11/13 Test #11: TrimValidationTest.TrimEmpty .................   Passed    0.00 sec
      Start 13: TrimValidationTest.TrimCorrect
12/13 Test #12: TrimValidationTest.TrimTrivial ...............   Passed    0.00 sec
13/13 Test #13: TrimValidationTest.TrimCorrect ...............***Failed    0.00 sec
Running main() from /tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = TrimValidationTest.TrimCorrect
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from TrimValidationTest
[ RUN      ] TrimValidationTest.TrimCorrect
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:44: Failure
Expected equality of these values:
  trimmed_both_sides
    Which is: " hello"
  expected_both_trimmed
    Which is: "hello"
Failed to trim string: '  hello '

/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:46: Failure
Expected equality of these values:
  trimmed_both_sides_explicit
    Which is: " hello"
  expected_both_trimmed
    Which is: "hello"
Failed to trim string: '  hello '

/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:49: Failure
Expected equality of these values:
  trimmed_left_side
    Which is: " hello "
  expected_left_trimmed
    Which is: "hello "
Failed to trim string: '  hello '

[  FAILED  ] TrimValidationTest.TrimCorrect (0 ms)
[----------] 1 test from TrimValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] TrimValidationTest.TrimCorrect

 1 FAILED TEST


92% tests passed, 1 tests failed out of 13

Total Test time (real) =   0.02 sec

The following tests FAILED:
	 13 - TrimValidationTest.TrimCorrect (Failed)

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
