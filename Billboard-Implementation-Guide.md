# Billboard Implementation Guide

Global guide on how to Implement a Billboard that updates based off of a set list of string parameters in Project OST.

Use this guide to learn how you can add your own stuff to Project OST

## 1. Create a new `LogicalVisibility` interface
> This interface will be used to toggle the visibility of our BillboardDevice
- Naviage to `TycoonStomper/cc/ci.verse`
- Create a new interface called LogicalVisibility
- Add 2 public Show and Hide methods

![image](https://github.com/user-attachments/assets/45270a6c-0477-4269-9679-ea6cce973cdc)

## 2. Create a new `StringReturnables` interface
> This interface will be used to return a map of items such as ` "[Name]" => "{Name}" ` Later we'll build a function that takes this map and converts it to its real value. 
- Add a public GetStringParams method that returns a map of [string]string

![image](https://github.com/user-attachments/assets/922c2f29-34d9-4b05-a3d7-1a4cbe130286)


## 3. Create a new `StringInaugurable` interface
> This interface will be used to build out our billboard_main class and to define its StringReturnable list such as ` "[Name]" => "{Name}" `
- Add a public Initialize Method that takes a StringReturnableInterface

![image](https://github.com/user-attachments/assets/6a0122be-e773-4f9e-8b69-ed26620b931c)
