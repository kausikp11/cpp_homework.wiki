```
Author: kausikp11
Branch: homework_5_pixelator
Commit: a1ebf8410276a93979fdd14c883225e6d2f5dbb4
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
|  |  | Build code | ❌ |

# Encountered errors

<details><summary><b>Homework 5 | Pixelator build | Build code</b></summary>


**`Status code`** 2

**`stderr`**
```css
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:18:1: error: expected unqualified-id before ‘this’
   18 | this &operator = ( pixelator::StbImageDataView &&other )
      | ^~~~
gmake[2]: *** [pixelator/CMakeFiles/stb_image_data_view.dir/build.make:76: pixelator/CMakeFiles/stb_image_data_view.dir/stb_image_data_view.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1182: pixelator/CMakeFiles/stb_image_data_view.dir/all] Error 2
gmake[1]: *** Waiting for unfinished jobs....
gmake: *** [Makefile:166: all] Error 2

```

**`stdout`**
```
[  1%] Building CXX object external/googletest/googletest/CMakeFiles/gtest.dir/src/gtest-all.cc.o
[  2%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/box.cpp.o
[  3%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/color.cpp.o
[  4%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/color_info.cpp.o
[  6%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/image.cpp.o
[  7%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/screen.cpp.o
[  8%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/string.cpp.o
[  9%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/terminal.cpp.o
[ 10%] Linking CXX static library libftxui-screen.a
[ 10%] Built target screen
[ 12%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/automerge.cpp.o
[ 13%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/blink.cpp.o
[ 14%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/bold.cpp.o
[ 15%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/hyperlink.cpp.o
[ 16%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/border.cpp.o
[ 18%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/box_helper.cpp.o
[ 19%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/canvas.cpp.o
[ 20%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/clear_under.cpp.o
[ 21%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/color.cpp.o
[ 22%] Linking CXX static library ../../../lib/libgtest.a
[ 22%] Built target gtest
[ 24%] Building CXX object pixelator/CMakeFiles/stb_image_data_view.dir/stb_image_data_view.cpp.o
[ 25%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/composite_decorator.cpp.o
[ 26%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/dbox.cpp.o
[ 27%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/dim.cpp.o
[ 28%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/flex.cpp.o
[ 30%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/flexbox.cpp.o
[ 31%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/flexbox_config.cpp.o
[ 32%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/flexbox_helper.cpp.o
[ 33%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/focus.cpp.o
[ 34%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/frame.cpp.o
[ 36%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/gauge.cpp.o
[ 37%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/graph.cpp.o
[ 38%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/gridbox.cpp.o
[ 39%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/hbox.cpp.o
[ 40%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/inverted.cpp.o
[ 42%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/linear_gradient.cpp.o
[ 43%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/node.cpp.o
[ 44%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/node_decorator.cpp.o
[ 45%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/paragraph.cpp.o
[ 46%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/reflect.cpp.o
[ 48%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/scroll_indicator.cpp.o
[ 49%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/separator.cpp.o
[ 50%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/size.cpp.o
[ 51%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/spinner.cpp.o
[ 53%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/strikethrough.cpp.o
[ 54%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/table.cpp.o
[ 55%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/text.cpp.o
[ 56%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/underlined.cpp.o
[ 57%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/underlined_double.cpp.o
[ 59%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/util.cpp.o
[ 60%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/vbox.cpp.o
[ 61%] Linking CXX static library libftxui-dom.a
[ 61%] Built target dom

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
