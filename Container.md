A `Container` contains pointers to other widgets (`children`) and reciprocates `Widget` methods upon them. It adds it's own position values to that of it's `children`.

##Descendants :
* [CursorMenu]()

##Constructors :
```cpp
Container::Container(int set_pos_x, int set_pos_y)
```
Creates a container at the specified position. 

```cpp
Container::Container(int set_pos_x, int set_pos_y, std::vector<Widget*>* set_children) : Widget(set_pos_x, set_pos_y)
```
Creates a container at the specified position with the given children.

##Methods :

* [Widget]() methods are reciprocated upon it's children.

* ```cpp
  std::vector<Widget*>* get_children()
  ```
  Returns the vector of it's children.

* ```cpp
  void add_child(Widget* new_child)
  ```
  Add a child.

* ```cpp
  void add_children(std::vector<Widget*>* new_children);
  ```
  Add children from a vector.

##Destructor :

```cpp
~Container()
```
Frees the container and all of it's children.