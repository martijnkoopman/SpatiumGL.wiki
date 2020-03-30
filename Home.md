Welcome to the SpatiumGL wiki!

# Important classes
To render anything you need a **RenderWindow**. A concrete implementation is **GlfwRenderWindow**. This _RenderWindow_ supports only desktop systems (Windows, Linux, macOS), but in the future there may be other _RenderWindows_ for mobile and web.

A _RenderWindow_ has a **RenderWindowInteractor** that defines how the user can interact with the window. For example, panning, zooming, rotating, etc. Concrete implementations are **PivotInteractor** and **PlaneInteractor**. 

A _RenderWindow_ also has a **Camera** which might be an **OrthographicCamera** or **PerspectiveCamera**.

Any object that has a position in 3D space is a **SceneObject**. Any object that also has an extent and can be rendered is a **RenderObject**. There's a _RenderObject_ for each type of data. A _Renderer_ is responsible for rendering a _RenderObject_. There is also a _Renderer_ for each type of data. The _RenderWindow_ has a collection of _Renderers_.

| Dataset | Reader | Writer | RenderObject | Renderer |
| ------- | ------ | ------ | ------------ | -------- |
| PointCloud | LasReader | LasWriter | PointCloudObject | PointCloudRenderer |
| Mesh | ObjReader | - | MeshObject | MeshRenderer |

## Example
TODO: Insert code
```
1. Create GlfwRenderWindow
2. Read OBJ-file as Mesh
3. Create MeshObject
4. Create MeshRenderer
5. Set RenderWindowInteractor
6. Show RenderWindow
```

