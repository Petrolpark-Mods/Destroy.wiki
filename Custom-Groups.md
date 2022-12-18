Destroy facilitates third-party add-ons to itself which explore areas of chemistry that Destroy does not - for example, Destroy does not currently include extensive alkyne chemistry, but if you wanted to make that in an add-on then the way to do that would be through Groups.

# Generic Reactions

This whole thing is going to be pretty chemistry-intensive. To understand more about this subject area I recommend such platforms as a college education.

Most Reactions in Destroy are 'hard-coded' - the reactants and products are unambiguous, certain species, for example:

`Methyl Acetate + Carbon Monoxide -> Acetic Anhydride`

All three species here have defined structures. Adding unambiguous Reactions to your Destroy add-on is easy and there is sufficient documentation in [the source](https://github.com/petrolpark/Destroy/tree/main/src/main/java/com/petrolpark/destroy/chemistry/Reaction.java).

However, organic chemistry is modular and so Reactions can be 'generic' - taking place between any members of homologous series (groups of chemicals containing the same motif). An example of a generic Reaction would be:

`Carboxylic Acid + Alcohol -> Ester + Water`

In this example, the first three species are not defined single molecules, but rather entire sets - there are an infinite number of molecules which are carboxylic acids. The way Destroy deals with Reactions like these is by identifying 'Groups' - tantamount to functional groups in chemistry. Carboxylic acids are all Molecules containing the 'Carboxylic Acid Group'.

# Defining A Group

Groups should extend the abstract class `Group`, (1) include all relevant Atoms as private attributes (2) with suitable getters, and (3) the only way of setting being in the initiation. Additionally, you must (4) include a static method `getID()`, which returns a unique String. The method `getExampleMolecule()` is used for aesthetic purposes. I will use the example of a Carboxylic Acid Group.

```java
public class CarboxlyicAcidGroup extends Group {
    //(1) all relevant Atoms as private attributes:
    private Atom carbon;
    private Atom carbonylOxygen;
    private Atom alcoholOxygen;
    private Atom proton;

    public CarboxlyicAcidGroup(Atom carbon, Atom carbonylOxygen, Atom alcoholOxygen, Atom proton) {
        //(3) attributes are only set in the initiation:
        this.carbon = carbon;
        this.carbonylOxygen = carbonylOxygen;
        this.alcoholOxygen = alcoholOxygen;
        this.proton = proton;
    };
    
    //(2) getters for all Atoms:
    public Atom getCarbon() {
        return this.carbon;
    };

    public Atom getCarbonylOxygen() {
        return this.carbonylOxygen;
    };

    public Atom getAlcoholOxygen() {
        return this.alcoholOxygen;
    };

    public Atom getProton() {
        return this.proton;
    };

    //(4) public static 'getID' method
    public static String getID() {
        return "CARBOXYLIC_ACID";
    };

    @Override
    public Molecule getExampleMolecule() {
        return DestroyMolecules.GENERIC_CARBOXYLIC_ACID;
    };
};
```

You will also want to include any methods you might need for informing Reactions - for example, if this was the Alcohol Group, it would be good to have a method like `getOrder()` to indicate whether it was primary, secondary or tertiary.

# Group Finders

The system must be able to identify what constitutes your Group. This is done with a Group Finder. Group Finder objects have a method `findGroups()` which is called every time a new Molecule is created, or a Molecule is deserialized. The method `findGroups()` is passed the 'structure' of the Molecule (a `Map` mapping all Atoms in the Molecule to the list of Bonds each Atom has), and should return a list of Group objects.

You only need one Group Finder, as a single one can handle all your Groups, and can be used to prevent conflicts (for example, two different finders assigning a carbon as both being in a Carboxylic Acid Group and a Carbonyl Group). However you may wish to add more than one Group Finder for cleanliness. Group Finders should extend the abstract class `Group Finder`. Ensure the super is called in the constructor.

```java
public class MyNewGroupFinder extends GroupFinder {

    public MyNewGroupFinder() {
        super();
    };

    @Override
    public List<? extends Group> findGroups(Map<Atom, Bond> structure) {
        List<Group> groups = new ArrayList<>();
        for (Atom atom : structure.keySet()) {
            //do the logic that determines if an Atom is part of a Group
            groups.add(new CarboxylicAcidGroup(atom, otherAtom1, otherAtom2, otherAtom3);
        };
        return groups;
    };
    
};
```

To alert Destroy to the fact your Group Finder exists (so it can then use the Group Finder in the circumstances described above), simply instantiate the class (for example, by calling the following `register` method from your main mod class). **Ensure this is done before you register your Molecules.**

```java
public static void register() {
    MyNewGroupFinder finder = new MyNewGroupFinder();
};
```

Destroy will handle the rest automatically.