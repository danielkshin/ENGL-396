# missing_vinyl()

Returns albums not owned on vinyl that meet the minimum rating, sorted from highest to lowest rating.

**Usage**

`missing_vinyl(missing_vinyl_rating.var)`

**Parameters**

| Parameter | Description |
| :---- | :---- |
| `missing_vinyl_rating.var` | Minimum album rating required for inclusion. |

**Return Value**

A data frame with Album, Artist, and Rating columns.

**Example**

`missing_vinyl(6)`
