# favorite_bands()

Returns up to fifteen artists with the highest average ratings who meet the minimum album count.

**Usage**

`favorite_bands(min_albums.var, live_ep.var)`

**Parameters**

| Parameter | Description |
| :---- | :---- |
| `min_albums.var` | Minimum number of albums ranked required for inclusion. |
| `live_ep.var` | Option to exclude EPs and live albums. |

**Return Value**

A data frame with Artist, Rating, and NumAlbums columns.

**Example**

`favorite_bands(6, FALSE)`
