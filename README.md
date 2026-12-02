# The Complexity Zoo

A low-poly, first-person 3D zoo of computational complexity classes, built with three.js.

Walk down the central road. Each wooden pen holds one complexity class (L, NL, P, ZPP, BPP, BQP, NP, co-NP, NP-complete, NP-hard, PH, #P, PSPACE, IP, EXPTIME, EXPSPACE, R, RE). The animals are their own names in chunky 3D letters with smiley faces, wandering their pens aimlessly. A sign on each fence explains what the class means, gives an example problem, and lists how it relates to its neighbours.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000. It needs an internet connection to load three.js and fonts from CDNs.

## Controls

| Input | Action |
| --- | --- |
| W A S D / arrow keys | Walk |
| Mouse | Look around (click to lock the cursor) |
| Shift | Run |
| Esc | Pause |
| Touch | Drag left half to walk, right half to look |
