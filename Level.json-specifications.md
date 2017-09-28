# File Name
Each level has a file, named `levelX_vX.json` the vX is for version, not currently used yet.

# File Structure
Each file contains one JSON object which is an array of `Segments`
```json
[{
    "wooden_boards": [...],
    "spiders": [...],
    "length": 1000
}, {
    "wooden_boards": [...],
    "spiders": [...],
    "length": 900
}]
```

# Segment Structure
Each `Segment` has an array of `Wooden Board`, an array of `Spider` and a `length`
```json
{
    "wooden_boards": [{
        "height_ratio": 0.2,
        "rope": 0
    }, {
        "height_ratio": 0.45,
        "rope": 1
    }, {
        "height_ratio": 0.75,
        "rope": 0
    }, {
        "height_ratio": 0.9,
        "rope": 2
    }],
    "spiders": [{
        "height_ratio": 0.6,
        "rope": 2
    }],
    "length": 1000
}
```

# Entities
* `Wooden Board` and `Spider` have the same properties, `height_ratio` and `rope`.  
* `height_ratio` is for its relative position in the segment to the `length`. I.E. a `height_ratio` of `0.2` in a segment where `length` is `1000` would place this object at `200`.  
* `rope` is the rope index it's attached to. For `Wooden Board`, it's the left rope that it's spanning.