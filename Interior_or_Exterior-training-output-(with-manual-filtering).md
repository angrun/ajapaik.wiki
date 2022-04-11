As a next step we decided to perform manual filtering with interior_exterior labels. Our strategy was to take under consideration all images where there was at least 1 label "interior" or "exterior". Motivation behind it was that our first strategy "choosing images where given label was present the most times" was not able to always produce correct results. For some images (despite the labels) it was false positive. We wanted to verify how much better could be the result if we fully filter images manually.

Before manual filtering:

* interior: **3794**
* exterior: **8813**

After manual filtering:

* interior: **1892**
* exterior: **4221**

For evaluation following set up was used:

Not manually filtered images

* interior
    * test:
    * train:
* exterior
    * test:
    * train:


Manually filtered images

* interior
    * test: 378
    * train: 1514
* exterior
    * test: 844
    * train: 3377

![result_interior_vs_exterior](https://user-images.githubusercontent.com/36757639/162794298-7d83b9fd-22fa-4271-b381-421185e56001.png)

