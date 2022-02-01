To edit a questionnaire's items, select that questionnaire, then select the _Items_ tab. In the items panel you can add items by pressing the _Add Item_ button at the top right. Each individual item panel will have a delete button at its top right that you can use to delete that item again (you will not be prompted again, and deleting an item cannot be undone).

Each item definition consists of several parts. On the item definition panel's left is an indicator of the item's index, as well as two buttons that allow moving the item within the item order. Next, each item has the following properties:

| Property | Description |
| :------- | :---------- |
| **Item Name** | The item's name. This is never shown to the participant, it is only used to identify the item in the response files. |
| **Prompt** | The item's instructional text. |
| **Mandatory** | If checked then the item's "Continue" button will be disabled until the participant has provided an input. |
| **Item Type** | Sets the item's response format. Setting this will display additional configuration options specific to the item type. See below for details on the different item types. Please note that while common properties like item name are preserved when switching item types, type specific sub-options will be reset. I.e., if you switch from one type to another, and then back, the original configuration will not be restored. |

## Item Types

### Text

The text item type is the default. It is a pseudo-type, as it has no actual response format, and thus no further configuration options. It is used to display bigger amounts of text, for example as instruction text for the items following it. As it has no actual response it is omitted in the response log files.

### Likert Scale

A Likert Scale using multiple discrete points. Each of the scale ends can have an associated label. This item type uses the following sub-options:

| Property | Description |
| :------- | :---------- |
| Number of Points | The number of scale points. Note that the total scale has a fixed width on the device, which is equally divided among the individual point buttons. Therefore the buttons become smaller the higher the number of points, and thus harder to press accurately. In our experience a 7 point scale is the upper limit of usability. |
| Left and Right Labels| The labels at the scale end points. |

When logged, the leftmost point would be indicated by a value of 1.

### Visual Analogue Scale

A continuous visual analogue scale using a slider as an input. Each of the scale ends can have an associated label, which can be set using the item's sub-options.

The scale end points are indicated by the values 0 and 100, making this a 101 step scale. Note, however, that technically the scale steps are not equal intervals, as the scale is displayed as around 220 pixels wide, meaning there is no one-to-one correspondence between pixels and steps on the scale. While this means that some intervals are harder to target specifically than others (something that does not happen anyway) the scale is linear, meaning there are no biases in one direction or the other.

### Numeric

This item type allows for numeric responses. It consists of a number display in which on of the digits is highlighted. Participants can tap digits to highligt them. Two buttons then allow the participant to increment or decrement the selected digit. It uses the following sub-options:

| Property | Description |
| :------- | :---------- |
| **Number of Digits** | The number of digits displayed. This implicitly also sets the range of possible values. |
| **Minimum and Maximum Values** | The end points of the range that can be input. |

The initial value will either be 0, or the set minimum value, if it is higher.

### Options

The options type item allows to display multiple text options for the participant to choose from, similar to a dropdown menu. These options are presented in a roller, with up to three options visible at a time and the middle (selected) option highlighted. The participant can navigate it by swiping through the options.

Initially it has only one sub-option, which is the number of answer options for the participant. Once you set it to a value higher than 0, you will see the corresponding number of additional input options become available for you to edit. Note that when you lower the number of options again, the unneded options will be deleted, alongside their content. This is not reversible, so if you have the last option configured with some text, then lower the number of options by one and then increase it again by one, the last option will be empty.