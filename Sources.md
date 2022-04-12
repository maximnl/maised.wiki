# Files

Menu Sources/Files allows to import raw data (csv, excel and many other formats of data). 
Data is imported into a generic tables with column names similar to Excel ,A , B, C etc. The source name of the file is stored in the Source column. The imported data can be connected to specific #activity or #activities.

Example: Import temperature data KNMI (dutch weather site)

1. download a proper KNMI dataset. 
<img width="662" alt="image" src="https://user-images.githubusercontent.com/33482502/162950965-f8031611-d32d-4c4a-bcde-db84c6c93d94.png">
[KNMI download page](https://www.knmi.nl/nederland-nu/klimatologie/daggegevens)
For this example we download data for de Bilt weather station. Please open it and notice the file begins with the columns description. 

<img width="1245" alt="image" src="https://user-images.githubusercontent.com/33482502/162951355-fbb11eaa-b378-4373-b354-5d8779b32c03.png">
  
We unzip the file and go to MAISED menu source/files, to add a new file. 
<img width="780" alt="image" src="https://user-images.githubusercontent.com/33482502/162951644-608466a9-4672-4f15-a4b8-6cdc28d0d7a9.png">

Open file in Excel to prepare the data. We remove the column descriptions such that the fields row is the first row. 
The data has 40K rows. This cannot be imported yet, so we remove old years of data and the first row is 2020 jan 01. Save a new file with extension xlsx.  
We drag and drop the file into the file name field. Do not worry about the other fields , we will setup them in a second after clicking Add button. 

<img width="985" alt="image" src="https://user-images.githubusercontent.com/33482502/162951882-1f50eac7-7c53-4fce-8f88-b10bae4256bd.png">

Click on Preview button to see the data. Data has 821 rows. 

<img width="1429" alt="image" src="https://user-images.githubusercontent.com/33482502/162973750-887c0b7d-93b4-48d5-9bc8-711a958c67f5.png">

Notice that date field is in the column B. Date data has format YYYYMMDD. We need to set it in the file settings. 
Go back to file and set up date field. 

<img width="1303" alt="image" src="https://user-images.githubusercontent.com/33482502/162974891-a8e843c7-f0db-445e-848e-280392a56455.png">

Field date is set to B (column name), Date format is set to Ymd.
Click on Run Import. 

<img width="559" alt="image" src="https://user-images.githubusercontent.com/33482502/162975256-0637ea6d-f5bf-4bcd-8160-372085cf9caf.png">

The import detected 41 columns and imported 832 records. Notice that records skipped is 0. If data value does not fit formatting, a row would be skipped. 
Now we can go back to file tab and view the imported data, click on [Imported data] button.
<img width="1602" alt="image" src="https://user-images.githubusercontent.com/33482502/162975715-3f072598-9d6b-43bd-b6b3-0e2153665623.png">



 