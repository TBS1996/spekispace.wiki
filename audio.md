
there should be a front and a back side audio possibility

question is what's the identifier lol

hash, uuid, filename

i think uuid is simplest

i think we can integrate it with the item trait fairly well?

serialize/deserialize would simply be to bytes instead of text

identifier thing though.. how to tell the firebase thing that it'll have to go in a separate place

either merge into indentifier or create a new method on item trait that tells which backend it uses idk

or just create a new provider for firebase storage and on the speki-web thing i'll just use that on the item struct only

yeah.. i think thats the simplest way