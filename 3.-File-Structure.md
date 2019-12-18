## Before you Begin

Make sure that your window looks like mine. 
![](https://cdn.discordapp.com/attachments/570709996350734336/655115433313173515/unknown.png)
Most importantly you should see Android in the top left. If it's not selected then open the drop down and select if. If it isn't an option you didn't import the project correctly and you have to try again. Secondly, to the right of the hammer you should see a configuration named "TeamCode". Lastly you should see 3 items in your project. FtcRobotController, TeamCode, Gradle Scripts. Ignore everything except FtcRobotController.

## The Important Files

Even though the configuration says "TeamCode" we never actually touch the team code folder. The only folder we care about is in FtcRobotController. When you open that you should see 6 folders. "manifests", "java", "java (generated)", "assets", "res", "res (generated)". For starters, completely ignore the generated folders. The only 2 folders you will ever need is "res" and "java". Even then, the res folder is only for specialized things. 

Once you open the "java" you will see 2 folders, "internal", and "external.samples". The internal folder is where you will put all of your code. But before you into that you will want to check out the samples folder. Inside of there you will see a lot of different java files that will show you how to use certain sensors or controls. It is a good idea to look here before beginning to code for a sensor that you haven't used. 