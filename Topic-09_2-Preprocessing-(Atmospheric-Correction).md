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
  - Assuming diffuse surface, energy at a given wavelength scattered in cones of solid angle $`E_{\lambda}  W/(m^2 \cdot sr)`$
  - For solar zenith angle 𝜃_𝑡:𝐸_𝜆 cos⁡𝜃_𝑡
  - Over range of wavelengths 𝐸_𝜆 cos⁡𝜃_𝑡 (∆𝜆)
  - Fraction reflected from a Lambertian surface 𝑅_𝑠
  - Available scattered radiance of a pixel, 𝐿_𝑟:
      - 𝐿_𝑟=𝐸_𝜆  cos⁡〖𝜃_𝑡 (∆𝜆)〗 𝑅_𝑠/𝜋 (assuming that it can scatter over the hemisphere)

