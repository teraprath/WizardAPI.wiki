# Implementation
## Using Maven
> ⚠️ Currently not available.
## Using Gradle
> ⚠️ Currently not available.
## Manual
1. Download the [latest](https://github.com/teraprath/WizardAPI/releases/latest) version
2. Add `WizardAPI.jar` file to your project. (Example: Create `libs/` folder in root directory and move the `.jar`-File)<br>

**Maven**
```xml
<dependency>
    <groupId>dev.mending</groupId>
    <artifactId>WizardAPI</artifactId>
    <version>{VERSION}</version>
    <scope>provided</scope>
    <systemPath>${project.basedir}/libs/WizardAPI-{VERSION}.jar</systemPath>
</dependency>
```
**Gradle**
```gradle
compileOnly files('libs/WizardAPI-{VERSION}jar')
```

# Getting Started
```java

// You need to specify a id (string) for every wand.    
Wand wand = new Wand("custom_wand", new ItemStack(Material.STICK)); // You can use any itemstack here

Spell spell = new Spell(player -> {

    // Spell Logic

}, Spell.ClickType.LEFT, Spell.ClickType.RIGHT, Spell.ClickType.RIGHT); // Combination: L-R-R

/*
 You can add up to multiple spells. But you have maximum of 8 since the combinations are limited.
 Possible Combinations: L-L-L, L-L-R, L-R-L, L-R-R, R-R-R, R-R-L, R-L-R, R-R-L 
*/
wand.bind(spell);

// You need to register wands into the API
WizardAPI.getInstance().register(wand);
```
# Methods
```java
WizardAPI api = WizardAPI.getInstance(); // Get instance

api.register(Wand wand); // Register wand
api.getWandById(String id); // Get Wand by ID
api.getWandByItem(ItemStack itemstack); // Get Wand by ItemStack
api.isWand(ItemStack itemstack); // Checks if a ItemStack is a Wand
api.getAllWands(); // Get all wands
```
# Full Example