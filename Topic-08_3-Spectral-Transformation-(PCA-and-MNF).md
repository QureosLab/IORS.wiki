# Data matrix  
- The image matrix $`M~<l \times m \times d> `$  
- Transformed into the data matrix $` D~< (l \cdot m) \times d>`$   
- where $` n= l\cdot m `$  


# Principal Component Analysis  

- Calculating covariance matrix  
  [[https://user-images.githubusercontent.com/108613686/180944854-00af5996-ee12-4992-81bf-b4f520ce60f5.png|width = 450px]]  

- Eigenvalue decomposition 
  - $`~~ C = V \Lambda V^{-1}  `$  
    - $`V <d \times n> `$  
    - $`\Lambda <n \times n> `$   
  - when $`C`$ is symmetric  

    $`~~ C = V \Lambda V^{T}  `$  

  - Assume a transformation $`e`$  

    $`~~ Y = Xe   `$  

  - then  
    
    $` Cov(Y) = \frac{1}{n} Y^{T}Y    `$  

    $`~~~~~~~~~~~~~~~= \frac{1}{n}  (Xe)^{T}Xe   `$  

    $`n \cdot Cov(Y) = e^{T}X^{T}X e   `$  

    $`~~~~~~~~~~~~~~~ = e^{T} V \Lambda V^{T} e  `$

 







