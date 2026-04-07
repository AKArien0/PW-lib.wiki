A `Container` contains to other widgets (`children`). They are placed in a local space, where their coordinates are relative to the container.

## Descendants :
* [CursorMenu](https://github.com/AKArien0/PW-lib/wiki/CursorMenu)

## Constructors :
```cpp
Container::Container(int set_pos_x, int set_pos_y)
```
Creates a container at the specified position. 

```cpp
Container::Container(int set_pos_x, int set_pos_y, std::vector<Widget*>* set_children) : Widget(set_pos_x, set_pos_y)
```
Creates a container at the specified position with the given children.

## Methods :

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

## Destructor :

```cpp
~Container()
```
Frees the container and all of it's children.