# Wheels-of-Prophecy-PL
Polish translation and audio for WoP mod

Changes in original content

1. In .tp2 file:

LANGUAGE 

"Polish (by Stars of Mystra, part of CoB Clan)"

"polish"

 ~wheels/lang/english/setup.tra~

 ~wheels/lang/polish/setup.tra~

2. In setup.tra, on the end, after @3173 (need to aply in all languages):

// Missing in oryginal traify scripts entries

@10000 = ~This head is silent.~

@10001 = ~Some enchantment seems to be keeping you from approaching the head. You cannot immediately discern its source, though you sense that it is somewhere close by.~

3. In heads/dw#head2.baf, same in head3 and head4 there:

		DisplayString(Myself,~This head is silent.~) 

->

		DisplayString(Myself,@10000) 

4. In heads/itheads same as abowe and:

		DisplayString(Myself,~Some enchantment seems to be keeping you from approaching the head. You cannot immediately discern its source, though you sense that it is somewhere close by.~)
->

		DisplayString(Myself,@10001)


