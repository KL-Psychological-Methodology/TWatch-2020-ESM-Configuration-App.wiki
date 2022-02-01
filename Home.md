Welcome to the TWatch-2020-ESM-Configuration-App wiki! This software can be used to create study configuration files for our in-situ self-report firmware for the Lilygo T-Watch 2020 V2 (found here: https://github.com/KL-Psychological-Methodology/TWatch-2020-ESM).

## Getting the Application

To get the application, go to this repository's [Releases](https://github.com/KL-Psychological-Methodology/TWatch-2020-ESM-Configuration-App/releases), and download the _.zip_ file corresponding to your platform from the latest release. Once unpacked on your computer, you should be able to simply run the executable.

## Saving and Loading

At the far right of the top bar are two buttons: _Load_ and _Save_. Clicking the _Load_ button opens a file browser you can use to navigate to an existing configuration file and open it. Please note that at this point the applications lacks validity checks and safeguards, so trying to open an invalid configuration file (or a differen type of file alltogether) could result in unexpected behavior (usually the application should just do nothing).

Clicking the _Save_ button will also open a file browser. In it you can select a folder. You won't be able to select individual files or set a file name, as the configuration file needs to be called _config.json_ to work properly. Please note again that the application still lacks common features like autosave or a warning dialogue when you would overwrite an existing configuration file, so be careful when saving.

## Setting the Study Name

The top left corner shows the name of the study (_"New Study"_ for new studies). Clicking the icon next to it will allow you to change the studie's name.