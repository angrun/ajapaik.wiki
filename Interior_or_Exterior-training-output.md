In this tests, we aimed to solve the problem of class labels inequality (having 400+ pictures for one label and 1500+ for different) and validate which approach produces the most accurate result

1. In the first approach we validated exterior_or_interior data using the initial state and not generating additional pictures for training
Set-up:
* exterior:
   * train: 1083
   * test:  465
* interior:
   * train: 260
   * test:  112 

All pictures are unique (for testing and training)
![result_interior_vs_exterior](https://user-images.githubusercontent.com/36757639/156922531-7303863b-40e1-4b2a-a828-8b4c976f7040.png)


2. In the second approach we validate exterior_or_interior data using the initial state and additionally generated pictures for interior label with a purpose to make pictures number between labels equal.

Set-up:
* exterior:
   * train: 1083
   * test:  465
* interior:
   * train: 1083 (823 generated)
   * test:  465 (353 generated)

All pictures are unique (for testing and training)
![result_interior_vs_exterior](https://user-images.githubusercontent.com/36757639/156937586-61dd80a7-f8d7-4440-9072-2ce3edbf31cf.png)


3.

Set-up:
* exterior:
   * train: 4500 (1083 original pictures count)
   * test:  1500 (465 original pictures count)
* interior:
   * train: 4500 (260 original pictures count)
   * test:  1500 (112 original pictures count)
![result_interior_vs_exterior](https://user-images.githubusercontent.com/36757639/156983461-e92e5839-fdb9-4a71-8d1f-b9580cb959b8.png)


4. 