```
Author: kausikp11
Branch: homework_5_pixelator
Commit: 494623345d1ddf34c7217d3ed538ce95ad72a953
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
In file included from /tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:1:
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.hpp:22:29: error: expected type-specifier before ‘;’ token
   22 |   StbImageDataView &operator;
      |                             ^
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:18:1: error: ‘pixelator::StbImageDataView::StbImageDataView’ names the constructor, not the type
   18 | pixelator::StbImageDataView::StbImageDataView &operator=(
      | ^~~~~~~~~
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:36:30: error: expected unqualified-id before ‘(’ token
   36 | pixelator::StbImageDataView::(StbImageDataView &&other_image) {
      |                              ^
gmake[2]: *** [pixelator/CMakeFiles/stb_image_data_view.dir/build.make:76: pixelator/CMakeFiles/stb_image_data_view.dir/stb_image_data_view.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1184: pixelator/CMakeFiles/stb_image_data_view.dir/all] Error 2
gmake[1]: *** Waiting for unfinished jobs....
gmake: *** [Makefile:166: all] Error 2

```

**`stdout`**
```
[  1%] Building CXX object external/googletest/googletest/CMakeFiles/gtest.dir/src/gtest-all.cc.o
[  2%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/box.cpp.o
[  3%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/color.cpp.o
[  4%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/color_info.cpp.o
[  5%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/image.cpp.o
[  7%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/screen.cpp.o
[  8%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/string.cpp.o
[  9%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/terminal.cpp.o
[ 10%] Linking CXX static library libftxui-screen.a
[ 10%] Built target screen
[ 11%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/automerge.cpp.o
[ 12%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/blink.cpp.o
[ 14%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/bold.cpp.o
[ 15%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/hyperlink.cpp.o
[ 16%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/border.cpp.o
[ 17%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/box_helper.cpp.o
[ 18%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/canvas.cpp.o
[ 20%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/clear_under.cpp.o
[ 21%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/color.cpp.o
[ 22%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/composite_decorator.cpp.o
[ 23%] Linking CXX static library ../../../lib/libgtest.a
[ 23%] Built target gtest
[ 24%] Building CXX object pixelator/CMakeFiles/stb_image_data_view.dir/stb_image_data_view.cpp.o
[ 25%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/dbox.cpp.o
[ 27%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/dim.cpp.o
[ 28%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/flex.cpp.o
[ 29%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/flexbox.cpp.o
[ 30%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/flexbox_config.cpp.o
[ 31%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/flexbox_helper.cpp.o
[ 32%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/focus.cpp.o
[ 34%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/frame.cpp.o
[ 35%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/gauge.cpp.o
[ 36%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/graph.cpp.o
[ 37%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/gridbox.cpp.o
[ 38%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/hbox.cpp.o
[ 40%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/inverted.cpp.o
[ 41%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/linear_gradient.cpp.o
[ 42%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/node.cpp.o
[ 43%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/node_decorator.cpp.o
[ 44%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/paragraph.cpp.o
[ 45%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/reflect.cpp.o
[ 47%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/scroll_indicator.cpp.o
[ 48%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/separator.cpp.o
[ 49%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/size.cpp.o
[ 50%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/spinner.cpp.o
[ 51%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/strikethrough.cpp.o
[ 52%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/table.cpp.o
[ 54%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/text.cpp.o
[ 55%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/underlined.cpp.o
[ 56%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/underlined_double.cpp.o
[ 57%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/util.cpp.o
[ 58%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/vbox.cpp.o
[ 60%] Linking CXX static library libftxui-dom.a
[ 60%] Built target dom

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
