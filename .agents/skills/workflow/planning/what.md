# Define what changes

For a bug, write the observed behavior, the expected behavior, and the conditions that reproduce it. For a feature, write the requested addition or update and what a user or caller should observe when it works.

Define acceptance checks for the changed behavior and its relevant failure path. For a state-changing operation, check the resulting state and whether a rejected request leaves it intact. Carry these checks into [Where](where.md).
