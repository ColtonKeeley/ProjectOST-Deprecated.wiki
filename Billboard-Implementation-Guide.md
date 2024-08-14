# Billboard Implementation Guide

Global guide on how to Implement a Billboard that updates based off of a set list of string parameters in Project OST.

Use this guide to learn how you can add your own stuff to Project OST

## 1. Create a new `LogicalVisibility` interface
- Naviage to `TycoonStomper/cc/ci.verse`
- Create a new interface called LogicalVisibility
- Add 2 public Show and Hide methods
![image](https://github.com/user-attachments/assets/45270a6c-0477-4269-9679-ea6cce973cdc)
## 2. Create a new `SuperClassInagurable` interface
- Naviage to `TycoonStomper/cc/ci.verse`
- Create a new interface called SuperClassInaugurable
- Add a public Initialize method that takes a Purchaseable as a param
![image](https://github.com/user-attachments/assets/20f26397-7c25-4289-8c38-c0c6ce2f783f)

## 3. Create a new `billboard_main` class
- Naviage to `TycoonStomper/cc/cc.verse`
- Create a new concrete class called billboard_main that implements the LogicalVisibility, SuperClassInaugurable & Runtime interfaces
- Add an optional variable MaybeOwner of type purchaseable 
- Add an editable BillboardDevice of type billboard_device
- Add an editable BillboardText of type string
- Implement the show and hide methods using BillboardDevice.ShowText/HideText
- Implement the OnBegin method that hide's the billboard
- Implement the Initialize method that defines the Owner 
![image](https://github.com/user-attachments/assets/8cabe1ca-642e-4e19-8186-19dbd46ae2f6)

## 4. Create a new `UseStringParamaters` function
