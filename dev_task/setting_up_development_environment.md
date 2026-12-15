# Setting Up Development Environment

## Prerequisites

* If R is not installed on your machine, follow the [R installation instructions](https://cloud.r-project.org/bin/).  
* If RStudio is not installed on your machine, follow the [RStudio installation instructions](https://docs.posit.co/ide/user/download.html).  
* If Git is not installed on your machine, follow the [Git installation instructions](https://git-scm.com/install/). 

## Instructions

1. Open a Terminal window.  
2. In your desired directory, clone the project repository:  
   ```
   git clone https://github.com/UW-Example-Student/MyFavoriteAlbums.git
   ```  
3. Open RStudio and open the project from the cloned directory.  
4. In the console, install required packages:  
   ```r
   install.packages(  
     c("shiny", "dplyr", "ggplot2", "plotly"),  
     repos = "https://cloud.r-project.org"  
   )
   ```  
     
   The console shows a message like `Installing packages into ‘/opt/homebrew/lib/R/4.6/site-library’ (as ‘lib’ is unspecified)`, then proceeds to download and install all packages.

## Next Steps
With the developer environment set up, you can now make changes to the application:
- [Creating a New Analysis Feature](/dev_task/creating_a_new_analysis_feature.md)
- [Modifying an Existing Analysis Feature](/dev_task/modifying_an_existing_analysis_feature.md)
- [Modifying Album Rankings Dataset](/dev_task/modifying_album_rankings_dataset.md)
