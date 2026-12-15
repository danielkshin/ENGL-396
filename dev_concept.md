# Conceptual Overview for Developers

*This document is intended for developers familiar with R programming who want to maintain or further develop My Favorite Albums. It provides an overview of the application’s architecture, dependencies, data processing, and visualization components.*

## What is My Favorite Albums?

My Favorite Albums is an R Shiny application that helps users analyze and visualize their personal rankings and ratings of their favorite albums. My Favorite Albums supports a wide range of analyses through filtering, sorting, and data selection, like the annual top albums for a specific time period, individual artist data, favorite artists by rating, and much more. My Favorite Albums helps you visualize and compare two different artists by using external libraries to display a graph of their albums and ratings by year. My Favorite Albums uses Shiny’s native dropdown menus, buttons, and range selector that let users adjust their analysis parameters.

## Software Limitations

The application acts as a read-only dashboard for the various analyses that it supports. The software does not support making changes to the dataset directly from the web interface. Rather, the software pulls from an internal CSV file that stores a user’s album ranking data.

## Dependencies

My Favorite Albums utilizes several external dependencies to support its features.

* [shiny](https://shiny.posit.co/) is an interactive web interface library that supports the application’s frontend with text, dropdowns, buttons, and a range selector  
* [dplyr](https://dplyr.tidyverse.org/) is a library for data manipulation and wrangling, which allows filtering, sorting, and summarizing album ranking data  
* [ggplot2](https://ggplot2.tidyverse.org/) is a library for producing visualizations of data, which builds the artist comparison chart  
* [plotly](https://plotly.com/) is a library for making interactive web graphics, which makes the artist comparison chart interactive

## Key Concepts

### CSV File

My Favorite Albums uses a single CSV file, namely `album-rankings.csv`, to store the entire album rankings dataset that the web application uses to show analyses and visualizations. The CSV loads at startup into a shared `album_data` variable, and analysis helper functions access the data frame directly. Therefore, after making changes to the CSV, you need to restart the R application for it to reflect the updated dataset.

### Rating vs. Ranking

An album’s rating and ranking are both used in various analyses, so it is important to understand the difference between them.

* A rating is the user’s numerical evaluation of an album from 1 to 10\.  
* A ranking represents the user’s ordering of albums (with the same release year) relative to each other, with 1 being the highest.

### Shiny Reactivity

The application is created so that UI inputs trigger server calculations that the UI uses to display to the user. UI components like the range selector and the artist comparison update immediately, while other analyses initially require the user to click the **Submit** button.

## Application Architecture

![](assets/dev_concept/architecture.png ':class=img-border')

The application separates UI, server-side interactions, and data analysis functions into separate R files. This separation allows you to modify an analysis function without directly changing the UI, and new features can be integrated by connecting the appropriate UI controls to server logic and helper functions.

* `app.R` \- Main application that loads libraries and sources R files  
* `app_ui.R` \- Loads data and defines the analysis tabs and controls  
* `app_server.R` \- Connects user inputs, helper functions, and interface outputs  
* `data/album-rankings.csv` \- Stores the user’s album rankings data  
* Data analysis helper functions  
  * `home.R` \- Calculates the total albums, total artists, and the artist with the most albums in the dataset  
  * `number_one_albums.R` \- Retrieves the number-one ranked album within a selected year range  
  * `albums_by_year.R` \- Retrieves a selected year’s albums, ordered by their ranking  
  * `albums_by_band.R` \- Retrieves a selected artist’s albums, ordered by their release year, and calculates album count and average rating  
  * `fav_bands.R` \- Retrieves up to 15 artists with the highest average ratings, with minimum album count and optional exclusion of EPs and live albums  
  * `compare_bands.R` \- Processes two artists’ album data and builds an interactive chart comparing their ratings over time  
  * `vinyl.R` \- Retrieves albums exceeding a selected minimum rating that are not owned on vinyl

The application uses R Shiny, with `app.R` as the main application file. `app_ui.R` loads the CSV into shared variables and defines the interface, while `app_server.R` connects user inputs to analysis helper functions. These functions filter and summarize the shared data into tables, statistics, and charts, using dplyr. For `compare_bands`, ggplot2 builds the comparison chart and plotly adds the interactivity.

## Data Flow

![](assets/dev_concept/data_flow.png ':class=img-border')  

At the application start, it loads the `album-rankings.csv` file into a shared `album_data` variable. When a user adjusts a control or clicks **Submit**, the Shiny server calls the relevant analysis helper function to filter, sort, or summarize the data using dplyr. Shiny displays the results as tables, summary statistics, or an artist comparison graph built with ggplot2 and made interactive with plotly.