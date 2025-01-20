lets say current stability is 50

if at a given point you succeed in recall it'll become 130
if at that point you fail, the new stability is 20

let's say the recall rate at that point is 0.8

expected gain = (0.8 * 120) + ((1 - 0.8) * 20) - 50 = 58

we can sort cards based on their expected gain so you know which reviews give you most benefit
maybe also multiply with the priority of the card

limitations:
- it's greedy, so, maybe the optimum long term strategy is not to just take the one with highest expected gain 
- maybe it'll be biased to long or short term ? could be fixed by having a time horizon variable where you can bias certain information to near or long term stability

for example if you're learning two languages, maybe one you need to use 6 months from now and another you have no specific plans it'll bias more to near-term stability for first one and long term for 2nd one