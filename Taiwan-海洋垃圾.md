# Marine Debris
## 河川排放垃圾的起始點
根據資料的經緯度網格點設定`o.seed_elements()`
## 垃圾基本參數
- 直徑 (diameter) [m]
- 重量 (mass) [kg]
- 密度 (density) [kg/m3]
- ...

# 資料
## 流場
### 地轉流場 (x_sea_water_velocity, y_sea_water_velocity)
#### CMEMS 
下載 CMEMS :　https://resources.marine.copernicus.eu/product-download/SEALEVEL_GLO_PHY_L4_MY_008_047
* 選擇資料的空間範圍
![image](https://user-images.githubusercontent.com/54256479/180588800-381d2987-c3a7-46ac-804b-ff057f6dd44f.png)
> * 經度選擇範圍必須介於-179.875到179.875之間，後續程式才可順利執行。  
* 選擇資料的時間範圍
![image](https://user-images.githubusercontent.com/54256479/180588821-5d7d119e-54c3-4e38-b6bc-d817127e018a.png)

* 選擇東西向流速變數 (ugos)，並下載存檔
![image](https://user-images.githubusercontent.com/54256479/180588841-99af7166-3022-47d6-80ca-f0d0ef6bfe1b.png)

* 下載東西向流速變數存檔，重複上面三個步驟，再下載南北向流速 (vgos)
![image](https://user-images.githubusercontent.com/54256479/180588853-c70ca4c9-7ca8-41ac-b102-b1515e43fb7b.png)

* Matlab 讀檔 : 
**[nc_to_mat.m](https://github.com/ja754969/Pacific-Opendrift/blob/master/pre_process/nc_to_mat.m)**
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
執行[topo_for_CMEMS.m](https://github.com/ja754969/Pacific-Opendrift/blob/master/pre_process/topo_for_CMEMS.m) (大約需執行一天可完成)  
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
## 執行[copy_CMEMS_rev.m](https://github.com/ja754969/Pacific-Opendrift/blob/master/pre_process/copy_CMEMS_rev.m)
設定`timex`變數  
```
timex=datetime(2001,01,01):datetime(2001,06,30);  
```  
datetime(2001,01,01) : datetime(年,月,日)  
* 使用地轉流的資料執行[copy_CMEMS_rev.m](https://github.com/ja754969/Pacific-Opendrift/blob/master/pre_process/copy_CMEMS_rev.m)  
* 執行[copy_CMEMS_rev.m](https://github.com/ja754969/Pacific-Opendrift/blob/master/pre_process/copy_CMEMS_rev.m)時，每半年 (前半年 : 一(Jan)到六(Jun)月; 後半年 : 七(Jul)到十二(Dec)月) 執行一次。  
* 地轉流資料格式 (資料夾 : `./pre_process/data`)
> * 東西方向流速資料 : CMEMS_ADT_u-current_Jan_to_Jun_2xxx.nc 或 CMEMS_ADT_u-current_Jul_to_Dec_2xxx.nc
> * 南北方向流速資料 : CMEMS_ADT_v-current_Jan_to_Jun_2xxx.nc 或 CMEMS_ADT_v-current_Jul_to_Dec_2xxx.nc
# 以Python使用[example_radionuclides_basic_for_surface.py](https://github.com/ja754969/Pacific-Opendrift/blob/master/example_radionuclides_basic_for_surface.py)進行軌跡模擬
## 基本參數設定
### 設定起始點的時間
```
# SEEDING
td=datetime(2000,6,1,0,0,0)
time = datetime(td.year, td.month, td.day, 0)
```
### 設定起始點的座標 (經緯度)  
```
latseed= 25.03;   lonseed= 122.24
```
* latseed : 緯度 [-59.875 59.875]  
* lonseed : 經度 [-179.875 179.875]  
### 設定軌跡數量
```
ntraj=1 # number of trajectory
```
### 設定起始點的下放深度
```
iniz=np.linspace(0.,0.,ntraj) # seeding the radionuclides in the upper 0m (surface) 
```
* iniz=np.linspace(0.,0.,ntraj) : 下放深度為0m  
### 設定起始點的下放半徑範圍(radius)
```
o.seed_elements(lonseed, latseed, z=iniz, radius=0,number=ntraj,time=time)
```
* radius : 起始點的下放半徑範圍 (每一個軌跡的起始點位置都相同)  
> * radius=0 : 起始點的下放半徑範圍為0m，如果radius=0，輸出檔案中每一個軌跡的經緯度起始點皆相同  
> * radius=1000 : 起始點的下放半徑範圍為1000m，如果不是設定radius=0，輸出檔案中每一個軌跡的經緯度起始點皆不相同  
### 設定執行參數
```
#%%
# Running model (save to nc file)
o.run(steps=360, time_step=timedelta(days=1), time_step_output=timedelta(days=1),outfile='example_radionuclides_output.nc')
```
* steps : 要模擬的時長 (以time_step為單位)
* time_step : 每一筆資料之間的時間間隔  
* time_step_output : 輸出的每一筆資料之間的時間間隔  
* outfile : 輸出的nc檔檔案名稱  
## 次要參數設定
### o.set_config() 內的所有參數，必須符合研究需求。  
https://opendrift.github.io/_modules/opendrift/models/basemodel.html#OpenDriftSimulation.set_config  

#### o.set_config()參數列表
```
o.list_configspec()
```
opendrift/opendrift/models/basemodel.py [[Ref]](https://github.com/OpenDrift/opendrift/blob/5980f83f9ea53c57cda1ef2420726aa0a695e732/opendrift/models/basemodel.py#L250)
(./envs/opendrift/Lib/site-packages/opendrift/models)
```
# type, default, min, max, enum, important, value, units, description
            'general:use_auto_landmask': {
                'type':
                'bool',
                'default':
                True,
                'description':
                'A built-in GSHHG global landmask is used if True, '
                'otherwise landmask is taken from reader or fallback value.',
                'level':
                self.CONFIG_LEVEL_ADVANCED
            },
            'general:coastline_action': {
                'type':
                'enum',
                'enum': ['none', 'stranding', 'previous'],
                'default':
                'stranding',
                'level':
                self.CONFIG_LEVEL_BASIC,
                'description':
                'None means that objects may also move over land. '
                'stranding means that objects are deactivated if they hit land. '
                'previous means that objects will move back to the previous location '
                'if they hit land'
            },
            'general:time_step_minutes': {
                'type':
                'float',
                'min':
                .01,
                'max':
                1440,
                'default':
                60,
                'units':
                'minutes',
                'level':
                self.CONFIG_LEVEL_BASIC,
                'description':
                'Calculation time step used for the simulation. The output time step may '
                'be equal or larger than this.'
            },
            'general:time_step_output_minutes': {
                'type':
                'float',
                'min':
                1,
                'max':
                1440,
                'default':
                None,
                'units':
                'minutes',
                'level':
                self.CONFIG_LEVEL_BASIC,
                'description':
                'Output time step, i.e. the interval at which output is saved. This must be larger than '
                'the calculation time step, and be an integer multiple of this.'
            },
            'seed:ocean_only': {
                'type':
                'bool',
                'default':
                True,
                'description':
                'If True, elements seeded on land will be moved to the closest '
                'position in ocean',
                'level':
                self.CONFIG_LEVEL_ADVANCED
            },
            'seed:number': {
                'type': 'int',
                'default': 1,
                'min': 1,
                'max': 100000000,
                'units': 1,
                'description': 'The number of elements for the simulation.',
                'level': self.CONFIG_LEVEL_BASIC
            },
            'drift:max_age_seconds': {
                'type': 'float',
                'default': None,
                'min': 0,
                'max': np.inf,
                'units': 'seconds',
                'description':
                'Elements will be deactivated when this age is reached',
                'level': self.CONFIG_LEVEL_ADVANCED
            },
            'drift:advection_scheme': {
                'type':
                'enum',
                'enum': ['euler', 'runge-kutta', 'runge-kutta4'],
                'default':
                'euler',
                'level':
                self.CONFIG_LEVEL_ADVANCED,
                'description':
                'Numerical advection scheme for ocean current advection'
            },
            'drift:current_uncertainty': {
                'type': 'float',
                'default': 0,
                'min': 0,
                'max': 5,
                'units': 'm/s',
                'description':
                'Add gaussian perturbation with this standard deviation to current components at each time step',
                'level': self.CONFIG_LEVEL_ADVANCED
            },
            'drift:current_uncertainty_uniform': {
                'type': 'float',
                'default': 0,
                'min': 0,
                'max': 5,
                'units': 'm/s',
                'description':
                'Add gaussian perturbation with this standard deviation to current components at each time step',
                'level': self.CONFIG_LEVEL_ADVANCED
            },
            'drift:horizontal_diffusivity': {
                'type': 'float',
                'default': 0,
                'min': 0,
                'max': 100000,
                'units': 'm2/s',
                'description': 'Add horizontal diffusivity (random walk)',
                'level': self.CONFIG_LEVEL_BASIC
            },
            'drift:wind_uncertainty': {
                'type': 'float',
                'default': 0,
                'min': 0,
                'max': 5,
                'units': 'm/s',
                'description':
                'Add gaussian perturbation with this standard deviation to wind components at each time step.',
                'level': self.CONFIG_LEVEL_ADVANCED
            },
            'drift:relative_wind': {
                'type': 'bool',
                'default': False,
                'description':
                'If True, wind drift is calculated for absolute wind (wind vector minus ocean surface current vector).',
                'level': self.CONFIG_LEVEL_ADVANCED
            },
            'drift:deactivate_north_of': {
                'type': 'float',
                'default': None,
                'min': -90,
                'max': 90,
                'units': 'degrees',
                'description':
                'Elements are deactivated if the move further north than this limit',
                'level': self.CONFIG_LEVEL_ADVANCED
            },
            'drift:deactivate_south_of': {
                'type': 'float',
                'default': None,
                'min': -90,
                'max': 90,
                'units': 'degrees',
                'description':
                'Elements are deactivated if the move further south than this limit',
                'level': self.CONFIG_LEVEL_ADVANCED
            },
            'drift:deactivate_east_of': {
                'type': 'float',
                'default': None,
                'min': -360,
                'max': 360,
                'units': 'degrees',
                'description':
                'Elements are deactivated if the move further east than this limit',
                'level': self.CONFIG_LEVEL_ADVANCED
            },
            'drift:deactivate_west_of': {
                'type': 'float',
                'default': None,
                'min': -360,
                'max': 360,
                'units': 'degrees',
                'description':
                'Elements are deactivated if the move further west than this limit',
                'level': self.CONFIG_LEVEL_ADVANCED
            },
```
opendrift/opendrift/models/oceandrift.py [[Ref]](https://github.com/OpenDrift/opendrift/blob/0e39ded3c17e724cf004383db85dd253ad1bd63a/opendrift/models/oceandrift.py#L26)
(./envs/opendrift/Lib/site-packages/opendrift/models)
```
# Defining the oil element properties
        ('wind_drift_factor', {'dtype': np.float32,
                               'units': '1',
            'description': 'Elements at surface are moved with this '
                'fraction of the vind vector, in addition to currents '
                'and Stokes drift',
                               'default': 0.02}),
        ('current_drift_factor', {'dtype': np.float32,
                                  'units': '1',
            'description': 'Elements are moved with this fraction of the '
                            'current vector, in addition to currents '
                            'and Stokes drift',
                               'default': 1}),
        ('terminal_velocity', {'dtype': np.float32,
                               'units': 'm/s',
            'description': 'Terminal rise/sinking velocity (buoyancy) '
                'in the ocean column',
                               'default': 0.})])
```
```
seed:wind_drift_factor              [0.02] float min: None, max: None [1] Elements at surface ...  
seed:current_drift_factor           [1] float min: None, max: None [1] Elements are moved w...  
seed:terminal_velocity              [0.0] float min: None, max: None [m/s] Terminal rise/sinkin...  
```
opendrift/opendrift/readers/basereader/consts.py [[Ref]](https://github.com/OpenDrift/opendrift/blob/ca2d28a4822eb5396965ff1b2412d39e59b4b2f6/opendrift/readers/basereader/consts.py#L2)
(./envs/opendrift/Lib/site-packages/opendrift/readers/basereader)
```
    'x_wind': {'valid_min': -50, 'valid_max': 50, 'units': 'm/s',
               'long_name': 'Component of wind along x-direction '
                            '(eastwards if projection is lonlat/Mercator)'},
    'y_wind': {'valid_min': -50, 'valid_max': 50, 'units': 'm/s',
        'long_name': 'Component of wind along y-direction (northwards if '
                      'projection is lonlat/Mercator)'},
    'x_sea_water_velocity': {'valid_min': -15, 'valid_max': 15,
        'units': 'm/s',
        'long_name': 'Component of ocean current along x-direction '
                     ' (eastwards if projection is lonlat/Mercator)'},
    'y_sea_water_velocity': {'valid_min': -15, 'valid_max': 15, 'units': 'm/s',
        'long_name': 'Component of ocean current along y-direction '
                      '(northwards if projection is lonlat/Mercator)'},
    'land_binary_mask': {'valid_min': 0, 'valid_max': 1,
                         'long_name': '1 is land, 0 is sea'},
    'sea_floor_depth_below_sea_level': {'valid_min': 0, 'valid_max': 12000,
                         'long_name': 'Depth of seafloor'},
    'ocean_vertical_diffusivity': {'valid_min': 0, 'valid_max': 1}
```
```
environment:constant:x_sea_water_velocity [None] float min: -15, max: 15 [m/s] Component of ocean c...  
environment:fallback:x_sea_water_velocity [None] float min: -15, max: 15 [m/s] Component of ocean c...  
environment:constant:y_sea_water_velocity [None] float min: -15, max: 15 [m/s] Component of ocean c...  
environment:fallback:y_sea_water_velocity [None] float min: -15, max: 15 [m/s] Component of ocean c...  
environment:constant:x_wind         [None] float min: -50, max: 50 [m/s] Component of wind al...  
environment:fallback:x_wind         [0] float min: -50, max: 50 [m/s] Component of wind al...  
environment:constant:y_wind         [None] float min: -50, max: 50 [m/s] Component of wind al...  
environment:fallback:y_wind         [0] float min: -50, max: 50 [m/s] Component of wind al...  
environment:constant:land_binary_mask [None] float min: 0, max: 1 [None] 1 is land, 0 is sea...  
environment:fallback:land_binary_mask [None] float min: 0, max: 1 [None] 1 is land, 0 is sea...  
environment:constant:sea_floor_depth_below_sea_level [None] float min: 0, max: 12000 [None] Depth of seafloor...  
environment:fallback:sea_floor_depth_below_sea_level [None] float min: 0, max: 12000 [None] Depth of seafloor...  
environment:constant:ocean_vertical_diffusivity [None] float min: 0, max: 1 [None] Use constant value f...  
environment:fallback:ocean_vertical_diffusivity [0.0001] float min: 0, max: 1 [None] Fallback value for o...  
```
opendrift/opendrift/models/radionuclides.py [[Ref]](https://github.com/OpenDrift/opendrift/blob/e965d10a9cc21620ab181a1d9182aa214754c19a/opendrift/models/radionuclides.py#L74)
(./envs/opendrift/Lib/site-packages/opendrift/models)
```
        'ocean_mixed_layer_thickness': {'fallback': 50},
        'sea_water_temperature': {'fallback': 10, 'profiles': True},
        'sea_water_salinity': {'fallback': 34, 'profiles': True},
        'upward_sea_water_velocity': {'fallback': 0},
        'conc3': {'fallback': 1.e-3},
```
```
environment:constant:ocean_mixed_layer_thickness [None] float min: None, max: None [None] Use constant value f...  
environment:fallback:ocean_mixed_layer_thickness [50] float min: None, max: None [None] Fallback value for o...  
environment:constant:sea_water_temperature [None] float min: None, max: None [None] Use constant value f...  
environment:fallback:sea_water_temperature [10] float min: None, max: None [None] Fallback value for s...  
environment:constant:sea_water_salinity [None] float min: None, max: None [None] Use constant value f...  
environment:fallback:sea_water_salinity [34] float min: None, max: None [None] Fallback value for s...  
environment:constant:upward_sea_water_velocity [None] float min: None, max: None [None] Use constant value f...  
environment:fallback:upward_sea_water_velocity [0] float min: None, max: None [None] Fallback value for u...  
environment:constant:conc3          [None] float min: None, max: None [None] Use constant value f...  
environment:fallback:conc3          [0.001] float min: None, max: None [None] Fallback value for c...  
```
opendrift/opendrift/models/oceandrift.py [[Ref]](https://github.com/OpenDrift/opendrift/blob/0e39ded3c17e724cf004383db85dd253ad1bd63a/opendrift/models/oceandrift.py#L117)
(./envs/opendrift/Lib/site-packages/opendrift/models)
```
            'drift:vertical_advection': {'type': 'bool', 'default': True, 'description':
                'Advect elements with vertical component of ocean current.',
                'level': self.CONFIG_LEVEL_BASIC},
            'drift:vertical_mixing': {'type': 'bool', 'default': False, 'level': self.CONFIG_LEVEL_BASIC,
                'description': 'Activate vertical mixing scheme with inner loop'},
            'vertical_mixing:timestep': {'type': 'float', 'min': 0.1, 'max': 3600, 'default': 60,
                'level': self.CONFIG_LEVEL_ADVANCED, 'units': 'seconds', 'description':
                'Time step used for inner loop of vertical mixing.'},
            'vertical_mixing:diffusivitymodel': {'type': 'enum', 'default': 'environment',
                'enum': ['environment', 'stepfunction', 'windspeed_Sundby1983',
                 'windspeed_Large1994', 'gls_tke','constant'], 'level': self.CONFIG_LEVEL_ADVANCED,
                 'units': 'seconds', 'description': 'Algorithm/source used for profile of vertical diffusivity. Environment means that diffusivity is aquired from readers or environment constants/fallback.'},
            'vertical_mixing:background_diffusivity': {'type': 'float', 'min': 0, 'max': 1, 'default': 1.2e-5,
                'level': self.CONFIG_LEVEL_ADVANCED, 'units': 'm2s-1', 'description':
                'Background diffusivity used below mixed layer for wind parameterisations.'},
            'vertical_mixing:TSprofiles': {'type': 'bool', 'default': False, 'level':
                self.CONFIG_LEVEL_ADVANCED,
                'description': 'Update T and S profiles within inner loop of vertical mixing. This takes more time, but may be slightly more accurate.'},
            'drift:wind_drift_depth': {'type': 'float', 'default': 0.1,
                'min': 0, 'max': 10, 'units': 'meters',
                'description': 'The direct wind drift (windage) is linearly decreasing from the surface value (wind_drift_factor) until 0 at this depth.',
                'level': self.CONFIG_LEVEL_ADVANCED},
            'drift:stokes_drift': {'type': 'bool', 'default': True,
                'description': 'Advection elements with Stokes drift (wave orbital motion).',
                'level': self.CONFIG_LEVEL_ADVANCED},
            'drift:use_tabularised_stokes_drift': {'type': 'bool', 'default': False,
                'description': 'If True, Stokes drift is estimated from wind based on look-up-tables for given fetch (drift:tabularised_stokes_drift_fetch).',
                'level': self.CONFIG_LEVEL_ADVANCED},
            'drift:tabularised_stokes_drift_fetch': {'type': 'enum', 'enum': ['5000', '25000', '50000'], 'default': '25000',
                'level': self.CONFIG_LEVEL_ADVANCED, 'description':
                'The fetch length when using tabularised Stokes drift.'},
            'general:seafloor_action': {'type': 'enum', 'default': 'lift_to_seafloor',
                'enum': ['none', 'lift_to_seafloor', 'deactivate', 'previous'],
                'description': '"deactivate": elements are deactivated; "lift_to_seafloor": elements are lifted to seafloor level; "previous": elements are moved back to previous position; "none"; seafloor is ignored.',
                'level': self.CONFIG_LEVEL_ADVANCED},
            'drift:truncate_ocean_model_below_m': {'type': 'float', 'default': None,
                'min': 0, 'max': 10000, 'units': 'm',
                'description': 'Ocean model data are only read down to at most this depth, and extrapolated below. May be specified to read less data to improve performance.',
                'level': self.CONFIG_LEVEL_ADVANCED},
             'seed:z': {'type': 'float', 'default': 0,
                    'min': -10000, 'max': 0, 'units': 'm',
                'description': 'Depth below sea level where elements are released. This depth is neglected if seafloor seeding is set selected.',
                'level': self.CONFIG_LEVEL_ESSENTIAL},
            'seed:seafloor': {'type': 'bool', 'default': False,
                'description': 'Elements are seeded at seafloor, and seeding depth (z) is neglected.',
                'level': self.CONFIG_LEVEL_ESSENTIAL},
```
opendrift/opendrift/models/radionuclides.py [[Ref]](https://github.com/OpenDrift/opendrift/blob/5980f83f9ea53c57cda1ef2420726aa0a695e732/opendrift/models/radionuclides.py#L109)
(./envs/opendrift/Lib/site-packages/opendrift/models)
```
# TODO: descriptions and units must be added in config setting below 
            'radionuclide:transfer_setup': {'type': 'enum',
                'enum': ['Sandnesfj_Al','Bokna_137Cs', '137Cs_rev', 'custom'], 'default': '137Cs_rev',
                'level': self.CONFIG_LEVEL_ESSENTIAL, 'description': ''},
            'radionuclide:slowly_fraction': {'type': 'bool', 'default': False,
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},
            'radionuclide:irreversible_fraction': {'type': 'bool', 'default': False,
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},
            'radionuclide:dissolved_diameter': {'type': 'float', 'default': 0,
                'min': 0, 'max': 100e-6, 'units': 'm',
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},
            'radionuclide:particle_diameter': {'type': 'float', 'default': 5e-6,
                'min': .45e-6, 'max': 63.e-6, 'units': 'm',
                'level': self.CONFIG_LEVEL_ESSENTIAL, 'description': 'Mean particle diameter. Determines the settling velocity.'},
            'radionuclide:particle_diameter_uncertainty': {'type': 'float', 'default': 1e-7,
                'min': 0, 'max': 100e-6, 'units': 'm',
                'level': self.CONFIG_LEVEL_ESSENTIAL, 'description': 'Standard deviation of particle size distribution.'},
            'radionuclide:particlesize_distribution': {'type':'enum',
                'enum': ['normal','lognormal'], 'default':'normal',
                'level':self.CONFIG_LEVEL_ADVANCED, 
                'description':'Distribution of particle diameter around a mean value at seeding, NB: not at sorption!'},
            'seed:LMM_fraction': {'type': 'float','default': .1,
                'min': 0, 'max': 1, 'units': '1',
                'level': self.CONFIG_LEVEL_ESSENTIAL, 'description': 'Fraction of initial discharge released as LMM species'},
            'seed:particle_fraction': {'type': 'float','default': 0.9,
                'min': 0, 'max': 1, 'units': '1',
                'level': self.CONFIG_LEVEL_ESSENTIAL, 'description': 'Fraction of initial discharge released as particle species'},
            'seed:total_release': {'type': 'float','default': 100.e9,
                'min': 0, 'max': 1e36, 'units': 'Bq',
                'level': self.CONFIG_LEVEL_ESSENTIAL, 'description': 'Total release (Bq)'},

            # Species
            'radionuclide:species:LMM': {'type': 'bool', 'default': True,
                'level': self.CONFIG_LEVEL_BASIC, 'description': 'Toggle LMM species'},
            'radionuclide:species:LMMcation': {'type': 'bool', 'default': False,
                'level': self.CONFIG_LEVEL_BASIC, 'description': ''},
            'radionuclide:species:LMManion': {'type': 'bool', 'default': False,
                'level': self.CONFIG_LEVEL_BASIC, 'description': ''},
            'radionuclide:species:Colloid': {'type': 'bool', 'default': False,
                'level': self.CONFIG_LEVEL_BASIC, 'description': ''},
            'radionuclide:species:Humic_colloid': {'type': 'bool', 'default': False,
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},
            'radionuclide:species:Polymer': {'type': 'bool', 'default': False,
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},
            'radionuclide:species:Particle_reversible': {'type': 'bool', 'default': True,
                'level': self.CONFIG_LEVEL_BASIC, 'description': ''},
            'radionuclide:species:Particle_slowly_reversible': {'type': 'bool', 'default': False,
                'level': self.CONFIG_LEVEL_BASIC, 'description': ''},
            'radionuclide:species:Particle_irreversible': {'type': 'bool', 'default': False,
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},
            'radionuclide:species:Sediment_reversible': {'type': 'bool', 'default': True,
                'level': self.CONFIG_LEVEL_BASIC, 'description': ''},
            'radionuclide:species:Sediment_slowly_reversible': {'type': 'bool', 'default': False,
                'level': self.CONFIG_LEVEL_BASIC, 'description': ''},
            'radionuclide:species:Sediment_irreversible': {'type': 'bool', 'default': False,
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},

            # Transformations
            'radionuclide:transformations:Kd': {'type': 'float', 'default': 2.0,
                'min': 0, 'max': 1e9, 'units': 'm3/kg',
                'level': self.CONFIG_LEVEL_BASIC, 'description': ''},
            'radionuclide:transformations:Dc': {'type': 'float', 'default': 1.16e-5,
                'min': 0, 'max': 1e6, 'units': '',
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},
            'radionuclide:transformations:slow_coeff': {'type': 'float', 'default': 1.2e-7,
                'min': 0, 'max': 1e6, 'units': '',
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},

            # Sediment
            'radionuclide:sediment:sedmixdepth': {'type': 'float', 'default': 1,
                'min': 0, 'max': 100, 'units': 'm',
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},
            'radionuclide:sediment:sediment_density': {'type': 'float', 'default': 2600,
                'min': 0, 'max': 10000, 'units': 'kg/m3',
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},
            'radionuclide:sediment:effective_fraction': {'type': 'float', 'default': 0.9,
                'min': 0, 'max': 1, 'units': '',
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},
            'radionuclide:sediment:corr_factor': {'type': 'float', 'default': 0.1,
                'min': 0, 'max': 10, 'units': '',
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},
            'radionuclide:sediment:porosity': {'type': 'float', 'default': 0.6,
                'min': 0, 'max': 1, 'units': '',
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},
            'radionuclide:sediment:layer_thick': {'type': 'float', 'default': 1,
                'min': 0, 'max': 100, 'units': 'm',
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},
            'radionuclide:sediment:desorption_depth': {'type': 'float', 'default': 1,
                'min': 0, 'max': 100, 'units': 'm',
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},
            'radionuclide:sediment:desorption_depth_uncert': {'type': 'float', 'default': .5,
                'min': 0, 'max': 100, 'units': 'm',
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},
            'radionuclide:sediment:resuspension_depth': {'type': 'float', 'default': 1,
                'min': 0, 'max': 100, 'units': 'm',
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},
            'radionuclide:sediment:resuspension_depth_uncert': {'type': 'float', 'default': .5,
                'min': 0, 'max': 100, 'units': 'm',
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},
            'radionuclide:sediment:resuspension_critvel': {'type': 'float', 'default': .01,
                'min': 0, 'max': 1, 'units': 'm/s',
                'level': self.CONFIG_LEVEL_ADVANCED, 'description': ''},
```
### o.seed_elements()
```
o.seed_elements(lonseed, latseed, z=..., radius=..., number=..., time=..., density=..., neutral_buoyancy_salinity=...,
                        wind_drift_factor=..., current_drift_factor=..., terminal_velocity=..., origin_marker=..., specie=...)
```
```
seed:origin_marker                  [0] float min: None, max: None [None] An integer kept cons...  
seed:diameter                       [0.0] float min: None, max: None [m] Seeding value of dia...  
seed:neutral_buoyancy_salinity      [31.25] float min: None, max: None [[]] Seeding value of neu...  
seed:density                        [2650.0] float min: None, max: None [kg/m^3] Seeding value of den...  
seed:specie                         [0] float min: None, max: None [] Seeding value of spe...  
```
```
'seed:z': {'type': 'float', 'default': 0,
                    'min': -10000, 'max': 0, 'units': 'm',
                'description': 'Depth below sea level where elements are released. This depth is neglected if seafloor seeding is set selected.',
                'level': self.CONFIG_LEVEL_ESSENTIAL},
```

# 將模擬軌跡以MATLAB處理 : [read_output_nc.m](https://github.com/ja754969/Pacific-Opendrift/blob/master/read_output_nc.m)
```
filename = 'example_radionuclides_output.nc';
```
* 讀取自[example_radionuclides_basic_for_surface.py](https://github.com/ja754969/Pacific-Opendrift/blob/master/example_radionuclides_basic_for_surface.py)輸出的nc檔
* 執行[read_output_nc.m](https://github.com/ja754969/Pacific-Opendrift/blob/master/read_output_nc.m)


---
# References
- Dagestad, K.-F., Röhrs, J., Breivik, Ø., and Ådlandsvik, B.: OpenDrift v1.0: a generic framework for trajectory modelling, Geosci. Model Dev., 11, 1405-1420, https://doi.org/10.5194/gmd-11-1405-2018, 2018.
- Strand K.O., Huserbråten M., Dagestad K.-F., Mauritzen C., Grøsvik B.E., Nogueira L.A., Melsom A., Röhrs J., Potential sources of marine plastic from survey beaches in the Arctic and Northeast Atlantic, Science of The Total Environment, Vol 790, 10, 2021, https://doi.org/10.1016/j.scitotenv.2021.148009
> - Keywords: oceanic backtracking simulations, marine plastic
> - Marine (macroscopic) litter is transported faster than microplastics, and in more diverse directions.
- Van der Mheen, M., Pattiaratchi, C., Cosoli, S., & Wandres, M. (2020). Depth-dependent correction for wind-driven drift current in particle tracking applications. Frontiers in Marine Science, 7, 305.
> - Keywords: particle tracking, surface drift, surface current vertical shear, wind-driven drift current, ocean surface drifters, high-frequency radar, Stokes drift  
- Laxague, N. J., Özgökmen, T. M., Haus, B. K., Novelli, G., Shcherbina, A., Sutherland, P., ... & Molemaker, J. (2018). Observations of near‐surface current shear help describe oceanic oil and plastic transport. Geophysical Research Letters, 45(1), 245-249.
> - Keywords: transport of debris


