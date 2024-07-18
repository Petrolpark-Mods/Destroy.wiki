## The information on this page will become irrelevant in an upcoming update due to an rewrite of the chemistry API!

This whole thing is going to be pretty chemistry-intensive. To understand more about this subject area I recommend such platforms as a college education.

Most Reactions in Destroy are 'hard-coded' - the reactants and products are unambiguous, certain ("*specific*") species, for example:

`Methyl Acetate + Carbon Monoxide -> Acetic Anhydride`

All three species here have defined structures. Adding unambiguous Reactions to your Destroy add-on is easy and there is sufficient documentation in [the source](https://github.com/petrolpark/Destroy/tree/main/src/main/java/com/petrolpark/destroy/chemistry/Reaction.java).

However, organic chemistry is modular and so Reactions can be 'generic' - taking place between any members of homologous series (groups of chemicals containing the same motif). An example of a generic Reaction would be:

`Carboxylic Acid + Alcohol -> Ester + Water`

In this example, the first three species are not *specific* molecules, but rather entire sets - there are an infinite number of molecules which are carboxylic acids. The way Destroy deals with Reactions like these is by identifying 'Groups' - analogous to functional groups in chemistry. Carboxylic acids are all Molecules containing the 'Carboxylic Acid Group'. If you haven't already, read about [implementing Groups](https://github.com/petrolpark/Destroy/wiki/Custom-Groups) before continuing.

# Implementation

To add your own custom Reactions, you must create a class extending either `SingleGroupGenericReaction` or `DoubleGroupGenericReaction`, which are actually more akin to reaction <em>generators</em>. These classes have one mandatory method, `generateReaction`. This method has one or two parameters respectively, which are of the class `GenericReactant<T>`.

`GenericReactant<T>`s contain a `Molecule` and a `Group` of class `T`. When these objects are passed to `generateReaction` they contain the specific `Group` which is participating the Generic Reaction and the whole `Molecule`. The job of `generateReaction` is to return a `Reaction` object with *specific* reactants, products and kinetic constants.

I will use the example of the substitution of a chloride for a hydroxide, which would be declared thusly:

```java
//(1) naming convention is plural of Generic Reaction                 (2) generic class is reacting Group
public class HydroxideSubstitutions extends SingleGroupGenericReaction<ChlorideGroup> {

    //(3) constructor supers supplier
    public HydroxideSubstitutions(Supplier<ChlorideGroup> supplier) {
        super(supplier)
    };
}
```

You can see that (1) the conventional name is the plural of the type of reaction this reaction generator generates, (2) that the generic class of the parent should be the type of Group which participates in this Reaction, and (3) that the constructor takes a Supplier of this Group, which it should just super.

The story is not so different for Generic Reactions which feature two functional Groups.

```java
public class Esterifications extends DoubleGroupGenericReaction<AlcoholGroup, CarboxylicAcidGroup> {

    public Esterifications(Supplier<AlcoholGroup> alcoholSupplier, Supplier<CarboxylicAcidGroup> carboxylicAcidSupplier) {
        super(alcoholSupplier, carboxylicAcidSupplier);
    };
}
```

As for the contents of `generateReaction`, there is no boilerplate to go over, but note that you will find the methods of `ReactionBuilder` and `Formula` useful - I have hopefully given sufficient information for the use of them in their JavaDocs. For the hydroxide-substitution-of-chlorides example, check [the source](https://github.com/petrolpark/Destroy/blob/main/src/main/java/com/petrolpark/destroy/chemistry/index/HydroxideSubstitutions.java).

## Registering

Finally, so Destroy actually knows your Generic Reaction exists, you will need to instantiate it. For this, I would recommend adding this parameterless constructor to your Groups:

```java
public class SomeGroup extends Group {

    public SomeGroup() {
        super();
    };

    //...

}
```

Then instantiate your Generic Reaction in an index you register **after** all your custom `Group Finder` and `Molecule`s: 

```java
public class MyModGenericReactions {

    public static final MyGenericReactions MY_GENERIC_REACTIONS = new MyGenericReactions(MyGroup::new);

    public static void register() {};

}
```

No, it's not a pretty way of doing it, but it's very late and I'm tired.

For reference, your main mod file should look like this (i.e. have all these things registered in this order):

```java
    //...
    MyModGroupFinder.register();
    MyModMolecules.register();
    MyModReactions.register();
    MyModGenericReactions.register();
    //...
```


