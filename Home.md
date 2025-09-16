<p><img src="/KnifMelti/WAU-Settings-GUI/blob/main/Sources/assets/WAU%20Settings%20GUI.png"></p>

1. [What is WAU Settings GUI](https://github.com/KnifMelti/WAU-Settings-GUI/wiki#what-is-wau-settings-gui)
2. [History](https://github.com/KnifMelti/WAU-Settings-GUI/wiki#history)

## What is WAU Settings GUI
First and foremost a graphical user interface (**GUI**) for managing every setting when it comes to [Winget-AutoUpdate (**WAU**)](https://github.com/Romanitho/Winget-AutoUpdate)...<br>
...but, it's really so much more than that:
* An information collector (settings, versions, paths, last run)
* Screenshot source
* **Work in progress...**
* 
* 
## History
After seeing a few users (over the years) mentioning some sort of graphical interface for the settings of **WAU**, [@G0rocks](https://github.com/G0rocks) - **Huldar, the Icelandic scout** - finally made a request:<br>
[_Allow reconfiguration (settings) after install_](https://github.com/Romanitho/Winget-AutoUpdate/issues/954)

Initially, I responded as a corporate administrator, pointing out that everything proposed could be done locally using **GPO** by importing the **ADMX/ADML** files.

But I began reflecting on the issue a little bit more when a reply later on in that thread contained:<br>
_"../I am assuming that the project is not only built for corporations (since I don't see anything about that on the homepage of the repo)/.."_

After consulting [Mr Claude](https://claude.ai/) about the feasibility (having just upgraded to a Pro plan), I completed the first version of this **GUI**.

The following month was intense/insane, me coding away in **Vibe Style** and making commit after commit (they finally reached **100+**) when the wise **WAU Repo owner** said it out loud:<br>
_"../This would be another thing to maintain (author's addition: for all of us), for something not requiring daily adjustments./.."_

I came to the same conclusion and decided that this would be a perfect thing for an **add-on** in my own repository, making sure I have something to do when retiring from work in a couple of years.<br>
And now **5.5K+** lines of code later, I really do understand the reluctance to integrate this in **WAU**!