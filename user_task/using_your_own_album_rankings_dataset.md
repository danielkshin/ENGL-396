# Using Your Own Album Rankings Dataset

1. Navigate to the My Favorite Albums project directory folder using Finder (macOS), File Explorer (Windows), or your OS native file explorer.  
2. In the project directory, open the `data` folder.  
3. (Optional) Make a copy of the current `album-rankings.csv` as a backup.  
4. Open `album-rankings.csv` using a spreadsheet editor.  
   * For Google Sheets, in a new spreadsheet, click **File \> Import \> Upload \> Browse**, then select the CSV file and click **Import Data**.  
   * For Microsoft Excel, open the file using Microsoft Excel.  
5. Make changes to the dataset with your personal album rankings data. Refer to [Dataset Column Definitions](/column_def.md).  
6. Save the changes to the same `album-rankings.csv` file in the `data` directory.  
   * If you are making changes using Google Sheets:  
      1. Click **File \> Download \> Comma Separated Values** to download the modified CSV file.  
      2. Rename the file to `album-rankings.csv`.  
      3. Move the file to the `data` directory and replace the existing file if prompted.    
7. If a My Favorite Albums instance is running, close the window.  
8. Run the application. Refer to [Running My Favorite Albums](/user_task/setting_up_my_favorite_albums.md#running-my-favorite-albums). The UI menus and analysis tables/visualizations now reflect your updated dataset.
