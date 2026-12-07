# TSP using Branch & Bound (Reduced Cost Matrix) — Interactive Animation

**Student:** Vinayak Lamba (SAP ID 590027120) · Applied Machine Learning (CSAI2017P), UPES Dehradun

An interactive, step-by-step visualisation of the Travelling Salesperson Problem solved with
Branch & Bound using the reduced cost matrix lower bound.

## Live demo
`https://<your-github-username>.github.io/<repo-name>/`  (enable GitHub Pages: Settings → Pages → Branch: main, folder: /root)

## Tool used
Plain HTML + CSS + JavaScript (no libraries, no installation).

## How to run
- Online: open the live demo link above (or scan the QR code in the report).
- Offline: download `index.html` and double-click it to open in any browser.

## What you see
- **State-space tree**: each node is a partial tour; number inside = city, number below = lower bound.
  Orange = current node, blue = expanded, grey = live, red = pruned, green = best tour.
- **Reduced cost matrix** of the selected node (zeros highlighted). Click any tree node to inspect it.
- **Log** explaining each step: `child bound = parent bound + M[i][j] + reduction`.

## What you can change
Number of cities (4–7), random matrix, the classic 5-city example (optimal cost 28),
manual edit of any matrix entry, speed, Step / Auto-play / Run to end / Reset.

## Algorithm in short
1. Reduce the matrix (subtract row minima, then column minima); the sum is the root bound.
2. For a move i→j: bound = parent bound + M[i][j] + reduction of the new matrix
   (row i and column j set to ∞, and j→start blocked).
3. Always expand the live node with the smallest bound; prune nodes with bound ≥ best tour.
4. Stop when no live node remains; the best tour is optimal.
