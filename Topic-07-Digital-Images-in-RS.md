# Raster vs. Vector  
- Raster  
  - A format of digital data that is stored in a regular grid cells (e.g. images)  
  - Great redundancy for sparse data  
  - Easy for using with other data sets  
- Vector  
  - A representation of data by coordinates of each data point  
  - Adventageous for sparse data  

$`~~~~`$  [[https://user-images.githubusercontent.com/108613686/181007596-8c422f11-aaf7-4b3f-bcca-dbbf51dafb89.png|width = 450px]]  


# Digital image terminologies  

  [[https://user-images.githubusercontent.com/108613686/179666651-cb114c6b-490a-4a41-81f6-d441b7cf4065.png|width = 550px]] 

- Digital RS data are stored as a matrix (array) of digital numbers, whereby each pixel has a location value (row i and column j) in the matrix and a brightness value (BV) for each of the individual spectral bands (k) goes to $`BV_{i, j, k}`$  
- Pixel : each cell in a regular grid  
- Columns and Rows (행렬) are sometimes called as Samples and Lines.    
- Digital Number (DN)  
  [[https://user-images.githubusercontent.com/108613686/179667330-d120a3ec-b366-4453-8520-a89da29ed4ba.png|width = 450px]]  
- n spectral bands are registered to one another  
  - i and j for a pixel are the same in all bands  
  - a pixel’s BV may vary from band to band  

# Formats for Image Matrix  
  [[https://user-images.githubusercontent.com/108613686/180354148-32e95103-4ab6-49b4-9211-0a0dcc73c3cc.png|width = 500px]]  

  [[https://user-images.githubusercontent.com/108613686/180353708-d5683246-2034-4c79-8c8a-6b90590cb7ea.png|width = 500px]]  


# Representing Colors  
- True, false, and panchromatic (monochromatic) images  
  [[https://user-images.githubusercontent.com/108613686/179762977-65730134-f36b-4c24-a76d-d3d46d1e41fa.png| width=550px]]  

- Panchromatic images (전정색)   
  [[https://user-images.githubusercontent.com/108613686/179764392-98d39eaa-a052-4670-897c-f55d0e1c5d96.png |width=550px]]  
  - If airborne cameras use black/white film or satellite sensors use a single band, it produces panchromatic image (gray scale image)  

- Color composite (색합성)  
  [[https://user-images.githubusercontent.com/108613686/179764694-f76bf408-d294-420b-af58-d69187e5c36f.png |width=250px]]  
  - Many colors are formed by combining color primaries in various proportions  
  - Same principles apply to producing color images taken from airborne cameras or satellite sensors  

- Greyscale vs. RGB 
  - Greyscale is typically used to display a single band  
  - RGB (“Red”, “Green”, “Blue”) images can display 3 bands, corresponding to the red, green and blue phosphors on a monitor.  
  [[https://user-images.githubusercontent.com/108613686/179765456-4294fa40-1ebe-4b87-ab74-6f33d621a322.png|width = 600px]] 

- True color (천연색) and false color (위색) images  
  - True color image- the color of the image is the same as the color of the object imaged.  
  - A false color image is one in which the R,G, and B values do not correspond to the true colors of red, green and blue. The most commonly seen false-color images display the very-near infrared as red, red as green, and green as blue.  
  - For instance, different types of vegetation might appear as blue, red, green or yellow. Intuitively, vegetation would appear green.  
  - Vegetation appear red in this color composite.    
  [[https://user-images.githubusercontent.com/108613686/179766122-09af29ae-c29e-49ff-971d-0949b1a17658.png|width = 400px]]  


# 4 types of image resolutions  
- Spatial resolution (공간해상도)  
  [[https://user-images.githubusercontent.com/108613686/179665557-6c1719ea-7a4c-4e93-b95d-ca56e4d97043.png|width=700px]]  
  - Spatial: pixel size; The size of the smallest possible feature that can be detected.   
  - In a digital image, the resolution is limited by the pixel size, i.e. the smallest resolvable object cannot be smaller than the pixel size.  
  - Fine or high resolution image refers to one with a small resolution size. Fine details can be seen in a high resolution image.  
  - Coarse or low resolution image is one with a large resolution size, i.e. only coarse features can be observed in the image.  
  - Aerial photo has higher resolution  
  - The image resolution and pixel size are not equivalent.  
  [[https://user-images.githubusercontent.com/108613686/179762217-42033ce5-a885-4a88-805a-ff9c50dee45c.png| width=600px]] 

- Temporal resolution (시간해상도)   
  [[https://user-images.githubusercontent.com/108613686/179760761-010b25c2-6cac-4aae-9208-f13dbd1ee25a.png|width=700px]]  
  - How frequent a given location on the earth surface can be imaged by imaging system.  
  - For satellite image, it can be regular (satellites are orbiting the earth in regular time interval)  
  - Revisit period or revisit time (time taken for a satellite to come back to the initial poisition)  

- Spectral resolution (분광해상도)   
  - The number, wavelength position and width of spectral bands a sensor has  
  - A band is a region of the EMR to which a set of detectors are sensitive.   
  - Multi-spectral sensors have a few, wide bands(several spectral bands)  
  - Hyper-spectral sensors have a lot of narrow bands (hundreds of spectral bands)  
  [[https://user-images.githubusercontent.com/108613686/179766600-2c1b9a43-8bec-4f4f-9c5b-41714dfae3ee.png |width=650px]]  
  [[https://user-images.githubusercontent.com/108613686/179766860-e1e3291b-4167-47bd-a838-38bb0abdf942.png |width=650px]]  

  - full width at half maximum (FWHM)  
  [[https://user-images.githubusercontent.com/108613686/179769115-6475d52c-12c1-4e0e-98be-ffe7ee92368a.png|width = 400px]]  
[(source: Wikipedia)](https://en.wikipedia.org/wiki/Full_width_at_half_maximum)  


- Radiometric resolution (복사 또는 방사해상도)   
  - The radiometric resolution of an imaging system describes its ability to discriminate very slight differences in energy (intensity level)  
  - It depends on:  
    1. Radiance range-bits/pixel  
    2. Signal to noise ratio (S/N) of the detector. The ratio of the level of the signal carrying real information to that carrying spurious information as a result of defects in the system.  

  [[https://user-images.githubusercontent.com/108613686/179767733-ae197843-f9c2-4cf0-8136-937934630758.png|width=650px]]  
  - The finer the radiometric resolution of a sensor, the more sensitive it is to detecting small differences in reflected or emitted energy.  


[(Source: Slideplayer.com)](https://slideplayer.com/slide/4802059/)  


# Examples  

![image](https://user-images.githubusercontent.com/108613686/179761395-90ac8425-fbcd-4e59-bbef-2c2c5323d183.png)



