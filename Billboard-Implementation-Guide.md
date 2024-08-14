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

## 4. Create a new `GetStringParamters` function
- > This function will be used to fetch [string]string values from anything wtih the StringReturnable interface implemented. 
- > This will then convert these values to their real values. I.e `Input: "Hi I'm [Base]" => Output: "Hi I'm ExampleBaseNameHere"`

- > #### Lets plan out how we'll create this function.
- > First we need to find every [] inside a string, then fetch the StringReturnables map and get the Value assocaited with the Key we found between the []
- > For example if the value between the brackets is Name then we need to go to our StringReturnable map and input Name as the Key
- > Then if there is an associated value to this Key we'll then replace whats inside the brackets with this value
- > Then we need to delete the brackets `[]` and update our current string value.
- > If we can no longer find any [] then we'll simply return the current string value.
#### My implementation
![A](https://github.com/user-attachments/assets/a33b5195-2b02-43f2-9d01-192bc7ab1ea2)
#### Explanation
