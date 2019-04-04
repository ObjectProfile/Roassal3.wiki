Welcome to the Roassal3 wiki!

# Difference between Roassal2 and Roassal3



# Migrating from Roassal2 to Roassal3

- Acronym namespace differs. In Roassal2, Roassal classes begins with `RT`, in Roassal3 classes begins with `RS`. In Roassal2, Trachel classes begins with `TR`, in Roassal3 they begins with `TS`.
- `RTBox new` should be replaced with `RSShapeBuilder box`
- `RTLine edgeFrom: el1 to: el2` should be replaced with `RSEdgeBuilder line from: el1; el2; edge.`