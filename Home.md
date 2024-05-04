```
Author: kausikp11
Branch: Homework_5_update
Commit: 6f77d9b181dc981b2366f9a32f21c8657f2a4b28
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
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:6:1: error: definition of explicitly-defaulted ‘pixelator::StbImageDataView::StbImageDataView()’
    6 | pixelator::StbImageDataView::StbImageDataView()
      | ^~~~~~~~~
In file included from /tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:1:
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.hpp:16:3: note: ‘pixelator::StbImageDataView::StbImageDataView()’ explicitly defaulted here
   16 |   StbImageDataView() =default;
      |   ^~~~~~~~~~~~~~~~
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:7:15: error: mixing declarations and function-definitions is forbidden
    7 |     : cols_{0}, rows_{0}, channels_{0}, image_{nullptr} {}
      |               ^
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:7:22: error: expected constructor, destructor, or type conversion before ‘{’ token
    7 |     : cols_{0}, rows_{0}, channels_{0}, image_{nullptr} {}
      |                      ^
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:7:25: error: expected unqualified-id before ‘,’ token
    7 |     : cols_{0}, rows_{0}, channels_{0}, image_{nullptr} {}
      |                         ^
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:7:36: error: expected constructor, destructor, or type conversion before ‘{’ token
    7 |     : cols_{0}, rows_{0}, channels_{0}, image_{nullptr} {}
      |                                    ^
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:7:39: error: expected unqualified-id before ‘,’ token
    7 |     : cols_{0}, rows_{0}, channels_{0}, image_{nullptr} {}
      |                                       ^
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:7:47: error: expected constructor, destructor, or type conversion before ‘{’ token
    7 |     : cols_{0}, rows_{0}, channels_{0}, image_{nullptr} {}
      |                                               ^
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:7:57: error: expected unqualified-id before ‘{’ token
    7 |     : cols_{0}, rows_{0}, channels_{0}, image_{nullptr} {}
      |                                                         ^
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
/tmp/homework_checker/pixelator_49f31b418e38cf02e8a85fd80ff03369/pixelator/stb_image_data_view.cpp:38:31: error: ‘other_image’ was not declared in this scope
   38 |   if (image_) stbi_image_free(other_image);
      |                               ^~~~~~~~~~~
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
