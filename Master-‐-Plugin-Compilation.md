**Alert:** This information is intended for developers. Learn how to use Java first!

### Set up an IDE

If you would like to [submit a Pull request (PR)](https://github.com/FlyingPikachu/Quests/pulls) without the use of Github's online tools, or would just like to change some aspects of the plugin for yourself, the best way to do so is to compile the plugin locally on your own machine.

Although this can be accomplished in several programs, this guide will proceed using the popular Eclipse IDE _for Java Developers_. Get it from their official website at [https://www.eclipse.org/downloads/packages/](https://www.eclipse.org/downloads/packages/)



Once you've got Eclipse up and running, you're also **required** to integrate Maven by Apache. This is another popular piece of software for project management. The easiest way to integrate maven is through M2Eclipse, which can be added directly to Eclipse. Open Eclipse then [go here for installation instructions!](http://help.eclipse.org/2018-09/index.jsp?topic=/org.eclipse.platform.doc.user/tasks/tasks-127.htm) The "preference page" it tells you to go to should look something like this:

![SoftwarePic](http://download.eclipse.org/errors/content/eclipse-software-install-win10-v1.png)

Lastly, there's one more thing you'll need. In order to download the Quests source from Github, you'll need an interface for the Git version control system. Although you can install EGit via the same method as Maven, it's easier to just **drag** this Install link into Eclipse:

[![Drag to your running Eclipse* workspace. *Requires Eclipse Marketplace Client](http://marketplace.eclipse.org/sites/all/themes/solstice/public/images/marketplace/btn-install.png)](http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=1336 "Drag to your running Eclipse* workspace. *Requires Eclipse Marketplace Client")

### Download the source code

With your machine raring to go, let's download the Quests source. Copy this link:

`git@github.com:FlyingPikachu/Quests.git`

In Eclipse, click the Clone a Git Repository button. You're looking for it in this perspective added by EGit:

![clone](https://i.imgur.com/3WO7i8O.png)

**Pro-tip:** If you don't see the Git Repositories perspective, go to `Window -> Open Perspective -> Other... -> Git`

Now, you should see a window like this appear:

![git](https://i.imgur.com/uYqn92k.png)

If you copied the link from earlier, all the necessary fields should populate. Otherwise, enter all the text manually. When you're done click `Next >` and then `Finish`.

Great! You've got everything you need - you just can't see it yet. Right-click in the Package Explorer perspective, then select `New -> Java Project`. In the `Project name:` field, call it something appropriate like "Quests" and then **un-check** the box labeled `Use default location`. Click 'Browse' and (on most installations) select `YourAccountName -> git -> Quests`. 

Last step! Right-click on the project name in the Package Explorer perspective, then go down to `Configure >`. If you see an option called `Convert to Maven Project`, click it! Otherwise, you're all set!

### Making edits

WIP 12/07/18