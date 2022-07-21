# Intervention by the atmosphere  

  [[https://user-images.githubusercontent.com/108613686/179930849-c52b9432-5eec-4f1e-8a9e-dfda13f82d4e.png|width=550px]]  
- The atmosphere is a medium consisting of a variety of gases and aerosols between satellite sensors and the Earth’s surface.  

# Atmospheric layers  
  [[https://user-images.githubusercontent.com/108613686/180099723-94320b39-ab48-485f-b40d-f7ed3e909774.png|width=500px]]  
- The [troposphere](https://scied.ucar.edu/learning-zone/atmosphere/troposphere) is the lowest layer of our atmosphere (대류권). Starting at ground level, it extends upward to about 10 km (6.2 miles or about 33,000 feet) above sea level. We humans live in the troposphere, and nearly all weather occurs in this lowest layer. Most clouds appear here, mainly because 99% of the water vapor in the atmosphere is found in the troposphere. [Air pressure drops, and temperatures get colder, as you climb higher in the troposphere](https://scied.ucar.edu/learning-zone/atmosphere/change-atmosphere-altitude).    

- The next layer up is called the [stratosphere](https://scied.ucar.edu/learning-zone/atmosphere/stratosphere) (성층권). The stratosphere extends from the top of the troposphere to about 50 km (31 miles) above the ground. The infamous ozone layer is found within the stratosphere. Ozone molecules in this layer absorb high-energy ultraviolet (UV) light from the Sun, converting the UV energy into heat. Unlike the troposphere, the stratosphere actually gets warmer the higher you go! That trend of rising temperatures with altitude means that air in the stratosphere lacks the turbulence and updrafts of the troposphere beneath. Commercial passenger jets fly in the lower stratosphere, partly because this less-turbulent layer provides a smoother ride. The jet stream flows near the border between the troposphere and the stratosphere.  

- Above the stratosphere is the [mesosphere](https://scied.ucar.edu/learning-zone/atmosphere/mesosphere) (중간권). It extends upward to a height of about 85 km (53 miles) above our planet. Most meteors burn up in the mesosphere. Unlike the stratosphere, temperatures once again grow colder as you rise up through the mesosphere. The coldest temperatures in Earth's atmosphere, about -90° C (-130° F), are found near the top of this layer. The air in the mesosphere is far too thin to breathe (the air pressure at the bottom of the layer is well below 1% of the pressure at sea level and continues dropping as you go higher).  

- The layer of very rare air above the mesosphere is called the [thermosphere](https://scied.ucar.edu/learning-zone/atmosphere/thermosphere) (열권). High-energy X-rays and UV radiation from the Sun are absorbed in the thermosphere, raising its temperature to hundreds or at times thousands of degrees. However, the air in this layer is so thin that it would feel freezing cold to us! In many ways, the thermosphere is more like outer space than a part of the atmosphere. Many satellites actually orbit Earth within the thermosphere! Variations in the amount of energy coming from the Sun exert a powerful influence on both the height of the top of this layer and the temperature within it. Because of this, the top of the thermosphere can be found anywhere between 500 and 1,000 km (311 to 621 miles) above the ground. Temperatures in the upper thermosphere can range from about 500° C (932° F) to 2,000° C (3,632° F) or higher. The aurora, the Northern Lights and Southern Lights, occur in the thermosphere.  


# Atmospheric gases  
  [[https://user-images.githubusercontent.com/108613686/180099081-1405baca-b196-4034-9c80-a25f7572c04a.png|width=500px]]  

  [[https://user-images.githubusercontent.com/108613686/180099129-f9bebd32-f9df-4d8b-af15-e80d397b8ec1.png|width = 500px]]  

# Aerosols  
  [[https://user-images.githubusercontent.com/108613686/180099215-80d6b567-a375-476a-8bb8-90e434082b37.png|width = 500px]]  

- Basic properties of aerosols  
  - Atmospheric aerosols are solid or liquid particles or both suspended in air with diameters between about 0.002 µm to about 100 µm.  
  - Interaction of the particulate matter (aerosols and clouds particles) with electromagnetic radiation is controlled by the particle size, composition, mixing state, shape and amount.  
  - Atmospheric particles vary greatly in sources, production mechanisms, sizes, shapes, chemical composition, amount, distribution in space and time, and how long they survive in the atmosphere (i.e., lifetime)  

- Primary and secondary aerosols  
  - **Primary atmospheric aerosols** are particulates that emitted directly into the atmosphere (for instance, sea-salt, mineral aerosols (or dust), volcanic dust, smoke and soot, some organics).  
  - **Secondary atmospheric aerosols** are particulates that formed in the atmosphere by gasto-particles conversion processes (for instance, sulfates, nitrates, organics)  

- Classification of aerosols  
  - **By location in the atmosphere**: stratospheric and tropospheric aerosols  
  - **By geographical location**: marine(maritime), continental, rural, industrial, polar, desert aerosols, etc.  
  - **By producer**: anthropogenic sources (biomass burning, gas to particle conversion; industrial processes; agriculture’s activities), and natural (sea-salt, dust storm, biomass burning, volcanic debris, gas to particle conversion)  

# Atmospheric scattering  
 The size parameter is defined as  
```math
\chi = \frac{2\pi r}{\lambda}
```
, where $`r`$ is the radius of the sphere.  

- Rayleigh scattering  
  - If $`\chi`$ is smaller than 0.01, the _Rayleigh scattering_ formulas are valid. 
  - Rayleigh scattering is easy to handle in remote sensing because its priciples are easily understood.  
  - The only variable is the optical depth, which is quite stable globally.  

  [[https://user-images.githubusercontent.com/108613686/180102582-21f63f43-7fc8-43ed-a5a9-1056891b96a4.png|width = 300px]]  [[https://user-images.githubusercontent.com/108613686/180102907-5a131f6f-a480-4576-8efd-871e5fb610a0.png|width = 300px]]  

- Mie scattering  
  - If the particle size is very close to the wavelength (i.e. 0.1 < $`\chi`$ <50), such as the most aerosol particles in the atmosphere, their scattering behavior can be characterized by **Mie scattering**.  
  [[https://user-images.githubusercontent.com/108613686/180103364-0d28eaf0-eba1-4bf6-80b5-14057456c9cf.png|width = 500px]]  

# Atmospheric absorption  
- Gas absorption  
  - Absorption is caused mainly by atmospheric gases such as water vapor, ozone, and oxygen, as well as aerosols.  
  - For most multispectral sensors, we are concerned mainly with water vapor and ozone since other gases absorb energy in a very narrow spectral range in the optical region and their concentrations are quite stable.  

- Impact of water vapor (left) and ozone (right)  
  [[https://user-images.githubusercontent.com/108613686/180103921-6b1fb41a-ca6e-4248-9fee-75056559ffd3.png|width=400px]] [[https://user-images.githubusercontent.com/108613686/180103844-98570375-e44b-4b5a-87bf-22bb33cf0f0b.png|width= 400px]]  

- Vertical profile of ozone  
  [[https://user-images.githubusercontent.com/108613686/180104043-82fe0aa5-55f9-4c73-9b69-70c49cb09e34.png|width=600px]]  

- Vertical profile of water vapor  
  [[https://user-images.githubusercontent.com/108613686/180104221-87dbb5e3-fced-4605-81db-2f458898f1f3.png|width = 600px]]  

- Total transmittance of a standard atmosphere  
  [[https://user-images.githubusercontent.com/108613686/180104130-2c238c67-babd-4f68-a550-a5942a79cbaa.png|width=600px]]  

- Downward solar radiation and the attenuation by atmospheric gases  
  [[https://user-images.githubusercontent.com/108613686/180104317-cc59390a-29f5-4d7d-9d4d-f3bd810087db.png|width = 600px]]  






