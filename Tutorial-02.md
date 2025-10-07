## Intro

This tutorial outlines the workflow from data import to the definition of an interpolation function and its application.  

The data come from the following article:  
*Terrigenous input off northern South America driven by changes in Amazonian climate and the North Brazil Current retroflection during the last 250 ka.*  
*Clim. Past, 10, 843–862, 2014*  
www.clim-past.net/10/843/2014/  
doi:10.5194/cp-10-843-2014  

-- _Prepared by Aline Govin (LSCE)_


```mermaid
flowchart LR
A["Import data"] --> B["Define interpolation"] --> C["Apply interpolation"]
```

## Data import

Import Cibicides data (δ18O and δ13C) from `tutorial_02/GeoB3938-1_Data.xlsx`, sheet `3938-1 data`.  
<img width="500" src="https://github.com/user-attachments/assets/b76c08a5-5a8c-47ba-a2b7-24d34919b051" />

Copy using `Ctrl+C` (use the down arrow to select all rows). Note that the format used is X, Y1, Y2.  
Open the **Import Data** window in PyAnalySeries, paste the data, and click **Import series**.  
<img width="500" src="https://github.com/user-attachments/assets/4c0d881f-56f5-4027-a475-6951b61dc33a" />

Repeat the same process with the XRF data.  
<img width="500" src="https://github.com/user-attachments/assets/d1997136-f4d6-4513-b2a5-c13db6c0921b" />  

<img width="500" src="https://github.com/user-attachments/assets/d8e1262c-a99a-4809-9058-7e784dc8ff97" />

### Visual checks

At this stage, you should have a worksheet (WS) as follows:  
<img width="800" src="https://github.com/user-attachments/assets/2acdbb6e-56c0-4cd7-a294-02203e540dba" />

Rename the worksheet as `WS_GeoB3938.xlsx`.

You can plot the series individually. It may also be convenient to plot them stacked using **Edit / Display Stacked**.  
Note: a maximum of 8 series can be displayed in the same window.  
<img width="800" src="https://github.com/user-attachments/assets/0169cf2d-c0e4-418c-8346-d11219cb0a44" />

Import data from `tutorial_02/MD95-2042_Ref_Data.xlsx` as `WS_MD2042.xlsx` and from `tutorial_02/LR04_Ref_Data.xlsx` as `WS_LR04.xlsx`.

Click on **Y axis inverted** for δ18O series.

You should now have PyAnalySeries displayed as follows:  
<img width="800" src="https://github.com/user-attachments/assets/1cee71a2-1f8a-4ab0-9905-30df8dc84962" />

## Define the interpolation

### Import pointers

Import pointers (14C dates) from `tutorial_02/GeoB3938-1_Data.xlsx`, sheet `Dating Data`.  
<img width="300" src="https://github.com/user-attachments/assets/9cd86835-5ee9-4164-961e-e7f2a465ab59" />

From the **Import Data** window in PyAnalySeries, import them as pointers.  
<img width="700" src="https://github.com/user-attachments/assets/ff356c25-0840-4602-9668-275cf520049e" />

Rename the interpolation as **14C dates** and display the imported pointers.  
<img width="700" src="https://github.com/user-attachments/assets/6338bc96-720d-46a1-a995-f0c39d948956" />

### Add more pointers

Now select **14C dates** and the relevant series to define new matches between peaks or transitions.  
These define additional pointers that will be used for the interpolation function.

<img width="800" src="https://github.com/user-attachments/assets/c9363ad0-95f3-4522-9a20-032a2bf82614" />

Define new pointers using:  
 * δ18O Cib as the reference serie and δ18O from MD95-2042 as the distorted serie  
<img width="800" src="https://github.com/user-attachments/assets/7737a00d-28e7-4019-a24b-9f75ef91264a" />

 * δ13C Cib as the reference and δ13C from MD95-2042 as the distorted serie  
<img width="800" src="https://github.com/user-attachments/assets/c02ce89d-2e47-4408-a10d-468ed604f7a1" />

 * and finally δ18O Cib against δ18O LR04  
<img width="800" src="https://github.com/user-attachments/assets/973c1870-7b45-46bf-b95a-272bb22ae17f" />

For comparison, you can import all pointers from `tutorial_02/GeoB3938-1_Data.xlsx`, sheet `Dating Data`, and check against those you created.  
<img width="600" src="https://github.com/user-attachments/assets/3d04ffe2-1b1b-4f12-9d23-2044263a44bf" />

Here are the initial pointers and those created.  
<img width="600" src="https://github.com/user-attachments/assets/9d52b8c7-f019-40ec-8b6e-6d4f4b28fa4a" />  
<img width="600" src="https://github.com/user-attachments/assets/d1e65d2e-dce1-41f1-ad32-6577c0d365c1" />

Place a pointer on a transition  
<img width="600" src="https://github.com/user-attachments/assets/30020d2b-5f51-493c-8d6b-1a12beb6cea0" />  
or hold the `Ctrl` key to display the data points and position the pointer precisely.  
<img width="600" src="https://github.com/user-attachments/assets/7edcf9f4-2ddc-44c6-b06f-57f9f2427558" />

Here is an animated GIF showing the placement of two pointers.  
<img width="800" src="https://github.com/user-attachments/assets/9e2c9806-26e2-4daf-a960-4a74bff21693" />

Have a look to the final interpolation function and its gradient.  
<img width="600" src="https://github.com/user-attachments/assets/1c15d621-e8a5-4643-afde-632025c181e4" />

## Apply the interpolation

Now apply the interpolation to the XRF series.  
<img width="800" src="https://github.com/user-attachments/assets/cfc7018b-71a1-405b-992b-fb6b79d27f0f" />

All series are now interpolated.  
<img width="800" src="https://github.com/user-attachments/assets/d20bb339-a85d-418a-af4a-d322b0faea63" />

## Visualization

Select the interpolated series and display them with **Edit / Display Stacked**.  
<img width="800" src="https://github.com/user-attachments/assets/a360f46d-d089-40bd-8db1-5108b7580633" />

## Sampling vs Interpolation

You can compare different approach to smooth the interpolated serie.
By applying a moving average :
<img width="800" src="https://github.com/user-attachments/assets/20e0af44-f235-4124-833c-e2adea1b65a0" />

or by sampling with integration for example :
<img width="800" alt="image" src="https://github.com/user-attachments/assets/87ef3bf7-dc4d-422b-ae55-3dbcab398178" />


