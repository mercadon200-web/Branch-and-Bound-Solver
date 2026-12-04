# Branch & Bound Explorer
Open index.html in a browser. No dependencies or server required.

GitHub Pages: create a public repository, upload index.html and README.md to its root, then Settings > Pages > Deploy from a branch > main > / (root) > Save. Open the published URL and submit it.

Algorithm: enumerate pairwise constraint intersections for each bounded two-variable LP; select the pending node with greatest LP upper bound; branch on the first fractional variable using floor/ceiling; prune infeasible nodes or nodes whose bound cannot improve the incumbent. Explored count includes each processed node, including pruned nodes. Pending nodes have precomputed LP bounds for best-bound selection.
