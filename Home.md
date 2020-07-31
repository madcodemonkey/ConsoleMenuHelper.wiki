# ConsoleMenuHelper

Used to create .NET Core console applications with menus.  It uses reflection to find the menu items and builds the menus for you so that you can focus on the work the menu item does.  It was originally developed to help me test Azure Functions.

# Examples
- [Example 1](Example-1) - Shows how to setup a console application from scratch

# Concepts
- [Switching menus](Concept-Switching-Menus)
- [Overriding built-in classes](Concept-overriding)

# Included Helpers
- [Prompt Helper](Prompt-Helper) (**TODO**)- An injectable service that helps you get information from users
- [Console Command](Console-Command) (**TODO**) - An injectable service that wraps Console so that you can more easily Unit test your menu items.  I use it mainly for testing Prompt Helper.
