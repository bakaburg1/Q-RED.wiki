The first step is to install R (https://cloud.r-project.org/) and RStudio (https://www.rstudio.com/products/rstudio/download/).

The second step is to insert the information about your reports in the spreadsheet "Report_data.xlsx", located in the folder.
Each row of the spreadsheet refer to a report; you have to fill out:
  - The month and year of the report;
  - The report type;
  - The surveyed place/ward/department etc;
  - A report unique identifier code (better to use an actual ID code from the reports if they have one, to facilitate retrieval).  
Then there are the Comments columns:
  - Notes or reminds about the report (like something that it is better to check out);
  - Problems in how the report was written (like wrong dates or wrong legislation references);
  - Non-conformities reported in the survey.
However, it is not mandatory to use these types of comments; you can use these 3 columns how do you prefer, changing their names (more on this later). Keep in mind though that every column is associated with a color in the report and you cannot choose them (for now).  

In the folder you will two version of Report_Data, with some example data in two languages. To activate the file for the app you need to remove the suffix _it or _en, from the file of the language you want to use.

Finally you need to activate the file "Labels.xlsx", again by removing the language suffix. This file allows you to customize all text in the app, in order to adapt it to your project.  
Note that the first 8 rows are described as "Column labels"; these columns have to be consistent with the column names in the Report_Data file, otherwise the app will break. For example if you want to change the comment field Notes in e.g. "Payed" in Labels, you need also to change the name of the relative column in the Report_Data file.  
IMPORTANT: NEVER EDIT THE FIRST COLUMN, OTHERWISE THE APP WILL BREAK!

Now you can run the app by opening Q-RED. Take in account the at the first opening it will take a while to load, since the app is installing all the R package it needs (an internet connection is require).

So, summing up:
1. Install R and RStudio.
2. Choose your language and activate Report and Labels files by removing the final part of the names.
3. Add your data to the Report file.
4. Personalize your app by editing the Labels file (keep in mind that the column labels have to match with those in the Report file).
5. Open QRed.

To close the app you need to close RStudio, closing the browser window is not enough.