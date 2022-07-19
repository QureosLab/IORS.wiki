# Active vs. Passive Sensors  
   [[https://user-images.githubusercontent.com/108613686/179657686-7187f480-b069-40e3-a44f-509182b027e9.png|width = 550px]]  
    [source: NASA](https://gpm.nasa.gov/education/images/active-and-passive-remote-sensing-diagram)  
   
   [[https://user-images.githubusercontent.com/108613686/179657872-b17b6f74-e150-4b0b-b4b4-bb0de125c3a1.png|width = 550px]]  
    [source: Wikipedia](https://en.wikipedia.org/wiki/Remote_sensing)  

- Passive sensors  
  - Detect electromagnetic radiation that is naturally reflected (visible, near-infrared, shortwave infrared) or emitted (thermal infrared) by objects  
  - Energy source = sun  
- Active sensors  
  - Detect electromagnetic radiation that is backscattered from objects that are irradiated from artificially generated energy sources  
  - Energy sources = Radio, Sound, or Light Detection and Ranging systems  


# Scanning vs. Imaging  
- Scanning System  
  - System that senses a scene point by point (e.g., small areas within the scene) along successive lines over a finite time  
  - Involves movement of either the entire sensor or of one or more of its components  
- Non-Scanning System (~ Framing system)  
  - Sensors that either don’t sweep (e.g., laser) or that produce an image instantaneously (e.g., camera, eye, TV) 

- Imaging  
    - System that measures the intensity of radiation as a function of position on the Earth’s surface so that a 2D-image of radiation intensity can be generated (e.g., cameras, scanners)  
- Non-Imaging  
    - Either does not measure the intensity of radiation or does not do so as a function of position on the Earth’s surface (average of signal strength, etc.; 1D)   

# Imaging system  

- Frame grabber  

  [[https://user-images.githubusercontent.com/108613686/179640457-72ff7554-5214-47e9-a357-60a2435b7773.png| width = 500px]]  
(http://www.eomonline.com/EOM_Jul05/article.php?Article=department3)


- Whiskbroom  (across-track sensor)  
  [[https://user-images.githubusercontent.com/108613686/179659931-d745a41e-1ebb-43ba-8067-1d3144decbcb.png|width = 350px]]  [[https://user-images.githubusercontent.com/108613686/179660087-d1615ed9-adf5-493e-97b3-d9c330de9305.png| width=350px]]  
  - Utilizes a mirror that sweeps in a direction perpendicular to the flight path  
  - As mirror sweeps across the path, EMR directed via the optics into a series of mirrors and prisms  
  - EMR split into its various wavelengths and focused onto detectors  
  - Detectors measure EMR from point on ground, storing the value as a digital number   
  - Image built of multiple rows of discrete ground segments called “pixels” through the forward motion of the platform  

  [[https://user-images.githubusercontent.com/108613686/179640731-4168199e-7557-4e2e-aad5-487734008cd6.png|width = 450px]]  

- Pushbroom (along-track sensor)  

  - Uses a one-dimensional array of charged couple devices aligned in a direction perpendicular to the flight direction  
  - Each CCD aimed at a specific point on the ground with the neighboring CCD viewing the neighboring ground location  
  - Entire line of image data (line of pixels) acquired simultaneously  

  [[https://user-images.githubusercontent.com/108613686/179640932-12af87f2-56b9-4db9-b214-418dd5db8937.png|width = 250px]] [[https://user-images.githubusercontent.com/108613686/179641065-9f3bdb3d-0333-4d92-8716-81883fdab704.png|width = 300px]]  






