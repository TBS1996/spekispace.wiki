on the item trait/provider system

have like a method describing getters for attributes

like for example flashcard one a getter for "front_side" that returns text

then it would use this value to index stuff

so like everytime you save a card it'll use the getter to put the front text in a separate field to search for it more easily and also create an indexed thing 

maybe support both text indexing and also values lik ecan have a sorted vector of all cards by a certain value and then you can easily get all cards below or above a certain value

hmm should I have an in-memory cache of those providers too? 

like just an in-memory wrapper basically so i can make the indexing logic generic 

idk how to make it strongly typed though, like maybe a generic i put in to retrieve a value?
but what value, and i guess then I'd have to have separate one for text and numbers or vectors?

seems not very nice lol, maybe dynamic is good enough

like a method that returns a list of text attributes, and one for numerical attributes? 

i mean we'd like to have a load_all function that takes in a filter like where frnt_text contains "hello world", then i guess it'll use some generated index thing, if it's not there return an error or create it? if front_text isn't defined in the getter method or whatever it'll return an error though




