The Fairly Restrictive Overcumbersome Way to Notate Species, adapted from [SMILES](https://en.wikipedia.org/wiki/Simplified_molecular-input_line-entry_system), is my way of representing Molecules in String format. It is used primarily to:
* Compare structures, e.g. if a species with the structure `CC(=O)C` is generated from a reaction, it is useful for the Mod to be able to identify this as Acetone.
* Store structures as NBT

## Chain Notation
FROWNS is very similar to SMILES with regards to acylcic compounds. FROWNS strings of linear and branched Molecules must be preceeded with the identifier `linear`. Examples of simple Molecules:
* Methane: `linear:C`
* Ethane: `linear:CC`
* Ethanol: `linear:CCO`
* Propan-2-ol: `linear:CC(O)C`
* 3-(dimethylethyl)-pentane: `linear:CCC(C(C)(C)C)CC`

Acidic Protons are notated as `H+<pkA>`, for example:
* Butanoic Acid: `linear:CCCC(=O)(OH+4.82)`

## Cyclic vs Acyclic Compounds
To save myself a nightmare when rendering cyclic Molecules in 3D, all cyclic Molecules must be represented as derivatives of the simplest topologically equivalent cycle (this is where the 'FR' in FROWNS comes from). Each cycle has hard-coded positions, and the FROWNS string looks like this: `<cycle>:<substituent1>,<substituent2>,<substituent3>,...`.
For example:
* Benzene: `benzene:,,,,,`
* Methylbenzene: `benzene:C,,,,,`
* 1,3-dimethylbenzene: `benzene:C,,C,,,`

Each substituent can be a Chain Molecule, for example:
* Aspirin: `benzene:C(=O)(OH+3.5),OC(=O)C,,,,`
