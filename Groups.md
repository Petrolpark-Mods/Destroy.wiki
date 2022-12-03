Destroy facilitates third-party add-ons to itself which explore areas of chemistry that Destroy does not - for example, Destroy does not currently include extensive alkyne chemistry, but if you wanted to make that in an add-on then the way to do that would be through Groups.

# Generic Reactions

This whole thing is going to be pretty chemistry-intensive. To understand more about this I recommend such platforms as a college education.

Most Reactions in Destroy are 'hard-coded' - the reactants and products are unambiguous, certain species, for example:

`Methyl Acetate + Carbon Monoxide -> Acetic Anhydride`

All three species here have defined structures. Adding unambiguous Reactions to your Destroy add-on is easy and there is sufficient documentation in [https://github.com/petrolpark/Destroy/tree/main/src/main/java/com/petrolpark/destroy/chemistry/Reaction.java](the source).

However, organic chemistry is modular and so Reactions can be 'generic' - taking place between any members of homologous series (groups of chemicals containing the same motif). An example of a generic Reaction would be:

`Carboxylic Acid + Alcohol -> Ester + Water`

In this example, the first three species are not defined single molecules, but rather entire sets - there are an infinite number of molecules which are carboxylic acids. The way Destroy deals with Reactions like these is by identifying 'Groups' - tantamount to functional groups in chemistry. Carboxylic acids are all Molecules containing the 'Carboxylic Acid Group'.

# Defining A Group

Groups should extend the abstract class `Group`, and (1) include all relevant Atoms as private attributes, (2) with suitable getters, and (3) the only way of setting being in the initiation. I will use the example of a Carboxylic Acid Group.

```java
import com.petrolpark.destroy.chemistry.Atom;
import com.petrolpark.destroy.chemistry.Group;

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
};
```




