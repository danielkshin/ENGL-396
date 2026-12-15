# Setting Up My Favorite Albums

## Prerequisites

* If R is not installed on your machine, follow these instructions to install R:  
  * macOS: Download the .pkg installer from [R for macOS](https://cloud.r-project.org/bin/macosx/), then open it and follow the prompts.   
  * Windows: Download the .exe installer from [R for Windows](https://cran.r-project.org/bin/windows/base/), then run it with the default options.  
  * Linux: Follow specific distro instructions from [R for Linux](https://cran.r-project.org/bin/linux/).  
* If RStudio is not installed on your machine, follow the [RStudio installation instructions](https://docs.posit.co/ide/user/download.html).  
* If Git is not installed on your machine, follow the [Git installation instructions](https://git-scm.com/install/). 

## Installing My Favorite Albums

1. Open RStudio.  
2. In the menu bar, click the **New Project Wizard** icon ![](../assets/user_task/new_project_wizard.png).  
3. Click the **Version Control** option, then click the **Git** option.  
4. In the **Repository URL** input box, enter `https://github.com/UW-Example-Student/MyFavoriteAlbums/`.
   ![](../assets/user_task/step_4.png)    
5. In the **Project directory name** input box, enter a directory name of your choice, or leave it as `MyFavoriteAlbums`.  
6. (Optional) In the **Create project as subdirectory of** input box, click **Browse** to select the root directory where the project directory will be created.  
7. Click **Create Project**. RStudio creates the My Favorite Albums project directory and opens it.  
8. In the **Console** section, run this command to install required packages: 
   ```r
   install.packages(  
     c("shiny", "dplyr", "ggplot2", "plotly"),  
     repos = "https://cloud.r-project.org"  
   )
   ```
   The console shows a message like `Installing packages into ‘/opt/homebrew/lib/R/4.6/site-library’ (as ‘lib’ is unspecified)`, then proceeds to download and install all packages.

## Running My Favorite Albums

1. If the My Favorite Albums project directory is not open in RStudio:  
   1. Open RStudio.  
   2. Click **File \> Open Project**, then navigate to and open the project directory at `MyFavoriteAlbums` or the directory name that you chose previously.  
2. Click `app.R` in the **Files** tab to open the file in the editor.  
3. Click **Run App** in the top right corner of the editor. RStudio creates a window for the My Favorite Albums application.
