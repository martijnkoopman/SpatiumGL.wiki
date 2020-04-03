Welcome to the SpatiumGL wiki!

# Important classes
To render anything you need a **RenderWindow**. A concrete implementation is **GlfwRenderWindow**. This _RenderWindow_ is supported on desktop systems (Windows, Linux, macOS).

A _RenderWindow_ has a **RenderWindowInteractor** that defines how the user can interact with the window. For example, panning, zooming and rotating the view. Concrete implementations are **PivotInteractor** and **PlaneInteractor**. 

A _RenderWindow_ also has a **Camera** which might be an **OrthographicCamera** or **PerspectiveCamera**.

Any object that has a position in 3D space is a **SceneObject**. Any object that also has an extent and can be rendered is a **RenderObject**. A **Renderer** is responsible for rendering a _RenderObject_. There is a _RenderObject_ and _Renderer_ for each type of data. The _RenderWindow_ has a collection of _Renderers_.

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

