The left panel with the title _Questionnaires_ gives an overview of all questionnaires (it will be empty for new studies). To create a new questionnaire click the plus button on the top of this panel. New questionnaires will be called _"New Questionnaire"_ by default (please note that questionnaires should not have the same name, as this will cause unexpected behavior of the device. However, this is not checked by the application at this time).

If multiple questionnaires are present in a study, you can select a questionnaire to edit in the left panel by clicking it.

## Basic Configuration

Basic configuration of the questionnaire can be done in the top panel right of the _Questionnaires_ panel. You can set the questionnaire's name by clicking the edit button next to the name in the top left. With the _Delete Questionnaire_ button in the bottom right of this panel you can remove the questionnaire from the study (note that at this time the application will not ask again, and that deleting a questionnaire cannot be undone).

Below the study name are two checkboxes corresponding to the following questionnaire configuration options:

| Property | Description |
| :------- | :---------- |
| **active** | Whether or not the questionnaire is active or not. Inactive questionnaires are ignored by the device. This can be used to when you have a pool of common questionnaires for which you just want to deactivate certain questionnaires for a specific study without completely deleting the configuration. <br />Please note that inactive questionnaires still have to temporarily be parsed by the device each time it accesses the configuration, so having too many inactive questionnaires might cause slight slowdowns. |
| **event** | Used for event-scheduled questionnaires. If active, the questionnaire will be displayed in a list where it can be selected by the participant at any time. |

Below the top panel are three tabs, one for the configuration of items, one for setting notification times, and one for randomizing the order of groups of questions. See the corresponding wiki entries for information on the [configuration of items](https://github.com/KL-Psychological-Methodology/TWatch-2020-ESM-Configuration-App/wiki/Configuring-Items) and [notification times](https://github.com/KL-Psychological-Methodology/TWatch-2020-ESM-Configuration-App/wiki/Configuring-Notification-Times).

## Random Groups

The tab _Random Groups_ can be used to define groups of questions that should be randomized in order. To add a group, click the _Add Randomization Group_. Per default the device will read in up to five groups per questionnaire. You can then define a range of question indices. This range is inclusive. E.g., if the first item was an item with instruction text that should always be displayed, but the following five items should be randomized, you can define a random group from item 2 to item 6. Should you want to remove an item group again you can click the remove button to the right of the corresponding group.