Certainly! I'll expand the glossary to include more details and make sure as much relevant information as possible is captured. I'll also include the file location for each item to help users navigate the codebase effectively.

---

# Glossary

This glossary provides detailed definitions and explanations for all the key elements, classes, methods, and properties within ProjectOST. Use this as a reference guide while working with the TycoonStomper system. The file location for each item is also provided for easy reference.

## **A**

### **AnimationStyle**  
*File: `ce.verse`*  
- **Grouped**: A style of animation where elements are grouped together.
- **LegoLike**: A Lego-like animation style.
- **LegoLike5x**: A Lego-like animation style with a 5x multiplier effect.

## **B**

### **Base_Setup**  
*File: `BaseManager.verse`*  
- Configuration settings for a base within the game, allowing users to set up and manage various elements like Props, Collectables, Conveyors, etc.
- **BaseClaimer**: Defines the claiming zone for the base and associated actions like hiding the zone, transmitting signals, etc.
- **TeamToAddTo**: Assigns players to a specific team upon claiming the base.

### **Base (Class)**  
*File: `BaseManager.verse`*  
- **UniqueID**: A unique identifier for each base.
- **Status**: The current claim status of the base (e.g., Unclaimed, Claimed).
- **Players**: An array that holds the list of players associated with the base.
- **Owner**: Reference to the `tycoon_stomper` owning the base.
- **Rebirthed**: Event triggered when a player performs a rebirth within the base.
- **Editable Arrays**: Arrays holding different types of elements that can be part of the base, such as `BasicProps`, `Collectables`, `Conveyors`, `Currencies`, etc.

### **BasicProps**  
*File: `BaseManager.verse`*  
- Basic properties or items associated with a base. These can be edited and configured as needed.

### **Billboard Device (Display)**  
*File: `cc.verse`*  
- A visual representation device used in the game to display information, typically linked to currencies or other significant game elements.

## **C**

### **CanLoad**  
*File: `superclass.verse`*  
- A logic property indicating whether an item can be loaded or not.

### **ClaimStatus**  
*File: `BaseManager.verse`*  
- The current state of a base regarding its claim status, which might be `Unclaimed` or `Claimed`.

### **CollectionZone**  
*File: `cc.verse`*  
- The zone within a base where currency can be collected by players.
- When enabled player's currency will be placed in this collection zone and a player must walk into it to claim.
- When disabled player's currency will instantly be granted to them. 

### **Conveyor (Class)**  
*File: `conveyor.verse`*  
- Represents a conveyor system within the game.
- **ConveyorConfig**: The configuration settings for the conveyor, including speed and end coordinates.
- **ConveyorID**: Identifies the specific conveyor index within the base.
- **ConveyorEnd**: The endpoint of the conveyor’s movement.
- **ConveyorSpeed**: The speed at which the conveyor moves items.

### **CurrencyConfig (Class)**  
*File: `cc.verse`*  
- **Name**: The name of the currency.
- **Display**: The visual representation of the currency, typically a billboard device.
- **MaybeCollectionZone**: An optional collection zone for the currency.
- **VFX**: Visual effects associated with the currency.
- **SFX**: Sound effects associated with the currency.
- **AmountToClaim**: The amount of currency that can be claimed.

### **CreateID**  
*File: `cf.verse`*  
- A utility function that generates a random string of a specified length, used to create unique IDs within the game.

### **CurrencyOnHitID**  
*File: `hitable.verse`*  
- The ID of the currency granted when a hitable target is successfully hit by the player.

### **CurrencyToSpendID**  
*File: `superclass.verse`*  
- ID of the currency required to purchase a particular item.

### **CurrencyToReceiveID**  
*File: `superclass.verse`*  
- ID of the currency received upon a successful transaction or action.

### **ConveyorProp**  
*File: `conveyor.verse`, `dropper.verse`*  
- The visual and functional representation of the conveyor within the game.

### **Conveyors**  
*File: `BaseManager.verse`*  
- Array holding all conveyors associated with a base.

## **D**

### **DecimalTruncation**  
*File: `BaseManager.verse`*  
- A setting that truncates large numbers to a specified decimal place, often used to simplify currency or score displays (e.g., 1,356,000 becomes 1.35M).
- The value you specify describes how many decimal values are included.

### **Detail**  
*File: `superclass.verse`, `cc.verse`*  
- A method used to print detailed information about a purchasable item, including its name, ID, description, price, and currency information.

### **Dropper (Class)**  
*File: `dropper.verse`*  
- Represents a dropper system in the game that dispenses items or currency.
- **DropperConfig**: Configuration settings for the dropper, such as `RewardID`, `RewardAmount`, and `SpawnInterval`.
- **ConveyorProp**: The conveyor associated with the dropper.

### **Droppers**  
*File: `BaseManager.verse`*  
- Array holding all droppers associated with a base.

## **E**

### **EXPIRAMENTAL_DEBUG**  
*File: `cc.verse`, `cf.verse`*  
- A boolean variable that enables or disables debug logging when set to `true`. This is used for troubleshooting and testing purposes.

### **ExpandedFX**  
*File: `cfxi.verse`*  
- An interface that extends `IntegralFX` and adds methods for playing and stopping both visual and audio effects.

### **ExpandedAudibles**  
*File: `cfxi.verse`*  
- An interface defining methods to manage audio effects, including playing and stopping sounds.

### **ExpandedVisuals**  
*File: `cfxi.verse`*  
- An interface defining methods to manage visual effects, including playing and stopping visuals.

## **F**

### **FXSystem**  
*File: `cfxi.verse`*  
- An interface that defines the structure for handling events and effects within the game. Key methods include `OnEvent` and `EndEvent`.

### **FadeIn**, **SlowFadeIn**, **FastFadeIn**  
*File: `ce.verse`*  
- Different types of animations that control how elements appear on screen.
- All Fade elements start 1000m in the sky and will then fade down. 


## **G**

### **GlobalSuperlog**  
*File: `cf.verse`*  
- A logging function that prints information to the console when global logging is enabled.
- Can only be enabled by entering the `cf.verse` file & setting UseGlobalSuperLog = true

### **GlobalizedDetailing**  
*File: `cf.verse`*  
- A method that provides detailed information about a purchasable item, formatted for easy reading.

### **GrantMoney**  
*File: `cf.verse`, `hitable.verse`*  
- A function that grants currency to a player based on specific events or actions.
- By default the GrantMoney function can only work if the Player is located in the base that was parsed

## **H**

### **Hitable (Class)**  
*File: `hitable.verse`*  
- Represents a target or object that can be interacted with by players, typically involving shooting or hitting with a pickaxe.
- **HitableConfig**: Configuration settings for the hitable item, including `CurrencyOnHitID`, `OnHitGrantAmount`, and `OptItemGranter`.
- **OnHitExperienceAmount**: The experience points granted to the player when they successfully hit the target.

### **HideProps**  
*File: `superclass.verse`*  
- A method that hides the props associated with a purchasable item or base.

### **HudConfig**  
*File: `hitable.verse`*  
- Configuration related to the HUD (Heads-Up Display) that shows information or updates based on game events.

## **I**

### **Initialize**  
*File: All Files*  
- A method used across various classes to set up and prepare objects or items for use. This often involves setting initial values and linking to other game elements.
- Classes withthe Inagurable, LogicalInagurable and SuperInagurable interfaces will always provide a default Initialize implimentation

### **IntegralFX**  
*File: `cfxi.verse`*  
- An interface that provides methods for initializing both visual (`IntegralVisuals`) and audio (`IntegralAudibles`) effects.

### **IntegralVisuals**  
*File: `cfxi.verse`*  
- An interface that manages the initialization of visual effects.

### **IntegralAudibles**  
*File: `cfxi.verse`*  
- An interface that manages the initialization of audio effects.

## **L**

### **LogicalStatus**  
*File: `ce.verse`*  
- Represents whether an object or element is `Enabled` or `Disabled`.

### **LegoLike**, **LegoLike5x**  
*File: `ce.verse`*  
- Specific styles of animation that mimic the appearance of Lego constructions.

## **M**

### **MoneyLeague**  
*File: `cc.verse`, `BaseManager.verse`*  
- A class managing the currency generation within a base. Tracks and updates the amount of currency generated per second for each ID.
- The money league itself isn't required for currency transactions to occur.

### **MoneyGranted**  
*File: `BaseManager.verse`

- An event within a base that records when money is granted to a player, including details such as player ID, amount, and currency ID.

### **MoveTime**  
*File: `conveyor.verse`*  
- The time it takes for a prop or item to move from the start to the end of a conveyor.

## **N**

### **NPCSpawners**  
*File: `BaseManager.verse`*  
- Arrays within the base class that manage the spawning of NPCs (Non-Player Characters) within the game.

### **Name**  
*File: `superclass.verse`, `cc.verse`*  
- The name of an item, prop, or currency, often editable by the user.

## **O**

### **OnBought**  
*File: `superclass.verse`*  
- A method triggered when a purchasable item is bought, often used to apply additional effects or configurations.

### **OnHit**  
*File: `hitable.verse`*  
- An event triggered when a player successfully hits a target, usually leading to rewards or effects.

### **OptItemGranter**  
*File: `hitable.verse`*  
- An optional configuration that grants items to players upon a successful hit.

### **OverrideHudConfig**  
*File: `hitable.verse`*  
- An optional HUD configuration that can override the default HudConfig and use the custom messages you provide when an event occurs.

## **P**

### **Pets**  
*File: `BaseManager.verse`*  
- Arrays within the base class that manage pets associated with the base.

### **PurchaseableType**  
*File: `ce.verse`*  
- An enumeration describing the type of a purchasable item, such as `Undefined`, `BasicProp`, `Conveyor`, `Dropper`, `NPCBuyable`, `Shootable`, `Hitable`, `DanceFloor`, and `Pet`.

### **PurchasedStatus**  
*File: `ce.verse`*  
- An enumeration indicating whether an item has been `Purchased` or `NotPurchased`.

## **R**

### **Rebirth**  
*File: `BaseManager.verse`, `cf.verse`*  
- A gameplay mechanic where players can reset certain progress in exchange for bonuses or multipliers. Associated with the `Rebirthed` event in bases.

### **RebirthCashMultiplier**  
*File: `BaseManager.verse`*  
- A multiplier applied to cash rewards when a player undergoes a rebirth.


### **Rebirthable**  
*File: `ci.verse`*  
- A interface that defines if a specific class knows what to do when it is told to rebirth.


## **S**

### **Shootable (Class)**  
*File: `BaseManager.verse`*  
- Represents a shootable target or item within the game that players can interact with.
- **ShootableConfig**: Configuration settings for the shootable item.

### **ShowProps**  
*File: `superclass.verse`*  
- A method that reveals or displays the props associated with a purchasable item or base.

### **StringShow**  
*File: `cf.verse`*  
- A method to display a localized message on the HUD for a specific player.

## **T**

### **TestAndCommitPurchase**  
*File: `superclass.verse`*  
- A method that checks if the player has enough resources to purchase the item and commits the purchase if conditions are met.

## **U**

### **Unlock**  
*File: `superclass.verse`*  
- A method that unlocks an item, making it available for use or purchase.

### **UnlockDependents**  
*File: `superclass.verse`*  
- A method that unlocks all items dependent on the currently unlocked item.
- This will unlock all items listed in the `UnlockTheseItems` setting.

### **UseGlobalSuperLog**  
*File: `cf.verse`*  
- A global setting that enables comprehensive logging when set to `true`. Useful for mass debugging.

## **V**

### **VFX (Visual Effects)**  
*File: `cc.verse`, `cfxi.verse`*  
- Visual effects associated with various items, events, or actions within the game. Managed by the `IntegralVisuals` and `ExpandedVisuals` interfaces.

### **Vector3**  
*File: `conveyor.verse`*  
- A data structure representing a 3D coordinate (x, y, z), often used to define positions or directions in the game.

## **X**

### **XP (Experience Points)**  
*File: `hitable.verse`*  
- Points awarded to players for completing actions, hitting targets, or achieving milestones within the game.
- This feature isnt fully implemented. And is not to be confused with Accolades / Battle Pass XP. 

---

This expanded glossary covers a wide range of elements and includes the file locations for easy reference. Let me know if there are any more elements you’d like to include or if you have any further requests!