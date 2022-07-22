# Acquisition Platforms

- Ground-based  (tower, ladder, truck, etc)  
- Airborne (aircraft, drone, kite, etc)  
- Space-borne (satellite, space station, etc)  

# Taxonomy of satellite  
- By weight  
  - Large satellite (> 1000 kg), medium-sized satellite (> 500 kg), micro-satellite (> 10 kg), nano-satellite (> 1kg), small satellite  
  - There is no unanimous criteria on this classification  
- By sensors  
  - Optical (visible light, passive), radar (microwave, active), gravity, microwave (microwave, passive), infrared (passive)  
- By usage  
  - earth observation (EO), communication, GPS, AIS, outer space observation  
  [[https://user-images.githubusercontent.com/108613686/179867882-984cd939-d359-4eef-8c4f-dcfaf8fd13cc.png|width = 400px]]  
- By purposes (among EO satellites)  
  - **Atmosphere**: meteorological (mostly on a geostationary orbit for typhoon, cloud, water vapor), atmospheric gas (CO2), trace gas (ozone, NO2)    
  - **Terrestrial**: forestry (lidar, optical, SAR), hydrologocial (soil moisture, microwave), sand dust   
  - **Ocean**: ocean color (optical), sea surface height (for ocean current, altimeter), sea ice (SAR, LiDAR), surface temeperature (infrared)   
  - **General**: radiation budget (for albedo estimation), gravity (for underwater topography e.g. GRACE satellite)  


# Satellite orbits  
- Kepler's laws of planetary motion  
  - Satellite orbital period(주기) is proportional to satellite altitude.  

 [[https://user-images.githubusercontent.com/108613686/179513268-85868781-ba9f-4404-b662-93aa31c44c3d.png |width=300px]]    $`T = 2\pi \sqrt{\frac{r^3}{\mu}}`$
 
, where  
$`~~~~~~~~~~`$ $`T`$ : orbital period (time for  1 cycle)  
$`~~~~~~~~~~`$ $`r`$ : semi-major axis  = $`a + r_e`$  
$`~~~~~~~~~~`$ $`a`$ : satellite altitude  
$`~~~~~~~~~~`$ $`r_e`$ : radius of the earth (6,380 km)  
$`~~~~~~~~~~`$ $`\mu`$ : Earth's gravitational constant ($`3.986 \times 10^{14}~m^3s^{-2}`$)  

  

- Elements of elliptical orbit  
  [[https://user-images.githubusercontent.com/108613686/179517298-e71ed99a-7e58-4322-8eb6-bc67e343bab1.png |width= 400px]]  

  - $`a`$ : semi-major axis  
  - $`i`$ : inclination = orbital elevation angle  
  - $`\Omega`$ : longitude  
  - $`\omega`$ : argument of perigee  
  - $`a\nu`$ : true anomaly  
  - $`e`$ : eccentricity (이심률)  
  - Apogee (원지점)  
    - furthest point from Earth  
  - Perigee (근지점)   
    - closest point to Earth  
  - Ascending/Descending node  
    - equitorial crossings 


- Ground track  
 [[https://user-images.githubusercontent.com/108613686/179519450-4253bd22-f3ed-4429-bc6c-0f3114f5c40a.png |width = 550px]]  
(Martin, 2014, An introduction to Ocean Remote Sensing, Cambridge Univ. Press)  

- Orbits in 3D-track on earth surface  
   [[https://user-images.githubusercontent.com/108613686/179520954-bb0fbe2a-a054-4523-a9ea-62be347a025e.png|width=400px]]  
  - The point where the position vector from the Earth's center cuts the Earth surface is called the **sub-satellite point**.   
  - The trace of the sub-satellite point is called **ground track**.  
  - During one orbital revolution the ground track makes a sort of **sinesoid**.  
  - The maximum latitude is equal to the inclination (or $`180\degree - i`$)  
  - In the next revolution this pattern is shifted _westward_ by $`\Delta\lambda = 15\degree \times T`$ (in hours)  
  - For low Earth orbits: $`\Delta\lambda = 23\degree`$  
  - When the sub-satellite point is withtin a **visibility circle** of a ground station, it can be **seen** (and tracked) from the station.   

# Major satellite orbits  
[[https://user-images.githubusercontent.com/108613686/179522187-75d8f0f7-744e-49d3-8c06-c38fa6d3db3d.png |width = 520px]]  
  - Geosynchronous orbit : 35,800 km above equator, $`i \neq 0 \degree`$    
  - Geostationary orbit : $`i = 0 \degree`$   
    - almost full hemisphere observation  
  - Sun synchronous orbit (태양동기궤도) :
    - synonym to polar orbit (usage: polar orbiting satellites, polar orbiters)  
    - crosses a given latitude at the same local time each day  
    - almost same solar illumination of each scene  
  [[https://user-images.githubusercontent.com/108613686/179526998-33beb73a-801b-4a00-b971-96085778062c.png |width=550px]]  


- Video illustration  
  - [Orbit simulations](https://www.youtube.com/watch?v=PZAkiXNJIqc)  
  - [Sun synchronous orbit simulation](https://www.youtube.com/watch?v=ylvgxNF3C0c)  

- Groundtracks of Topex Poseidon Altimetric satellite  
  [[https://user-images.githubusercontent.com/108613686/179523249-2bcdac0e-1be3-4f5f-be45-a1976c6483d3.png |width=550px]]  
  - Ground track for a single orbit and ground track pattern traced out in one day for the prograde orbit with 66 degree inclination.  
  - Repeat orbit  

- Landsat orbit  
  [[https://user-images.githubusercontent.com/108613686/179523778-67765c8b-c697-4e41-aeae-0abdc8e658a6.png |width = 350px]]  

- Groundtrack of Landsat-8  
  [[https://user-images.githubusercontent.com/108613686/179524534-98c1e24a-e94a-4e42-8b25-9a8219f5ea7d.png |width = 400px]]  

# Examples 
- GOES satellite (geostationary)  
  [[https://user-images.githubusercontent.com/108613686/179660716-ff34770c-da00-41d9-95ba-046528d5a8a8.png|width = 600px]]  

- Landsat 1-3  
  [[https://user-images.githubusercontent.com/108613686/179664439-c35c9663-3995-4d54-b640-4627ba257020.png|width = 600px]]  
  - Sun-synchronous, circular orbit  
  - Nominal altitude: 919 km  
  - Orbital inclination: 99º (nearly polar; crosses equator at 9 degree)  
  - 1 orbit/103 min. 14 orbits/day  
  - Position below spacecraft moves: → 2,875 km/orbit → 40,250 km/day  
  - Orbit 15 is displaced from orbit 1 at equator by 159 km → 18 days later, orbit 252 falls directly over orbit 1 → ~ 26 km of overlap between successive orbits  
  - Path & Row World Reference System (WRS) → 57,784 scenes each 185 km wide and 170km long  

[source: Slideplayer.com](https://slideplayer.com/slide/12268273/)  
