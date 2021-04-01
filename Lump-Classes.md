Lump Classes are defined in branch scripts.  
They adapt between raw_bytes & python objects

## Struct
`bsp_tool` uses the built-in [struct](https://docs.python.org/3/library/struct.html) module to read bytes  
every LumpClass has a `_format` attribute, defining a format string for `struct.unpack`  

`struct` uses the following selection of characters (and others) to identify a c struct  
numbers can be placed before any char to act as a count of a given type  
e.g. `struct.unpack("12s", b"Hello World\0") -> ("Hello World",)`  

| char | C type | python type | size |
| :--: | :----- | :----------- | :--: |
| c | char | `List[bytes]  [b"\x00", b"\x01"]` | 1 |
| b | signed char | `int` | 1 |
| B | unsigned char | `int` | 1 |
| ? | _Bool | `bool` | 1 |
| h | short | `int` | 2 |
| H | unsigned short | `int` | 2 |
| i | int | `int` | 4 |
| I | unsigned int | `int` | 4 |
| l | long | `int` | 4 |
| L | unsigned long | `int` | 4 |
| q | long long | `int` | 8 |
| Q | unsigned long long | `int` | 8 |
| e | float16 / half float | `float` | 2 |
| f | float | `float` | 4 |
| d | double | `float` | 8 |
| s | char[] | `bytes  b"\x00\x01"` | 1 |

## Examples
The most basic Lump Class maps a single C object to a python object  
```python
class Index(int):
    """C short int -> Python int"""
    _format = "H"  # unsigned short
```
These map the only entry in the tuple `struct.unpack` returns to the classes base type (in this case: `int`).  

The next simplest Lump Class are `bsp_tool.branches.base.MappedArray` subclasses:
```python
# bsp_tool/branches/developer/branch_script.py
from .. import base


class Vertex(base.MappedArray):
    x: float  # python type hints
    y: float
    z: float
    _format = "3f"  # 3 * "f" == C float[3]
    _mapping = [*"xyz"]  # * unpacks lists (*"xyz" == ["x", "y", "z"])
```
`MappedArray` takes the tuple from `struct.unpack(MappedArray._format, raw_lump_bytes)` and maps each entry to a name in `_mapping`
it also has a method named `.flat()`, which returns it's contents to `tuple` form for writing  

The `base.Struct` class is similar, but more advanced:  
```python
# bsp_tool/branches/id_software/quake3.py
from .. import base

class Face(base.Struct):  # LUMP 13
    texture: int  # index into Texture lump
    effect: int  # index into Effect lump; -1 for no effect
    type: int  # polygon, patch, mesh, billboard (env_sprite)
    first_vertex: int  # index into Vertex lump
    num_vertices: int  # number of Vertices after first_vertex in this face
    first_mesh_vertex: int  # index into MeshVertex lump
    num_mesh_vertices: int  # number of MeshVertices after first_mesh_vertex in this face
    # lightmap.index: int  # which of the 3 lightmap textures to use
    # lightmap.top_left: List[int]  # approximate top-left corner of visible lightmap segment
    # lightmap.size: List[int]  # size of visible lightmap segment
    # lightmap.origin: List[float]  # world space lightmap origin
    # lightmap.vector: List[List[float]]  # lightmap texture projection vectors
    normal: List[float]
    size: List[float]  # texture patch dimensions
    __slots__ = ["texture", "effect", "type", "first_vertex", "num_vertices",
                 "first_mesh_vertex", "num_mesh_vertices", "lightmap", "normal", "size"]
    _format = "12i12f2i"
    _arrays = {"lightmap": {"index": None, "top_left": [*"xy"], "size": ["width", "height"],
                            "origin": [*"xyz"], "vector": {"s": [*"xyz"], "t": [*"xyz"]}},
               "normal": [*"xyz"], "size": ["width", "height"]}
```
As you can see, this definition is far more complex  
`base.Struct` uses `__slots__` to define top level  attributes  
A more basic `base.Struct` subclass could use `__slots__` like the `_mapping` attribute of a `base.MappedArray`
New here is the `_arrays` attribute.  This attribute maps attributes named in `__slots__` to `base.MappedArray` children

Let's take a closer look at the `"lightmap"` attribute in `_arrays`:  
```python
{
 "lightmap": {"index": None,
              "top_left": [*"xy"],
              "size": ["width", "height"],
              "origin": [*"xyz"],
              "vector": {"s": [*"xyz"], "t": [*"xyz"]}
              }
}
```

> `lightmap.index: int  # which of the 3 lightmap textures to use`  

First, the most obscure edge case.  Since lightmap has multiple entries with their own complex mappings, it uses a dict mapping.
However `Face.lightmap.index` has not children, being an integer, so `{"index": None}` tells `MappedArray.__init__()` to only collect one value and assign it to `Face.lightmap.index`, rather than creating another `MappedArray`

> `lightmap.top_left: List[int]  # approximate top-left corner of visible lightmap segment`  
> `lightmap.size: List[int]  # size of visible lightmap segment`  
> `lightmap.origin: List[float]  # world space lightmap origin`  

`top_left`, `size` & `origin` are fairly simple `MappedArray` subclasses, mapping a series of ints / floats to names

```python
top_left -> top_left.x, top_left.y
size -> size.width, size.height
origin -> origin.x, origin.y, origin.z
``` 
> `lightmap.vector: List[List[float]]  # lightmap texture projection vectors`  

And finally, `Face.lightmap.vector` has another dictionary, indicating many nested `MappedArray`  
Creating `Face.lightmap.vector.s` & `Face.lightmap.vector.t`, each mapping 3 floats to `*"xyz"`  

It's worth noting that since type hints can't be directly given for nested attributes, these hints are given as comments  

These base classes are designed to keeping the amount of code needed to define a well abstracted object to a minimum
If you think you have a more elegant solution / improvement, be sure to open an issue or pull request.