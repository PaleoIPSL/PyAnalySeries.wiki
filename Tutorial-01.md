## Intro

Here is a tutorial outlining the workflow from data import to defining and applying interpolation from data import to interpolation definition and its application.  
The data originate from the Ocean Drilling Program (ODP).  

 -- _Prepared by Elisabeth Michel (LSCE)_

* At the first stage, we import the series from a spreadsheet.
```mermaid
flowchart LR
A["Import data ODP849, ODP846, Age Probstack scale as series"]
```

* In this stage, we interpolate series from ODP846 to the horizontal axis of series from ODP849. With PyAnalySeries, multiple series can be interpolated simultaneously, allowing switching between δ13C and δ18O from ODP846, and δ13C and δ18O from ODP849, to define the most consistent interpolation relative to the reference. When defining pointers, i.e. the connections between series, it is preferable in our case to consider transitions rather than individual data points. Once the interpolation is defined, it can be applied to all series of interest that have not yet been interpolated. At the end of this stage, δ13C and δ18O from ODP‑846 should be interpolated onto the horizontal axis of the ODP‑849 series.

```mermaid
flowchart LR
B["Define Interpolation from depth ODP846 to depth ODP849"] --> C["Apply defined Interpolation to depth ODP846 series"]
```

* Next, we define an interpolation from the depth axis of ODP‑849 to the Probstack age model. Then we apply that interpolation to all series using the ODP‑849 depth axis.

```mermaid
flowchart LR
D["Define Interpolation from depth ODP849 to Age Probstack scale"] --> E["Apply defined Interpolation to all depth ODP849 series and ODP846 interpolated series to ODP849"]

```

Let us detail each step below.

## Data Import

- Open the file `tutorial_01/data_DP849_DP846.xlsx` using a spreadsheet application.

- Launch **PyAnalySeries** and open the **Create / Import Data** menu.

- In the spreadsheet, select the range of cells to copy. Be sure to include the column headers.  
  Use `Ctrl + Shift + ↓` to select all rows, then copy the selection with `Ctrl + C`.  
  <img src="https://github.com/user-attachments/assets/d0b3b93a-01d1-4ec9-a742-29c47131d858" />
  
- In the **Import Data** window of PyAnalySeries, paste the content from the clipboard using `Ctrl + V`.  
  <img src="https://github.com/user-attachments/assets/d87cc066-ed5a-4656-a625-6eecf653cecc" />

- Click on **Import series**.

- The first 3 series are now successfully imported into PyAnalySeries.  
  <img src="https://github.com/user-attachments/assets/0105ff6c-673e-40d5-8be5-7a9a43a2e2af" />

- Rename the worksheet as your convenience. Here: `myWS.xlsx`

- Repeat this process for the other measurements using the **X, Y1, Y2** format, ensuring the corresponding columns are selected.  
  No need to erase the Import Data window; just paste the new clipboard content using `Ctrl + V`.  
  <img src="https://github.com/user-attachments/assets/8b6cc530-1953-49a8-bf4d-2182e83c4897" />  
  <img src="https://github.com/user-attachments/assets/606374bd-0192-4042-858d-a705c1350046" />

- You should now have all the series to continue your work.  
  <img src="https://github.com/user-attachments/assets/bacdf651-b5ef-4313-9d72-62b3799409de" />

- Save the worksheet using `Ctrl + S`


### Visualization

- Explore the different display modes: **Display Single**, **Display Together**, and **Display Stacked**  
  <img src="https://github.com/user-attachments/assets/04e9f436-35b5-41c1-a7ab-a53e55ca2449" />

- Learn how to pan and zoom on a plot, both horizontally and vertically. Learn how to reset axis ranges or the entire view.  
  Here is a summary of interactions:

  | Interaction             | Area             | Action / Shortcut       |  
  |-------------------------|------------------|--------------------------|
  | Zoom                    | Axis & Plot      | Mouse scroll (up/down)  |
  | Pan                     | Axis & Plot      | Click + drag            |
  | Reset view (auto range) | Axis & Plot      | Press **A**             |

- Refer to the `Stats` tab when displaying a series  
  <img width="50%" alt="G" src="https://github.com/user-attachments/assets/0256c38f-87ca-4677-867b-6d41afa36465" />

- Change colors and orientation as needed.

- Add units or rename axes if needed by clicking in the corresponding column (Name, X, Y).

## Define the Interpolation to depth ODP849

Select all series that are appropriate for defining the interpolation. The order of the selected series will determine the order of display in the combo box.  
<img src="https://github.com/user-attachments/assets/ae9f04a2-dfb4-4e1a-81cd-c94f98e565fb" />

Here pointers defined with δ18O from ODP849 and ODP846.  
<img src="https://github.com/user-attachments/assets/e0c2f3e4-17b0-48dc-9cc7-c3c1e2ec0e26" />

Then switch to δ13C from ODP849 and ODP846.  
<img src="https://github.com/user-attachments/assets/471eb4a7-cbd3-4231-b374-1ac74e26d13f" />

### Apply the Interpolation

You can save the interpolation and apply it to the currently selected disordered series. This may result in duplicated interpolation items, which can be removed with Ctrl+X.

You can also apply an interpolation that has already been saved. Simply select the series you want to interpolate and apply the chosen interpolation.  
<img src="https://github.com/user-attachments/assets/8d2beb4c-682d-4e71-a989-cba4b11bba7d" /> 

At this stage, you should have δ13C and δ18O from ODP846 interpolated to the horizontal axis of ODP849 series.  
<img src="https://github.com/user-attachments/assets/4378e9a1-73ce-4435-b648-8b4c37634621" />

## Define the Interpolation to Age Probstack scale

Select all series with a depth ODP849 axis and the serie δ18O with the Age Probstack scale, and define pointers.  
<img src="https://github.com/user-attachments/assets/ce932338-2b37-4118-9b9f-e6c1b9f10d5b" />

### Apply the Interpolation

Apply the previously defined interpolation to δ18O series with a depth ODP849 axis.

You should have items as in the following capture.
<img src="https://github.com/user-attachments/assets/7b63fa11-f3d2-49c3-bc6c-a89cab53653d" />

## Final Worksheet

You can download the [final worksheet](https://github.com/PaleoIPSL/PyAnalySeries/blob/main/tutorial_01/WS_DP849_DP846.xlsx) from here.

