# RoImGui API

RoImGui contains many functions for creating elements. Some of them create items, others will change styles. Some come in pairs (which must be paired) whereas others can be called anywhere. Not every combination will work which may be down to common sense or may be a bug which can be reported.

***

### Terminology
| Term | Description |
| ---- | ----------- |
| Window | A movable box with a title and ElementFrame |
| ElementFrame | A box which contains Elements and a DrawCursor |
| Element | Any interactable object that can be drawn on a Window |
| DrawCursor | The internal name for managing where to show Elements |
| Flags | A set of boolean values which control the behaviour of an item |
| Call | The calling of a function, ie. `RoImGui:Text("Text")` |

## Window
Windows are the fundamental element in RoImGui. They contain every other element and can be moved and resized. Windows contain three separate items: a title, a menubar and an element frame. The title is at the top and displays the name of the Window. If allowed by the flags, it will also contain a dropdown button on the left and a close button on the right. The menubar is optional and is placed directly under the title. It is only visible if you choose to enable it. It contains menus which are organised in a horizontal row. The ElementFrame contains everything else and fills the rest of the space. Unless in a menu loop, any call under a Window will go to the element frame.

### Begin
| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |
| windowName | string | Yes | The unique name of the window. |
| open | { boolean } | No | A boolean table for controlling whether the window is open or not. |
| flags | WindowFlags | No | Flags which control the window behaviour. |

Returns: void

### End
| Parameter | Type | Required | Description |
| --------- | ---- | -------- | ----------- |

Returns: void