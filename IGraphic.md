# IGraphic

`Done=✅ InProgress=⚠️ NotStarted=❌ (obviously done means only that there is working version but it can evolve)`

## window

- [IWindow](https://github.com/P-E-R-R-Y/PERRY/tree/main/project/Interfaces/graphic/window/IWindow.hpp) ✅
- [ICamera](https://github.com/P-E-R-R-Y/PERRY/tree/main/project/Interfaces/graphic/window/ICamera.hpp) ✅

## graphic

### 2D
- [ISprite](https://github.com/P-E-R-R-Y/PERRY/tree/main/project/Interfaces/graphic/graphic/ISprite.hpp) ✅
- [IPolygon](https://github.com/P-E-R-R-Y/PERRY/tree/main/project/Interfaces/graphic/graphic/IPolygon.hpp) ✅
- [IText](https://github.com/P-E-R-R-Y/PERRY/tree/main/project/Interfaces/graphic/graphic/IText.hpp) ❌

### 3D
- [IModel](https://github.com/P-E-R-R-Y/PERRY/tree/main/project/Interfaces/graphic/graphic/IModel.hpp) ✅
```md
obj file are written using 5-6 differents parts:
  - first one is `v` meaning vertices (3D vector that describe position of every points of the object)
  - second is `vn` knowns as vertices normals 
  - third one is `vt` (don't understood)
  - fourth is `g Name` (defining meshes name)
  - fifth one `f` define triangles.
```

## event

- [IEvent](https://github.com/P-E-R-R-Y/PERRY/tree/main/project/Interfaces/graphic/event/IEvent.hpp) ✅
- [IKeyboard](https://github.com/P-E-R-R-Y/PERRY/tree/main/project/Interfaces/graphic/event/IKeyboard.hpp) ✅
- [IMouse](https://github.com/P-E-R-R-Y/PERRY/tree/main/project/Interfaces/graphic/event/IMouse.hpp) ✅