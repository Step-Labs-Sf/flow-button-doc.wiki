# Inputs
## Button label
Defines the label of the button. It can be static or dynamically filled with a formula.

## Button variant
Defines the button style and is taken directly from the [lwc](https://developer.salesforce.com/docs/component-library/bundle/lightning-button/specification) documentation.

> Accepted variants include base, neutral, brand, brand-outline, destructive, destructive-text, inverse, and success.
This value defaults to neutral.

![slds buttons](https://user-images.githubusercontent.com/46635736/204367161-74a73431-ad46-4399-83d9-f3986f8616c2.png)

The layout can be seen in the [SLDS documentation](https://www.lightningdesignsystem.com/components/buttons/).

**Default value:** neutral

## Navigation type
Specifies what type of navigation the button represents. The values come directly from the lwc `lightning/flowSupport` [module](https://developer.salesforce.com/docs/component-library/bundle/lightning-flow-support/documentation).
Acceptable types include NEXT, BACK, PAUSE, FINISH.

Please note that the defined type must be available on this screen. For example, if you define `Type = NEXT` and the screen is the last screen in the flow, then the only available option is `FINISH` and the button click will not proceed the user to the next element in the flow.

**Default:** NEXT

## Icon name
Defines an icon that can appear on the left or right side of the button label.
It is taken directly from the [lwc](https://developer.salesforce.com/docs/component-library/bundle/lightning-button/specification) documentation.

>Names are written in the format 'utility:down' where 'utility' is the category, and 'down' is the specific icon to be displayed.

A list of icons can be found in the [SLDS documentation](https://www.lightningdesignsystem.com/icons/).

## Icon position
Determines whether the selected icon appears on the left or right side of the button label.
Options include left and right side.

**Default:** Left

## Disabled
Specifies whether the button is disabled. You can use a formula to make this attribute dynamic.

**Default:** False

## Button classes
Defines the classes of the `lighting-button` element. In most cases you will use [SLDS classes](https://www.lightningdesignsystem.com/).

For example, you can use `slds-align_absolute-center` to center the element in a section.

![2022-11-28 20 59 55](https://user-images.githubusercontent.com/46635736/204369990-973993c8-bdbf-4015-90d0-39722668d297.png)

![2022-11-28 21 01 18](https://user-images.githubusercontent.com/46635736/204369982-8cc4853b-9b76-49ff-8b74-b7f08fff491b.png)

# Outputs
## Component value
This variable is filled with the button label if the user clicks this button. This lets you know which button the user clicked, just check if this variable equals the label.

![image](https://user-images.githubusercontent.com/46635736/204374984-4c7c0696-f564-42ee-85b4-caffe90a96b3.png)

We strongly recommend using either a variable, formula, or constant for the button label. This way, you can check against this flow attribute, and you can prevent any typos in the decision element.

![image](https://user-images.githubusercontent.com/46635736/204374844-9c5590fb-641b-49fb-b6b0-53df29fd3107.png)

Or you can simply check whether `innerValue` is null or not.

![image](https://user-images.githubusercontent.com/46635736/204374430-473a5932-332e-4cca-be02-86901d92d693.png)
