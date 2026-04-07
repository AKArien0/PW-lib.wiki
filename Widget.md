A `Widget` itself is largely useless, not doing anything on it’s own. It implements the coordinates system that all other widgets inherit.

Descendants :
* [Container](https://github.com/AKArien0/PW-lib/wiki/Container)
* [Image](https://github.com/AKArien0/PW-lib/wiki/Image)
* [TextBox](https://github.com/AKArien0/PW-lib/wiki/TextBox)

## Constructor :
```cpp
Widget(int set_pos_x, int set_pos_y)
```

## Methods :
* ```cpp
  void Widget.display()
  void Widget.hide()
  ```
  Serves for polymorphism of classes that inherit `Widget`.

* ```cpp
  void Widget.change_pos(int new_pos_x, int new_pos_y)
  ```
  Hides the widget and displays it at the new position.

* ```cpp
  void Widget.add_pos(int add_pos_x, int add_pos_y)
  ```
  Like change_pos, but is a shorthand for adding instead of setting.

* ```cpp
  int Widget.get_pos_x()
  ```
  Returns the X position.

* ```cpp
  int Widget.get_pos_y()
  ```
  Returns the Y position.