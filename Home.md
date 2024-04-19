```
Author: kausikp11
Branch: homework_4_header_cmake
Commit: e02960c6cb19a06e9909210ca241f8e101a47ef6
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
|  |  | Build code | ❌ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ❌ |

# Encountered errors

<details><summary><b>Homework 4 | Strings processing library | Build code</b></summary>


**`Status code`** 2

**`stderr`**
```css
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/examples/trim_strings.cpp: In function ‘int main()’:
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/examples/trim_strings.cpp:14:33: error: ‘Trim’ is not a member of ‘no_strings_attached’; did you mean ‘no_strings_attached::string_trim::Trim’?
   14 |   output = no_strings_attached::Trim(str,' ',no_strings_attached::Side::kBoth);
      |                                 ^~~~
In file included from /tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/examples/trim_strings.cpp:5:
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_trim.h:12:21: note: ‘no_strings_attached::string_trim::Trim’ declared here
   12 |         std::string Trim(const std::string& str);
      |                     ^~~~
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/examples/trim_strings.cpp:14:67: error: ‘no_strings_attached::Side’ has not been declared
   14 |   output = no_strings_attached::Trim(str,' ',no_strings_attached::Side::kBoth);
      |                                                                   ^~~~
gmake[2]: *** [examples/CMakeFiles/trim_strings.dir/build.make:76: examples/CMakeFiles/trim_strings.dir/trim_strings.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1080: examples/CMakeFiles/trim_strings.dir/all] Error 2
gmake[1]: *** Waiting for unfinished jobs....
gmake: *** [Makefile:146: all] Error 2

```

**`stdout`**
```
[  5%] Building CXX object external/googletest/googletest/CMakeFiles/gtest.dir/src/gtest-all.cc.o
[ 10%] Building CXX object no_strings_attached/CMakeFiles/string_split.dir/string_split.cpp.o
[ 15%] Linking CXX static library libstring_split.a
[ 20%] Linking CXX static library ../../../lib/libgtest.a
[ 20%] Built target string_split
[ 25%] Building CXX object no_strings_attached/CMakeFiles/string_trim.dir/string_trim.cpp.o
[ 25%] Built target gtest
[ 30%] Building CXX object external/googletest/googlemock/CMakeFiles/gmock.dir/src/gmock-all.cc.o
[ 35%] Linking CXX static library libstring_trim.a
[ 35%] Built target string_trim
[ 40%] Building CXX object external/googletest/googletest/CMakeFiles/gtest_main.dir/src/gtest_main.cc.o
[ 45%] Linking CXX static library ../../../lib/libgtest_main.a
[ 45%] Built target gtest_main
[ 50%] Building CXX object examples/CMakeFiles/split_strings.dir/split_strings.cpp.o
[ 55%] Linking CXX executable split_strings
[ 55%] Built target split_strings
[ 60%] Building CXX object examples/CMakeFiles/trim_strings.dir/trim_strings.cpp.o
[ 65%] Linking CXX static library ../../../lib/libgmock.a
[ 65%] Built target gmock

```


--------

</details>


<details><summary><b>Homework 4 | Strings processing binaries | Build code</b></summary>


**`Status code`** 2

**`stderr`**
```css
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/examples/trim_strings.cpp: In function ‘int main()’:
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/examples/trim_strings.cpp:14:33: error: ‘Trim’ is not a member of ‘no_strings_attached’; did you mean ‘no_strings_attached::string_trim::Trim’?
   14 |   output = no_strings_attached::Trim(str,' ',no_strings_attached::Side::kBoth);
      |                                 ^~~~
In file included from /tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/examples/trim_strings.cpp:5:
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_trim.h:12:21: note: ‘no_strings_attached::string_trim::Trim’ declared here
   12 |         std::string Trim(const std::string& str);
      |                     ^~~~
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/examples/trim_strings.cpp:14:67: error: ‘no_strings_attached::Side’ has not been declared
   14 |   output = no_strings_attached::Trim(str,' ',no_strings_attached::Side::kBoth);
      |                                                                   ^~~~
gmake[2]: *** [examples/CMakeFiles/trim_strings.dir/build.make:76: examples/CMakeFiles/trim_strings.dir/trim_strings.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1080: examples/CMakeFiles/trim_strings.dir/all] Error 2
gmake[1]: *** Waiting for unfinished jobs....
gmake: *** [Makefile:146: all] Error 2

```

**`stdout`**
```
[  5%] Building CXX object external/googletest/googletest/CMakeFiles/gtest.dir/src/gtest-all.cc.o
[ 10%] Building CXX object no_strings_attached/CMakeFiles/string_split.dir/string_split.cpp.o
[ 15%] Linking CXX static library libstring_split.a
[ 15%] Built target string_split
[ 20%] Building CXX object no_strings_attached/CMakeFiles/string_trim.dir/string_trim.cpp.o
[ 25%] Linking CXX static library libstring_trim.a
[ 25%] Built target string_trim
[ 30%] Building CXX object examples/CMakeFiles/split_strings.dir/split_strings.cpp.o
[ 35%] Linking CXX executable split_strings
[ 35%] Built target split_strings
[ 40%] Building CXX object examples/CMakeFiles/trim_strings.dir/trim_strings.cpp.o
[ 45%] Linking CXX static library ../../../lib/libgtest.a
[ 45%] Built target gtest

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
