# Dowel-Based Desk Shelf

A modular, dowel-based shelf system designed to help organise your desk! It uses 3D-printed supports to hold wooden dowels, with modular attachments that can either screw onto or snap onto them.

The website will let users customise their shelf by picking and placing different components. Once they're happy with their design, they can download a ZIP containing all the necessary files, along with a BOM (Bill of Materials) for the non-3D-printed parts.

<table align="center">
  <tr>
    <td width="50%"><img src="https://github.com/user-attachments/assets/74043d49-c202-4a29-bdc7-798b7061a741" width="100%" /></td>
    <td width="50%"><img src="https://github.com/user-attachments/assets/dc7102d1-4260-43e1-8475-4d8916c63085" width="100%" /></td>
  </tr>
</table>

# Okay, Website and Macropad Time!

The macropad is a bonus controller. Everything on the site also works with a keyboard (see the key guide below), and the firmware isn't flashed yet, so the macropad doesn't work at the moment.

So, I made a mouse macropad as my very first hardware project and my very first Hack Club project. Unfortunately, I soldered it horribly the first time around and made the case too small.

I still had a few spare components and several PCBs left over, though, and we were a little stumped for ideas for this week. Rather than letting perfectly usable hardware collect dust in a drawer, we decided to give it another life!

We're repurposing the macropad and adapting its firmware so it can act as a controller for navigating the website. It isn't a newly designed part of this project; we're reusing existing hardware and giving it a new purpose. Think of it as a bit of a poor man's treasure(get it **treasure** ): finding something useful in what you already have lying around!

The firmware is on Oliver's (peak firmware guy ) GitHub, and the macropad looks like this:
(not claiming time for design; any macropad time claimed is either for assembling or writing new firmware )
<p align="center">
  <img src="treasure-table/docs/images/macropad.png" width="35%" alt="The original macropad" />
</p>

**Keyboard equivalents for each macropad button:**
| Macropad button | Keyboard key |
|---|---|
| Top | Up arrow (jump) |
| Left | Q |
| Middle | M (select) |
| Right | K |
| Bottom | Down arrow |
(not claiming design time only assembling and new firmware were done here)
The firmware is on Oliver's (peak firmware guy ) GitHub, and the macropad looks like this:

<p align="center">
  <img src="treasure-table/docs/images/macropad.png" width="35%" alt="The original macropad" />
</p>

(Unfortunately, I'd flash the firmware , but I lost my data cable, so it doesn't work at the moment :()

# Onto the Website!

Here's how it works.

## 1. The opening page

<p align="center">
  <img src="treasure-table/docs/images/opening-page.png" width="75%" alt="Website opening page" />
</p>

Press the **up arrow** to jump. Feeling a bit lazy? Just press **K**.

***If you're using the macropad, press the top button to jump and the right button to skip to the next page.***

## 2. When you crash...

<p align="center">
  <img src="treasure-table/docs/images/crash-screen.png" width="65%" alt="Crash screen" />
</p>

This is what happens when you lose and crash into an obstacle.

## 3. After 15 obstacles

<p align="center">
  <img src="treasure-table/docs/images/after-15-obstacles.png" width="65%" alt="Progress after 15 obstacles" />
</p>

Survive 15 obstacles and you'll make it to the next section!

*****Q** is the leftmost button on the macropad.***

## 4. The models

<p align="center">
  <img src="treasure-table/docs/images/model-gallery.png" width="75%" alt="Model selection screen" />
</p>

After pressing K, you get to this section!

<table align="center">
  <tr>
    <td width="50%"><img src="treasure-table/docs/images/model-view-1.png" width="100%" alt="Model view 1" /></td>
    <td width="50%"><img src="treasure-table/docs/images/model-view-2.png" width="100%" alt="Model view 2" /></td>
  </tr>
</table>

You can move the models around and explore the different components.

On certain browsers, the first two models might not be visible due to rendering limitations.

***To select a component, hover over the circle and press **M**. M is the middle button on the macropad.***

You can also use Q and K to scroll horizontally, and the up and down arrows to scroll vertically.

The macropad layout in keyboard terms is:

```text
       UP

   Q   M   K

      DOWN
```

Yes, it spells QMK. And yes, Q holds a special place in my heart. Don't ask.

## 5. Customising your shelf

<p align="center">
  <img src="treasure-table/docs/images/customise-shelf.png" width="75%" alt="Component information and customisation" />
</p>

Once you select a component, its weight and print time are displayed here. Infill settings also affect these values!

## 6. Downloading your design

<p align="center">
  <img src="treasure-table/docs/images/download-options.png" width="75%" alt="Download options" />
</p>

Finally, you can download your design as a ZIP file, with exports available in either **3MF or STEP** format.

The ZIP includes the files needed for your design, as well as a BOM for the non-3D-printed parts.

And that's all! I hope you enjoy playing around with it!
