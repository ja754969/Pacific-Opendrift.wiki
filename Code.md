# 程式環境設定
- Python : 執行[OpenDrift](https://opendrift.github.io/index.html#)，取得輸出結果，存為nc檔 (ex. example_output.nc)  
- Matlab : 將example_output.nc的變數讀入MATLAB之後，分析與處理example_output.nc內的資訊
---
# MATLAB  
## 版本  
MATLAB 2019x, 2020x, 2021x, 2022x
## Toolbox
1. 安裝[M_Map](https://www.eoas.ubc.ca/~rich/map.html)  
2. 安裝 [GSHHS](https://www.ngdc.noaa.gov/mgg/shorelines/gshhs.html)(G) high-resolution coastline database  
3. 安裝 [m_etopo2](https://www.eoas.ubc.ca/~rich/mapug.html#p9.3)  
4. 設定路徑(Set Path)  
▨▨▨▨▨  
### 1. 安裝[M_Map](https://www.eoas.ubc.ca/~rich/map.html)  
#### Step 1 : 下載壓縮檔 
![image](https://user-images.githubusercontent.com/54256479/179910385-a831bea4-ffe1-4405-a69b-384e31a41b5c.png)  
- 下載`gzipped tar-file`  

#### Step 2 : 解壓縮 
![image](https://user-images.githubusercontent.com/54256479/179913073-c2e7a21b-f4de-4084-ab66-b99cb00447a6.png)  
- 將`m_map`資料夾放入 `C:/Program Files/MATLAB/R20xxx/toolbox` 目錄  


▨▨▨▨▨  
### 2. 安裝 [GSHHS](https://www.ngdc.noaa.gov/mgg/shorelines/gshhs.html)(G) high-resolution coastline database  
#### Step 1 : 下載壓縮檔
![註解 2022-07-20 143013](https://user-images.githubusercontent.com/54256479/179912983-90778617-afd9-4152-8ec7-bb96d63b7ec7.jpg)  
- 下載`gshhg-bin-2.3.6.zip`

#### Step 2 : 解壓縮 
![image](https://user-images.githubusercontent.com/54256479/179914119-55bf5255-7d57-43f2-8a62-de7591324f2c.png)  
- 將`gshhg-bin-2.3.6.zip`解壓縮為資料夾`gshhg-bin-2.3.7`後，放入`C:/Program Files/MATLAB/R20xxx/toolbox/m_map` 目錄  

▨▨▨▨▨  
### 3. 安裝 [m_etopo2](https://www.eoas.ubc.ca/~rich/mapug.html#p9.3)  
#### Step 1 : 下載壓縮檔
![註解 2022-07-20 144116](https://user-images.githubusercontent.com/54256479/179914653-6042a16d-4b67-47d4-bed8-a3bebb2d5c7e.jpg)  
- 下載`etopo1_ice_g_i2.zip`  

#### Step 2 : 解壓縮 
![image](https://user-images.githubusercontent.com/54256479/179914945-23d12d86-7b82-425b-bb2b-74d3a4540cdf.png)  
- 將`gshhg-bin-2.3.6.zip`解壓縮後，放入`C:/Program Files/MATLAB/R20xxx/toolbox/m_map/data/ETOPO1` 目錄  

### 4. 設定路徑(Set Path)
![image](https://user-images.githubusercontent.com/54256479/179917366-15110677-e16b-472d-8fdb-e231de215c9c.png) 
- Select "Set Path"  
![image](https://user-images.githubusercontent.com/54256479/179918949-dc91a0af-477b-4156-b859-417cae85a61f.png)  
- "Add with Subfolder" to the path for `m_map`, `ETOPO1`, and `gshhg-bin-2.3.7`  

---
# Python 
## 版本  
Python 3.xx
## 安裝套件  
`numpy>=1.15.4`
`scipy>=1.2.0`
`matplotlib`
`netCDF4>=1.4.3`
`pyproj>=2.2`
`cartopy`
`roaring-landmask`
`pykdtree`
`imagemagick`

# Opendrift
## [example_radionuclides.py](https://opendrift.github.io/gallery/example_radionuclides.html)
### 輸入變數
![image](https://user-images.githubusercontent.com/54256479/177686867-9b3f5258-ee67-4349-b515-142d2f6138ba.png)

## 運算參數調整  
### o.set_config()


`o.set_config()`內的參數 
## 畫圖參數調整 
### (method) animation: 
(
* buffer: float = 0.2, 
* corners: Any | None = None, 
* filename: Any | None = None, 
* compare: Any | None = None, 
* background: Any | None = None, 
* bgalpha: float = 0.5, 
* vmin: Any | None = None, 
* vmax: Any | None = None, 
* drifter: Any | None = None, 
* skip: int = 5, 
* scale: int = 10, 
* color: bool = False, 
* clabel: Any | None = None, 
* colorbar: bool = True, 
* cmap: Any | None = None, 
* density: bool = False, 
* show_elements: bool = True, 
* show_trajectories: bool = False, 
* hide_landmask: bool = False, 
* density_pixelsize_m: int = 1000, 
* unitfactor: int = 1, 
* lcs: Any | None = None, 
* surface_only: bool = False, 
* markersize: int = 20, 
* legend: Any | None = None, 
* legend_loc: str = 'best', 
* fps: int = 10, 
* lscale: Any | None = None, 
* fast: bool = False  
) -> Any  
Animate last run.  
### (method) plot:
(
* background: Any | None = None, 
* buffer: float = 0.2, 
* corners: Any | None = None, 
* linecolor: Any | None = None, 
* filename: Any | None = None, 
* show: bool = True, 
* vmin: Any | None = None, 
* vmax: Any | None = None, 
* compare: Any | None = None, 
* cmap: str = 'jet', 
* lvmin: Any | None = None, 
* lvmax: Any | None = None, 
* skip: int = 2, 
* scale: int = 10, 
* show_scalar: bool = True, 
* contourlines: bool = False, 
* trajectory_dict: Any | None = None, 
* colorbar: bool = True, 
* linewidth: int = 1, 
* lcs: Any | None = None, 
* show_particles: bool = True, 
* density_pixelsize_m: int = 1000, 
* surface_color: Any | None = None, 
* submerged_color: Any | None = None, 
* markersize: int = 20, 
* title: str = 'auto', 
* legend: bool = True, 
* legend_loc: str = 'best', 
* lscale: Any | None = None, 
* fast: bool = False, 
* hide_landmask: bool = False, 
* **kwargs: Any  
) -> Any  
Basic built-in plotting function intended for developing/debugging.

Plots trajectories of all particles. Positions marked with colored stars:

green: all start positions
red: deactivated particles
blue: particles still active at end of simulation
Requires availability of Cartopy.

Arguments:
    background: string, name of variable (standard_name) which will
        be plotted as background of trajectories, provided that it can be read with one of the available readers.

    buffer: float; spatial buffer of plot in degrees of
        longitude/latitude around particle collection.

    background: name of variable to be plotted as background field. Use two element list for vector fields, e.g. ['x_wind', 'y_wind']

    vmin, vmax: minimum and maximum values for colors of background.

    linecolor: name of variable to be used for coloring trajectories.

    lvmin, lvmax: minimum and maximum values for colors of trajectories.

    lscale (string): resolution of land feature ('c', 'l', 'i', 'h', 'f', 'auto'). default is 'auto'.

    fast (bool): use some optimizations to speed up plotting at the cost of accuracy

    :param hide_landmask: do not plot landmask (default False). See model_landmask_only_model for example usage.
    :type hide_landmask: bool