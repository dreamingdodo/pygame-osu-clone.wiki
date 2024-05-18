### Technical Documentation for Pygame OSU! Clone

#### 1. Introduction

- **Date:** 17/05/2024
- **Purpose:** This documentation serves as a guide for installation, usage, and further development of the Pygame OSU! Clone.
- **Overview:** This documentation covers system requirements, installation instructions, user guide, troubleshooting, and appendix.

#### 2. System Requirements

**Hardware Requirements:**
To play OSU! in Pygame, you only need about 4 GB of RAM, of which the game itself will only use about 300 MB. Additionally, the CPU should have a clock frequency of at least 2 GHz.

**Software Requirements/Dependencies:**
- Python
- Pygame
- os
- zipfile
- math
- bisect
- numpy
- shutil
- tkinter
- BeautifulSoup

#### 3. Installation

- **Install Python:** Download the latest version of Python from python.org and install it.
- **Install Packages:** Open a terminal or command prompt and execute the following command:
    pip install pygame numpy beautifulsoup4
- **Download Project:** Clone the repository or download the project files.

#### 4. User Guide

**Starting the Game:** Run `osu.py` to start the game.

**Main Menu:**
Navigate the main menu with the mouse by clicking on the song you want to play. To exit the game, press 1, which also takes you back to the main menu.

**Downloading Beatmaps:**
- **Automatic:** Press 'd' in the main menu, select a song to download and play. To see more songs, you can scroll down. This function is only possible with an internet connection.
- **Manual:** Download a beatmap from osu.ppy.sh and run `new_song.py` to select the file.

**Options:**
- Open Options Menu: Press 'o' in the main menu.
- Change Key Bindings: Click on the button you want to change and press the new key.
- Enable/Disable Sliders: Go to settings and select 'Sliders'. Press '1' or '0' to enable or disable them.

#### 5. Testing

**Test Strategy:**
Basic manual tests were conducted to ensure that the main functions work properly.

**Test Environment:**
Tests were performed on the following operating systems to ensure compatibility: Win10, Arch Linux, Ubuntu, Win11.

**Test Procedure:**
- Game Startup: Test if the game starts successfully.
- Beatmap Download: Test if beatmaps are downloaded and loaded correctly.
- Key Bindings: Test if key bindings can be changed correctly in the options menu.

**Automation:**
No automated tests are currently implemented.

#### 6. Troubleshooting

**Known Issues:**
No known critical issues.

**Troubleshooting:**
- Game Doesn't Start: Make sure all dependencies are installed.
- Nothing Happens When Pressing 'D': Check the internet connection and if beatconnect.io is available.

#### 7. Performance Measurement

**Data Collection:**
The game is tested for FPS, CPU usage, and memory consumption using a special performance test version. This version is available on GitHub as a branch. The performance testing was done with [this](https://osu.ppy.sh/beatmapsets/1712395#osu/358034) map on the hardest diff and no input.

**System specs**
- CPU: AMD Ryzen 5 5600 
- RAM: 16GB 3200MHZ 

**Data Evaluation:**
After collecting a sufficient amount of performance data, we can analyze it to determine the minimum hardware requirements. Here are some graphs representing the data:
![RAM-sliders](https://github.com/dreamingdodo/pygame-osu-clone/assets/81778299/625ef0b6-5711-4c48-820b-b966d21a8277)
- RAM usage over time with sliders

![RAM-noslider](https://github.com/dreamingdodo/pygame-osu-clone/assets/81778299/15d72fde-b1fa-492d-a101-b8e4d457438b)
- RAM usage over time with no sliders

![FPS-sliders](https://github.com/dreamingdodo/pygame-osu-clone/assets/81778299/52ec2ffe-0d96-40b0-b9be-6a9b3b0af586)
FPS over time with sliders

![FPS-noslider](https://github.com/dreamingdodo/pygame-osu-clone/assets/81778299/13c2cfca-371e-4049-9952-38b47ee0afc5)
FPS over time with no sliders

![CPU-sliders](https://github.com/dreamingdodo/pygame-osu-clone/assets/81778299/7823c31a-d301-4a5d-88b9-cd6ed0399ad5)
CPU usage over time with sliders

![CPU-noslider](https://github.com/dreamingdodo/pygame-osu-clone/assets/81778299/9bd42d98-3575-4264-9746-3b2fed11474e)
CPU usage over time with no sliders

#### 8. Appendix

**References:**
- Official Pygame Documentation: [pygame.org/docs](pygame.org/docs)
- OSU! Community: [osu.ppy.sh](osu.ppy.sh)

## Credits
- AI-assisted parts of the code are marked with comments.
- Preinstalled assets are sourced from [this skin](https://osu.ppy.sh/community/forums/topics/1491596).
- Downloading Beatmaps from beatconnect.io

