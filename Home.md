```
Author: kausikp11
Branch: Homework_5_update
Commit: 214d5c053ce28378abe87d993a28618ed0bdcb33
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
|  |  | Run your and validation tests | ✅ |
|  | Strings processing binaries | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Split string | ✅ |
|  |  | Trim string | ✅ |
| Homework 5 | Pixelator build | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ✅ |
|  |  | Inject and build validation tests | ❌ |

# Encountered errors

<details><summary><b>Homework 5 | Pixelator build | Inject and build validation tests</b></summary>


**`Status code`** 2

**`stderr`**
```css
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/validation_tests/image_test.cpp: In member function ‘virtual void ImageValidationTest_DefaultConstructorCreatesAnEmptyImage_Test::TestBody()’:
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/validation_tests/image_test.cpp:12:15: error: uninitialized ‘const image’ [-fpermissive]
   12 |   const Image image;
      |               ^~~~~
In file included from /tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/validation_tests/image_test.cpp:1:
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/image.hpp:10:7: note: ‘const class pixelator::Image’ has no user-provided default constructor
   10 | class Image {
      |       ^~~~~
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/image.hpp:18:3: note: constructor is not user-provided because it is explicitly defaulted in the class body
   18 |   Image() = default;
      |   ^~~~~
In file included from /tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/image.hpp:5,
                 from /tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/validation_tests/image_test.cpp:1:
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.hpp:11:7: note: and the implicitly-defined constructor does not initialize ‘int pixelator::Size::row’
   11 |   int row;
      |       ^~~
In file included from /tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/external/googletest/googletest/include/gtest/gtest.h:71,
                 from /tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/validation_tests/image_test.cpp:4:
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/validation_tests/image_test.cpp:14:26: error: ‘struct pixelator::Size’ has no member named ‘cols’; did you mean ‘col’?
   14 |   EXPECT_EQ(image.size().cols, 0);
      |                          ^~~~
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/validation_tests/image_test.cpp:15:26: error: ‘struct pixelator::Size’ has no member named ‘rows’; did you mean ‘row’?
   15 |   EXPECT_EQ(image.size().rows, 0);
      |                          ^~~~
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/validation_tests/image_test.cpp: In member function ‘virtual void ImageValidationTest_ImageCreatedWithSizeHasCorrectSize_Test::TestBody()’:
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/validation_tests/image_test.cpp:22:26: error: ‘struct pixelator::Size’ has no member named ‘rows’; did you mean ‘row’?
   22 |   EXPECT_EQ(image.size().rows, 10);
      |                          ^~~~
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/validation_tests/image_test.cpp:23:26: error: ‘struct pixelator::Size’ has no member named ‘cols’; did you mean ‘col’?
   23 |   EXPECT_EQ(image.size().cols, 20);
      |                          ^~~~
In file included from /tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/external/googletest/googletest/include/gtest/gtest.h:71,
                 from /tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/validation_tests/drawer_test.cpp:3:
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/validation_tests/drawer_test.cpp: In member function ‘virtual void DrawerValidationTest_InitializeWithFixedSize_Test::TestBody()’:
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/validation_tests/drawer_test.cpp:15:27: error: ‘struct pixelator::Size’ has no member named ‘rows’; did you mean ‘row’?
   15 |   EXPECT_EQ(drawer.size().rows, 42);
      |                           ^~~~
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/validation_tests/drawer_test.cpp:16:27: error: ‘struct pixelator::Size’ has no member named ‘cols’; did you mean ‘col’?
   16 |   EXPECT_EQ(drawer.size().cols, 84);
      |                           ^~~~
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:90: validation_tests/CMakeFiles/validation_tests.dir/image_test.cpp.o] Error 1
gmake[2]: *** Waiting for unfinished jobs....
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:76: validation_tests/CMakeFiles/validation_tests.dir/drawer_test.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1482: validation_tests/CMakeFiles/validation_tests.dir/all] Error 2
gmake: *** [Makefile:166: all] Error 2

```

**`stdout`**
```
-- CMAKE_BUILD_TYPE: Release
-- ┌─ FTXUI options ─────────────────────
-- │ FTXUI_ENABLE_INSTALL     : ON
-- │ FTXUI_BUILD_EXAMPLES     : OFF
-- │ FTXUI_QUIET              : OFF
-- │ FTXUI_BUILD_DOCS         : OFF
-- │ FTXUI_BUILD_TESTS        : OFF
-- │ FTXUI_BUILD_TESTS_FUZZER : OFF
-- │ FTXUI_ENABLE_COVERAGE    : OFF
-- │ FTXUI_DEV_WARNINGS       : OFF
-- │ FTXUI_CLANG_TIDY         : OFF
-- └─────────────────────────────────────
-- Configuring done (0.0s)
-- Generating done (0.0s)
-- Build files have been written to: /tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/build
[  2%] Built target gtest
[ 10%] Built target screen
[ 12%] Built target gmock
[ 14%] Built target gtest_main
[ 16%] Built target stb_image_data_view
[ 18%] Built target gmock_main
[ 20%] Built target image
[ 22%] Built target stb_image_data_view_test
[ 61%] Built target dom
[ 63%] Built target pixelate_image
[ 65%] Built target image_test
[ 67%] Built target drawer
[ 69%] Built target pixelate_image_test
[ 93%] Built target component
[ 94%] Built target drawer_test
[ 96%] Built target pixelate
[ 97%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/drawer_test.cpp.o
[ 98%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/image_test.cpp.o

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
