Lump Classes are defined in branch scripts.  
They adapt between raw_bytes & python objects

## Struct
`bsp_tool` uses the built-in [struct](https://docs.python.org/3/library/struct.html) module to read bytes  
every LumpClass has a `_format` attribute, defining a format string for `struct.unpack`  

The `struct` module uses the following strings to identify c struct formats  
A count can be placed before any character in sequence  
e.g. `struct.unpack("2c16s", b"\x01\x02Hello World\0\0\0\0\0") -> (1, 2, "Hello World")`  

| char | C type | python type | size |
| :--: | :----- | :----------- | :--: |
| c | char | `int` | 1 |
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
| s | char[] | `bytes  b"\x01\x02\x03ABC"` | 1 |


## Basic LumpCLasses
The most basic Lump Class maps a single C object to a python object  
```python
class UnsignedShorts(int):
    _format = "H"
```
`bsp_tool.branches.shared` holds a few helpful BasicLumpClasses  
When a `Bsp` is created, it will look for BasicLumpClasses in `branch_script.BASIC_LUMP_CLASSES`
```python
# paraphrased from branches.id_software.quake
from . import shared

class Edge(list):  # LUMP 12
    _format = "2H"  # List[int]

BASIC_LUMP_CLASSES = {"EDGES": Edge, "SURFEDGES": shared.Shorts}
```

> IdTechBsp & D3DBsp (Infinity Ward) do not have lump versions

For ValveBsp / RespawnBsp:
```python
# branches.valve.orange_box
from . import shared

# {"LUMP_NAME": {version: LumpClass}}
BASIC_LUMP_CLASSES = {"DISPLACEMENT_TRIS":         {0: shared.UnsignedShorts},
                      "LEAF_FACES":                {0: shared.UnsignedShorts},
                      "SURFEDGES":                 {0: shared.Ints},
                      "TEXTURE_DATA_STRING_TABLE": {0: shared.UnsignedShorts}}
```


## LumpClasses
Most lump classes are more complex than this, and are made up of multiple structs of the same type  
These are mapped with subclasses of either `base.MappedArray` or `base.Struct`

### MappedArray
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

### Struct  
Here is the most complex `base.Struct` LumpClass in bsp_tool:
```python
# bsp_tool/branches/id_software/quake3.py
from .. import base

class Face(base.Struct):  # LUMP 13
    texture: int                          # index into Texture lump
    effect: int                           # index into Effect lump; -1 for no effect
    type: int                             # polygon, patch, mesh, billboard (env_sprite)
    first_vertex: int                     # index into Vertex lump
    num_vertices: int                     # number of Vertices after first_vertex in this face
    first_mesh_vertex: int                # index into MeshVertex lump
    num_mesh_vertices: int                # number of MeshVertices after first_mesh_vertex in this face
    # lightmap.index: int                 # which lightmap texture to use
    # lightmap.top_left: List[int]        # approximate top-left corner of visible lightmap segment
    # lightmap.size: List[int]            # size of visible lightmap segment
    # lightmap.origin: List[float]        # world space lightmap origin
    # lightmap.vector: List[List[float]]  # lightmap texture projection vectors
    normal: List[float]                   # surface normal
    size: List[float]                     # texture patch dimensions

    __slots__ = ["texture", "effect", "type", "first_vertex", "num_vertices",
                 "first_mesh_vertex", "num_mesh_vertices", "lightmap", "normal", "size"]

    _format = "12i12f2i"

    _arrays = {"lightmap": {"index": None, "top_left": [*"xy"], "size": ["width", "height"],
                            "origin": [*"xyz"], "vector": {"s": [*"xyz"], "t": [*"xyz"]}},
               "normal": [*"xyz"], "size": ["width", "height"]}
```
As you can see, this definition is far more complex, so let's break it down

#### Type Hints  
At the top, we have a block of type hints  
These are entirely optional, but make it much easier to decipher the `_format` string  
Light documentation for each attribute is also given here by the comments  

Note the type hints for the lightmap are commented out, but still present  
Python doesn't allow for writing type hints that point into an object, only top level hints  

#### `__slots__`
`base.Struct` uses `__slots__` to define top level attributes  
A more basic `base.Struct` subclass could use `__slots__` like the `_mapping` attribute of a `base.MappedArray`

#### `_format`
As with `base.MappedArray`, the `_format` attribute holds a format string for the Python `struct` module

#### `_arrays`
The `_arrays` attribute is what really separates a `Struct` from a `MappedArray`  

When a new `base.Struct` is created, a tuple is assembled from `_format`, and is sorted out into `__slots__`
if an attribute in `__slots__` has a corresponding entry in `_arrays`, a `MappedArray` is created from the "sub-mapping"

Sub-mappings come in four varieties:
 1. Integer  
    `{"attr": 2}` gives 2 entries from the tuple to attr as a list
 2. List
    `{"attr": [*"xy"]}` or `{"attr": ["x", "y"]}` creates `attr.x` & `attr.y`
 3. Dict
    `{"attr": {"a": 2, "b": 2}}` goes a layer deeper, creating another mapping inside itself

To explain the fourth kind of sub-mapping, let's take a closer look at `quake3.Face._arrays["lightmap"]`:  
```python
"lightmap": {"index": None,                             # int                # which lightmap texture to use
             "top_left": [*"xy"],                       # List[int]          # approximate top-left corner of visible lightmap segment
             "size": ["width", "height"],               # List[int]          # size of visible lightmap segment
             "origin": [*"xyz"],                        # List[float]        # world space lightmap origin
             "vector": {"s": [*"xyz"], "t": [*"xyz"]}}  # List[List[float]]  # lightmap texture projection vectors
```

`"index": None`  
Since `_arrays["lightmap"]` is a dict, there is no way with the 3 kinds of mapping to give only one value to `lightmap.index`  
(`"index": 1` would create a list, so the value would end up stored at `lightmap.index[0]`, which isn't intuitive)  
By mapping "index" to `None`, `base.MappedArray.__init__` acts as if `lightmap.index` has no deeper mapping,  
and hands it a single value from the tuple  

This fourth way of mapping allows for creating mappings where an attribute like `lightmap.index` as exist on the same layer as more complex mappings  


## Special LumpClasses (TODO)

### GameLumps (TODO)


## Closing Notes
While these mappings can be very complex, we hope you can see how useful the systems behind them are  
These base classes are designed to keep the amount of code needed to define a LumpClass to a minimum  
(a C implementation would easily take up as much space as the type hints!)

However, these LumpClasses also serve as documentation!
If you believe you have a new solution to mapping LumpClasses that is more intuitive, don't hestitate to point it out in a GitHub Issue!