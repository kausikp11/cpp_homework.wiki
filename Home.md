```
Author: kausikp11
Branch: homework_4_header_cmake
Commit: 91898d07556ed71bc4a7fb6a9a4a01b15a26fe08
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
|  |  | Trim string | ✅ |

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
    Start 1: TestTopic.TrivialEquality
    Start 2: TestTopic.HelloWorldSplit
1/9 Test #1: TestTopic.TrivialEquality ....................   Passed    0.00 sec
    Start 3: SplitValidationTest.SplitDelimeterNotFound
2/9 Test #2: TestTopic.HelloWorldSplit ....................   Passed    0.00 sec
    Start 4: SplitValidationTest.SplitTwoWordsOnString
3/9 Test #3: SplitValidationTest.SplitDelimeterNotFound ...   Passed    0.00 sec
    Start 5: SplitValidationTest.SplitMoreWords
4/9 Test #4: SplitValidationTest.SplitTwoWordsOnString ....   Passed    0.00 sec
    Start 6: SplitValidationTest.RepeatedString
5/9 Test #5: SplitValidationTest.SplitMoreWords ...........***Failed    0.00 sec
Running main() from /tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = SplitValidationTest.SplitMoreWords
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from SplitValidationTest
[ RUN      ] SplitValidationTest.SplitMoreWords
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_split.cpp:39: Failure
Expected equality of these values:
  "split"
  split[1]
    Which is: "_split"
Failed to split: 'some_string__split__with_underscores'

/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_split.cpp:40: Failure
Expected equality of these values:
  "with_underscores"
  split[2]
    Which is: "_with_underscores"
Failed to split: 'some_string__split__with_underscores'

[  FAILED  ] SplitValidationTest.SplitMoreWords (0 ms)
[----------] 1 test from SplitValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] SplitValidationTest.SplitMoreWords

 1 FAILED TEST

    Start 7: TrimValidationTest.TrimEmpty
6/9 Test #6: SplitValidationTest.RepeatedString ...........   Passed    0.00 sec
    Start 8: TrimValidationTest.TrimTrivial
7/9 Test #7: TrimValidationTest.TrimEmpty .................   Passed    0.00 sec
    Start 9: TrimValidationTest.TrimCorrect
8/9 Test #8: TrimValidationTest.TrimTrivial ...............   Passed    0.00 sec
9/9 Test #9: TrimValidationTest.TrimCorrect ...............   Passed    0.00 sec

89% tests passed, 1 tests failed out of 9

Total Test time (real) =   0.01 sec

The following tests FAILED:
	  5 - SplitValidationTest.SplitMoreWords (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
