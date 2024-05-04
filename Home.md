```
Author: kausikp11
Branch: Homework_5_update
Commit: cf5118b5ee55917f7bb4d01068209261f87df994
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
|  |  | Inject and build validation tests | ✅ |
|  |  | Run your and validation tests | ❌ |

# Encountered errors

<details><summary><b>Homework 5 | Pixelator build | Run your and validation tests</b></summary>


**`Status code`** 8

**`stderr`**
```css
Errors while running CTest

```

**`stdout`**
```
Internal ctest changing into directory: /tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/build
Test project /tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/build
      Start 11: PixelateImage.test1
      Start  2: Image_test.test2
 1/23 Test  #2: Image_test.test2 .................................................   Passed    0.00 sec
      Start  6: Image_test.test6
 2/23 Test  #6: Image_test.test6 .................................................   Passed    0.00 sec
      Start  7: StbImage_test.test1
 3/23 Test  #7: StbImage_test.test1 ..............................................   Passed    0.00 sec
      Start  8: StbImage_test.test2
 4/23 Test #11: PixelateImage.test1 ..............................................   Passed    0.01 sec
      Start  4: Image_test.test4
 5/23 Test  #8: StbImage_test.test2 ..............................................   Passed    0.00 sec
      Start 10: StbImage_test.test4
 6/23 Test  #4: Image_test.test4 .................................................   Passed    0.00 sec
      Start  9: StbImage_test.test3
 7/23 Test #10: StbImage_test.test4 ..............................................   Passed    0.00 sec
      Start 12: Drawer_Test.test1
 8/23 Test  #9: StbImage_test.test3 ..............................................   Passed    0.00 sec
      Start  1: Image_test.test1
 9/23 Test #12: Drawer_Test.test1 ................................................   Passed    0.00 sec
      Start  5: Image_test.test5
10/23 Test  #1: Image_test.test1 .................................................   Passed    0.00 sec
      Start  3: Image_test.test3
11/23 Test  #5: Image_test.test5 .................................................   Passed    0.00 sec
      Start 13: DrawerValidationTest.InitializeWithFixedSize
12/23 Test  #3: Image_test.test3 .................................................   Passed    0.00 sec
      Start 14: DrawerValidationTest.SetFromImage
13/23 Test #13: DrawerValidationTest.InitializeWithFixedSize .....................   Passed    0.00 sec
      Start 15: ImageValidationTest.DefaultConstructorCreatesAnEmptyImage
14/23 Test #14: DrawerValidationTest.SetFromImage ................................   Passed    0.00 sec
      Start 16: ImageValidationTest.ImageCreatedWithSizeHasCorrectSize
15/23 Test #15: ImageValidationTest.DefaultConstructorCreatesAnEmptyImage ........   Passed    0.00 sec
      Start 17: ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor
16/23 Test #16: ImageValidationTest.ImageCreatedWithSizeHasCorrectSize ...........   Passed    0.00 sec
      Start 18: ImageTest.AtMethodSetsAndReturnsCorrectColor
17/23 Test #17: ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor ...   Passed    0.00 sec
      Start 19: ImageTest.CanBeConstructedByCopyingAnExistingImage
18/23 Test #18: ImageTest.AtMethodSetsAndReturnsCorrectColor .....................   Passed    0.00 sec
      Start 20: ImageTest.CanBeConstructedByMovingAnExistingImage
19/23 Test #19: ImageTest.CanBeConstructedByCopyingAnExistingImage ...............   Passed    0.00 sec
      Start 21: StbImageDataViewValidationTest.Initialization
20/23 Test #20: ImageTest.CanBeConstructedByMovingAnExistingImage ................   Passed    0.00 sec
      Start 22: StbImageDataViewValidationTest.MoveConstructor
21/23 Test #21: StbImageDataViewValidationTest.Initialization ....................   Passed    0.00 sec
      Start 23: StbImageDataViewValidationTest.MoveAssignmentOperator
22/23 Test #22: StbImageDataViewValidationTest.MoveConstructor ...................***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = StbImageDataViewValidationTest.MoveConstructor
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from StbImageDataViewValidationTest
[ RUN      ] StbImageDataViewValidationTest.MoveConstructor
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/validation_tests/stb_image_data_view_test.cpp:36: Failure
Value of: image.empty()
  Actual: false
Expected: true

[  FAILED  ] StbImageDataViewValidationTest.MoveConstructor (0 ms)
[----------] 1 test from StbImageDataViewValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] StbImageDataViewValidationTest.MoveConstructor

 1 FAILED TEST

23/23 Test #23: StbImageDataViewValidationTest.MoveAssignmentOperator ............***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = StbImageDataViewValidationTest.MoveAssignmentOperator
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from StbImageDataViewValidationTest
[ RUN      ] StbImageDataViewValidationTest.MoveAssignmentOperator
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/validation_tests/stb_image_data_view_test.cpp:65: Failure
Expected equality of these values:
  image_to_move_to.at(3, 0)
    Which is: 4-byte object <01-00 00-00>
  kWhite
    Which is: 4-byte object <01-0F FF-FF>

[  FAILED  ] StbImageDataViewValidationTest.MoveAssignmentOperator (0 ms)
[----------] 1 test from StbImageDataViewValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] StbImageDataViewValidationTest.MoveAssignmentOperator

 1 FAILED TEST


91% tests passed, 2 tests failed out of 23

Total Test time (real) =   0.03 sec

The following tests FAILED:
	 22 - StbImageDataViewValidationTest.MoveConstructor (Failed)
	 23 - StbImageDataViewValidationTest.MoveAssignmentOperator (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
