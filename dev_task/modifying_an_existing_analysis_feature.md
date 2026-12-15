# Modifying an Existing Analysis Feature

In this tutorial, you will modify the existing “Top Albums by Year” analysis by adding a minimum album rating dropdown option.

![](../assets/dev_task/modifying_existing_analysis.png ':class=img-border')

1. With the project open in RStudio, add a minimum rating parameter so the helper function can filter albums by both year and rating. Modify the helper function in `albums_by_year.R`, replacing the existing `year_albums` with:  
   ```r
   # List albums for a year that meet the minimum rating, in ranking order  
   year_albums <- function(year.var, min_rating.var = 0){  
     # Sort by ranking and filter by year and minimum rating  
     year_list <- select(  
       filter(album_data[order(album_data$Ranking),],  
              Year == year.var, Rating >= as.numeric(min_rating.var)),  
       Ranking, Album, Artist, Rating)  
   }  
   ```
     
2. To let users choose a minimum rating, replace the existing “Top Albums by Year” tab in `app_ui.R` with the code below.
   ```r
        tabPanel("Top Albums by Year",  
                 htmlOutput("textTopAlbums"),  
                 selectInput("year", "Choose a year:", all_years),  
                 # Let the user choose a minimum album rating  
                 selectInput("year_min_rating", "Minimum rating:",  
                             c("Any rating" = 0, "7 and higher" = 7,  
                             "8 and higher" = 8, "9 and higher" = 9,  
                             "Only 10 ratings" = 10)),  
                 actionButton("action_button2", label = "Submit"),  
                 htmlOutput("textBreak"),  
                 tableOutput("year_table")),
   ```  
     
3. Connect the new dropdown menu to the helper in `app_server.R` so the minimum rating determines which albums appear by replacing the existing `observeEvent(input$action_button2, …)` with:  
   ```r
     observeEvent(input$action_button2,{  
       # Pass both dropdown selections to the analysis helper  
       output$year_table <- renderTable({  
         return(year_albums(input$year, input$year_min_rating))  
       })  
     })
   ```  
     
4. Open `app.R` and run the application. The “Top Albums by Year” tab appears with the new minimum album rating dropdown option.
