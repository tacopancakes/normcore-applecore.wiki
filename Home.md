# Uzt!!
## Basic template code for Normcore v2

* bool + SetActive
* snippits
* external: dictionary
* external: binder plugin
* Main note and practice. when building out a more heady Component that has a lot of logic, you might as well just begin with all data that is gonna be synced or rather that holds state, into a simple class or struct.

Reasoning, for two, you don't have to go scrambling to find what might be data needed to sync. Two to de larger resync's for clients joining you have to retain a local copy of data AND the model anyway.

more on this double sync. In practice for say this video player sync. You have to retain a local var and the launching starts with this var(s) ..... Need to reword this after some tests