As a next step we decided to perform manual filtering with interior_exterior labels. Our strategy was to take under consideration all images where there was at least 1 label "interior" or "exterior". Motivation behind it was that our first strategy "choosing images where given label was present the most times" was not able to always produce correct results. For some images (despite the labels) it was false positive. We wanted to verify how much better could be the result if we fully filter images manually.

Before manual filtering:

* interior: **3794**
* exterior: **8813**

After manual filtering:

* interior: **1892**
* exterior: **4221**

For evaluation following set up was used:

### Not manually filtered images

* interior
    * test: 260
    * train: 120
* exterior
    * test: 1083
    * train: 465

<img width="1295" alt="Screenshot 2022-04-11 at 20 17 31" src="https://user-images.githubusercontent.com/36757639/162794630-5ca69879-5dad-42c2-af80-e3a128853f74.png">


### Manually filtered images

* interior
    * test: 378
    * train: 1514
* exterior
    * test: 844
    * train: 3377
<img width="1295" alt="Screenshot 2022-04-11 at 20 17 31" src="https://user-images.githubusercontent.com/36757639/162794298-7d83b9fd-22fa-4271-b381-421185e56001.png">


From the evaluation it is clearly seen that training with manually filtered images produced much higher results (given the fact that images count was not equal).

We wanted to verify what was the % of incorrectly labelled images (within those that were labelled automatically). Here are the results:
