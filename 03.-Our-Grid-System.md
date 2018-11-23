# Introduction

*In this section, we explain how the layout of our digital platform is constructed and the rationale behind it.*

Our responsive layout grid adapts to screen size and orientation, ensuring consistency across layouts. The responsive UI is based on a column-variate grid layout. A simplified summary would be that the grid has 12 columns on desktop computers, 8 columns on tablets and 4 columns on handsets. Margins and spacing between columns vary, depending on the available screen width, but they are always fixed to a specific width. Only the columns have fluid widths. Se our Breakpoint System below for a more detailed explanation:


| Breakpoint Range in px  | Portrait | Landscape | Columns | Margins/gutters |
| ------------- | -------------   | -------------  | ---| ------------- |
| 0-359         | Small Handset   |                | 4  | 16 |
| 360-399       | Medium Handset  |                | 4  | 16 |
| 400-479       | Large Handset   |                | 4  | 16 |
| 480-599       | Large Handset   | Small Handset  | 4  | 16 |
| 600-719       | Small Tablet    | Medium Handset | 8  | 16 |
| 720-839       | Large Tablet    | Large Handset  | 8  | 24 |
| 840-959       | Large Tablet    | Large Handset  | 8  | 24 |
| 960-1023      |                 | Small Tablet   | 12 | 24 |
| 1024-1279     |                 | Large Tablet   | 12 | 32 |
| 1280-1359     | Computer Small  | Large Tablet   | 12 | 32 | 
| 1400-1600     | Computer XLarge |                | 12 | 40 |


# Baseline Grid & Spacing

An 8px baseline grid determines the spacing and sizes of our visual components to ensure that our layouts are visually balanced.

Smaller components, such as iconography and typography, can align to an increments of 8 grid (e.g. 2px or 4px).

![](Untitled-ad941217-df96-4238-8669-2469a82c7434.png)

The sizing of components and the spacing between them are based on the 8 point rule, to ensure a pleasing vertical rhythm and maintain consistency throughout the interface 

![](Untitled-6f68e24d-016a-4400-88c2-27f03d7a93cb.png)

Margins differ depending on the size of the viewport. On a mobile screen, margins are 16px wide and the width of the columns equal the remaining width of the viewport divided by 4.
