# Weekly 2 Submission: Can You Trust a Generated 3D Model?

**1. Data Provenance & Intellectual Property:** Tools like Meshy, Tripo and Point-E train on scraped repositories (ShapeNet, Objaverse, Sketchfab) and photogrammetry whose copyright stays with thousands of original uploaders and the owners of the real objects scanned, rights almost never cleared for commercial reuse. The corpus is opaque with potential licensing encumbrance. Dropping a generated register into a commercial coffee-shop twin therefore risks reproducing a protected POS vendor design or trademarked form, a liability that engineer-authored CAD avoids.

**2. Domain Fidelity & Edge Gaps:** For the counter and register a generative tool would likely output a pristine, stylized "coffee counter" at an arbitrary, non-metric scale, and collapse the cabinet, countertop, card reader and monitor into one monolithic mesh with no sub-object segmentation. That breaks the Thing_Number_Part logic the twin relies on to attach POS timestamps to the register specifically, and it would miss the true 2.0 x 0.7 x 1.1 m footprint that sets queue spacing, plus any real-world wear or reconfiguration.

**3. Operational Verification Controls:** I would approve a generated asset only as a visual placeholder, never as the metric source, until it clears:

1. Metric-scale validation against a spec sheet (true 2.0 x 0.7 x 1.1 m)
2. Applied-scale and watertight/manifold mesh checks
3. Polygon optimization
4. Component segmentation into discrete parts
5. Semantic re-tagging to Thing_Number_Part
6. An IP and licence audit of the model
7. Human sign-off

Only after all seven may it drive a twin decision.
