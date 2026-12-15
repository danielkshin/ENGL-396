# Conceptual Overview for End Users

*This document is intended for My Favorite Albums users with little to no technical experience. It introduces the application’s key concepts, supported analyses, and user interfaces to help users understand its capabilities.*

## What is My Favorite Albums?

My Favorite Albums is a web application that helps you analyze and visualize your personal rankings and ratings of your favorite albums. My Favorite Albums supports a wide range of analyses, like the annual top albums for a specific time period, individual artist data, favorite artists by rating, and much more. My Favorite Albums helps you visualize and compare two different artists by displaying a graph of their albums and ratings by year. My Favorite Albums includes dropdown menus, a range selector, and an interactive graph that let you adjust your analysis parameters.

## Software Limitations

Although the application supports useful and helpful analyses and visualizations, there is one key limitation to the application. The application does not support making changes to the dataset directly from the web interface. Rather, to add or update your personal rankings album data, you need to manually make changes to the internal CSV file, a text file that stores the data. Therefore, to use the web application with your personal data, you must run it locally on your machine.

## Key Concepts

### CSV File

A CSV file is a simple, plain-text document that stores a table of data (like a spreadsheet) using commas to separate each piece of information. My Favorite Albums uses a single CSV file, namely `album-rankings.csv`, to store the entire album rankings dataset that the web application uses to show analyses and visualizations. To add or update your personal album rankings data, you must make changes to this file.

### Rating vs. Ranking

An album’s rating and ranking are both used in various analyses, so it is important to understand the difference between them.

* A rating is your personal numerical score of an album from 1 to 10\.  
* A ranking is your personal ordering of albums (with the same release year) relative to each other, with 1 being the highest.

### Menu Row

![](assets/user_concept/menu_row.png ':class=img-border')

Below the main heading, the application has a menu row with tabs that allow you to navigate to a specific analysis you want to use.

## How Does My Favorite Albums Work?

My Favorite Albums uses your album rankings stored in the CSV file to generate summaries, analyses, and visualizations. After updating the CSV file and starting the application locally, you can navigate between the analysis tabs to explore your data. Each tab displays a different perspective on your album collection.

## What Analyses Does My Favorite Albums Support?

My Favorite Albums supports a wide range of analyses categorized by its tabs, as shown in the [Menu Row](#menu-row). These tabs can be categorized into Summary, Album Analyses, Artist Analyses, and Collection Analyses.

### Summary

#### Home

![](assets/user_concept/home.png ':class=img-border')

This is a general summary, which displays the total albums, total artists, and the artist with the most albums in the dataset.

### Album Analyses

#### Number One Albums

![](assets/user_concept/number_one_albums.png ':class=img-border')

This analysis lets you choose a time period with the range selector interface and displays a table of the number-one ranked album per year, along with the release year, album name, and artist.

#### Top Albums by Year

![](assets/user_concept/top_albums_by_year.png ':class=img-border')

This analysis lets you choose a year from the dropdown menu and displays a table of the selected year’s albums ordered from highest-ranked to lowest-ranked, along with the ranking number, album name, and artist.

### Artist Analyses

#### Artists' Albums

![](assets/user_concept/artists_albums.png ':class=img-border')

This analysis lets you choose an artist from the dropdown menu and displays a table of the selected artist’s albums ordered by their release year chronologically, along with the album name, release year, and rating number. It also displays the number of albums by the artist and the average rating of their albums.

#### Favorite Artists

![](assets/user_concept/favorite_artists.png ':class=img-border')

This analysis displays a table of artists (up to 15\) with the highest average rating across all their albums, along with the artist name, average rating, and number of albums. It lets you choose the minimum threshold for the number of albums from the dropdown menu and an option to exclude EPs and live albums from being counted in the average rating.

#### Artist Comparison

![](assets/user_concept/artist_comparison.png ':class=img-border') 
 
This visual analysis lets you choose two artists from the dropdown menus and displays a line graph showing album rating vs. year with the two artists’ album data plotted. The interactive graph supports actions like hovering for more details, zooming in, and hiding an artist from the graph.

### Collection Analyses

#### Vinyl

![](assets/user_concept/vinyl.png ':class=img-border')

This analysis displays a table of the albums not owned on vinyl, ordered by their rating (from high to low), along with the album name, artist name, and rating number. It lets you choose the minimum threshold for album rating to filter the table, from at least 7 to only 10 ratings, from the dropdown menu.
