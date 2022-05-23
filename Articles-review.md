# 1. "COCO-Stuff: Thing and Stuff Classes in Context"

Article: https://arxiv.org/pdf/1612.03716.pdf

Article covered staff classes subject,  which allow to explain important
aspects of an image (scene type, which
thing classes are likely to be present and their location
(through contextual reasoning), physical attributes, material types and geometric properties of the scene). Article authors introduced an efficient stuff annotation protocol based on superpixels, which leverages the original thing annotations.

Stuff classes -> grass and sky

What contributions were made?

* introduced COCO-Stuff, which augments the original COCO
dataset with stuff annotations
* introduced an annotation protocol for COCO-Stuff which leverages the existing
thing annotations and superpixels. Both the
quality and efficiency of this protocol was demonstrated.
* Using COCO-Stuff, the role of stuff from multiple angles was analyzed
    * the importance of stuff and thing classes in terms of their surface cover and how frequently they are
mentioned in image captions
    * the spatial relations between stuff and things, highlighting the rich contextual relations that make COCO-Stuff unique
    * the performance of a modern semantic segmentation method on thing and stuff classes was compared

## **Defining things and stuff**

**Things:** characteristic shapes (car, cat,
phone), occur
at characteristic sizes with little variance, thing classes have identifiable parts

**Stuff:**  is amorphous (sky, grass, water), stuff regions are highly variable in size, stuff
classes do not have identifiable parts (a piece of grass is still grass, but a
wheel is not a car), are typically not countable, have no clearly defined instances, are typically
highly textured


Thoughts about an article?
1. In terms of my thesis, does it make sense to concentrate on stuff if we have certain categories for labelling?