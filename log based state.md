log based meaning each change in the state of the program is based on a log of actions, like, create new card, suspend, do review, etc...

advantages is, would make it easier to debug when an incorrect state happened, can easily roll back stuff, if i wanna make a schema change to something i can simply change how the events create the items, then remove the state and re-run the actions to re-create it.

also fits well with syncing i guess? easy to just pick up logs from a given timestamp

disadvantage, well, it's more cumbersome, potentially slower but i dont think that's a big problem. 