# Known Bugs in Version 1.0.0

## Common
**Bug id W002**: Flying nodes

**Definition**: If user moves the protein nodes fast, nodes might fly to a distant position and the scene might get distorted by expanding.

**Solution**: Please move proteins slowly.

## Windows
**Bug id W001**: Gene search indexing bug

**Definition**: This bug may occur when a user runs Robinviz consequtively, where Robinviz may not delete outputs/gene_index.txt file results with an error at the GUI loading phase of a erroneous run.

**Solution**: Close Robinviz GUI, start with Robinviz.exe and use "Ctrl+D" shortcut. The last run should be loaded without any error.

## Linux
No known bugs.