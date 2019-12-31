      | |      (_)    | |      (_)     ___   
      | |__    | |    | |__    | |    / _ \  
      |____|  _|_|_   |____|  _|_|_   \___/  
    _|"""""|_|"""""|_|"""""|_|"""""|_|"""""| 
    "`-0-0-'"`-0-0-'"`-0-0-'"`-0-0-'"`-0-0-' 


LiLio is build by privacy focused individuals and we believe your private data is important to you, so we go to great lengths to make sure your data is properly anonymized. That being said, the decision was made to collect analytics early in the development process and it was a decision made in the interest in growing LiLio as a platform. The data is completely anonymous and is only used to track which programs and platforms are actually being used and which aren't. While we do share this information with partners and other interested parties, the information shared is general numbers relating to large swaths of users (think "67.3% of users are on Raspberry Pi 4, 22.56% on Raspberry Pi 3b+, 10.14% on Raspberry Pi 3b). This information varies during the lifecycle of the program, but it is all layed out below.

### Installation
During installation, we collect information about country, device, operating system, and others. This data is all collected during install in `dataCollect.py`, and formatted into a JSON file before being sent to our servers. Below is an example JSON file with explinations on what, how, and the data being collected is.
```
[
    "device": [
        "model": "Raspberry Pi 4",
        "os": "Raspbian Buster September 2019",
        "disk": "128gb",
    ],
    "install": [
        "country": "America",
        "commit": "94e5e95db330152c7a300488e142638a09f0eebd",
        "started": "1577770206",
        "taken": "67.2",
        "verbose": true
    ]
]
```
* device - This is information about the device LiLio is installed on
  * model - The version of Raspberry Pi you used in your LiLio console
  * os - The version of Rasbian (or other OS) you have installed on your device
  * disk - The size of SD card you have installed in your device
* install - Information about the installation of LiLio
  * country - The country you are in, this is collected through IP address but is process locally
  * commit - The version of LiLio you are installing on your device
  * started - When did you start the installation according to UNIX epoch time
  * taken - How long, in seconds, did the install take
  * verbose - Did the user pass the `--verbose` flag at install time

## Talk to us
We want to make the LiLio's community a welcome place for gamers, developers, hackers, and everyone who makes LiLio an amazing. At the following places you can find users and LiLio team members who are excited to help you with any issues or questions you may have.
* [Discord](https://discord.gg/kDXvKex) - This is probably the fastest way to get help for both hardware and software, plus this is the home base for the entire LiLio community!
* [Github Issues](https://github.com/LvInSaNevL/LiLio/issues) - While Github Issues are a place for hardware issues, this method usually tends to get responses from more software minded people, but it *is* free to submit a question!
* [Email](mailto:mattwollam@gmail.com?subject=Issues%20with%20LiLio%20-%20[Please%20include%20either%20Hardware%20or%20Software]) - This is a direct line to the staff on the LiLio team, while this is a slower method but we do our best to help you a quick as we can!