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
<img width="500" src="https://github.com/user-attachments/assets/b76c08a5-5a8c-47ba-a2b7-24d34919b051" />

Copy with a Ctrl+C (use down arrow to select all rows). Note that we use the X,Y1,Y2 format. 
Open the Import data window from PyAnalySeries and paste the data. Then push 'Import series'.  
<img width="500" src="https://github.com/user-attachments/assets/4c0d881f-56f5-4027-a475-6951b61dc33a" />

Do the the same with the XRF data.  
<img width="500" src="https://github.com/user-attachments/assets/d1997136-f4d6-4513-b2a5-c13db6c0921b" />

<img width="500" src="https://github.com/user-attachments/assets/d8e1262c-a99a-4809-9058-7e784dc8ff97" />

### Visual checkings

At this stage, you should have a worksheet (WS) as following :  
<img width="800" src="https://github.com/user-attachments/assets/2acdbb6e-56c0-4cd7-a294-02203e540dba" />

Rename the worksheet with the name `WS_GeoB3938.xlsx`.

You can plot individually the different series. You may also find convinient to plot them stacked, use 'Edit / Display Stacked'.
Note that there is a limit of 8 series in the same window.  
<img width="800" src="https://github.com/user-attachments/assets/0169cf2d-c0e4-418c-8346-d11219cb0a44" />

Import data from `tutorial_02/MD95-2042_Ref_Data.xlsx` as `WS_MD2042.xlsx` and `tutorial_02/LR04_Ref_Data.xlsx` as `WS_LR04.xslx`.

Click on `Y axis inverted` for d18O quantities.

You should now have PyAnalySeries as follows:  
<img width="800" src="https://github.com/user-attachments/assets/1cee71a2-1f8a-4ab0-9905-30df8dc84962" />

## Define the Interpolation

### Import pointers

Import pointers (14c dates) from the `tutorial_02/GeoB3938-1_Data.xlsx` file in the sheetname `Dating Data`.  
<img width="300" src="https://github.com/user-attachments/assets/9cd86835-5ee9-4164-961e-e7f2a465ab59" />

From the 'Import data' window of PyAnalySeries, import as pointers.  
<img width="700" src="https://github.com/user-attachments/assets/ff356c25-0840-4602-9668-275cf520049e" />

Rename the Interpolation as '14C dates' and display the pointers imported.  
<img width="700" src="https://github.com/user-attachments/assets/6338bc96-720d-46a1-a995-f0c39d948956" />


### Complete by adding more pointers

Now select `14C dates` and series that can be compared to set new matching between pics or transitions. They will define pointers and be used to define the interpolation function.

<img width="800" src="https://github.com/user-attachments/assets/c9363ad0-95f3-4522-9a20-032a2bf82614" />

Try to define new pointers using :
 * the d18O Cib as the reference serie and the d18O from MD95-2042 as the distorded serie  
<img width="800" src="https://github.com/user-attachments/assets/7737a00d-28e7-4019-a24b-9f75ef91264a" />

 * the d13C Cib as the reference and the d13C from MD95-2042 as the distorded serie  
<img width="800" src="https://github.com/user-attachments/assets/c02ce89d-2e47-4408-a10d-468ed604f7a1" />

 * and finally as the d18O Cib avec le d18O de LR04.  
<img width="800" src="https://github.com/user-attachments/assets/973c1870-7b45-46bf-b95a-272bb22ae17f" />

As answer, you can import all pointers from the `tutorial_02/GeoB3938-1_Data.xlsx` file in the sheetname `Dating Data` and compare to the pointers you have defined.    
<img width="600" src="https://github.com/user-attachments/assets/3d04ffe2-1b1b-4f12-9d23-2044263a44bf" />

<img width="600" src="https://github.com/user-attachments/assets/1c15d621-e8a5-4643-afde-632025c181e4" />

### Apply the Interpolation

Now you can apply the interpolation to the XRF series.  
<img width="800" src="https://github.com/user-attachments/assets/cfc7018b-71a1-405b-992b-fb6b79d27f0f" />

and get all series interpolated.  
<img width="800" src="https://github.com/user-attachments/assets/d20bb339-a85d-418a-af4a-d322b0faea63" />

## Visualization

Select interpolated series and display them with `Edit / Display Stacked`.  
<img width="800" src="https://github.com/user-attachments/assets/a360f46d-d089-40bd-8db1-5108b7580633" />


## Sampling vs Interpolation

