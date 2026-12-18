---
title: "Top-Down Modeling"
excerpt: "Designing and 3D printing a custom ultrasound probe holder for an ER nurse using a top-down modeling approach."
header:
  image: /assets/img/TDM/Initial_prototype_v2.png
  teaser: /assets/img/TDM/Initial_prototype_v2.png

gallery:
  - url: /assets/img/TDM.jpeg
    image_path: /assets/img/TDM.jpeg
    alt: "Presenting the models"

  - url: /assets/img/TDM/Initial_prototype_v2_sideView.png
    image_path: /assets/img/TDM/Initial_prototype_v2_sideView.png
    alt: "Second design iteration"

permalink: /portfolio/Top-Down-Modeling/
---

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfd0a612fc7ac3007a?mode=embed" width="800" height="600" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>

## Introduction

The purpose of this project was to design and manufacture a custom ultrasound probe holder for Ellie, an ER nurse with a partial hand amputation. Ellie currently uses tape to attach an ultrasound probe to her hand when locating a patient's vein for IV insertion. The problem with tape is that the probe can shift over time or when pressure is applied. It also looks makeshift in a clinical setting. The goal was to create a more professional and reusable holder while maintaining Ellie's existing wrist mobility.

Using a hybrid modeling approach, also known as top-down modeling, in Fusion 360, I modified multiple components within the context of an assembly. The 3D scan of Ellie's hand and the ultrasound probe models were used as references to determine the geometry of the custom components.

## Design Requirements

- Accommodate both ultrasound probe sizes.
- Position the probe close to Ellie's palm.
- Preserve wrist mobility.
- Minimize probe displacement when pressure is applied.
- Use materials and finishes appropriate for skin contact and compatible with germicidal wipes.
- Model at least two custom components using existing assembly geometry.
- Provide a professional alternative to tape.

## Design Process

### First Iteration

The initial design consisted of three main components: two custom 3D printed nylon components and an off the shelf 22 mm silicone wristband. The geometry of Ellie's hand determined the curvature of the supporting components, while the ultrasound probe models determined their placement and orientation. The dimensions of the silicone wristband were also used to design the attachment features.

Nylon was selected because of its rigidity and suitability for polymer selective laser sintering (PSLS). Each printed component had an extending feature that could be inserted into the silicone wristband.

Keeping the components separate rather than combining them into one body allowed the holder to be disassembled for cleaning and made it easier to put on and remove.

![First design iteration](/assets/img/TDM/Design_one.png)

*Figure 1. Initial design utilizing two custom nylon components and a silicone wristband.*

### Second Iteration

For the second iteration, I redesigned the attachment mechanism while continuing to use PSLS printing to manufacture the rigid nylon components. Instead of relying on a silicone wristband, nylon webbing and adjustable strap hardware were usedd.

The revised design uses a contoured support that sits against Ellie's hand. The nylon strap wraps around the assembly and ultrasound probe, allowing the user to adjust the tension and secure the probe against the supporting component.

The advantage of this approach is that the retention mechanism does not rely entirely on the holder having a precise fit around the probe. Adjusting the strap provides greater flexibility when accommodating different probe geometries and positioning the probe close to the palm.

![Second design iteration](/assets/img/TDM/Initial_prototype_v2.png)

*Figure 2. Second prototype mounted on the plaster model of Ellie's hand.*

![Second iteration side view](/assets/img/TDM/Initial_prototype_v2_sideView.png)

*Figure 3. Side view showing the positioning of the ultrasound probe and the contoured hand support.*

An additional strap configuration was explored by wrapping the webbing around the assembly twice. This distributes the tension across a larger portion of the holder and provides another method of securing the ultrasound probe.

![Alternative strap configuration](/assets/img/TDM/proto.png)

*Figure 4. Prototype with two passes of nylon webbing around the assembly.*

## Off-the-Shelf Components

Using off-the-shelf components reduced the number of custom parts that needed to be manufactured and allowed for easier replacement of individual components.

- [22 mm silicone wristband](https://www.amazon.com/dp/B07DF64JWJ) (first iteration)
- Nylon webbing
- Adjustable strap hardware
- Side-release buckle

![Nylon webbing](/assets/img/TDM/nylon_wrap.png)

*Figure 5. Nylon webbing used in the second design iteration.*

![Assembly components](/assets/img/TDM/assembly_parts.png)

*Figure 6. Off-the-shelf buckle and strap adjustment components.*

![Strap adjustment mechanism](/assets/img/TDM/METAL.png)

*Figure 7. Nylon webbing routed through the strap adjustment mechanism.*

## Manufacturing and Material Selection

Both design iterations were manufactured using polymer selective laser sintering (PSLS). Nylon was selected because the supporting components needed to be rigid enough to maintain the position of the ultrasound probe while remaining relatively lightweight.

An advantage of PSLS is that the surrounding powder acts as a support during the printing process. This allowed the curved geometry of the holder to be manufactured without additional support structures.

Since the holder is intended for a medical environment, skin contact and compatibility with germicidal wipes are important considerations. Although nylon provides the structural properties needed for the prototype, the textured surface of the printed parts and the woven nylon straps may make cleaning more difficult.

Further testing of the specific nylon material, surface finish, and compatibility with disinfectants would be necessary before the device could be used in a clinical environment.

## Prototype Testing and Limitations

The second prototype was assembled on the plaster model of Ellie's hand to evaluate the fit and positioning of the ultrasound probe. The prototype demonstrated how an adjustable strap could be used to secure the supporting components and position the probe close to the palm.

One advantage of the second design is the ability to adjust the strap tension rather than relying solely on the geometry of the printed components. However, additional testing with both ultrasound probe sizes and under applied pressure would be necessary to determine how effectively the design prevents probe displacement.

The plaster model also does not fully represent the movement or deformation of Ellie's hand during use.

If I had more time, I would further refine the strap configuration, improve the distribution of pressure across the hand, and investigate a smoother and more easily disinfected strap material. I would also evaluate whether incorporating a controlled degree of freedom would improve the ability to position the ultrasound probe while maintaining its stability.

After Ellie demo day: After testing the prototype in person with Ellie, she did not appreciate the restriction in her wrist and believed the nylon straps to be hard to clean. Overall, this design would not be ideal for her needs as it needs to be easy to use as well as easy to remove and clean. As stated before I would improve this configuration by not have the lofted shell of her wrist and hand on her hand. Additionally I think the orientation of the probes was not what Ellie wanted ultimately, and so other models were a lot better for her. I think I would simply redesign my model and create a third version that relies more on a band(like an Apple Watch band **sadly mine was stolen in Madrid when i was with Tyler dove in spain** ) and incorporate magnets, and have the probe stick outwards. On the project itself, I really enjoyed making something that would impact someone's life, however I agree that one demo day made it difficult to come up with one good model for Ellie. I still very much enjoyed this project, as I was able to explore my CAD skills (sorry for using the 3d sketch, and splines).

**I did not remember to take a photo of Ellie using my device, I apologize, I was really focused on hearing what she had to say and trying to make my device work

## CAD Model

The embedded Fusion 360 model below shows the original design.

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf90a6767a3114a26a?mode=embed" width="100%" height="600" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" frameborder="0"></iframe>Material choice for skin contact and wipe compatibility

Version 2:
<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfd0a612fc7ac3007a?mode=embed" width="800" height="600" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>
