# Reference Documentation

## My Favorite Albums

*This document includes a function API reference, intended for developers familiar with R programming who want to maintain or further develop My Favorite Albums. It also includes the dataset column definitions intended for users who want to add their own album ranking data.*

# Function API Reference

Functions used by My Favorite Albums are listed in alphabetical order below:

### **albums\_by\_bands()**

Returns albums by an artist in chronological order.

#### Usage

albums\_by\_bands(band.var)

#### Parameters

| Parameter | Description |
| :---- | :---- |
| band.var | Artist name to retrieve albums for. |

#### Return Value

A data frame with Album, Year, and Rating columns.

#### Example

albums\_by\_bands("Radiohead")

### **band\_album\_comparison\_chart()**

Returns a line graph of year vs. album rating.

#### Usage

band\_album\_comparison\_chart(var.artist1, var.artist2)

#### Parameters

| Parameter | Description |
| :---- | :---- |
| var.artist1 | First artist name to compare. |
| var.artist2 | Second artist name to compare. |

#### Return Value

An interactive Plotly line chart of album ratings by year.

#### Example

band\_album\_comparison\_chart("Radiohead", "Arctic Monkeys")

### **band\_album\_count()**

Returns the number of albums by an artist.

#### Usage

band\_album\_count(band.var)

#### Parameters

| Parameter | Description |
| :---- | :---- |
| band.var | Artist name to count albums for. |

#### Return Value

A formatted string of the number of albums, in the format "Number of Albums Ranked: X".

#### Example

band\_album\_count("The Strokes")

### **band\_mean\_rating()**

Returns the average rating of albums by an artist.

#### Usage

band\_mean\_rating(band.var)

#### Parameters

| Parameter | Description |
| :---- | :---- |
| band.var | Artist name to calculate average album rating for. |

#### Return Value

A formatted string of the average album rating, in the format "Average Rating: X.XX".

#### Example

band\_mean\_rating("Arctic Monkeys")

### **favorite\_bands()**

Returns up to fifteen artists with the highest average ratings who meet the minimum album count.

#### Usage

favorite\_bands(min\_albums.var, live\_ep.var)

#### Parameters

| Parameter | Description |
| :---- | :---- |
| min\_albums.var | Minimum number of albums ranked required for inclusion. |
| live\_ep.var | Option to exclude EPs and live albums. |

#### Return Value

A data frame with Artist, Rating, and NumAlbums columns.

#### Example

favorite\_bands(6, FALSE)

### **missing\_vinyl()**

Returns albums not owned on vinyl that meet the minimum rating, sorted from highest to lowest rating.

#### Usage

missing\_vinyl(missing\_vinyl\_rating.var)

#### Parameters

| Parameter | Description |
| :---- | :---- |
| missing\_vinyl\_rating.var | Minimum album rating required for inclusion. |

#### Return Value

A data frame with Album, Artist, and Rating columns.

#### Example

missing\_vinyl(6)

### **most\_pop\_artist()**

Returns the artist with the most albums in the dataset.

#### Usage

most\_pop\_artist()

#### Return Value

A formatted string containing the artist with the most albums, in the format "Artist with most albums in the database: X".

### **number\_one\_album()**

Returns the number-one ranked album for each year within the specified year range.

#### Usage

number\_one\_album(var.startyear, var.endyear)

#### Parameters

| Parameter | Description |
| :---- | :---- |
| var.startyear | Start year of time range (inclusive). |
| var.endyear | End year of time range (inclusive). |

#### Return Value

A data frame with Year, Album, and Artist columns.

#### Example

number\_one\_album(2006, 2026\)

### **total\_album\_count()**

Returns the total number of albums in the dataset.

#### Usage

total\_album\_count()

#### Return Value

A formatted string containing the total number of albums, in the format "Albums in the database: X".

### **total\_band\_count()**

Returns the total number of artists in the dataset.

#### Usage

total\_band\_count()

#### Return Value

A formatted string containing the total number of artists, in the format "Artists in the database: X".

### **year\_albums()**

Returns the top albums for a year in ranking order.

#### Usage

year\_albums(year.var)

#### Parameters

| Parameter | Description |
| :---- | :---- |
| year.var | Year to get the top albums for. |

#### Return Value

A data frame with Ranking, Album, and Artist columns.

#### Example

year\_albums(2006)

# Dataset Column Definitions

A line in the dataset CSV file follows a specific column definition format. 

An example line is shown below:  
1997,1,OK Computer,Radiohead,10,v,,

| Column | Data type | Description | Example |
| :---- | :---- | :---- | :---- |
| Year | Integer | Release year of the album. | 1997 |
| Ranking | Integer | Numerical ordering of the album by user preference of albums released in a given year, with 1 being the highest. | 1 |
| Album | String | Name of the album. | OK Computer |
| Artist | String | Name of the album’s artist/band. | Radiohead |
| Rating | Integer | Numerical evaluation of the album by user preference from 1 to 10\. | 10 |
| Vinyl | String (“v” or blank) | Whether the user owns the album on vinyl. | v |
| EP | String (“v” or blank) | Whether the release is an EP. |  |
| Live | String (“v” or blank) | Whether the release is a live album. |  |

