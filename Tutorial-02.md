## Intro

Here is a tutorial outlining a work that details the different stages from data import to interpolation definition and its application. 
 
Data come from the following article. 
Terrigenous input off northern South America driven by changes in Amazonian climate and the North Brazil Current retroflection during the last 250 ka.  
Clim. Past, 10, 843–862, 2014  
www.clim-past.net/10/843/2014/  
doi:10.5194/cp-10-843-2014

 -- _Prepared by Aline Govin (LSCE)_

### Work in progress...

## Data Import

Import Cibicides data (d180 and d13C) from the `tutorial_02/GeoB3938-1_Data.xlsx` file in the sheetname `3938-1 data`. 
<img width="679" height="685" alt="image" src="https://github.com/user-attachments/assets/b76c08a5-5a8c-47ba-a2b7-24d34919b051" />

Copy with a Ctrl+C (use down arrow to select all rows). Note that we use the X,Y1,Y2 format. 
Open the Import data window from PyAnalySeries and paste the data. Then push 'Import series'.  
<img width="820" height="655" alt="image" src="https://github.com/user-attachments/assets/4c0d881f-56f5-4027-a475-6951b61dc33a" />

Do the the same with the XRF data.  
<img width="588" height="628" alt="image" src="https://github.com/user-attachments/assets/d1997136-f4d6-4513-b2a5-c13db6c0921b" />

<img width="820" height="655" alt="image" src="https://github.com/user-attachments/assets/d8e1262c-a99a-4809-9058-7e784dc8ff97" />

### Visual checkings

At this stage, you should have a worksheet (WS) as following :  
<img alt="image" src="https://github.com/user-attachments/assets/2acdbb6e-56c0-4cd7-a294-02203e540dba" />

Rename the worksheet with the name `WS_GeoB3938.xlsx`.

You can plot individually the different series. You may also find convinient to plot them stacked, use 'Edit / Display Stacked'.
Note that there is a limit of 8 series in the same window.  
<img width="1143" height="1065" alt="image" src="https://github.com/user-attachments/assets/0169cf2d-c0e4-418c-8346-d11219cb0a44" />

Import data from `tutorial_02/MD95-2042_Ref_Data.xlsx` as `WS_MD2042.xlsx` and `tutorial_02/LR04_Ref_Data.xlsx` as `WS_LR04.xslx`.

Click on `Y axis inverted` for d18O quantities.

You should now have PyAnalySeries as follows:
<img src="https://github.com/user-attachments/assets/a38c9bf3-8e7c-45a2-99de-506a59441695" />








## Define the Interpolation

### Import pointers

Import pointers (14c dates) from the `tutorial_02/GeoB3938-1_Data.xlsx` file in the sheetname `Dating Data`.  
<img width="312" height="515" alt="image" src="https://github.com/user-attachments/assets/9cd86835-5ee9-4164-961e-e7f2a465ab59" />

From the 'Import data' window of PyAnalySeries, import as pointers.  
<img width="820" height="655" alt="image" src="https://github.com/user-attachments/assets/ff356c25-0840-4602-9668-275cf520049e" />

Rename the Interpolation as '14C dates' and display the pointers imported.  
<img width="820" height="604" alt="image" src="https://github.com/user-attachments/assets/6338bc96-720d-46a1-a995-f0c39d948956" />


### Complete by adding more pointers



As answer, you can import all pointers from the `tutorial_02/GeoB3938-1_Data.xlsx` file in the sheetname `Dating Data` and compare to the pointers you have defined.    
<img width="820" height="655" alt="image" src="https://github.com/user-attachments/assets/3d04ffe2-1b1b-4f12-9d23-2044263a44bf" />

<img width="820" height="604" alt="image" src="https://github.com/user-attachments/assets/1c15d621-e8a5-4643-afde-632025c181e4" />

### Apply the Interpolation

## Visualization

## Sampling vs Interpolation

