```
Author: kausikp11
Branch: homework_4_header_cmake
Commit: 364f06946ee722bfc85d3f36d870b5ed089744f2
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
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_split.cpp: In function ‘std::vector<std::__cxx11::basic_string<char> > no_strings_attached::string_split::Split(const string&, const string&)’:
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_split.cpp:18:7: error: expected ‘,’ or ‘;’ before ‘splited_string’
   18 |       splited_string.push_back(str_original.substr(0, split_location+string_length));
      |       ^~~~~~~~~~~~~~
gmake[2]: *** [no_strings_attached/CMakeFiles/string_split.dir/build.make:76: no_strings_attached/CMakeFiles/string_split.dir/string_split.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1106: no_strings_attached/CMakeFiles/string_split.dir/all] Error 2
gmake[1]: *** Waiting for unfinished jobs....
gmake: *** [Makefile:146: all] Error 2

```

**`stdout`**
```
[  5%] Building CXX object external/googletest/googletest/CMakeFiles/gtest.dir/src/gtest-all.cc.o
[ 10%] Building CXX object no_strings_attached/CMakeFiles/string_split.dir/string_split.cpp.o
[ 15%] Linking CXX static library ../../../lib/libgtest.a
[ 15%] Built target gtest

```


--------

</details>


<details><summary><b>Homework 4 | Strings processing binaries | Build code</b></summary>


**`Status code`** 2

**`stderr`**
```css
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_split.cpp: In function ‘std::vector<std::__cxx11::basic_string<char> > no_strings_attached::string_split::Split(const string&, const string&)’:
/tmp/homework_checker/no_strings_attached_b432770cd33fd77b640f742838d2e280/no_strings_attached/string_split.cpp:18:7: error: expected ‘,’ or ‘;’ before ‘splited_string’
   18 |       splited_string.push_back(str_original.substr(0, split_location+string_length));
      |       ^~~~~~~~~~~~~~
gmake[2]: *** [no_strings_attached/CMakeFiles/string_split.dir/build.make:76: no_strings_attached/CMakeFiles/string_split.dir/string_split.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1106: no_strings_attached/CMakeFiles/string_split.dir/all] Error 2
gmake[1]: *** Waiting for unfinished jobs....
gmake: *** [Makefile:146: all] Error 2

```

**`stdout`**
```
[  5%] Building CXX object external/googletest/googletest/CMakeFiles/gtest.dir/src/gtest-all.cc.o
[ 10%] Building CXX object no_strings_attached/CMakeFiles/string_split.dir/string_split.cpp.o
[ 15%] Linking CXX static library ../../../lib/libgtest.a
[ 15%] Built target gtest

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
