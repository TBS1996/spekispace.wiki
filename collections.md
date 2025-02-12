
a collection is a set of card references. cards may be chosen dynamically (e.g. dependencies of a card), and cards added manually.

for dynamically added cards, they may only use properties of cards that are not specific to a user when cards later can be shared. for now this means nothing from metadata or reviews

multiple collections may reference the same card.

a collection may reference another collection as long as there's no cycles. 

i should add negatives, so things in the negatives are not in the collection. 

for example you can make a collection which are all cards not in any other collection, to do this, on the positive add a condition that accept all cards, and on the negative section, add all the collections you made.
