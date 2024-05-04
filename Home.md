```
Author: kausikp11
Branch: Homework_5_update
Commit: ec45691c3854df2143a953ca2c2f9800ea29f853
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
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.hpp: In constructor ‘pixelator::StbImageDataView::StbImageDataView()’:
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.hpp:31:7: warning: ‘pixelator::StbImageDataView::cols_’ will be initialized after [-Wreorder]
   31 |   int cols_;
      |       ^~~~~
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.hpp:30:7: warning:   ‘int pixelator::StbImageDataView::rows_’ [-Wreorder]
   30 |   int rows_;
      |       ^~~~~
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:6:1: warning:   when initialized here [-Wreorder]
    6 | pixelator::StbImageDataView::StbImageDataView()
      | ^~~~~~~~~
In file included from /tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:1:
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.hpp:33:7: warning: ‘pixelator::StbImageDataView::channels_’ will be initialized after [-Wreorder]
   33 |   int channels_;
      |       ^~~~~~~~~
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.hpp:29:18: warning:   ‘unsigned char* pixelator::StbImageDataView::image_’ [-Wreorder]
   29 |   unsigned char* image_{nullptr};
      |                  ^~~~~~
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:6:1: warning:   when initialized here [-Wreorder]
    6 | pixelator::StbImageDataView::StbImageDataView()
      | ^~~~~~~~~
In file included from /tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:1:
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.hpp: In constructor ‘pixelator::StbImageDataView::StbImageDataView(pixelator::StbImageDataView&&)’:
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.hpp:33:7: warning: ‘pixelator::StbImageDataView::channels_’ will be initialized after [-Wreorder]
   33 |   int channels_;
      |       ^~~~~~~~~
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.hpp:29:18: warning:   ‘unsigned char* pixelator::StbImageDataView::image_’ [-Wreorder]
   29 |   unsigned char* image_{nullptr};
      |                  ^~~~~~
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:24:1: warning:   when initialized here [-Wreorder]
   24 | pixelator::StbImageDataView::StbImageDataView(StbImageDataView&& other_image)
      | ^~~~~~~~~
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp: In member function ‘pixelator::StbImageDataView& pixelator::StbImageDataView::operator=(pixelator::StbImageDataView&&)’:
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:37:16: error: ‘other_image’ was not declared in this scope
   37 |   if (this == &other_image) { return *this; }  // Do not self-assign.
      |                ^~~~~~~~~~~
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:40:22: error: ‘other_image’ was not declared in this scope
   40 |             image_ = other_image.image_;
      |                      ^~~~~~~~~~~
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:36:35: warning: unused parameter ‘other’ [-Wunused-parameter]
   36 |     pixelator::StbImageDataView&& other) {
      |     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^~~~~
gmake[2]: *** [pixelator/CMakeFiles/stb_image_data_view.dir/build.make:76: pixelator/CMakeFiles/stb_image_data_view.dir/stb_image_data_view.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1196: pixelator/CMakeFiles/stb_image_data_view.dir/all] Error 2
gmake[1]: *** Waiting for unfinished jobs....
gmake: *** [Makefile:166: all] Error 2

```

**`stdout`**
```
[  1%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/box.cpp.o
[  2%] Building CXX object external/googletest/googletest/CMakeFiles/gtest.dir/src/gtest-all.cc.o
[  3%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/color.cpp.o
[  4%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/color_info.cpp.o
[  5%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/image.cpp.o
[  6%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/screen.cpp.o
[  7%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/string.cpp.o
[  8%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/terminal.cpp.o
[  9%] Linking CXX static library libftxui-screen.a
[  9%] Built target screen
[ 10%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/automerge.cpp.o
[ 11%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/blink.cpp.o
[ 12%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/bold.cpp.o
[ 13%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/hyperlink.cpp.o
[ 14%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/border.cpp.o
[ 15%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/box_helper.cpp.o
[ 16%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/canvas.cpp.o
[ 17%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/clear_under.cpp.o
[ 18%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/color.cpp.o
[ 19%] Linking CXX static library ../../../lib/libgtest.a
[ 20%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/composite_decorator.cpp.o
[ 20%] Built target gtest
[ 21%] Building CXX object pixelator/CMakeFiles/stb_image_data_view.dir/stb_image_data_view.cpp.o
[ 22%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/dbox.cpp.o
[ 23%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/dim.cpp.o
[ 24%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/flex.cpp.o
[ 25%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/flexbox.cpp.o
[ 26%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/flexbox_config.cpp.o
[ 27%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/flexbox_helper.cpp.o
[ 28%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/focus.cpp.o
[ 29%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/frame.cpp.o
[ 30%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/gauge.cpp.o
[ 31%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/graph.cpp.o
[ 32%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/gridbox.cpp.o
[ 33%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/hbox.cpp.o
[ 34%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/inverted.cpp.o
[ 35%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/linear_gradient.cpp.o
[ 36%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/node.cpp.o
[ 37%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/node_decorator.cpp.o
[ 38%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/paragraph.cpp.o
[ 39%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/reflect.cpp.o
[ 40%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/scroll_indicator.cpp.o
[ 41%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/separator.cpp.o
[ 42%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/size.cpp.o
[ 43%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/spinner.cpp.o
[ 44%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/strikethrough.cpp.o
[ 45%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/table.cpp.o
[ 46%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/text.cpp.o
[ 47%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/underlined.cpp.o
[ 48%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/underlined_double.cpp.o
[ 49%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/util.cpp.o
[ 50%] Building CXX object external/ftxui/CMakeFiles/dom.dir/src/ftxui/dom/vbox.cpp.o
[ 51%] Linking CXX static library libftxui-dom.a
[ 51%] Built target dom

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
