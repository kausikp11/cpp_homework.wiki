```
Author: kausikp11
Branch: homework_4_header_cmake
Commit: bd5a0107a178534c7e7e5b3a8db8b17859821934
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
|  |  | Inject and build validation tests | ❌ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Split string | ✅ |
|  |  | Trim string | ❌ |

# Encountered errors

<details><summary><b>Homework 4 | Strings processing library | Inject and build validation tests</b></summary>


**`Status code`** 2

**`stderr`**
```css
Came in
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:5:28: error: ‘Side’ has not been declared in ‘no_strings_attached’
    5 | using no_strings_attached::Side;
      |                            ^~~~
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:6:28: error: ‘Trim’ has not been declared in ‘no_strings_attached’
    6 | using no_strings_attached::Trim;
      |                            ^~~~
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp: In member function ‘virtual void TrimValidationTest_TrimEmpty_Test::TestBody()’:
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:11:35: error: ‘Trim’ was not declared in this scope; did you mean ‘no_strings_attached::string_trim::Trim’?
   11 |   const auto trimmed_both_sides = Trim(test_string);
      |                                   ^~~~
      |                                   no_strings_attached::string_trim::Trim
In file included from /tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:2:
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_trim.h:12:21: note: ‘no_strings_attached::string_trim::Trim’ declared here
   12 |         std::string Trim(const std::string& str);
      |                     ^~~~
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:12:67: error: ‘Side’ has not been declared
   12 |   const auto trimmed_both_sides_explicit = Trim(test_string, ' ', Side::kBoth);
      |                                                                   ^~~~
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:13:57: error: ‘Side’ has not been declared
   13 |   const auto trimmed_left_side = Trim(test_string, ' ', Side::kLeft);
      |                                                         ^~~~
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:14:58: error: ‘Side’ has not been declared
   14 |   const auto trimmed_right_side = Trim(test_string, ' ', Side::kRight);
      |                                                          ^~~~
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp: In member function ‘virtual void TrimValidationTest_TrimTrivial_Test::TestBody()’:
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:23:35: error: ‘Trim’ was not declared in this scope; did you mean ‘no_strings_attached::string_trim::Trim’?
   23 |   const auto trimmed_both_sides = Trim(test_string);
      |                                   ^~~~
      |                                   no_strings_attached::string_trim::Trim
In file included from /tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:2:
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_trim.h:12:21: note: ‘no_strings_attached::string_trim::Trim’ declared here
   12 |         std::string Trim(const std::string& str);
      |                     ^~~~
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:24:67: error: ‘Side’ has not been declared
   24 |   const auto trimmed_both_sides_explicit = Trim(test_string, ' ', Side::kBoth);
      |                                                                   ^~~~
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:25:57: error: ‘Side’ has not been declared
   25 |   const auto trimmed_left_side = Trim(test_string, ' ', Side::kLeft);
      |                                                         ^~~~
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:26:58: error: ‘Side’ has not been declared
   26 |   const auto trimmed_right_side = Trim(test_string, ' ', Side::kRight);
      |                                                          ^~~~
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp: In member function ‘virtual void TrimValidationTest_TrimCorrect_Test::TestBody()’:
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:39:35: error: ‘Trim’ was not declared in this scope; did you mean ‘no_strings_attached::string_trim::Trim’?
   39 |   const auto trimmed_both_sides = Trim(test_string);
      |                                   ^~~~
      |                                   no_strings_attached::string_trim::Trim
In file included from /tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:2:
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_trim.h:12:21: note: ‘no_strings_attached::string_trim::Trim’ declared here
   12 |         std::string Trim(const std::string& str);
      |                     ^~~~
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:40:67: error: ‘Side’ has not been declared
   40 |   const auto trimmed_both_sides_explicit = Trim(test_string, ' ', Side::kBoth);
      |                                                                   ^~~~
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:41:57: error: ‘Side’ has not been declared
   41 |   const auto trimmed_left_side = Trim(test_string, ' ', Side::kLeft);
      |                                                         ^~~~
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/validation_tests/test_string_trim.cpp:42:58: error: ‘Side’ has not been declared
   42 |   const auto trimmed_right_side = Trim(test_string, ' ', Side::kRight);
      |                                                          ^~~~
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:90: validation_tests/CMakeFiles/validation_tests.dir/test_string_trim.cpp.o] Error 1
gmake[2]: *** Waiting for unfinished jobs....
gmake[1]: *** [CMakeFiles/Makefile2:1235: validation_tests/CMakeFiles/validation_tests.dir/all] Error 2
gmake: *** [Makefile:146: all] Error 2

```

**`stdout`**
```
-- Configuring done (0.0s)
-- Generating done (0.0s)
-- Build files have been written to: /tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/build
[  8%] Built target string_split
[ 17%] Built target gtest
[ 26%] Built target string_trim
[ 34%] Built target gmock
[ 43%] Built target gtest_main
[ 52%] Built target split_strings
[ 60%] Built target trim_strings
[ 69%] Built target string_split_test
[ 78%] Built target string_trim_test
[ 82%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/test_string_split.cpp.o
[ 91%] Built target gmock_main
[ 95%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/test_string_trim.cpp.o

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
- Your trimmed string: '  hello world   '
+Your trimmed string: 'hello world'

```

**`stderr`**
```css
  hello world   

```

**`stdout`**
```
Example program that trims strings.
Please enter a string:
 Your trimmed string: '  hello world   '
```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
