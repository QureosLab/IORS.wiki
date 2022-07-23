# Feature extraction in digital image   
- Spectral vs. Spatial  
- Spectral feature extraction  
  - For an image matrix of dimension $`m \times n \times p`$, spectral feature extraction reduces the data set into $`m \times n \times k`$  (k < p)  
  - So, this is a type of _**dimension reduction**_  
  - Why dimension reduction?  
     - Original dimensionality is too high for the information content (e.g. hyperspectral data)  
     - To extract imporant or meaningful information from the data, which is difficult to see in the original features  
     - To reduce the data volume  (DR is used for data compression, too)      
  - Examples include band ratio, various indecies, principal component analysis (PCA), minimum noise fraction (MNF), etc.  

# PCA

- Original image  
[[https://user-images.githubusercontent.com/108613686/179773763-f7b6835d-73cb-4f3f-b0c8-a0b985f583b8.png| width = 200px]]  

- Red, green, and blue  
[[https://user-images.githubusercontent.com/108613686/179775591-93ab84b0-7713-40c7-a4db-f59f4d4b5928.png|width=200px]] [[https://user-images.githubusercontent.com/108613686/179775610-08dc6a64-1c1d-4e67-b7a1-87109e1e9a66.png|width=200px]] [[https://user-images.githubusercontent.com/108613686/179775629-493e7916-f82c-4c8a-8496-56ade4255717.png|width=200px]]  

- PC1, PC2, and PC3  
[[https://user-images.githubusercontent.com/108613686/179773786-976f7c8a-065c-4e8e-a455-c3142a57d3df.png|width = 200px]] [[https://user-images.githubusercontent.com/108613686/179773810-60b6e4d0-3f25-4a7c-8b42-d59c6f0e6884.png|width = 200px]] [[https://user-images.githubusercontent.com/108613686/179773829-1a995c77-d820-48f0-b4db-d97c98b4350f.png|width = 200px]]  

- Original image (left) and reconstructed from PC1 and PC2 (PC3 removed) (right)   
[[https://user-images.githubusercontent.com/108613686/179773763-f7b6835d-73cb-4f3f-b0c8-a0b985f583b8.png| width = 200px]]  [[https://user-images.githubusercontent.com/108613686/179773849-27343be7-b5ea-418f-81ed-d3409e5e2b87.png|width= 200px]] 

# Various Indecies  
- Normalized Vegetation Difference Index (NDVI) 
  - The original data ($`m \times n \times p`$) reduces to $`m \times n \times 1`$  
  - When $`\rho_{NIR}`$ and $`\rho_{Red}`$ means the reflectance in near-infrared and red spectral region,   
```math
 NDVI = \frac{\rho_{NIR} - \rho_{Red}}{\rho_{NIR} + \rho_{Red}}
```  

- Reflectance spectrum   
  [[https://user-images.githubusercontent.com/108613686/180584419-50d6df35-cd66-40a0-a5d9-c18362774244.png|width = 600px]] 
[(source: ScienceDirect)](https://www.sciencedirect.com/topics/earth-and-planetary-sciences/spectral-reflectance)  

- RGB vs. NDVI  
  [[https://user-images.githubusercontent.com/108613686/180584393-d0e72564-ad8e-4390-aad6-dc9f37e8c9ab.png|width = 600px]]  
[(Guan, S., Fukami, K., Matsunaka, H., Okami, M., Tanaka, R., Nakano, H., ... & Takahashi, K. (2019). Assessing correlation of high-resolution NDVI with fertilizer application level and yield of rice and wheat crops using small UAVs. Remote Sensing, 11(2), 112.)](https://www.mdpi.com/2072-4292/11/2/112)  




- Normalized Burn Ratio (NBR)  
  - When $`\rho_{NIR}`$ and $`\rho_{SWIR}`$ means the reflectance in near-infrared and short-wave infrared spectral region.  
```math
 NBR = \frac{\rho_{NIR} - \rho_{SWIR}}{\rho_{NIR} + \rho_{SWIR}}
```

  [[https://user-images.githubusercontent.com/108613686/180359680-65114017-924f-4535-830b-18636707474e.png|width = 550px]]  

- Many more indices (mainly for land area)  

  [[https://user-images.githubusercontent.com/108613686/180360664-74c6fb1f-6983-415d-bed6-f0aaa5a061dd.png|width = 600px]]    
[Source: Sishodia, R. P., Ray, R. L., & Singh, S. K. (2020). Applications of remote sensing in precision agriculture: A review. Remote Sensing, 12(19), 3136.](https://www.mdpi.com/2072-4292/12/19/3136)  

- Indices in meteorological satellites  
  - Himawari-8 products  
  - cve(convection), dms(day microphysics), dnc(natural color), ngt(night microphysics), arm(air mass), dsl(snow fog), etc.  
  - July, 22nd, 2022 (9AM in Korean standard time)  

  [[https://user-images.githubusercontent.com/108613686/180362513-a0174f4c-3d03-4daa-b8e2-23c655a0b5fe.png|width = 800px]]  

