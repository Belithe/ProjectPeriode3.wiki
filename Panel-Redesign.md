## Intro
The redesign of the panels allows you to create different views more easily. Here's a guide on how to work with them.

## Step 1: creating a User Control
Panels are now User Control's. To add a new User Control, rightclick the UI project and click add > User Control. A popup will appear. Type in a name (best to end with 'View') and click 'create'.

## Step 2: general settings
Use '938, 455' as the User Controls size and if there is a title (label) set the position to '3,12' for the best results.

## Step 3: adding logic
Press F7 on your keyboard to go to the code. It's best create a new method with your logic to fetch something from the database and call this method from the constructor.

## Step 4: adding the panel to the main view
Go into 'SomerenUI' and add a new menuItem. Dubble click on that item to add a click event. Now type into the create method:

```cs
showPanel(new <User Control class name>());
```

For example, if you just created a User Control called 'CashRegisterView' it would be:

```cs
showPanel(new CashRegisterView());
```