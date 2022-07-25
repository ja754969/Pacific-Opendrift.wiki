# 河川排放垃圾的起始點
根據資料的經緯度網格點設定`o.seed_elements()`

# 資料
## 流場
### 地轉流場 (x_sea_water_velocity, y_sea_water_velocity)
#### CMEMS 
下載 CMEMS :　https://resources.marine.copernicus.eu/product-download/SEALEVEL_GLO_PHY_L4_MY_008_047
* 選擇資料的空間範圍
![image](https://user-images.githubusercontent.com/54256479/180588800-381d2987-c3a7-46ac-804b-ff057f6dd44f.png)

* 選擇資料的時間範圍
![image](https://user-images.githubusercontent.com/54256479/180588821-5d7d119e-54c3-4e38-b6bc-d817127e018a.png)

* 選擇東西向流速變數 (ugos)，並下載存檔
![image](https://user-images.githubusercontent.com/54256479/180588841-99af7166-3022-47d6-80ca-f0d0ef6bfe1b.png)

* 下載東西向流速變數存檔，重複上面三個步驟，再下載南北向流速 (vgos)
![image](https://user-images.githubusercontent.com/54256479/180588853-c70ca4c9-7ca8-41ac-b102-b1515e43fb7b.png)

* Matlab 讀檔 : 
**[nc_to_mat.m](https://github.com/ja754969/Pacific-Opendrift/blob/104e9cf63d8f6910a526d333dcde73cb9f56e971/pre_process/nc_to_mat.m)**
```Matlab=
function [U_1,V_1,LAT,LON,time] = nc_to_mat(input_file_for_u,input_file_for_v,output_file)
    %%
    ncdisp(input_file_for_u)
    ncdisp(input_file_for_v)
    %%
    LAT = nc_varget(input_file_for_u,'latitude');
    LON = nc_varget(input_file_for_u,'longitude');
    U_1 = permute(nc_varget(input_file_for_u,'ugos'),[2 3 1]);
    V_1 = permute(nc_varget(input_file_for_v,'vgos'),[2 3 1]);
    time = days(nc_varget(input_file_for_v,'time'))+datetime(1950,01,01);
    %%
    save(['./data/nc_to_mat/' output_file],'U_1','V_1','LAT','LON','time');
end
```
## 海底地形
### 海底地形資料 (sea_floor_depth_below_sea_level)
需先安裝[ETOPO2](https://github.com/ja754969/Pacific-Opendrift/wiki/Code#3-%E5%AE%89%E8%A3%9D-m_etopo2)加入Toolbox
```MATLAB=
[ELEV_topo,LON_topo,LAT_topo] = m_etopo2([LON(1) LON(end) LAT(1) LAT(end)]);
```
執行[topo_for_CMEMS.mat](https://github.com/ja754969/Pacific-Opendrift/blob/104e9cf63d8f6910a526d333dcde73cb9f56e971/pre_process/nc_to_mat.m) (大約需執行一天可完成)  
# 資料格式處理  
* 將 `東西向流速 (U_1)`、`南北向流速 (V_1)`、`海底地形 (ELEV_topo)` 整合為一個nc檔
* HYCOM 格式
> * lon
> * lat
> * time
> * sea_floor_depth_below_sea_level  
> * eastward_sea_water_velocity  
> * northward_sea_water_velocity  
* 經度網格資料必須由小到大排列，且數值介於-180到180之間 (不可超過180)  
## 執行[copy_CMEMS_rev.m](https://github.com/ja754969/Pacific-Opendrift/blob/104e9cf63d8f6910a526d333dcde73cb9f56e971/pre_process/copy_CMEMS_rev.m)
設定`timex`變數  
```
timex=datetime(2001,01,01):datetime(2001,06,30);  
```  
datetime(2001,01,01) : datetime(年,月,日)  
* 使用地轉流的資料執行[copy_CMEMS_rev.m](https://github.com/ja754969/Pacific-Opendrift/blob/104e9cf63d8f6910a526d333dcde73cb9f56e971/pre_process/copy_CMEMS_rev.m)  
* 地轉流資料格式 (資料夾 : ./pre_process/data)
> * 東西方向流速資料 : CMEMS_ADT_u-current_Xxx_to_Xxx_2xxx.nc
> * 南北方向流速資料 : CMEMS_ADT_v-current_Xxx_to_Xxx_2xxx.nc
## 
# References
- Dagestad, K.-F., Röhrs, J., Breivik, Ø., and Ådlandsvik, B.: OpenDrift v1.0: a generic framework for trajectory modelling, Geosci. Model Dev., 11, 1405-1420, https://doi.org/10.5194/gmd-11-1405-2018, 2018.
- Strand K.O., Huserbråten M., Dagestad K.-F., Mauritzen C., Grøsvik B.E., Nogueira L.A., Melsom A., Röhrs J., Potential sources of marine plastic from survey beaches in the Arctic and Northeast Atlantic, Science of The Total Environment, Vol 790, 10, 2021, https://doi.org/10.1016/j.scitotenv.2021.148009  