Thank you for helping on FrSky Ethos localization!

### What you need

1) the Ethos simulator (installation is explained [here](https://github.com/FrSkyRC/ETHOS-Feedback-Community/wiki/Ethos-simulators))
2) a text editor which is able to read / write your translations in UTF-8 encoding (i.e. Visual Studio Code)

### Preparation

Choose the right language in the simulator

![image](https://user-images.githubusercontent.com/50834778/110788740-50973680-826f-11eb-848b-cbe1655fba38.png)

#### Find the directory where you installed the simulator

It should be something like C:\Program Files (x86)\FrSky\Ethos\X20S

![image](https://github.com/FrSkyRC/ETHOS-Feedback-Community/assets/50834778/56118732-26ac-4e87-a69a-c2a3b4cea5da)

#### Enter in the directory "i18n" and find the CSV file associated to your language

You will find there the file which has been used for the current simulator translations. Don't modify the files in this directory, your changes won't be taken into account. Instead follow the next steps!

![image](https://github.com/FrSkyRC/ETHOS-Feedback-Community/assets/50834778/46de99ad-acc1-4905-aeef-aaaa91950786)

#### Find the directory where your Ethos settings are stored

It should be something like C:\Users\\\<username>\\\.ethos\\X20S

#### Create the translations subdirectory and copy your translations file there

![image](https://github.com/FrSkyRC/ETHOS-Feedback-Community/assets/50834778/13a90051-26c5-4d48-bd04-7a1af3202785)

###  Now work on your translations

#### Edit the translations file and save it with UTF-8 encoding

![image](https://github.com/FrSkyRC/ETHOS-Feedback-Community/assets/50834778/bf451180-fc2b-4372-8b02-37aef37b97d1)

#### Now restart the simulator to check your translations. It's mandatory to restart it after each change to take it into account.

![image](https://user-images.githubusercontent.com/50834778/110910759-12068800-8312-11eb-8af1-82dfc3c1325a.png)

### How to "compile" your translations so that they can be used on the radio

_TODO a new tool is coming in Ethos Suite for that purpose!_

### How to push your translations so that they are taken into account in the next release

You will need to clone this repository, using any git tool (the easiest solution today seems GitHub Desktop). Once this directory is cloned, you may replace the existing file with your own one, then open your own fork and push your modifications, then you may open a Pull Request so that it can be reviewed and integrated.

Thanks a lot for your participation!
