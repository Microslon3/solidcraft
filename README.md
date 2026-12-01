# Sealed spline cavity chamfer

These three SolidCraft command recipes reproduce issue [#25210](https://github.com/tangency-labs/solidcraft/issues/25210). Each extrudes a periodic spline by 1 mm, shells the solid to 0.24 mm with both skins intact, and chamfers the upper inside rim by 0.2 mm. The three nominal plate sizes are 100 × 20, 300 × 60 and 1000 × 200 mm.

Run `solidcraft-cli eval plate-0.1.json` for the smallest plate. The medium and large recipes are `plate-0.3.json` and `plate-1.json`. All three should return one closed solid with two shells. Independent expected volumes in ascending order are 801.040021, 7027.577951 and 77374.483215 mm³. The triangular strip of material at the concave corner increases the volume and leaves the center of the cavity empty.

The sections use the same camera, cutting plane (x = 0) and image size (850 × 470). The starting image shows the shelled small plate before applying the chamfer.

