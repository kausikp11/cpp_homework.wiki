```
Author: kausikp11
Branch: homework_4_header_cmake
Commit: 9ebecb8c833e4fae39a389cb5e0d5b7a3963ceec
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
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_trim.cpp: In function ‘std::string no_strings_attached::string_trim::Trim(const string&)’:
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_trim.cpp:62:20: error: call of overloaded ‘Trim(const string&, char, no_strings_attached::Side)’ is ambiguous
   62 |         return Trim(str,' ',Side::kBoth);
      |                ~~~~^~~~~~~~~~~~~~~~~~~~~
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_trim.cpp:8:17: note: candidate: ‘std::string no_strings_attached::string_trim::Trim(const string&, char, no_strings_attached::Side)’
    8 |     std::string Trim(const std::string& str, char char_to_trim, Side side){
      |                 ^~~~
In file included from /tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_trim.cpp:4:
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_trim.h:11:21: note: candidate: ‘std::string no_strings_attached::Trim(const string&, char, no_strings_attached::Side)’
   11 |         std::string Trim(const std::string& str, char char_to_trim, Side side);
      |                     ^~~~
gmake[2]: *** [no_strings_attached/CMakeFiles/string_trim.dir/build.make:76: no_strings_attached/CMakeFiles/string_trim.dir/string_trim.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1132: no_strings_attached/CMakeFiles/string_trim.dir/all] Error 2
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
[ 25%] Linking CXX static library ../../../lib/libgtest.a
[ 25%] Built target gtest

```


--------

</details>


<details><summary><b>Homework 4 | Strings processing binaries | Build code</b></summary>


**`Status code`** 2

**`stderr`**
```css
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_trim.cpp: In function ‘std::string no_strings_attached::string_trim::Trim(const string&)’:
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_trim.cpp:62:20: error: call of overloaded ‘Trim(const string&, char, no_strings_attached::Side)’ is ambiguous
   62 |         return Trim(str,' ',Side::kBoth);
      |                ~~~~^~~~~~~~~~~~~~~~~~~~~
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_trim.cpp:8:17: note: candidate: ‘std::string no_strings_attached::string_trim::Trim(const string&, char, no_strings_attached::Side)’
    8 |     std::string Trim(const std::string& str, char char_to_trim, Side side){
      |                 ^~~~
In file included from /tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_trim.cpp:4:
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_trim.h:11:21: note: candidate: ‘std::string no_strings_attached::Trim(const string&, char, no_strings_attached::Side)’
   11 |         std::string Trim(const std::string& str, char char_to_trim, Side side);
      |                     ^~~~
gmake[2]: *** [no_strings_attached/CMakeFiles/string_trim.dir/build.make:76: no_strings_attached/CMakeFiles/string_trim.dir/string_trim.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1132: no_strings_attached/CMakeFiles/string_trim.dir/all] Error 2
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
[ 25%] Linking CXX static library ../../../lib/libgtest.a
[ 25%] Built target gtest

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
