# Inputs
## Button Label
This defines the button label. It can be static or dynamicly populated by formula.

## Button Variant
This defines the style of the button and is taken directly from the [lwc documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning-button/specification).

> Accepted variants include base, neutral, brand, brand-outline, destructive, destructive-text, inverse, and success.
This value defaults to neutral.

![slds buttons](https://user-images.githubusercontent.com/46635736/204367161-74a73431-ad46-4399-83d9-f3986f8616c2.png)

The appearance can be seen in the [SLDS documentation](https://www.lightningdesignsystem.com/components/buttons/).

**Default:** neutral

## Navigation Type
This defines what navigation type the button represents. The values come directly from the lwc `lightning/flowSupport` [module](https://developer.salesforce.com/docs/component-library/bundle/lightning-flow-support/documentation).
Accepted types include NEXT, BACK, PAUSE, FINISH.

**Default:** NEXT

## Icon Name
This defines the icon which can be displayed on the left or right side of the button label.
It is taken directly from the [lwc documentation](https://developer.salesforce.com/docs/component-library/bundle/lightning-button/specification).

>Names are written in the format 'utility:down' where 'utility' is the category, and 'down' is the specific icon to be displayed.

The list of icons can be found in the [SLDS documentation](https://www.lightningdesignsystem.com/icons/).

## Icon Position
This defines if the selected icon will be displayed on the left or right side of the button label.
Options include left and right.

**Default:** Left

## Disabled
This defines if the button is disabled. You can utilize formula to have this attribute dynamic.

**Default:** False

## Button Classes
This defines the classes on the `lightning-button` element. Most of the time you will utilize the [SLDS classes](https://www.lightningdesignsystem.com/).

For example, you can use `slds-align_absolute-center` to make the component center in the section.

![2022-11-28 20 59 55](https://user-images.githubusercontent.com/46635736/204369990-973993c8-bdbf-4015-90d0-39722668d297.png)

![2022-11-28 21 01 18](https://user-images.githubusercontent.com/46635736/204369982-8cc4853b-9b76-49ff-8b74-b7f08fff491b.png)

# Outputs
## Component Value
This variable gets populated by the label input in case the user clicks this button. Thanks to this you know which button was clicked by the user, simply check, if this variable is equal to the label.

![image](https://user-images.githubusercontent.com/46635736/204374984-4c7c0696-f564-42ee-85b4-caffe90a96b3.png)

We highly suggest using either variable, formula or constant for the button label. This way you can check against this flow attribute, and you can prevent any typos in the decision element.

![image](https://user-images.githubusercontent.com/46635736/204374844-9c5590fb-641b-49fb-b6b0-53df29fd3107.png)

Or you can simply check if the `innerValue` is null or not.

![image](https://user-images.githubusercontent.com/46635736/204374430-473a5932-332e-4cca-be02-86901d92d693.png)

