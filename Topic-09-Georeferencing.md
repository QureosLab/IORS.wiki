# Terminologies  
- Georeferencing (지리참조) : activity to assign a spatial coordinate to each data point (either for raster of vector data)  
  - Georeferencing may or may not involve image resampling into a regular grid format.  
  - However, practically, georeferencing means image warping based on Ground Control Points (GCPs)  
- Geocoding = georeferencing  
- Geometric correction (기하보정) : activity to adjust spatial coordinates of data points so that they can have the right coordinates   
  - Geomtric correction does not warp image based on arbitrary functions.  

# Finding correct coordinates vs. representing them in a regular grid  
  - Finding correct coordinates of each data point (pixel in case of raster data)  
  -  

# Sensor modelling  
 [[https://user-images.githubusercontent.com/108613686/179870959-5153ca1d-3a1b-459f-b9e1-2bdef48aa0c0.png|width = 450px]]  
- Exterior orientation (6 parameters)  
  - X, Y, Z : sensor's position vector in 3D space  
  - omega, phi, kappa : attitude of the sensor (roll, pitch, yaw)  
  [[https://user-images.githubusercontent.com/108613686/179871103-623e1389-23c1-4727-831e-6f23bbddf711.png|width = 300px]]      [[https://user-images.githubusercontent.com/108613686/179871118-736012d6-096c-44d0-8ad2-fdd1ebb61db5.png|width = 300px]] 

- Interior orientation (> 4 parameters)  
  - focal length  
  - principle point offset (x, y)  
  - radial distortion  
  - etc.  

  [[https://user-images.githubusercontent.com/108613686/179871503-33db3270-fb36-4457-bc47-06d3bc322cae.png|width = 450px]]  

# Image warp or resampling  

 



