
***
# Description

PyAnalySeries Reimagined: A Legacy Tool Reborn

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21240987.svg)](https://doi.org/10.5281/zenodo.21240987)

**PyAnalySeries** is a Python application built on **matplotlib**, with a **PyQt-based graphical interface**, making it easily portable across platforms including **Linux**, **macOS**, and **Windows**.  
It is designed as a modern continuation of the <a href="https://github.com/PaleoIPSL/AnalySeries" target="_blank">**AnalySeries**</a>, the original application on MacOS, aiming to reproduce its core functionalities within a more robust and portable Python environment.  
Special attention has been given to **ergonomics**, emphasizing **simplicity** and **clarity**, while offering intuitive interactivity such as **zooming**, **panning**, and **scrolling**, with **linked or independent axis**.  
The core design follows a **"Define then Apply"** workflow for data processing operations such as **filtering**, **sampling**, and **interpolation**.  
Documents are read and saved in an **open format** spreadsheet (xlsx) with **multiple worksheets** for organization. It is also possible to import series or pointers directly from the **clipboard**, following a simple **copy (Ctrl+C)** and **paste (Ctrl+V)** operation from an external spreadsheet.  
The application leverages **robust, well-tested modules** for interpolation, notably **SciPy**, and features an **interactive interface** for defining **interpolation pointers** (formerly known as *Linage* and *Splinage*), allowing for **precise placement and manipulation**—either directly on data points or independently.  

Based on:
 * numpy
 * pandas
 * matplotlib
 * scipy
 * shapely
 * openpyxl
 * PyQt
 * Pyleoclim

Conception and developments: Patrick Brockmann LSCE/CEA - IPSL

![CeCILL License](https://img.shields.io/badge/license-CeCILL-blue)  
This project is distributed under the **CeCILL v2.1** license.


## Evolution

The code is managed on GitHub, where you are welcome to submit feature requests or bug reports via issues.
The architecture is designed to easily integrate new processing modules.  
We encourage you to actively contribute to the development or the documentation.

***
# Design and Interface

The application can be launched from a command line or via a shortcut (see installation procedure)  
The window that appears is organized as follows:  
<img width="800" src="https://github.com/user-attachments/assets/1a54d812-9ee1-40e1-ae83-1522bf7e176a" />


It features the menus File, Edit, Create, Display, Process, Settings, Help, and About.  

You can double-click an item in the Name, X, or Y column to add or modify its value.  
When you hover over the ID, a tooltip appears showing the history and the comment.

Icon | Description
-- | --
<img width="20" alt="image" src="https://github.com/user-attachments/assets/699fbb90-bf0d-4469-ae2b-2239f7a7ac6b" /> | Series
<img width="20" alt="image" src="https://github.com/user-attachments/assets/28464162-8f5a-45f3-a3ec-104f65fec6a3" /> | Series with replicated index points (X)
<img width="20" alt="image" src="https://github.com/user-attachments/assets/53dca096-1aa0-41a8-a4f0-1d5a1231988e" /> | FILTER, SAMPLE, INTERPOLATE
<img width="20" alt="image" src="https://github.com/user-attachments/assets/e86c47af-b50c-4378-80e3-511266f84c6f" /> | Series PSD (Power Spectral Density)

****
## File

<img width="800" alt="image" src="https://github.com/user-attachments/assets/c684f74c-f48b-403c-a6fb-fafed667764f" />

### New - Open - Save

A new worksheet can be created to host imported series or items cut from another worksheet.  
Worksheets can be removed from the application (right-click → Remove).  
Note that this does not delete the corresponding file from the filesystem.  
You can also rename a worksheet — in this case, the associated file on the filesystem will be renamed accordingly.  
Finally, the display order of worksheets can be adjusted using right-click → Up or Down.    
<img src="https://github.com/user-attachments/assets/425d4522-0c6b-44f8-a983-08787f4d4e0d" width=400 />

When a worksheet is modified and has not yet been saved to the filesystem, an asterisk * is displayed as a suffix to indicate unsaved changes.  
You can press Ctrl+S to save the current worksheet with unsaved changes.  
You can also press Ctrl+Shift+S to save all unsaved worksheets. 

### Exit
You can exit the application using this menu or the key 'Q' as shortcut.  
A confirmation prompt will appear before closing.

****
## Edit 

### Cut - Copy - Paste

These standard menus are available to manage the copying or moving of items between different worksheets.  
Within a single worksheet, you can also reorganize an item by dragging it with the right mouse button held down.

| Action        | Windows/Linux Shortcut | macOS Shortcut         |
|---------------|------------------------|------------------------|
| Copy          | Ctrl + C               | ⌘ (Cmd) + C            |
| Paste         | Ctrl + V               | ⌘ (Cmd) + V            |
| Cut           | Ctrl + X               | ⌘ (Cmd) + X            |

You can assign a name to the series or the treatment by clicking on the Name column section.  
<img src="https://github.com/user-attachments/assets/b38802fd-1a5f-4472-858d-add59f53d945" width=800 />  
Names in columns 'X' and 'Y' can also be changed.

Note, that you can also add a comment using Display and the Info tab.  
<img src="https://github.com/user-attachments/assets/f2ca33bc-53bd-4a07-a5b0-2a3fd93a1898" width=800 />


### Display

Each row represents a series, a filter, a sampling, a power spectrum density (PSD), or an interpolation. 

Any item can be displayed individually using Single Display (Ctrl+D). 

Series and PSDs can also be displayed in Together (Ctrl+T) or Stacked (Ctrl+K) views, which require multiple selected items. Multiple items can be selected using Shift-click for a contiguous selection or Ctrl-click for individual non-contiguous items. 

Any display window can be closed using the standard Ctrl+W shortcut.

The interactions when display a Series are available from context menu and following shortcuts:

| Interaction           | Area             | Action / Shortcut       |
|-----------------------|------------------|-------------------------|
| Zoom                  | Axis & Plot      | Mouse scroll (up/down)  |
| Pan                   | Axis & Plot      | Click + drag            |
| Autoscale global      | Axis & Plot      | Press **A** key         |
| Autoscale local       | Axis             | Press **a** key         |

Curve colors can be modified from the main window.
Already opened plots are not updated; they must be closed and redrawn to reflect the changes.

Different contextual menus are available depending on where you click within the plot area.

When clicking directly on the plot, the following menu is displayed:

<img width="600" src="https://github.com/user-attachments/assets/134db652-5496-47f9-aaa8-1926a637560f" />

When clicking on the horizontal axis, a dedicated menu appears:

<img width="600" src="https://github.com/user-attachments/assets/0e780c1e-122c-4064-bada-5d88348a7a09" />

Logarithmic transformations are automatically disabled when the data are not compatible (e.g., non-positive values).

When clicking on the vertical axis, a similar contextual menu is available:

<img width="600" src="https://github.com/user-attachments/assets/906b0961-93bf-40d6-9118-c37f0e965d71" />

Logarithmic transformations are also disabled when not applicable.

#### Single

| Action         | Windows/Linux Shortcut | macOS Shortcut         |
|----------------|------------------------|------------------------|
| Display Single | Ctrl + D               | ⌘ (Cmd) + D            |

The window appears like this:    
<img src="https://github.com/user-attachments/assets/1b90a5d7-5166-41de-a610-38469b38c6f7" width=800 />

Points can be displayed by holding down the Ctrl key while the mouse is over the plot.

In Display Single mode, in addition to the visible plot in the Plot tab, you have access to several other tabs: Data, Stats, and Info.

The Data tab shows the series values in a two-column table: X and Y.
Missing values are displayed as nan in orange, and duplicate values (same X values) are highlighted in yellow.  
<img width="600" src="https://github.com/user-attachments/assets/5a2fa83c-448b-40c4-9dc8-919ff292ee02" />

If needed, you can copy the serie values using Ctrl+C (or Cmd+C on Mac) to the clipboard for pasting into a spreadsheet.

The Stats tab provides statistical information about the series.  
<img width="800" src="https://github.com/user-attachments/assets/9c7b0079-7ab6-4d54-ad0f-37b6a04fa176" />

From the Info tab, you can read the history and write some text as comment.

#### Together

| Action           | Windows/Linux Shortcut | macOS Shortcut         |
|------------------|------------------------|------------------------|
| Display Together | Ctrl + T               | ⌘ (Cmd) + T            |

You can view multiple series at the same time using 'Display Together'.  
The series will then share the horizontal and vertical axis of the first selected series.  
<img src="https://github.com/user-attachments/assets/1d350bbf-c8b5-4d77-a8a8-5595071637d8" width=800 />

You can also get separated vertical or horizontal axis using the following menu:   
<img src="https://github.com/user-attachments/assets/9996e392-469c-494d-8d68-946e19e3ac9c" width=200 />

With the 'Separated axis vertical' or 'Separated axis horizontal' option, each series is displayed on its own axis, allowing independent zooming (scroll wheel up or down) and panning.  
To reset the view to the full range of a given serie, simply press 'a' on the desired axis.  
This keyboard shortcut restores the axis range limits for all series when applied directly on the plot.  
You can also control the visibility of each series by clicking on its name in the legend.

<img src="https://github.com/user-attachments/assets/ace4e2a4-f982-4bc0-a3f9-f45b8429ea58" width=800 />

#### Stacked

| Action           | Windows/Linux Shortcut | macOS Shortcut         |
|------------------|------------------------|------------------------|
| Display Stacked  | Ctrl + K               | ⌘ (Cmd) + K            |

In this mode, the series are displayed one above the other.  
When the 'Shared horizontal axis' option is enabled, plots can be grouped so that their horizontal axes are linked. Each plot can be assigned to a group (a, b, c, …), and all plots within the same group share the same X-axis limits and interactions (zoom, pan). By default, plots with identical X-axis names are automatically assigned to the same group, but this assignment can be manually adjusted through the interface. This allows flexible synchronization: some plots can be linked together while others remain independent.

<img width="800" src="https://github.com/user-attachments/assets/2f1923ab-33d3-43e5-86c7-5d6f0a642f14" />


****
## Create
<img src="https://github.com/user-attachments/assets/96ebb602-e891-4503-b0c6-ed3b22722408" width=400 />

### Import data
<img width="600" src="https://github.com/user-attachments/assets/61bb9fed-f3e0-4f62-b577-234ac6c1b0a1" />

Use this menu to open a window for importing series or pointers for interpolation.

Copy the columns, including column names, from a spreadsheet using Ctrl+C, then press Ctrl+V to paste them into the window.  
If you intend to import pointers, you can reorganize the columns using drag and drop if needed, or switch their order directly.

To start over, simply paste new data — there is no need to delete the previous content.

Multiple formats are supported:

| Type     | Accepted Column Formats              |
|----------|-------------------------------------|
| Pointers | Distorted, Reference                |
| Series   | X, Y or X, Y1, Y2, ...              |

When importing series, missing values are allowed for Y but not for the X index.  
When importing pointers, missing values are not allowed.

An optional **Drop missing values** setting allows you to exclude any rows where values are missing. When enabled, indices associated with missing values are not imported.

The import process automatically detects commas used as decimal separators and converts them to dots to match the numerical format used in the application.

During import, X values (index) do not need to be ordered. However, plots will always display the series using an increasing index.

### Random serie
<img src="https://github.com/user-attachments/assets/45f4cbe1-7982-448c-b1c2-7061390e3d8e" width=800 />

This menu opens a window to generate a serie with random values. You can control the X-axis excursion, the number of points, and the Y-axis range.  
This window is primarily intended for demonstration purposes, along with the associated class (resources/defineRandomWindow.py).

### Insolation / Astronomical serie
<img src="https://github.com/user-attachments/assets/0e5171aa-b598-4e86-adf7-fe627e4aec9f" width=800 />

This menu opens a window for generating time series based on astronomical parameters and insolation quantities.  
Different types of astronomical solutions are available, each with its own range of validity. Some insolation quantities are only available for specific solution types.  
The code behind these features is based on the work and original code developed by researcher Didier Paillard.

****
## Process
<img alt="image" src="https://github.com/user-attachments/assets/c5edae2c-c0f0-428a-8062-7ae81745c483" width=400 />

--- 
### Edit / Aggregate / Clean

<img src="https://github.com/user-attachments/assets/d86fd7e2-c82c-43b7-bfc8-2b7f47234288" width=600 />

Compute Edit / Aggregate / Clean is designed to clean and consolidate time series containing replicated measurements or missing values. The window combines manual data editing with configurable aggregation methods (mean, median, minimum, or maximum) and optional NaN handling. Changes are visualized in real time by overlaying the original and aggregated series, allowing users to immediately assess the impact of each operation before saving the aggregated result as a new series with full provenance information.

--- 
### Detrend

<img src="https://github.com/user-attachments/assets/44044630-9db8-47b9-8547-1fea5f2d0458" width=600 />

Compute Detrend is designed to isolate short- to medium-term variability by removing low-frequency trends from time series. The window provides direct access to several detrending techniques implemented in Pyleoclim, including constant, linear, Savitzky–Golay, and Empirical Mode Decomposition (EMD). Interactive visualization enables immediate comparison of the original and detrended signals, while configurable options such as mean preservation and the number of removed EMD modes offer fine control over the trend estimation. The resulting detrended series can then be saved as a new series, together with its complete processing history, ensuring full reproducibility.

--- 
### Sampling
<img src="https://github.com/user-attachments/assets/8372baaf-2348-4d9d-ba2c-0db13e04268a" width=600 />

This window allows you to resample a dataset either using a regular step or based on the X-values of another series.  
You can choose between different types of interpolation methods:

| Interpolation type | Description                                  |
|--------------------|----------------------------------------------|
| nearest            | Nearest-neighbor interpolation               |
| zero               | Step function interpolation to the left      |
| linear             | Straight-line interpolation between points   |
| quadratic          | Second-order spline interpolation            |
| cubic              | Third-order spline interpolation             |

#### Standard Sampling

When the **'Integration'** option is disabled, the time series is resampled by directly interpolating values at the specified sampling points. This interpolation uses the selected method (`'nearest'`, `'zero'`, `'linear'`, `'quadratic'`, `'cubic'`, etc.) and fills missing data in both directions. This approach is efficient and well suited for pointwise resampling where a direct value estimate at each sampling position is desired.

#### Integrated Sampling
<img src="https://github.com/user-attachments/assets/73e1f858-933f-4f03-88a4-18ef2a840a57" width=600 />

When the **'Integration'** option is enabled, resampling is performed by averaging the values of the curve over intervals defined between midpoints of consecutive sampling points. The underlying curve is modeled as a continuous function using `scipy.interpolate.interp1d`, and numerical integration is performed on each interval using **fixed-point Gaussian quadrature** (`fixed_quad`). This technique yields smoothed values that reflect the area under the curve, making it more suitable for low-resolution sampling or analyses focused on cumulative or average behavior. The boundaries of each integration interval are visually indicated by dashed vertical lines on the plot.

--- 
### Interpolation
<img src="https://github.com/user-attachments/assets/c85fa54a-4132-4bd5-8076-87f0f0f34e9c" width=800 />

**This menu opens a window that provides the core functionality of the application.**    
In this window, you can interpolate two data series by interactively placing correspondence pointers along their X-values.  
These pointers appear as vertical dashed lines and can be placed using **Shift + left-click**.  
You are free to reposition the pointers on each plot as long as they are not yet connected (key 'c').  
Once at least two connections are defined, the lower curve becomes available, interpolated onto the upper one (key 'z').  

You can place the pointers either **between points** (transitional zones) or **directly on data points** by pressing **Ctrl + left-click**.

You can switch between the different series selected when launching the window.  
This allows you to explore how various quantities respond to interpolation in real time.

#### Methods
Two interpolation methods are available:
* **Linear interpolation**, the interpolation constructs a piecewise linear transformation between two coordinate sets. The function linearly maps values from X2 back to the corresponding positions in the X1 domain, preserving a continuous relationship across the data range. For inputs outside the original range, the mapping is extended using linear extrapolation, ensuring consistent behavior beyond known data points.

* **PCHIP** (Piecewise Cubic Hermite Interpolating Polynomial), which preserves the shape and monotonicity of the data.  
PCHIP offers smoother transitions and avoids overshooting, making it more suitable when working with non-uniform or oscillating data. Outside the range, linear extrapolation is applied using the slope of the nearest segment to ensure stable results.


#### Interactions  
You can remove the last pointer (key 'u') and re-add it, which makes it easy to observe its effect.  
You can also remove all pointers (key 'X'). 
When the interpolated curve is displayed (key 'z'), the interpolated X-axis appears at the top of the plot.   

The available interactions are listed in the table below  (also accessible from the Help menu):

| Action                                                      | Description                                                   |
|-------------------------------------------------------------|---------------------------------------------------------------|
| Hold `shift key` while left click on a curve                | Create or move a pointer                                      |
| Hold down `ctrl key` on a plot                              | Display points of the curve                                   |
| Hold down `ctrl key` on a plot while left click on a curve  | Create or move a pointer snapped to a data point              |
| Press `c key`                                               | Connect pointers                                              |
| Hold down `x key` while left click on a connection          | Delete the connection; pointers remain                        |
| Press `u key`                                               | Undo last connection                                          |
| Press `X key`                                               | Delete all pointers and connections                           |
| Press `z key`                                               | Display/Hide interpolated curve with distorded vertical range |
| Press `Z key`                                               | Display/Hide interpolated curve with reference vertical range |                 

As shown in the table above, z toggles the interpolated curve’s visibility, while Z first matches its Y-axis limits to those of the reference curve. If the interpolated curve is already visible, press Z twice to see it with matching limits. To restore its own vertical range, hover over the right Y-axis and press a.

From the interpolation window (or Display INTERPOLATION window), you have access to two tabs: 'Pointers' and 'Pointers plot'.  
The first tab displays the pointer coordinates (x, y) in a table spreadsheet format.  
<img src="https://github.com/user-attachments/assets/7e2c0fc9-0d1f-4938-8d28-d9874ea43461" width=400 />

The second tab displays a plot of the pointers (x vs y) in blue, and the gradient (dy/dx) in orange.   
<img src="https://github.com/user-attachments/assets/6b1e3b4f-c92a-456a-a588-bde16ed7064a" width=400 />

#### Linked views
Linked views let you see how the same interpolation affects several pairs of series. For example, you can align two proxy records to a common reference and see how moving a tie point changes both alignments.

<img src="https://github.com/user-attachments/assets/2ffc4f81-5582-4e9a-b196-97fa899c6577" width=600 />


In Define Interpolation, select a reference series and a series to align, then click Add linked view. Each view keeps the selected pair and overlays both curves on the reference X axis, with a separate Y axis for each curve. Changes to the tie points or interpolation method update all open linked views while preserving each view’s zoom. Use Show pointers to display the tie points and Show secondary X axis to display the original X coordinates of the aligned series.

### Apply Filter, Sampling, Interpolation
Once you have defined a FILTER, a SAMPLING, or an INTERPOLATION, you can reuse it to apply the same process to other series.  
To do this, select the series and the process to apply.  
The transformed series will appear below the original ones.

<img src="https://github.com/user-attachments/assets/f740b599-10d4-443c-8130-197f3c222e73" width=800 />

--- 
### X-Domain Filter / Smoothing Average
<img src="https://github.com/user-attachments/assets/bb91be40-8d7e-4b8d-af44-f0d479099270" width=800 />

You can define a filter using a centered moving average, based on a convolution.  
The moving average is calculated as:  
$`\text{MA}_i = \frac{1}{N} \sum_{j=0}^{N-1} x_{i+j}`$

Where:
$x_j$ is the original series value at position $j$,  
$N$ is the window size (must be an odd number),  
$\text{MA}_i$ is the filtered value at index $i$.

Because the window size is odd, the result is centered: each output value is aligned with the center of the window.  
You can adjust the window size to control how much smoothing is applied and immediately view the effect.  
Once you're satisfied:
* You can save the filter and the filtered serie.  
* The filter can be reapplied to other series using the "Apply Filter smoothing average" from the Process menu.

---
### Spectral Estimation / Power Spectrum (PSD)

A time series can be viewed as an observation of an underlying process that contains variability at different time scales. 
Spectral analysis aims to quantify how the variance of the signal is distributed across frequencies (or periods).

The true spectrum of the underlying process is generally unknown and cannot be observed directly. Instead, it must be estimated from a finite set of observations. Methods such as the Periodogram, Welch, MTM, Lomb–Scargle, and WWZ are therefore spectral estimators: they provide different approximations of the underlying power spectrum.

The result of a spectral estimation is a Power Spectral Density (PSD), which describes the contribution of each frequency (or period) to the total variance of the signal. Peaks in the PSD indicate dominant periodicities present in the time series.

#### Periodogram vs Spectral Estimator

The periodogram is the simplest spectral estimator. It is computed directly from the Fourier transform of the series and provides a first estimate of the power spectrum.

However, the periodogram has a relatively high variance: spectral peaks may fluctuate substantially from one realization of the same process to another.

Methods such as Welch and MTM were developed to improve the statistical properties of the periodogram by reducing variance and spectral leakage. Similarly, Lomb–Scargle extends spectral estimation to unevenly sampled series, while WWZ allows the investigation of time-varying periodicities.

#### Spectral Estimator Decision Tree
The diagram below summarizes the recommended spectral estimator according to the sampling characteristics of the time series. It also indicates the preprocessing operations automatically performed before spectral estimation.

```mermaid
flowchart LR

    A[Time series] --> B{Sampling regular?}

    B -->|Yes| C{Objective?}

    C -->|Quick PSD| P[Periodogram]
    C -->|Reduce variance| W[Welch]
    C -->|Best peak detection| M[MTM]

    B -->|No| D{Objective?}

    D -->|Average spectrum| L[Lomb-Scargle]
    D -->|Time-frequency analysis| WWZ[WWZ]

    P --> P1["Preprocessing:
    standardize()
    interp()"]

    W --> W1["Preprocessing:
    standardize()
    interp()"]

    M --> M1["Preprocessing:
    standardize()
    interp()"]

    L --> L1["Preprocessing:
    standardize()"]

    WWZ --> WWZ1["Preprocessing:
    standardize()"]
```

****
## Help
This menu displays the following help information:  
<img src="https://github.com/user-attachments/assets/206a1a8c-b97a-4aed-9597-e409e8a310a8" width=600 />

****
## About
This menu displays the different people involved in this project:  
<img src="https://github.com/user-attachments/assets/502d65c6-eef4-4bbf-b929-53e5df0d9e3c" width=600 />

****
# Export figures
You can export the figures as PDF or PNG by right clicking on a plot, which will display the option "Save plot as PNG or PDF".
You can then easily edit the PDF using software like Inkscape (https://inkscape.org/), which allows you, for example, to modify the plot labels (size, font, etc.).