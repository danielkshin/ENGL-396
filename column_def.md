
# Dataset Column Definitions

*This document details the dataset column definitions intended for users who want to add their own album ranking data.*

The dataset CSV file follows a specific column definition format like the example line below:  
`1997,1,OK Computer,Radiohead,10,v,,`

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

For album or artist names with a comma, use quotation marks around them like the example line below:  
`2023,15,"Crying, Laughing, Waving, Smiling","Slaughter Beach, Dog",6,,,`
