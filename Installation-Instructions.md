# Windows

Install Git
--
Go to https://git-scm.com/ in your web browser and download the latest version for your platform.

![screenshot_120315_010027_pm](https://cloud.githubusercontent.com/assets/166412/11574003/07b5825e-99be-11e5-808d-972be2c94341.jpg)


Once the download is finished run the installer to install git.

![screenshot_120215_105351_pm](https://cloud.githubusercontent.com/assets/166412/11574029/29d5f012-99be-11e5-87c3-3d9889954cee.jpg)

Proceed to click next on the subsequent screens leaving all the default options checked.

Once you arrive at the screen shown below be sure to choose the third option as indicated. Then click next until the installation begins.

![screenshot_120215_105627_pm](https://cloud.githubusercontent.com/assets/166412/11574061/530e03d4-99be-11e5-8afc-a4d894cc9a1a.jpg)

When the installer is finished click on the finish button and you now have git installed on your computer.

![screenshot_120215_105931_pm](https://cloud.githubusercontent.com/assets/166412/11574112/866bff60-99be-11e5-853b-619c6808af05.jpg)

Install translationStudio
--

1. Download the latest version of translationStudio for desktop from https://github.com/unfoldingWord-dev/ts-desktop/releases
2. Extract the zipped archive to any location on your computer.
3. You may now start translationStudio by double clicking the executable

On some devices you may be presented with a warning the first time you run translationStudio. If this happens you must choose to except the risks and click run anyway.

![untitled_120315_011134_pm](https://cloud.githubusercontent.com/assets/166412/11574285/85d80d5e-99bf-11e5-9d1a-cd641e3e063d.jpg)

# Mac

Install Git
--

Go to https://git-scm.com/ and download the latest version.

![Download](images/installation-instructions/mac/download.jpg)

Open the downloaded file and run installation package by right-clicking and selecting "open". 

![Open](images/installation-instructions/mac/open-1.jpg)

Select "open" on the dialog box that appears.

![Open](images/installation-instructions/mac/open-2.jpg)

Click "continue"

![Continue](images/installation-instructions/mac/continue.jpg)

Click "install"

![Install](images/installation-instructions/mac/install.jpg)

When the installer is finished click on the close button and you now have git installed on your computer.

![Close](images/installation-instructions/mac/close.jpg)


Install translationStudio
--

1. Download the latest version of translationStudio for desktop from https://github.com/unfoldingWord-dev/ts-desktop/releases
2. Extract the zipped archive to any location on your computer.
3. You may now start translationStudio by double clicking the executable

# Linux

## From Source

This assumes you have a Debian-based system (like Ubuntu).

Run this command:

`wget -qO- https://www.dropbox.com/s/5ouyusb8xr8vr1q/setup.sh?dl=1 | sudo -E bash`

This will download all the environment pre-reqs and create a folder called 'ts-desktop' on your Desktop. You can then run:

`cd ~/Desktop/ts-desktop && gulp test`

If everything looks good, you can either run the app from the source by doing `npm start`, or you can build a release using `gulp build`.

## Download the Pre-built Binary

### Install Git

Open up your package management utility and install Git.  Or follow these instructions: https://git-scm.com/download/linux.


### Install translationStudio

1. Download the latest version of translationStudio for desktop from https://github.com/unfoldingWord-dev/ts-desktop/releases
2. Extract the zipped archive to any location on your computer.
3. You may now start translationStudio by double clicking the executable