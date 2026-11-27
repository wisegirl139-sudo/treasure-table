# Dowel-Based Desk Shelf

A modular, dowel-based shelf system for your desk! It uses 3D-printed supports to hold wooden dowels, with modular attachments that can either screw onto or snap onto them.

The website will let users customise their shelf by picking and placing different components. Once they're happy with their design, they can download a ZIP containing all the necessary files, along with a BOM (Bill of Materials) for the non-3D-printed parts.

<div align="center">
  <img width="49%" src="https://github.com/user-attachments/assets/74043d49-c202-4a29-bdc7-798b7061a741" />
  <img width="49%" src="https://github.com/user-attachments/assets/dc7102d1-4260-43e1-8475-4d8916c63085" />
</div>

# Okay, Website and Macropad Time!

So, I made a mouse macropad as my very first hardware project and my very first Hack Club project. But alas, I soldered it horribly the first time around and made the case too small.

Luckily, I still had four spare circuit boards and Oliver, who's great at firmware. So we repurposed the firmware to make the macropad the only thing you need to navigate the website! You might need a mouse on page 2, but that's all good.

The firmware is on Oliver's GitHub, and the macropad looks like this:

![Macropad](image.png)

(Unfortunately, I'd flash the firmware again, but I lost my data cable, so it doesn't work at the moment :()

# Onto the Website!

Here's how it works.

## 1. The opening page

![Opening page](image-2.png)

Press the **up arrow** to jump. Feeling a bit lazy? Just press **K**.

If you're using the macropad, press the top button to jump and the right button to skip to the next page.

## 2. When you crash...

![Crash screen](image-1.png)

This is what happens when you lose and crash into an obstacle.

## 3. After 15 obstacles

![15 obstacles](image-3.png)

Survive 15 obstacles and you'll make it to the next section!

**Q** is the leftmost button on the macropad.

## 4. The models

![Model selection](image-4.png)

After pressing K, you get to this section!

<div align="center">
  <img width="49%" src="image-5.png" />
  <img width="49%" src="image-6.png" />
</div>

You can move the models around and explore the different components.

On certain browsers, the first two models might not be visible due to rendering limitations.

To select a component, hover over the circle and press **M**. M is the middle button on the macropad.

You can also use Q and K to scroll horizontally, and the up and down arrows to scroll vertically.

The macropad layout is:

```text
       UP

   Q   M   K

      DOWN
```

Yes, it spells QMK. And yes, Q holds a special place in my heart. Don't ask.

## 5. Customising your shelf

![Component information](image-7.png)

Once you select a component, its weight and print time are displayed here. Infill settings also affect these values!

## 6. Downloading your design

![Download options](image-8.png)

Finally, you can download your design as a ZIP file, with exports available in either **3MF or STEP** format.

And that's all! I hope you enjoy playing around with it!
