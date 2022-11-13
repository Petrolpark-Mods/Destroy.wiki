# FROWNS
The Fairly Restrictive Overcumbersome Way to Notate Species, adapted from [SMILES](https://en.wikipedia.org/wiki/Simplified_molecular-input_line-entry_system), is my way of representing Molecules in String format. It is used primarily to:
* Compare structures, e.g. if a species with the structure `CC(=O)C` is generated from a reaction, it is useful for the Mod to be able to identify this as Acetone.
* Store structures as NBT

## Chain Notation
FROWNS is very similar to SMILES with regards to acylcic compounds. Examples of simple Molecules:
Methane: `linear:C`
Ethane: `linear:CC`
Ethanol: `linear:CCO`
Propan-2-ol: `linear:CC(O)C`
3-(t-Butyl)-pentane: `linear:CCC(C(C)(C)C)CC` 
