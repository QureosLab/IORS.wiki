## Radiometric calibration
- Activity that convert DN to radiance
- Usually done in a lab environment prior to the launch (or flight)
- It takes a linear form of
   L = a(DN - b)
   - where a is gain and b is the offset (or dark current) 
- But for a satellite sensor, the prelaunch calibration coefficients often do not hold in space

## On-board calibration
- Radiometric calibration conducted in satellite payload after launch
- The targets are various : solar radiation, moon, deep space
- It requires a significant part for onboard calibration

## Vicarious calibration
- A calibration activity that uses pseudo-reference or reference in a distance
- Pseudo invariant calibration sites (PICS)
- Calibration sites (observation towers, RadCalNet, CEOS cal/val sites etc.)
- Absolute vs. Relative?
- Involves radiative transfer simulation



## Why do atmospheric correction?
1. Relating measurements to surface properties
   - Atmosphere interference (primarily ozone and water vapor)
2. Visual interpretation impacted
   - Scattering increases inversely to wavelength
3. For quantitative use
   - Band ratios (commonly used for simple analyses) produce biased results due to wavelength (i.e. band specific) dependent scattering (both for DN and radiance data)
4. Consistency in analysis
   - Different dates/times of acquisition of image and ground reference data
   - Multitemporal and modeling studies can confound atmospheric variation with surface changes
5. However, some applications do not require it
   - Example: Single image classification

## Cirrus Clouds over Mojave Desert
![image](https://github.com/QureosLab/IORS/assets/108613686/defd30f3-b70e-4e4d-85b2-0ca8387a17e3)

## Downward radiance by altitudes
![image](https://github.com/QureosLab/IORS/assets/108613686/3f2c1179-19c2-4451-bf46-9a5c8eba7626)

## Absorption by water vapor
![image](https://github.com/QureosLab/IORS/assets/108613686/ea3d3c01-006c-485a-b06d-766b777ec2a7)
(Barducci et al., 2004)

![image](https://github.com/QureosLab/IORS/assets/108613686/91aaba15-7cd2-495d-a9d8-43f8f74ca144)

![image](https://github.com/QureosLab/IORS/assets/108613686/a7ec343a-7d3e-4478-8c33-88b7452a62d7)

## Anatomy of sensed radiance
![image](https://github.com/QureosLab/IORS/assets/108613686/2b7b1425-23dc-4d17-80d8-cfccbaba5094)

## Solar irradiance
- Solar irradiance at Earth’s surface
  - Assuming diffuse surface, energy at a given wavelength scattered in hemisphere $`E_{\lambda}`$ (unit:  $`W/(m^2 \cdot sr)`$)
  - For solar zenith angle $`\theta_o`$ : $`E_{\lambda} cos(\theta_o)`$ 
  - Over a range of wavelengths 
  - Fraction reflected from a Lambertian surface : $`R_s`$
  - Available scattered radiance of a pixel, $`L_r`$:
      - $`L_r = E_{\lambda} cos(\theta_o) R_s / \pi `$
- Now assume a non-ideal atmosphere
  - $` L_t = R_s T_{u}(\theta_v) (E_o T_d(\theta_o) cos(\theta_o) + E_d)/\pi  + L_p `$

## Various AC softwares
  - ATREM (ATmospheric REMoval)
  - ATCOR (Atmospheric & Topographic CORrection)
  - ACORN (Atomspheric CORrection Now)
  - FLAASH (Fast Line-of-sight Atmospheric Analysis of Spectral Hypercubes): Based on MODTRAN
  - HATCH (High accuracy ATmospheric Correction for Hyperspectral data)
  - QUAC (Quick Atmospheric Correction)


