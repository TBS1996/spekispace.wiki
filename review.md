

like the algorithm use to determine the review priority. so for example recall rate, min recall etc..
it should return something like an Option<f32>, meaning, whether it should be reviewed at all, and if it should, its priority


# review 

reviewing will be done by choosing two items

one is the collection of cards that will be reviewed.

the other is the predicate which may contain things like recall rate, stability, suspended status etc..

for simplicity sake there should be a collection which contains all cards.

hmm maybe we should allow metadata stuff like suspended since we can tie it to the user, i guess we'll have both user-level metadata and global one for cards?