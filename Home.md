# Welcome to the Salesforce Flow Button Documentation

Please use this wiki to find out how the package works and how to leverage it to the max potential. You will find here documented components in the package, as well as some examples of how it can be used.

# Package Overview

The package includes a single component, Navigation Button. This component plays the role of the standard navigation buttons that come out of the box from Salesforce. They can also be used together. The `innerValue` variable, which gets populated on user click, can be used to decide the next flow steps. 

# Navigation Button Component

This component has several inputs which modifies the look and behavior of the button. The single output then defines if the button was clicked or not.

## Inputs
### Button Label
This defines the button label. It can be static or dynamic populated by formula.

### Button Variant
This defines the style of the button and is taken directly from the [lwc documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning-button/specification). 

> Accepted variants include base, neutral, brand, brand-outline, destructive, destructive-text, inverse, and success.
This value defaults to neutral.

![slds buttons](https://user-images.githubusercontent.com/46635736/204367161-74a73431-ad46-4399-83d9-f3986f8616c2.png)

The appearance can be seen in the [SLDS documentation](https://www.lightningdesignsystem.com/components/buttons/).

### Navigation Type
This defines what navigation type the button represents. The values come directly from the lwc `lightning/flowSupport` [module](https://developer.salesforce.com/docs/component-library/bundle/lightning-flow-support/documentation).
Accepted types include NEXT, BACK, PAUSE, FINISH.

### Icon Name
This defines the icon which can be displayed on the left or right side of the button label. 
It is taken directly from the [lwc documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning-button/specification). 

>Names are written in the format 'utility:down' where 'utility' is the category, and 'down' is the specific icon to be displayed.

The list of icons can be found in the [SLDS documentation](https://www.lightningdesignsystem.com/icons/).

### Icon Position
This defines if the selected icon will be displayed on the left or right side of the button label.
Options include left and right.

### Disabled
This defines if the button is disabled. You can utilize formula to have this attribute dynamic.

### Button Classes
This defines the classes on the `lightning-button` element. Most of the time you will utilize the [SLDS classes](https://www.lightningdesignsystem.com/).

For example, you can use `slds-align_absolute-center` to make the component center in the section.

![2022-11-28 20 59 55](https://user-images.githubusercontent.com/46635736/204369990-973993c8-bdbf-4015-90d0-39722668d297.png)

![2022-11-28 21 01 18](https://user-images.githubusercontent.com/46635736/204369982-8cc4853b-9b76-49ff-8b74-b7f08fff491b.png)

## Outputs
### Component Value
This variable gets populated by the label input in case the user clicks this button. Thanks to this you know which button was clicked by the user, simply check, if this variable is equal to the label.

## Examples
1. Multiple buttons offering the user to decide next steps of the flow.

![image](https://user-images.githubusercontent.com/46635736/204371591-a73cd35a-ac95-4b62-84ae-d279a2b72ce8.png)


2. Same button twice, to increase the UX in case of long form.

![image](https://user-images.githubusercontent.com/46635736/204371313-7c46433e-81ce-4a32-8e86-593776f0394d.png)
