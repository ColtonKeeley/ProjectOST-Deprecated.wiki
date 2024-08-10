---

# Setting Up a Basic Prop in ProjectOST

Basic props in ProjectOST serve as both interactive and decorative elements that players can purchase and place within their tycoons. This guide will walk you through the process of setting up a basic prop, with detailed explanations of each `@editable` attribute that can be customized.

## Prerequisite: Creating a Plot

Before you can add a basic prop, ensure you have followed the **Creating a Plot** tutorial. This step is crucial as it sets up the environment where your basic props will be used.

1. Navigate to the **BasicProps** section within the TycoonStomper interface.
2. Click the **+** icon to create a new basic prop class. This will expose several `@editable` attributes that you can configure in the FrontEnd.

## Editable Attributes in `basic_prop_buyable`

The `basic_prop_buyable` class inherits from the `purchaseable` class, which provides a template for all purchasable items in ProjectOST. Below is a detailed explanation of each `@editable` attribute you can customize for your basic prop:

### **Name**
- **Description**: The `Name` attribute specifies the name of the basic prop, which is displayed in the game and used for identification. This is crucial for organizing and referencing your prop within the game.
- **Glossary Reference**: Refer to the **Name** entry in the glossary to understand how this attribute impacts in-game item identification.

### **Description**
- **Description**: This attribute provides a brief description of the basic prop, often used in the UI to inform players about the prop's purpose or characteristics.
- **Glossary Reference**: The **Description** attribute can be crucial for giving players context about what the prop does or represents.

### **Price**
- **Description**: The `Price` attribute determines how much in-game currency the player must spend to purchase the prop. This cost is deducted from the player's balance upon purchase.
- **Glossary Reference**: See the **Price** entry to understand how it ties into the game’s economy and player progression.

### **CurrencyToSpendID**
- **Description**: This attribute identifies the type of currency the player must spend to purchase the prop. If your game uses multiple currencies (e.g., coins, gems), select the appropriate one here.
- **Glossary Reference**: The **CurrencyToSpendID** entry will give you a deeper understanding of how currencies are managed and spent in the game.

### **Prop**
- **Description**: The `Prop` attribute points to the specific visual model or asset that represents the basic prop in the game. This is what the player will see and interact with.
- **Glossary Reference**: Refer to the **Prop** entry to learn more about how visual assets are linked to game objects and how they are rendered in the game environment.

### **Ptype**
- **Description**: This attribute defines the type of purchasable item the prop represents. For a basic prop, this should typically be set to `BasicProp`.
- **Glossary Reference**: The **Ptype** entry explains how this categorization affects the prop’s behavior and how it is treated within the game’s systems.

### **InitialStatus**
- **Description**: The `InitialStatus` attribute determines whether the prop is initially locked or unlocked. This is useful for controlling access to the prop, such as making it available only after the player meets certain conditions.
- **Glossary Reference**: See the **InitialStatus** entry to understand how locking and unlocking mechanisms work for items in the game.

### **CanLoad**
- **Description**: This boolean attribute controls whether the prop can be loaded into the game environment. Set this based on whether the player has met the necessary conditions to use the prop.
- **Glossary Reference**: The **CanLoad** entry provides insight into how this attribute interacts with the game’s loading and resource management systems.

### **VFX (Visual Effects)**
- **Description**: The `VFX` attribute allows you to specify any visual effects associated with the prop, such as glow effects or particle animations. This can enhance the prop’s visual appeal and make it more engaging for the player.
- **Glossary Reference**: Check the **VFX** entry to explore different types of visual effects and how they can be applied to game objects.

### **SFX (Sound Effects)**
- **Description**: The `SFX` attribute links sound effects to the prop, which play when the prop is purchased, used, or interacted with. Sound effects are essential for providing feedback to the player and enhancing the immersive experience.
- **Glossary Reference**: The **SFX** entry in the glossary will help you understand how sound effects are integrated into game interactions and events.

### **ExperiencePointsToAdd**
- **Description**: This attribute specifies the amount of experience points (XP) awarded to the player when the prop is purchased. This can be used to incentivize purchases and reward players for expanding their tycoon.
- **Glossary Reference**: Refer to the **ExperiencePointsToAdd** entry to learn more about how XP is managed and awarded in the game.

### **GrantAmount**
- **Description**: The `GrantAmount` attribute determines the amount of a specific currency or resource given to the player when the prop is purchased. This is particularly useful for props that generate ongoing value or benefits.
- **Glossary Reference**: See the **GrantAmount** entry for more details on how this attribute works and how it affects player progression.

### **GrantInterval**
- **Description**: This attribute sets the interval at which the grant amount is awarded to the player (in seconds). It’s useful for props that provide periodic benefits.
- **Glossary Reference**: The **GrantInterval** entry will give you a better understanding of how timing and intervals are managed in the game.

### **PurchaseAnimationStyle**
- **Description**: This attribute controls the style of animation that plays when the prop is purchased. It adds a visual effect to the purchasing process.
- **Glossary Reference**: Explore the **PurchaseAnimationStyle** entry to learn more about available animation styles and how they enhance user interactions.

### **PurchaseAnimation**
- **Description**: The specific animation that plays during the purchase of the prop, such as a fade-in effect. This adds a dynamic element to the buying process.
- **Glossary Reference**: The **PurchaseAnimation** entry provides examples of different animations and their impact on player experience.

### **StartAs**
- **Description**: Defines the initial status of the item, determining whether it begins as locked or unlocked.
- **Glossary Reference**: Refer to the **StartAs** entry to understand how this affects the item’s availability and interaction with other game mechanics.

### **Accolade**
- **Description**: Associates an accolade with the item, potentially rewarding the player for making the purchase.
- **Glossary Reference**: The **Accolade** entry explains how accolades work and how they can be used to incentivize player actions.

### **OnUnlockCinematic**
- **Description**: Specifies a cinematic sequence that plays when the prop is unlocked, adding a dramatic or celebratory element to the unlocking process.
- **Glossary Reference**: The **OnUnlockCinematic** entry will guide you on how to set up and trigger cinematic sequences in the game.

### **OnPurchaseCinematic**
- **Description**: Similar to the unlock cinematic, this attribute defines the cinematic sequence that plays when the prop is purchased.
- **Glossary Reference**: See the **OnPurchaseCinematic** entry to learn how these sequences enhance the player’s purchasing experience.

### **BypassZone**
- **Description**: Determines whether the purchase zone requirement is bypassed when buying the item. Useful for allowing direct purchases without zone restrictions.
- **Glossary Reference**: The **BypassZone** entry provides insight into how zones control item interactions and how this attribute overrides those controls.

### **UnlockTheseItems**
- **Description**: An array of items that will be unlocked when this prop is purchased. This allows for complex item interactions and dependencies.
- **Glossary Reference**: The **UnlockTheseItems** entry explains how item unlocking works and how you can create chains of unlockable content.

### **PropsToInitialize**
- **Description**: An array of creative props that will be initialized when the item is purchased. This can be used to dynamically introduce new elements into the player’s tycoon upon purchasing the prop.
- **Glossary Reference**: The **PropsToInitialize** entry details how props are initialized and how this attribute can be used to enhance gameplay.

## Example of a Basic Prop Setup

Let’s configure a basic prop called "Magic Fountain" using the `@editable` attributes:

- **Name**: Magic Fountain
- **Description**: A beautiful fountain that adds elegance to your tycoon.
- **Price**: 1000 coins
- **CurrencyToSpendID**: CoinCurrency
- **Prop**: A 3D model of a fountain with flowing water.
- **Ptype**: BasicProp
- **InitialStatus**: Locked (the player needs to unlock this prop through gameplay)
- **CanLoad**: True (the player can load this prop if they meet the conditions)
- **VFX**: Sparkling effect surrounding the fountain
- **SFX**: Soothing water flow sound
- **ExperiencePointsToAdd**: 50 XP (rewards the player for purchasing the fountain)
- **GrantAmount**: 100 (grants 100 coins every minute)
- **GrantInterval**: 60 seconds
- **PurchaseAnimationStyle**: AnimationStyle.Grouped
- **PurchaseAnimation**: