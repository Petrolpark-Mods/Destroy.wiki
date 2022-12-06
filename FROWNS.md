The Fairly Restrictive Overcumbersome Way to Notate Species, adapted from [SMILES](https://en.wikipedia.org/wiki/Simplified_molecular-input_line-entry_system), is my way of representing Molecules in String format. It is used primarily to:
* Compare structures, e.g. if a species with the structure `linear:CC(=O)C` is generated from a reaction, it is useful for the Mod to be able to identify this as Acetone.
* Store structures as NBT

I will attempt to explain , but the best way to understand is probably by checking [the extensive list of examples](https://github.com/petrolpark/Destroy/blob/main/src/main/java/com/petrolpark/destroy/chemistry/index/DestroyMolecules.java) I made for Destroy.

## Chain Notation
FROWNS is very similar to SMILES with regards to acylcic compounds - I'm not going to retype what you can perfectly easily find on [the Wikipedia page](https://en.wikipedia.org/wiki/Simplified_molecular-input_line-entry_system), so go and check that for your starter course on SMILES. Instead I will simply highlight the differences between SMILES and FROWNS.

FROWNS strings of linear and branched Molecules must be preceeded with the identifier `linear`. Examples of simple Molecules:
* Methane: `linear:C`
* Ethane: `linear:CC`
* Ethanol: `linear:CCO`
* Propan-2-ol: `linear:CC(O)C`
* 3-(dimethylethyl)-pentane: `linear:CCC(C(C)(C)C)CC`

Acidic Protons are notated as `H+<pkA>`, for example:
* Butanoic Acid: `linear:CCCC(=O)(OH+4.82)`

Double (2c4e) bonds are notated as `=`, triple (2c6e) bonds as `#`, and 'aromatic bonds' (a term I invented for interactions best represented in Lewis structures as one-and-a-half single bonds, i.e. 2c3e bonds) as `~`. For example:
* Buta-1,3-diene: `linear:C=CC=C`
* Ethanenitrile: `linear:CC#N`
* Acetate anion: `linear:CC(~O)~O`

Importantly, if an Atom is double (or otherwise non-single) bonded to the next Atom, and has a side group, the double bond notation must come first. For example chloroethene is `linear:C=(Cl)C` and not `linear:C(Cl)=C`.

## Cyclic vs Acyclic Compounds
To save myself a nightmare when rendering cyclic Molecules in 3D, all cyclic Molecules must be represented as derivatives of the simplest topologically equivalent cycle (this is where the 'Fairly Restrictive' in FROWNS comes from). Each cycle has hard-coded positions (see below), and the FROWNS string looks like this: `<cycle>:<substituent1>,<substituent2>,<substituent3>,...`.
For example:
* Benzene: `benzene:,,,,,`
* Methylbenzene: `benzene:C,,,,,`
* 1,3-dimethylbenzene: `benzene:C,,C,,,`

Each substituent can be a Chain Molecule, for example:
* Aspirin: `benzene:C(=O)(OH+3.5),OC(=O)C,,,,`
