# Billboard Implementation Guide

Global guide on how to Implement a Billboard that updates based off of a set list of string parameters in Project OST.

Use this guide to learn how you can add your own stuff to Project OST

## 1. Create a new `LogicalVisibility` interface
- ### This interface will be used to toggle the visibility of our BillboardDevice
- Naviage to `TycoonStomper/cc/ci.verse`
- Create a new interface called LogicalVisibility
- Add 2 public Show and Hide methods

![image](https://github.com/user-attachments/assets/45270a6c-0477-4269-9679-ea6cce973cdc)

## 2. Create a new `StringReturnables` interface
- ### Description 
  - This interface will be used to take a map of items such as ` "[Name]" => "{Name}" ` and return they're associated value

- Add a public GetStringParams method that returns a map of [string]string


## 3. Create a new `StringInaugurable` interface
- Add a public Initialize Method that takes a StringReturnableInterface
