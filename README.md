# EIGENVALUES-AND-EIGENVECTORS
## Aim:
To write a python program to find the Eigenvalues and Eigen Vectors
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
```
Step 1: Start the program.
Step 2: Import the NumPy library using import numpy as np.
Step 3: Get the matrix elements from the user and store them in a NumPy array.
Step 4: Using np.linalg.eig(), find the eigenvalues and eigenvectors of the given matrix and display the results.
Step 5: Stop the program.
```

## Program:
```
#Program to find the eigen values and eigen vectors.
#Developed by: VARSHA.S
#RegisterNumber: 212225040482

import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
a= np.array([[2,2],[1,3]])
values,vectors=np.linalg.eig(a)
print('Eigen values are {} and Eigen Vectors are {} '.format(values,vectors))
```

## Output:


<img width="1283" height="332" alt="image" src="https://github.com/user-attachments/assets/99bc36db-953b-47a7-b4f3-bc4b552d5bbf" />


## Result:
Thus the Eigenvalue and Eigenvector is successfully solved using python program
