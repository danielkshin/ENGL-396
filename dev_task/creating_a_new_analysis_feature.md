# Creating a New Analysis Feature

In this tutorial, you will create a new analysis called “Average Album Ratings by Year” with a table and graph visualization of average album ratings by release year and caption text with the highest-rated year and its average rating. The implementation of this feature follows the existing architecture with analysis helper functions in a separate file, UI in `app_ui.R`, and outputs in `app_server.R`.

![](../assets/dev_task/creating_new_analysis.png ':class=img-border')

1. With the project open in RStudio, create a `ratings_by_year.R` file alongside the other analysis helper function files.  
2. Calculate the average album rating for each year once in a helper function so the chart, table, and caption use the same calculation. Add the code below to `ratings_by_year.R`:  
   ```r
   # Find the average album rating for each year  
   average_year_ratings <- function(){  
     # Rating ~ Year summarizes Rating separately for each Year  
     # aggregate() applies mean() to each group and omits missing values  
     year_ratings <- aggregate(Rating ~ Year, album_data, mean)  
   }  
   ```
     
3. Create the visualization using ggplot by adding the code below to `ratings_by_year.R`:  
   ```r
   # Graph the average ratings by year  
   year_ratings_chart <- function(){  
     year_ratings <- average_year_ratings()  
     
     # Add a line, points, axis labels, and a title to the empty plot  
     # aes() maps Year to the horizontal axis and Rating to the vertical axis  
     p1 <- ggplot() +  
       geom_line(data = year_ratings, aes(x = Year, y = Rating)) +  
       geom_point(data = year_ratings, aes(x = Year, y = Rating)) +  
       xlab("Year") +  
       ylab("Average Rating") +  
       labs(title = "Average Album Ratings by Year")  
     
     # Convert to an interactive chart and hide the toolbar  
     ggplotly(p1)  %>% config(displayModeBar = FALSE)  
   }
   ```  
     
4. Create the caption text by adding the code below to `ratings_by_year.R`:  
   ```r
   # Describe the highest-rated year (Use the earliest year if tied)  
   highest_rated_year <- function(){  
     year_ratings <- average_year_ratings()  
     # which.max() finds the highest rating  
     # The blank after the comma keeps every column in the selected row  
     best_year <- year_ratings[which.max(year_ratings$Rating), ]  
     
     # Join the best year values and show the average with two decimals  
     print(paste0("Highest-rated year: ", best_year$Year,  
                  ", Average rating: ", format(round(best_year$Rating, 2), nsmall = 2)))  
   }
   ```  
     
5. Load the new helper file so its functions are available when the application runs. Add the code below in `app.R` alongside the existing `source()` calls, before the `shinyApp()` line: 
   ```r
   # Load the yearly summary, chart, and text helper functions  
   source("ratings_by_year.R")
   ```  
     
6. Add output placeholders to the UI to define where the chart, caption, and table will appear. Add the code below in `app_ui.R` inside `tabsetPanel()` alongside the existing `tabPanel()` calls:  
   ```r
           tabPanel("Ratings by Year",  
                    htmlOutput("textYearRatings"),  
                    plotlyOutput("year_ratings_plot"),  
                    textOutput("highest_year"),  
                    tableOutput("year_ratings_table")),
   ```
    The order of the `tabPanel()` calls determines the order of the tabs in the menu row.  
     
7. Connect each UI placeholder to a server output. Matching output names allows each result to appear in the correct location. Add the code below in `app_server.R` inside `server()` alongside the existing `output$` assignments:  
   ```r
     # Match each output name to its component in app_ui.R  
     # Heading  
     output$textYearRatings <- renderUI({  
       HTML("<h2>Average Album Ratings by Year</h2><br>")  
     })  
     
     # Display the interactive graph visualization  
     output$year_ratings_plot <- renderPlotly({  
       return(year_ratings_chart())  
     })  
     
     # Display the highest-rated year caption  
     output$highest_year <- renderText({  
       return(highest_rated_year())  
     })  
     
     # Display yearly averages table, rounded to two decimal places  
     output$year_ratings_table <- renderTable({  
       return(average_year_ratings())  
     }, digits = 2)
   ```
    You can group the `output$` assignments by tab and label each group with `# [N-th] tab - [Tab name]`.
     
8. Save all changes and file creation, and run the application in `app.R`. The “Ratings by Year” tab appears with the graph, caption, and table.
