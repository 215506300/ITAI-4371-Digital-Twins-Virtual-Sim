# Weekly 2: Can You Trust a Generated 3D Model?

**Week 10 | 10 points | Paired with [Lab 3](../../lab-3-openusd-asset/)**

## Summary

| Prompt | Main point |
|---|---|
| Data provenance and IP | Training corpora (ShapeNet, Objaverse, Sketchfab, photogrammetry) carry uncleared copyrights, so a generated register could reproduce a protected vendor design |
| Domain fidelity gaps | Generated counters tend to be pristine, non-metric and one monolithic mesh, which breaks `Thing_Number_Part` data binding |
| Verification controls | Approve as a visual placeholder only, after a seven-step checklist |

## Seven-step approval checklist

1. Metric-scale validation against a spec sheet
2. Applied-scale and watertight mesh checks
3. Polygon optimization
4. Component segmentation
5. Semantic re-tagging to `Thing_Number_Part`
6. IP and licence audit
7. Human sign-off

Full write-up: [submission.md](submission.md)

Week view: [week-10](../../../week-wise/week-10-openusd-and-generative-3d/weekly-2-generated-3d-models/)
