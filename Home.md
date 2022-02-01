Welcome to the TWatch-2020-ESM-Configuration-App wiki! This software can be used to create study configuration files for our in-situ self-report firmware for the Lilygo T-Watch 2020 V2 (found here: https://github.com/KL-Psychological-Methodology/TWatch-2020-ESM).

## Getting the Application

To get the application, go to this repository's [Releases](https://github.com/KL-Psychological-Methodology/TWatch-2020-ESM-Configuration-App/releases), and download the _.zip_ file corresponding to your platform from the latest release. Once unpacked on your computer, you should be able to simply run the executable.

## A Note on the State of the Application

This application is intended to make the creation of configuration files for the **TWatch-2020-ESM** project easyer, by taking care of generating a valid json files with the right key names, etc. However, while the functionality is there for that, the application is still early in development and lacks some features you may expect, like autosave, reopening the last edited configuration file on startup, an undo feature, and others. We intend to improve this software over time, but will include information on how to prevent the generation of improper configuration files in this wiki for the time being.

## Saving and Loading

At the far right of the top bar are two buttons: _Load_ and _Save_. Clicking the _Load_ button opens a file browser you can use to navigate to an existing configuration file and open it. Please note that at this point the applications lacks validity checks and safeguards, so trying to open an invalid configuration file (or a differen type of file alltogether) could result in unexpected behavior (usually the application should just do nothing).

Clicking the _Save_ button will also open a file browser. In it you can select a folder. You won't be able to select individual files or set a file name, as the configuration file needs to be called _config.json_ to work properly. Please note again that the application still lacks common features like autosave or a warning dialogue when you would overwrite an existing configuration file, so be careful when saving.

## Setting the Study Name

The top left corner shows the name of the study (_"New Study"_ for new studies). Clicking the icon next to it will allow you to change the studie's name.