I have now received feedback from Kandi from the Tempo team. Overall, they seemed happy with the project, feeling I'd met the brief and it was made in a way that allowed more stats to be added without too much work.

There were a few criticisms and issues raised, which I will list:

- One of the scripts had an unused reference to another script preventing a compile, an easy fix

- Stat changes should send some kind of event, as right now there's wasted processing through polling and also certain stats do not update exactly when changed

- The divide modifier is additive with multiplication, so doesn't correctly divide

- Stats aren't limited so can end up going to 0 or lower when that wouldn't make sense

- Have modifiers keep sources so all modifiers from a given source can be cleared

- Replace stat name lookups with an enum to prevent typos

- Add a readme to explain some of the decisions

I plan to address these criticisms and make some improvements, after which I will consider this project complete.