1)> selftest registry
  index: size==5, distinct weaknesses==3, count[holy]==3: OK
  knows: Lich present, Drake absent: OK
  recall: Wraith->hp==14, Drake==nullptr: OK
  hasWeakness: holy present, water absent: OK
  countWeakness: holy==3, water==0: OK
  forget: drop a shared weakness (count--), drop a last weakness (erased), absent==false: OK
  all phases OK
> knows Lich
  McCown knows 'Lich'.
> knows Drake
  McCown does not know 'Drake'.
> weaknesses
  blunt  (2 monsters)
  fire  (6 monsters)
  holy  (3 monsters)
  light  (2 monsters)
  slashing  (1 monsters)
  water  (1 monsters)
  (6 distinct weaknesses)
> lookup Lich
Lich   HP 35   ATK 6   weakness: holy
  (looked up in the Registry)
> weakness Fire
  Nothing in the bestiary fears Fire.
> weakness fire
  6 monsters fear fire.
> names
Bone Spider   HP 6   ATK 2   weakness: fire
Cave Troll   HP 28   ATK 7   weakness: fire
Cinder Bat   HP 4   ATK 1   weakness: water
Frostmaw   HP 22   ATK 6   weakness: fire
Goblin   HP 8   ATK 2   weakness: fire
Ironclaw Bear   HP 24   ATK 5   weakness: slashing
Lich   HP 35   ATK 6   weakness: holy
Marsh Lurker   HP 18   ATK 3   weakness: fire
Necrothrall   HP 16   ATK 4   weakness: light
Ratking   HP 9   ATK 2   weakness: fire
Shadow Hound   HP 12   ATK 4   weakness: light
Skeleton   HP 10   ATK 3   weakness: blunt
Stone Sentinel   HP 30   ATK 5   weakness: blunt
Wisp   HP 3   ATK 1   weakness: holy
Wraith   HP 14   ATK 4   weakness: holy
  (15 names, alphabetical ΓÇö std::map keeps them ordered)
> strike Goblin
  Struck 'Goblin' from the Hall of Names. (14 remain.)
> weakness fire
  5 monsters fear fire.
> recall Goblin
Goblin   HP 8   ATK 2   weakness: fire
  (recalled from the tree)
> benchmark names

-- The Hall of Names: linear scan vs BST vs std::map (1000 iterations per cell) --
  N=    100  query=last    linear=     2.006 us  BST=   0.198 us  std::map=   0.591 us  (tree height 13)
  N=    100  query=absent  linear=     1.099 us  BST=   0.247 us  std::map=   0.686 us  (tree height 13)
  N=   1000  query=last    linear=    13.838 us  BST=   0.563 us  std::map=   0.954 us  (tree height 22)
  N=   1000  query=absent  linear=     9.532 us  BST=   0.399 us  std::map=   0.707 us  (tree height 22)
  N=  10000  query=last    linear=   130.383 us  BST=   0.519 us  std::map=   0.978 us  (tree height 30)
  N=  10000  query=absent  linear=    82.650 us  BST=   0.496 us  std::map=   0.994 us  (tree height 30)
  N= 100000  query=last    linear=  1575.744 us  BST=   0.523 us  std::map=   1.601 us  (tree height 40)
  N= 100000  query=absent  linear=   804.831 us  BST=   0.383 us  std::map=   1.101 us  (tree height 40)

std::map::find tracks the BST ΓÇö both grow with log N, both crush
the linear scan. The difference is the code: the BST was a class you
wrote across a whole floor; std::map was one declaration. And unlike
your plain BST, std::map is balanced (a red-black tree), so it NEVER
degenerates into a stick ΓÇö the library gives you the balanced tree of
Floor 9┬╜ and a key->value index on top of it, for free.

> quit
McCown notes your departure. "You leave in order."

2) byName_.count("Wisp") > 0;
   byName_.at("Wisp").attack;
   weaknesses_.count("light") > 0;
   weaknessCounts_.at("holy");

   You use a set when you only need to store unique values, while a map stores keys with associated values.

3) map keeps all the keys sorted automatically, but in floor 9 we built the BST which stores the items in a similar way
   If you renamed it without moving it, it would miss it because I would search towards Z even though it would be in a different part of the list out of order

4) We gained the fact that map can just handle the search for us
   but we lost the ability to control the tree and see the recursive process

5) binary '[': no operator found which takes a left-hand operand of type 'const std::map<std::string,int,std::less<std::string>,std::allocator<std::pair<const std::string,int>>>' 
(or there is no acceptable conversion)

[] automatically adds it with a value of 0
because it is a const thats why it doesn't work because it won't allow it to add

6) Because it only removes it from the registry, the tree still holds Goblin so when you recall it, it can find it

7)The names command uses the alphabetical order because it prints all the monsters in order. The recall command doesn't need that order because it only searches for one monster. 
  If all we needed to do was check whether a name exists, keeping everything sorted probably wouldn't be worth it because maintaining the order takes extra work