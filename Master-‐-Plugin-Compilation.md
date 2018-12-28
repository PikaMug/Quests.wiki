**Alert:** This information is intended for developers. Learn how to use Java first!

### Set up an IDE

If you would like to [submit a Pull request (PR)](https://github.com/FlyingPikachu/Quests/pulls) without the use of Github's online tools, or would just like to change some aspects of the plugin for yourself, the best way to do so is to compile the plugin locally on your own machine.

Although this can be accomplished in several programs, this guide will proceed using the popular Eclipse IDE _for Java Developers_. Get it from their official website at [https://www.eclipse.org/downloads/packages/](https://www.eclipse.org/downloads/packages/)



Once you've got Eclipse up and running, you're also **required** to integrate Maven by Apache. This is another popular piece of software for project management. The easiest way to integrate maven is through M2Eclipse, which can be added directly to Eclipse. Open Eclipse then [go here for installation instructions!](http://help.eclipse.org/2018-09/index.jsp?topic=/org.eclipse.platform.doc.user/tasks/tasks-127.htm) The "preference page" it tells you to go to should look something like this:

![SoftwarePic](http://download.eclipse.org/errors/content/eclipse-software-install-win10-v1.png)

Lastly, there's one more thing you'll need. In order to download the Quests source from Github, you'll need an interface for the Git version control system. Although you can install EGit via the same method as Maven, it's easier to just **drag** this Install link into Eclipse:

[![Drag to your running Eclipse* workspace. *Requires Eclipse Marketplace Client](http://marketplace.eclipse.org/sites/all/themes/solstice/public/images/marketplace/btn-install.png)](http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=1336 "Drag to your running Eclipse* workspace. *Requires Eclipse Marketplace Client")

### Download the source code

With your machine raring to go, let's download the Quests source. If you intend on submitting a Pull request, we recommend [forking the Quests repository](guides.github.com) so that you have your own copy to edit, which you can then request to be merged into the original. Otherwise, if you only want to compile a copy with your own edits, copy this link:

`git@github.com:FlyingPikachu/Quests.git`

In Eclipse, click the Clone a Git Repository button. You're looking for it in this perspective added by EGit:

![clone](https://i.imgur.com/3WO7i8O.png)

**Pro-tip:** If you don't see the Git Repositories perspective, go to `Window -> Open Perspective -> Other... -> Git`

Now, you should see a window like this appear:

![git](https://i.imgur.com/uYqn92k.png)

If you copied the link from earlier, all the necessary fields should populate. Otherwise, enter all the text manually. When you're done click `Next >` and then `Finish`.

Great! You've got everything you need - you just can't see it yet. Right-click in the Package Explorer perspective, then select `New -> Java Project`. In the `Project name:` field, call it something appropriate like "Quests" and then **un-check** the box labeled `Use default location`. Click 'Browse' and (on most installations) select `YourAccountName -> git -> Quests`. 

Now, right-click on the project name in the Package Explorer perspective, then go down to `Configure >`. If you see an option called `Convert to Maven Project`, click it! Otherwise, you're all set!

Almost there! Right-click the project name in the Package Explorer perspective and click `Properties`. In the left pane, select `Resource` and select the `Other` bubble under `Text file encoding`. Set the drop-down option to "UTF-8".

In the left pane, select `Java Build Path` and then the `Libraries` tab. Highlight `JRE System Library` and click the `Edit...` button. Ensure that the `Execution environment` using JavaSE-1.8. If you don't see that option, you will need to [download JDK 8](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and restart Eclipse. Older versions of Java will not suffice. Select `Finish` once done.

The last step is to resolve errors by linking to required libraries. For the most part, these are other plugins that link with Quests.  Select `Add External JARs` and find all the appropriate plugin JARs that Quests needs, which you must download if needed. This includes (but is not limited to) the latest versions of:

* CraftBukkit
* CitizensBooks
* mcMMO
* PhatLoots

As of Quests 3.5.8, you will need the custom-made GPSAPI jar for compiling against the premium [GPS](https://www.google.com/search?q=spigot+gps&oq=spigot+gps&aqs=chrome.0.69i59j69i60l3j0.1271j0j7&sourceid=chrome&ie=UTF-8) plugin. Download it [here](https://github.com/FlyingPikachu/Quests/blob/master/lib/GPSAPI.jar).

### Sharing edits

Once you've made the changes you desire, you're ready to either package it or upload it to your forked repository.

**To compile Quests into a jar** for use in a server, right-click the Quests project in the Package Explorer perspective and select `Run as -> Run Configurations`. In the Run Configurations window, select the `New launch configuration` button as shown below:

![config](https://i.imgur.com/dRsLU9g.png)

Name the configuration something familiar like "compile quests" and click `Browse Workspace...` to select the base directory for Quests. For `Goals:` simply type "clean package" _without_ the quotes. Finally, click `Run`. Any remaining dependencies will be downloaded and you will end up with a finished JAR file in `C:\Users\YourAccountName\git\Quests\target`.

**To upload the changes** for future use in a Pull request, right-click the project in the Git Repositories perspective, and select `Commit...`. Drag any items in the Unstaged Changes window down into the Staged Changes window, then enter a brief description of the changes you made in the Commit Message window. Once you're completely sure you're ready to share your changes with the world, select the `Commit and Push...` button. No turning back now!

Visit your forked repository on Github and select the `New pull request` button to ask that the be merged into the original Quests repository. Follow the directions on-screen. Thank you for contributing to Quests!