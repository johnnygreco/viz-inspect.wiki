# Visual Inspection Guide 

Use the menu on the right to see examples of the indicated class of objects &rarr;


### Object Flags
- **candy**: These are our best sources, which are very likely to be LSB galaxies and make it into our final sample.
- **galaxy**: Objects that are clearly galaxies, but you have a feeling are not quite what we are looking for. e.g., they look like high-z HSB spirals or a HSB galaxy that made it through our cuts due to a bad size measurement. 
- **outskirts**: Any detection that is due to the outskirts/diffuse light of a (usually) bright galaxy. Often, this will occur in groups of detections (i.e., shredding).
- **tidal**: Sources that strongly resemble tidal tails, streams, and or shells.
- **cirrus**: Galactic cirrus. We've removed the most egregious patches, but we still have cirrus. These regions almost always have many detection is a small area. The single-band images are very helpful for identifying cirrus fields.
- **junk**: Everything else. These are usually not single objects and will mostly be blends, scattered light, or other image artifacts.

### Some tips
- When you are unsure about a source, always check the single-band images. 
- As a last resort, use *hscMap* to inspect the source. Only take the time to do this if we might want to keep it. 
- Use the *Analysis* dropdown menu in *hscMap* to select "SSP Color". Adjust the stretch parameters to make LSB features pop. 

### Important Notes
- If there is a slam-dunk target for which we very badly measure its size/centroid/whatever, still flag it as **candy** and make a comment noting that we need to look at this target by eye. 
- Ultimately, we are most concerned with sources that are flagged as **candy** and **galaxy**, so make sure you are happy with those that you vote in this category!
- We don't have a way for you to change your vote. If you make a mistake, send me the object ID number and your new vote.