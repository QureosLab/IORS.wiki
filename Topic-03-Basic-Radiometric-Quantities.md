# Radiance (Intensity)  

  * **Radiance** is defined as radiant energy in a given direction per unit time per 
unit wavelength (or frequency) range per unit solid angle per unit area perpendicular to 
the given direction.  
    - 복사휘도(輻射輝度)  
        - 바퀴살 복(輻)  
        - 빛날 휘 (ex: 輝煌燦爛(휘황찬란))    
        - 복사 = 방사 (放射), 놓을 방(放), 사방으로 나아가다  

```math
   dI_{\lambda} = \frac{dE_{\lambda}}{cos(\theta) \cdot d\Omega \cdot dt \cdot dA \cdot d\lambda}  
```

  - $`I_{\lambda}`$ is called **monochromatic** intensity.  

  - The unit of intensity (or radiance) is $` J sec^{-1} sr^{-1} m^{-2} \mu m^{-1} = W sr^{-1} m^{-2} \mu m^{-1} `$  

  [[https://user-images.githubusercontent.com/108613686/178381749-c5620543-c6e0-49f2-8317-eb83c8c83582.png |width=700px ]]  


  - **Solid angle** is the angle subtended at the center of a sphere by an area on its surface 
numerically equal to the square of the radius  
    - The units of solid angle is steradian (sr)  
    
```math
   \Omega = \frac{A}{r^2}  
```
 
 - A differential solid angle can be expressed as  
    $` d\Omega = \frac{dA}{r^2} = sin(\theta)d\theta d\phi `$   

 - using that a differential area is  
    $` dA = (r d\theta)(r sin(\theta) d\phi) `$   

 - Solid angle of a unit sphere is $`4\pi`$   

 - What is the solid angle of the Sun from the Earth?  
    - The distance from the Sun to the Earth, $`D=1.5 \times 10^8`$ km  
    - The radius of the Sun, $`R_{sun} = 6.96 \times 10^5 `$ km 

```math
 \Omega  = \frac{\pi R_s^2}{D^2} = 6.76 \times 10^{-5}  
```
  
 - Properties of intensity (or radiance)  
    - In general, intensity is a function of the coordinates ($`\overrightarrow{r}`$), direction($`\overrightarrow{\Omega}`$), wavelength, and time.  
    - Thus, it dependes on **seven** independent variables: **three** in space, **two** in angle, **one** in wavelength, and **one** in time.  
    - Intensity, as a function of position and direction, gives a complete description of the electromagnetic field.   
    - If intensity does not depend on the direction, the electromagnetic field is said to be **isotropic**.   
    - If intensity does not depend on position the field is said to be **homogeneous**.    

# Flux (irradiance)  

* **Flux** is defined as radiant energy in a given direction per unit time per unit wavelength (or frequency) range per unit area perpendicular to the given direction  
  - 복사조도(照度)  
  - 비칠 조 (ex: 조명(照明), 대조(對照))  

```math
   dF_{\lambda} = \frac{dE_{\lambda}}{dt \cdot dA \cdot d\lambda}  
```

* The units of flux is $` J sec^{-1} m^{-2} \mu m^{-1} = W m^{-2} \mu m^{-1} `$  

* Monochromatic flux is the integration of normal component of monochromatic intensity over a certain solid angle.  

```math
   F_{\lambda} = \int_{\Omega}^{} I_{\lambda} cos(\theta) d\Omega   
```

* Monochromatic upwelling (upward) hemispherical flux on a horizontal plane is the integration of the normal component of monochromatic intensity over the solid angle of the hemisphere.  

```math
   F_{\lambda}^{up} = \int_{2\pi}^{} I_{\lambda}^{up}(\overrightarrow{\Omega}) \overrightarrow{n} d\Omega   
   F_{\lambda}^{up} = \int_{0}^{2\pi}\int_{0}^{\pi/2} I_{\lambda}^{up}(\theta,\phi) cos(\theta) sin(\theta) d\theta d\phi  
                     = \int_{0}^{2\pi}\int_{0}^{1} I_{\lambda}^{up}(\theta,\phi) \mu d\mu d\phi   
```
   , where $`\mu = cos(\theta)`$  

  - Illustration of radiance cone and the normal   
     [[https://user-images.githubusercontent.com/108613686/178448264-73726cf1-f8eb-4806-80b3-fad206db22a7.png |width=300px]]  


* Spectral integration  
  
  - Radiative quantities can be spectrally integrated (e.g., in energy balance calculations: SW and LW).  
  - For example, the downwelling shortwave (SW) flux is  
```math
   F^{down} = \int_{0.1 \mu m}^{4.0 \mu m} F_{\lambda}^{down} d\lambda     
```

* Photosynthetically Active Radiation (PAR)  
  
  - designates the spectral range of solar light from 0.4 to 0.7 $`\mu`$m that photosynthetic organisms are able to use in the process of photosynthesis  
```math
   F_{PAR}^{down} = \int_{0.4 \mu m}^{0.7 \mu m} F_{\lambda}^{down} d\lambda     
```
# Other Photometric Unit  
* Luminous flux  
  - the measure of the perceived power of light  
  - luminous flux is adjusted to reflect the **varying sensitivity of the human eye** to different wavelengths of light  
  - The SI unit of luminous flux is _**lumen(lm)**_  

  [[https://user-images.githubusercontent.com/108613686/182489453-a4dfd0d9-b647-48a5-9ec7-ec52eb0570a0.png|width = 400px]]  

* Lumimous intensity   
  - a measure of the wavelength-weighted power emitted by a light source in a particular direction **per unit solid angle**   
  - unit: candela (cd) (=lm/sr)  

* Illuminance  
  - luminous flux per unit area    
  - unit : lux (lx) = lm/ m^2  
  - $` 1~lx = 1~lm/m^2 = 1~cd\cdot sr/m^2 `$  

* Conversion between the quantities  
  - 1 W (watt) = 683.0 lm (photopic) at 555 nm = 1700.0 lm (scotopic) at 507 nm  
  - 1 lm = 1.464 x 10-3 W at 555 nm = 1/(4π) candela (cd) (only if isotropic)  
  - 1 lm sec-1 (lumen seconds-1) = 1.464 x 10-3 J at 555 nm   
  - (Irradiance)  
  - 1 W m-2 = 10-4 W cm-2 = 6.83 x 102 lux (lx) at 555 nm  
  - 1 photon at 400 nm = 4.96 x 10-19 J  
  - 1 W m-2 at 400 nm = 1 J m-2 sec-1 = 3.3 µmol m-2 s21 = 3.3 µEinsten m-2 sec-1  
  - (Radiance)  
  - 1 W m-2 sr-1 = 6.83 x 102 lm m-2 sr-1 at 555 nm = 683 cd cm-2 at 555 nm  


# The Beer-Bouguer-Lambert law  

* **Extinction** and **emission** are two main types of the interactions between an electromagnetic radiation field and a medium (e.g., an atmosphere).   
  - Extinction : 감쇄 (소산)  
  - Emission : 방사  

* **Extinction** is a process that decreases the radiant intensity, while **emission** increases it.  
  - extinction = attenuation   

* Radiation is emitted by all bodies that have a temperature above absolute zero (O K) (often referred to as thermal emission).  

* Extinction is due to absorption and scattering.  
  - **Absorption** is a process that removes the radiant energy from an electromagnetic field and transfers it to other forms of energy.  
  - **Scattering** is a process that **_does not_** remove energy from the radiation field, but may redirect it.  

  [[https://user-images.githubusercontent.com/108613686/180438468-72b28d30-386a-4f97-8c4a-68882479c3e3.png|width = 550px]]  

* Beer-Bouguer-Lambert law (Beer's law in short)  
  - The fundamental law of extinction is the Beer-Bouguer-Lambert law, which states that the extinction process is linear in the intensity and amount of radiatively active matter, provided that the physical state (i.e., T, P, composition) is held constant.  
  - For a small volume $`\Delta V`$ of infinitesimal length $`ds`$ and area $`\Delta A`$ containing 
radiatively active matter, change in intensity along the path ds is proportional to the amount of matter in the path.  
  - **For extinction** : $` dI_{\lambda} = -\beta_{e, \lambda}I_{\lambda}ds `$  
  - **For emission** : $` dI_{\lambda} = \beta_{e, \lambda}J_{\lambda}ds `$  
    - where $`\beta_{e, \lambda}`$ is the **_volume extinction coefficient_** (LENGTH$`^{-1}`$) and $`J_{\lambda}`$ is the **_source function_**.  
    - Extinction coefficient  = absorption coefficient + scattering coefficient  
         namely, $` \beta_{e, \lambda} = \beta_{a, \lambda} + \beta_{s, \lambda} `$  

# Optical depth  

- Optical depth of a medium between points $`s_1`$ and $`s_2`$ is defined as  
  - $`\tau_{\lambda}(s_2;s_1) = \int_{s_1}^{s_2} \beta_{e, \lambda}(s)ds `$  

- If $`\beta_{e, \lambda}(s)ds `$ does not depend on position (called a homogeneous optical path), then 
  - $` \beta_{e, \lambda}(s)= \beta_{e, \lambda}~`$  and $`~ \tau_{\lambda}(s_2;s_1)  = \beta_{e, \lambda}(s_2-s_1) = \beta_{e, \lambda}\cdot s `$   

- For this case, the extinction law can be expressed as  
  - $` I_{\lambda} = I_0 \cdot exp(-\tau) = I_0 \cdot exp(-\beta_{e, \lambda}\cdot s)   `$   

  [[https://user-images.githubusercontent.com/108613686/180439899-f787fec8-c5e9-43da-bb28-73f329bb38e6.png|width = 500px]] 

