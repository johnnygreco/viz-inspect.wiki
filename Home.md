# Visual Inspection Guide 

Use the menu on the right to see examples of the indicated class of objects &rarr;

**Your Goal:** Find objects that look like single galaxy detections for galaxies with r_e > 3''. 

### Object Flags
- **candy**: These are our best sources, which are very likely to be LSB galaxies and make it into our final sample.
- **galaxy**: Objects that are clearly galaxies, but you have a feeling are not quite what we are looking for. e.g., they look like high-z HSB spirals or a HSB galaxy that made it through our cuts due to a bad size measurement. 
- **outskirts**: Any detection that is due to the outskirts/diffuse light of a (usually) bright galaxy. Often, this will occur in groups of detections (i.e., shredding).
- **tidal**: Sources that strongly resemble tidal tails, streams, and or shells.
- **cirrus**: Galactic cirrus. We've removed the most egregious patches, but we still have cirrus. These regions almost always have many detection is a small area. The single-band images are very helpful for identifying cirrus fields.
- **junk**: Everything else. These will mostly be composed of blends, scattered light, or other image artifacts.


### When to make a comments
- If there is something you find notable (e.g., interacting dwarf galaxies, insane merger, alien megastructures, potentially SBF-able, etc...).
- Strange image artifacts to be reported to the LSST software team.
- If the centroid is off and the object is near a bright star comment "star mask".
- If you find a good source whose size measurement is really bad comment "bad size".
- For great targets that are badly shredded. Comment "shredded" and vote candy. Since it is shredded, multiple detections will/should get voted as candy. However, don't pick ones that are way too small to be the source (e.g., vote SF lumps as junk).
- If the source is clearly a very high-z galaxy but is still a clean detection of a r_e > 3'' galaxy, vote *galaxy* and comment "high-z".

### Some tips
- When you are unsure about a source, always check the single-band images. 
- As a last resort, use *hscMap* to inspect the source. Only take the time to do this if we might want to keep it; that is, you are on the fence about voting candy or galaxy.  **BUT** don't use hscMap for very faint LSB puffs that you think might be a ultra-LSB galaxy (mu fainter than ~27). Why? Mock galaxies will not be in hscMap... just vote candy.
- Use the *Analysis* dropdown menu in *hscMap* and select "SSP Color". Adjust the stretch parameters to make LSB features pop. 

### Important Notes
- When you start a voting session, pick a random page.
- If there is a solid target for which we very badly measure its size/centroid/whatever, still flag it as **candy** and make a comment noting that we need to look at this target by eye. My philosophy on the mocks is that if it made it through the cuts, we'd have eyes on it and will keep it -- even if the measured parameters are not so great (we are going to redo these measurements more carefully on the final sample).
- Ultimately, we are most concerned with sources that are flagged as **candy** and **galaxy**, so make sure you are happy with objects that you vote into this category!
- We don't have a way for you to change your vote. If you make a mistake, send me the object ID number and your new vote.