# S08 Debate: Does the 2-coloring decomposition yield valid Polterovich surgery input?

Date: 2026-02-14

## Question
The 2-coloring of faces decomposes K into two sets L_A, L_B of non-adjacent polygonal faces. But L_A is a union of disjoint 2-cells, not a smooth Lagrangian surface. Polterovich surgery requires two smooth Lagrangian submanifolds intersecting transversely. Does the argument survive this gap?

## Working answer
The key insight is the immersed-surface viewpoint. At each vertex, group opposite faces (F_1, F_3) into one sheet and (F_2, F_4) into the other. Along the edges of K (away from vertices), these sheets are smooth (each edge belongs to exactly one face from each color class). The singularity is only at the vertices, where two smooth Lagrangian sheets cross transversely. This IS the standard input for Polterovich surgery. The gap is more presentational than mathematical: the 2-coloring gives a global consistent way to group faces into two immersed Lagrangian surfaces, each smooth except at isolated crossing points.

## Next check
- Verify that the immersed-surface construction works: does each color class assemble into a connected (or multi-component) smooth immersed Lagrangian surface away from vertices?
- Check: at each edge, the two adjacent faces (different colors) share a 1-dimensional edge. How do L_A and L_B behave near an edge? L_A has one face on one side of the edge; L_B has the face on the other side. They do NOT cross at the edge. The crossing is only at vertices.
- This needs a more careful local analysis near edges, not just vertices.
