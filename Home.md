# Redeye Optic Design System

***Version: 1.0***

# The 8 point Rule

We use increments of 8 to define all measuring aspects of our design system. Dimensions, padding, margins, color steps. All these elements are determined by using 8 as a base number. The obvious advantages to this restriction are:

**Fewer decisions = less time**

By limiting our options, we reduce uncertainties and subsequently speed up our development process.

**Consistent UI**

When all of our measurements follow the same rules we maintain consistency, thereby strengthening the quality of our visual platform.

## Why the number 8?

Measuring with increments of 8 offers a good amount of options, whereas a 6 point system would encumber us with too many variables and a 10 point system would be too limiting. 

**Case:**

Utilizing an even number like 8 to size and space elements makes scaling for a wide variety of devices easy and consistent. For example, devices that have a 1.5x resolution won't render an odd number cleanly. Scaling 5px by 1.5x will result in a half pixel offset, causing an unintentional blur effect.

However, the majority of popular screen sizes are divisible by 8 which makes for an easy fit. 

## Value

**For our Development Team:**

- Efficiency, less decisions to make while maintaining a quality rhythm between elements and components.
- A simple system of communication between designers and developers. A developer can easily identify an 8pt increment instead of having to measure each time.

**For our Users:** 

- Consistent aesthetic to the brand generates trust.
- No blurry half-pixel offsets on their preferred device.

# Our Grid System

## Introduction

*In this section, we explain how the layout of our digital platform is constructed and the rationale behind it.*

Our responsive layout grid adapts to screen size and orientation, ensuring consistency across layouts. The responsive UI is based on a column-variate grid layout. A simplified summary would be that the grid has 12 columns on desktop computers, 8 columns on tablets and 4 columns on handsets. Margins and spacing between columns vary, depending on the available screen width, but they are always fixed to a specific width. Only the columns have fluid widths. Se our Breakpoint System below for a more detailed explanation:

[Breakpoint System](https://www.notion.so/acb288f95fd24e1190e31f120ebfed8b)

## Baseline Grid & Spacing

An 8px baseline grid determines the spacing and sizes of our visual components to ensure that our layouts are visually balanced.

Smaller components, such as iconography and typography, can align to an increments of 8 grid (e.g. 2px or 4px).

![](Untitled-ad941217-df96-4238-8669-2469a82c7434.png)

**The sizing of components and the spacing between them are based on the 8 point rule, to ensure a pleasing vertical rhythm and maintain consistency throughout the interface** 

![](Untitled-6f68e24d-016a-4400-88c2-27f03d7a93cb.png)

**Margins differ depending on the size of the viewport. On a mobile screen, margins are 16px wide and the width of the columns equal the remaining width of the viewport divided by 4.**

# Our Colors

## Introduction

*In this section, we explain how our colors are determined and why we use them on our digital platform.*

Colors constitute one of the foundations of visual design. Color architecture and the orchestration of various colors requires a solid system in order for colors to be used in a systematic way. This insight has been a tenet of visual arts since the renaissance and is as valid within digital development now as it was for painters then.

Colors in a design system are not chosen on a whim or a personal preference. On the contrary, they are selected according to a specific set of rules informed by universal color principles and our brand values.

As you will find out, coloring according to a set of rules won't limit our options at all, rather it expands the number of options and adds additional rationale behind our contextual color choices.

More on the actual colors we use will be presented and discussed later, under the *Palette* section.

## Color Theory

Color theory is concerned with blending guidance, the effects that can be achieved with various combinations and what colors communicate.

---

### COLOR PSYCHOLOGY

For centuries and across cultures, colour has been used to evoke emotion and convey meaning.

Businesses use color psychology everyday to communicate targeted messages to their customers and to inspire emotional appeals. But how do colours relate to localization?

**Localization**

While not all colors convey the same universal language, online global communication and commerce has bridged the divide between different cultures and established a more unified meaning of colors across the world.

For instance, have you ever noticed how most international banks use the color blue in their branding? That's because in most parts of the world, blue is associated with trust, protection and responsibility- three traits that most customers find important in money handling.

The table below presents the major colors and their meaning as of today:

[Color Meanings and Psychology](https://www.notion.so/643753dac2c642809f1438369c047f32)

The meaning of color as an isolated subject makes some sense, but a brand is more than simply a number of appropriately chosen colors. For instance, a black background on our website doesn’t make our company, brand and products project elegance and sophistication by itself. 

The fact is that all aspects of how we communicate with our users add multiple layers of complexity to how Redeye's platform is perceived.

However, by applying color psychology we can strengthen our brand perception by utilizing the associations of color to identify hues that trigger the right emotions.

---

### VALUES & ASSOCIATIONS

Every single interaction that our users perform with us — whether they are attending an investor event, doing company research on our website or contacting customer support — should be characterized by *Spirit, Insight* and *Professionalism*. These values are a natural extension of the culture at the heart of our identity:

---

- We are different with a purpose (Spirit)
- We stay hungry to improve (Insight)
- We play for the marathon (Professionalism)

---

Hence, the main basic emotions that we want to evoke through color usage are:

---

- Passion (Spirit)
- Wisdom (Insight)
- Trust (Professionalism)

---

1. *Trust* and *Wisdom* is the foundation of our platform. In color terms they constitute our *Base color*. The Base color is used for backgrounds and comes in a number of shades for visual grouping purposes. 
2. *Passion* is expressed through actions, i.e. our *Primary Accent color*. The Primary Accent color is used for highlighting CTAs and important areas of the interface.

## Color Model

At Redeye we pick and set our colors using the HSL color model. The HSL code is then converted to a HEX code used in the digital platform.

There are a number of color models but HSL allows us to control saturation and brightness with ease, key factors in producing a comprehensive palette of colors. This also allows us to work towards standardized accessibility guidelines.

If you've ever asked a developer or designer for a specific color, then you're probably used to receiving color codes that look like this: 

1. red
2. #ff0000
3. rgb: 255, 0, 0

Hexadecimal and RGB colors use amounts of Red Blue Green to describe colors, which makes picking a color unintuitive for the layman. A more natural way to think about color is to ask questions like:

- What color is it?
- Is it Bright or dark?
- Is it vibrant or subdued?

E.g. *Bright Vibrant Red* or *Dark Matte Blue.*

We can define colors based on these properties by using the HSL system:

- **H** is Hue, the actual colour is described by its Angle on the color wheel, between 0 and 360
degrees. Where 0 degrees is red, 120 degress is green, 240 degrees is
blue.
- **S** is Saturation, i.e. how colourful it is. 0% is grey, 100% is maximum.
- **L** is lightness, where 50% is the middle value and has the most intense colour. 100% is white, 0% is black.

## Palette Setup

---

### INTRODUCTION

The Base color at Redeye is based on a Hue angle of 240 degrees and the Primary Accent color is based on a Hue angle of 360. These Hue angles  are derived from our 8 point rule:

30*8 = 240

45*8 = 360

The difference between our Base and Primary Accent colors is 120 degrees. That difference angle is also aligned with our 8 point rule:

15*8 = 120

On top of the Base color and Primary Accent color we use various shades of white. In HSL the color white and black are simply determined by the brightness level, so Hue and Saturation are both set to 0 degrees and the Lightness is set in increments.

---

### BASE COLOR

The base color at Redeye, with a Hue angle of 240, is known as Primary Blue.
Since we are using a dark color theme at Redeye, the blue hue won’t be clearly visible to the naked eye. The user will only perceive the color as blue subconsciously. This is in accordance with the theory of color and its power to evoke emotional responses in people.

*Targeted emotional responses:*

- Trust
- Security
- Stability
- Power
- Sophistication

![](Untitled-9603d542-6de4-4080-9fc8-b31360c3815d.png)

**The table above displays our pure Base color displayed with its lightness decreased from 100 to 0 %.**

> The color blue evokes a feeling of trust, security and stability, which is the foundation of Redeye’s relationship with our users.

---

**Base Color Scheme**

By darkening the color and desaturating it, we temper the colors intensity and the effect it has on the eyes. This ensures that the color won’t compete with page text or content for attention, thus allowing the user to read the page easily without visual distraction.

Accordingly, we start with a saturation value in the lower range of 0 to 100% expressed in multiples of 8, i.e. 32.

If we go from dark to light, decreasing Saturation and increasing Lightness by increments of 8. Remember, this is the background color. If we increase the Lightness by 8 or multiples thereof, the color tone will become too bright), we see a very different result than the previous color table . 

![](Untitled-56f54dde-c8df-461b-b8b1-0b452159ef9d.png)

**In the table above we decrease saturation by half increments of 8 and increase the brightness by quarter increments of 8**

The low saturation provides a subdued color tone that is easy on the eyes, while retaining a subtle shade of blue. Now we have various shades of our Base background color to use for groupings of content.

---

**Summary**

Our Base color has saturation and brightness values that are in accordance with our 8 point rule:

Saturation: 8*4 = 32
**Brightness: 8/2 = 4

The result is a natural near black color with a hint of blue in it. The color blue evokes a feeling of trust, security and stability, which is the foundation of Redeye’s relationship with our users.

---

### PRIMARY ACCENT COLOR

Numerous studies reveal that saturation seems to be the main property connected with color’s ability to elicit orienting response. Highly saturated colors are simply better at capturing attention regardless of Hue. So it stands to reason that we should reserve bright, saturated colors for *Calls To Action* and highlighting contextually important areas of the user interface, so that they are easy to identify and act upon.

*Targeted emotional responses:*

- Passion
- Energy
- Urgency
- Vibrancy

The Accent color at Redeye, with a Hue angle of 360, lies between what is known as the cold and warm groups of the color spectrum:

![](Untitled-9b5fa4e4-65a2-458f-8aa6-00bb624d9dcb.png)

**On the cold side of our 360 degree Hue, starting at an angle of 330 degrees, we find Pink and on the warm side, starting at 30 degrees, we find Orange.**

> The color red evokes a sense of passion and energy, which is how we approach what we do and provide for our users.

---

**Primary Accent Color Scheme**

Our Accent color is a pure red color, moving towards pink as Lightness increases (See the table below). We increase the Lightness percentage by half increments of 8 in order to distinguish our Accent red color from what is generally perceived as an *Error feedback*.

You can read more about Feedback colors in the section called *Support Colors*.

![](Untitled-fec99b5e-fd08-4f7f-84df-71725260887f.png)

**A continuous increase of the Lightness by 4 provides us with an Accent color in 5 shades that moves toward the cold side of the color spectrum.**

---

**Summary**

As with our Base color, the saturation and lightness values of the Accent color are based on our 8 point rule:

Saturation = 8*12 = 96
*Lightness =* 8*7+8/2 = 60

The result is a vibrant red color with a hint of pink in it. The color red evokes a sense of passion and energy, which is how we approach what we do and provide for our users.

---

### SECONDARY ACCENT COLOR

Our secondary accent colors are simply built with various shades of neutral gray with high sequential brightness values based on our 8 point rule. It comes in a number of shades in order for us to create various forms of visual weight, also known as element emphasis.

![](Untitled-377b3456-e644-480f-a69a-4c48d91b78b5.png)

**The brightness of white is reduced by quarters of 8, generating a scheme of neutral greys.**

---

### SUPPLEMENT COLORS

Supplement colors are used sparingly on our digital platform, mainly for representing different data sources in charts and graphs, or whenever we need an additional color for CTA purposes.

![](Untitled-7feec88c-dcdb-4fbe-b291-0a279582dbff.png)

---

### SUPPORT COLORS

Support colors are meant for indicating user feedback. The main examples of this are *Success*, *Warning*, *Error* and *Informational* feedback, such as:

- Your preferences have been saved (Success)
- If you close this window now, your preferences will not be saved (Warning)
- Enter a valid email address (Error)
- Learn more about our Rating model (Informational)

![](Untitled-0d22d784-74bf-4025-bc9b-d98541b41522.png)

## Color Palette

---

### MAIN COLORS

***Base Color***

![](Untitled-cef9f655-e4ad-4bd8-90ca-7faac7b38fc7.png)

***Accent Color***

![](Untitled-530138eb-3c1f-4fe5-8f03-ed797b0ed8ad.png)

***Secondary Color***

![](Untitled-b6273a47-ce2e-4efa-9edf-a55f886b005d.png)

***Supplement Colors***

![](Untitled-dbfbd50b-f3ab-4f77-9ab2-84a849a30fe2.png)

***Support Colors***

![](Untitled-a5d31b49-567b-4baf-afb2-0a9c68c96606.png)

# Typography

*In this section, we explain what fonts we use on our digital platform, how we apply them and why.*

## Fonts

---

### ROBOTO

Our main font is Roboto. Designed by Google specifically for usage in screen based media, it is largely geometric, while at the same time featuring friendly and open curves. While some grotesks distort their letterforms to force a rigid rhythm, Roboto allows letters to be settled into their natural width. This makes for a more natural reading rhythm more commonly found in humanist and serif types.

The font family supports all Latin, Cyrillic, and Greek characters in Unicode 7.0

*We use Roboto for:* 

- Headers
- Body copy
- Menus
- Buttons

---

### ROBOTO MONO

We use Roboto Mono for displaying tabular numbers. Related to its variable width cousin, Roboto Mono is a monospaced addition to the Roboto type family. Like the other members of the Roboto family, the fonts are optimized for readability on screens across a wide variety of devices and reading environments. 

*We use Roboto Mono for:*

- Numbers in tables
- Charts and graphs.

---

### OSWALD

Oswald is a reworking of the classic style historically represented by the 'Alternate Gothic' sans serif typefaces that were used mainly for news headlines and tabloid sheets. 

The characters of Oswald were initially re-drawn and reformed to better fit the pixel grid of standard digital screens. 

*We use Oswald for:*

- Titles
- Navigation components
- Prominent number displays

## Type Scale

Our typescale is based on multiples of 8, with sizes ranging from 12 up to 56 points.

The one exception to the rule is the 10pt *Overline heading*, which is used for categorizing highlighted financial data.

![](Untitled-953d52bf-79c8-41aa-af6b-5ae895d273bf.png)

---

### DISPLAY SIZES

Display sizes are used for information that needs to have a high visual weighting:

- Titles and Headers
- Numbers and data

---

### SUBTITLE SIZES

Subtitles are used for labeling:

- Sections
- Paragraph headers

---

### BODY SIZES

We use a number of sizes for body text:

- Large
- Default
- Small

The Default size is our main body size, used for paragraphs and links

Small is our body size on mobile screens, in order to preserve the line length of paragraphs and avoid unneccessary scrolling when reading.

Large is used for giving visual weight to an important paragraph.

## Accessibility

There are an estimated 285 million people in the world who are visually impaired. This number includes anyone from legally blind, to those with less than 20/20 vision.

The W3C (World Wide Web Consortium) has adressed this by issuing a set of Web Content Accessibility Guidelines (WCAG) for improving accessibility of text, images, sounds and markup on all media devices. Following these guidelines will also often make Web content more usable to users in general. 

---

### READABILITY

Redeye focuses mainly on the readability aspect of these guidelines, as the majority of our content is textual. 

People with astigmatism (which according to SCB represent roughly 10% of the Swedish population) find it harder to perceive white text on black than black text on white. Part of this has to do with light levels. When viewing a bright display the iris contracts, decreasing the effect of the astigmatic lens. With a dark display the iris expands to receive more light and the deformation of the lens causes the effect of blurry letterforms. 

This is why following Accessibility guidelines is crucial. By maintaining sufficient contrast between background and text and widening the letter spacing at smaller text sizes, we ensure that our members—regardless of eyesight—can use our platform without difficulty.

---

### SCORE AND RATIO

There is an [equation provided by the WCAG](https://www.w3.org/TR/2008/REC-WCAG20-20081211/#relativeluminancedef) that determines these two values:

1. The Score
2. The Ratio

The equation outputs a number between 0 and 21, with 21 being the highest amount of contrast—think black text and a white background—and 0 being no contrast—white on white.

The output of contrast between any two colors will fall somewhere on the spectrum between 0 – 21. That's where the scores are derived from.

*There are technically 5 scores:*

- **Fail** – Your text doesn't have enough contrast with the background. This is a score of less than `3.0`.
- **AA Large** – The smallest acceptable amount of contrast for type sizes of 18px and larger. This is a score of at least `3.0`.
- **AA** – This is the sweet spot for text sizes below ~18pt. This is a score of at least `4.5`.
- **AAA** – This is enhanced contrast with a score of at least `7.0`. Think longer form articles that will be read for a significant period of time.
- **AAA Large** – AAA Large means that your large text has a contrast ratio of **4.5** or higher, which is the same score as AA, which is why you won't see AAA Large as a visible score in our guidelines.

The WCAG describes `14pt bold` and `18pt` as "large" sizes. This roughly translates to `18.5px bold` on high resolution screens and `24px`  on low reolution screens (this is an approximation since letterform sizes can vary greatly between typefaces).