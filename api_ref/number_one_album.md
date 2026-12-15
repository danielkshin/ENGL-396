# number_one_album()

Returns the number-one ranked album for each year within the specified year range.

**Usage**

`number_one_album(var.startyear, var.endyear)`

**Parameters**

| Parameter | Description |
| :---- | :---- |
| `var.startyear` | Start year of time range (inclusive). |
| `var.endyear` | End year of time range (inclusive). |

**Return Value**

A data frame with Year, Album, and Artist columns.

**Example**

`number_one_album(2006, 2026)`
