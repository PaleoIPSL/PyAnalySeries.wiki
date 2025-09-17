## 1. Install Python

* Search “install Python” in your browser.
* Download the installer setup.
<img width="1321" height="556" alt="image" src="https://github.com/user-attachments/assets/0a88b1df-1b50-4abe-a916-565a11d71deb" />
* Open it and follow the steps (allow full permissions).

## 2. Install Anaconda

* Search “install Anaconda” in your browser.
* Download the installer setup (choose free download and skip registration).
<img width="1335" height="570" alt="image" src="https://github.com/user-attachments/assets/92634ea1-19dc-4079-821e-c7b9f5b63a67" />
* Open it and follow the steps.
* Make sure to check the three boxes during installation.
<img width="716" height="560" alt="image" src="https://github.com/user-attachments/assets/2785c5a7-696e-4742-b511-3c6345227428" />
<img width="722" height="563" alt="image" src="https://github.com/user-attachments/assets/4d3d7c2f-c583-4e7b-b341-cb934c1f28a6" />

## 3. Open a PowerShell and Install PyAnalySeries

* Install Git with:

  ```powershell
  winget install --id Git.Git -e --source winget
  ```
<img width="921" height="208" alt="image" src="https://github.com/user-attachments/assets/e803bc91-1921-4b27-b632-763c1e39208e" />
* Close and reopen PowerShell.
* Clone PyAnalySeries:

  ```powershell
  git clone https://github.com/PaleoIPSL/PyAnalySeries
  ```
<img width="921" height="249" alt="image" src="https://github.com/user-attachments/assets/2d9ec7cf-7643-454d-ae01-18ac1b7b1657" />
* Create a Python environment:

  ```powershell
  conda env create --file environment.yml
  ```
<img width="921" height="280" alt="image" src="https://github.com/user-attachments/assets/1095304a-e476-4ed9-a5a8-5a4c7118606f" />

> If `conda` is not recognized, add it to PATH (see steps below).

* List environments:

  ```powershell
  conda env list
  ```
<img width="921" height="507" alt="image" src="https://github.com/user-attachments/assets/2b65f39d-362a-4361-b2d8-d8f33fcd14da" />
* Activate environment:

  ```powershell
  conda activate env_PyAnalySeries
  ```
<img width="921" height="512" alt="image" src="https://github.com/user-attachments/assets/2089d6e4-3b65-4ed1-8262-934504c97f48" />

> If you get `CondaError: Run 'conda init' before 'conda activate'`, run:
>
> ```powershell
> conda init
> Set-ExecutionPolicy RemoteSigned
> ```
<img width="921" height="504" alt="image" src="https://github.com/user-attachments/assets/8fb5919d-6bc7-4d56-9376-56c7e4ef8189" />
>
> Then close and reopen PowerShell.

## 4. Test Installation

```powershell
python PyAnalySeries.py
python PyAnalySeries.py test/ws_ex.xlsx
python PyAnalySeries.py test/MD95-2042.xlsx test/GeoB3938.xlsx
```
<img width="1391" height="628" alt="Capture d'écran 2025-09-17 183519" src="https://github.com/user-attachments/assets/df3ccd5a-127f-4df4-a42d-3bf11a3450bb" />

---

# How to Add Conda to PATH in Windows

1. **Find Conda Installation**

   * Go to `C:\Users\YOUR_USERNAME\` and look for `anaconda3` or `miniconda3`.
   * Copy:

     * Main folder path: `C:\Users\YOUR_USERNAME\anaconda3`
     * Scripts folder path: `C:\Users\YOUR_USERNAME\anaconda3\Scripts`

2. **Edit Environment Variables**

   * Press `Windows + R`, type `sysdm.cpl`, press **Enter**.
   * Go to **Advanced > Environment Variables**.
   * Edit the **Path** variable under **System Variables**.
   * Add both copied paths.

3. **Restart and Verify**

   * Close and reopen PowerShell or CMD.
   * Check:

     ```powershell
     conda --version
     ```
   * If you see a version number, Conda is working.
