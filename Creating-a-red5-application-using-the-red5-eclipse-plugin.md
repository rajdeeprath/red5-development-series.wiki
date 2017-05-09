The second way to create a red5 application is to use the red5-eclipse plugin. The plugin way is not recommended by a lot of high end developers but for starters it is a simple and elegant way to build your red5 application and debug it with control. that's not to say that you cant do complex apps using the plugin. I have worked on some complex code myself including database apps which had their foundation using this plugin.

Using the red5-eclipse plugin has been quirky for many developers in the past. Mainly due to lack of information and lacking updates. But believe me when i say its not such a bad deal. The red5-eclipse plugin offers some nifty features such as:


* Application generation
* Smooth eclipse debugging
* Auto building and publishing to red5 media server
* Managing multiple virtual local servers for development (run-time)

You can select how you wish to use the plugin, whether you wish to let it do everything or do you wish to use it for debugging against the run-time only.

In this section i will explain how i use the plugin for both application generation, debugging and deployment. In the next section (For Serious developers), we will see how we can use the red5-eclipse plugin for debugging an application managed with maven.

<br>
---
To create a red5 application using the red5 plugin, follow the steps below :

##### START PROJECT SETUP

* Create a new java "Dynamic Web Project"
* Give a name for your project such as - "myapp"

##### CREATE A NEW RED5 RUNTIME

* Click on "New Run-time"
* From the list of available run-times , click select "Infrared5=>Red5 Server Runtime" and click "Next".

<br>

![Create new runtime](https://camo.githubusercontent.com/dc811f529242c2e9dc7b3e509091dba853f660f5/687474703a2f2f666c617368766973696f6e732e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031362f30392f726564352d70726f6a6563742d72756e74696d652d73656c656374696f6e2e706e67)

<br>

* In the next screen browse and select the root of your Red5 server distribution located on your computer. Click "Next" when done

##### COMPLETE PROJECT SETUP

* Select Dynamic web module version - 2.5 from the drop down
* Next to the Configuration selector, click on "Modify" and select "Red5 Application Generation"
* Click "Ok" to close the dialog and return to the project setup screen.

<br>

![Complete project setup](https://camo.githubusercontent.com/bc4ab0b6a6a986c9da60b35d58bf1f65ecb894a7/687474703a2f2f666c617368766973696f6e732e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031362f30392f726564352d70726f6a6563742d636f6e66696775726174696f6e2d636f6d706c6574696f6e2e706e67)

<br>

* Click "Finish" to compete setup and generate the project files.

At this point you should see a few errors (red markers)in eclipse saying the some class(s) could not be found. This is because the project hasn't been able to find the required red5 jars. We just have to help eclipse locate them.

<br>

![Posiible error after setup](https://camo.githubusercontent.com/b71096356d8ad425c21d7de31916536a0c0bc36e/687474703a2f2f666c617368766973696f6e732e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031362f30392f70726f6a6563742d6572726f722d31303234783139372e706e67)

<br>

---

#### CONFIGURE SYSTEM VARIABLE RED5HOME AND LOCATE JARS


* Right click on the project and select `properties` to bring up properties dialog.
* Click on `Add Variable` and click `Configure Variables => New`
* In the dialog window, enter `variable name` as `RED5HOM`E and `Path as` the path to red5 distribution root.
* Click **Ok** to close the dialog.
* Now in the **New Variable Classpath Entry**, select `RED5HOME` entry and click **Extend...** to launch **Choose extensions to RED5HOME** dialog.
* Select `red5-server.jar` and click ok close dialog
* Similarly add the `lib/red5-servercommon-1.0.x-RELEASE.jar`.
* Click **Ok** on any open dialog windows to close them and return to project work-space.
* Your project should now be error free and you are well set to run your project

<br>

##### SCREENCAST - A:

[![Alt text for your video](http://img.youtube.com/vi/Vlj3VF8T7lU/maxresdefault.jpg)](http://www.youtube.com/watch?v=Vlj3VF8T7lU&vq=hd72)




**Plugin Generated Code**: https://github.com/rajdeeprath/red5-development-series/tree/master/red5-plugin-generated-app/myapp


<br>
---


#### RUNNING YOUR PROJECT


The biggest advantage of the plugin comes right here. You can easily run and debug your project from within eclipse without having to worry about the process flow.

<br>

##### WORKFLOW ADVANTAGES

1. You can compile and build your project from within eclipse, using project -> clean
2. Your can publish the output to red5 server webapps from within eclipse
3. You can run and debug the code from within eclipse


<br>

##### RUNNING YOUR CODE

* From within your workspace, bring up the server view. **Window -> Show View -> Servers**
* Right click the Servers View and do **New -> Server**
* Make sure your Red5 runtime created earlier is selected, and Click **Next**
* In the next dialog fill in the relevant information. For linux / mac you would normally use the `.sh` scripts instead of the `.bat` ones.

<br>

![Configuring local server](http://flashvisions.com/wp-content/uploads/2016/09/new-local-server-setup.png)

* Click **Finish** to complete setup.

* Your local server is now ready for running your application.

* Right click your new local server and click on **Add/Remove**

* Select your application and click on **Add**

<br>

![Adding application to server](https://camo.githubusercontent.com/c7d4de7e5cc6796df5099e6edec3d09390dd536f/687474703a2f2f666c617368766973696f6e732e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031362f30392f6164642d6170702d746f2d6c6f63616c2d7365727665722e706e67)

<br>

* Click **Finish** to complete the step

* This adds the application to the new local server

* Finally right click the local server run-time and select **Debug** to start running the server with your code in it.

* So stop the server : **Right click and select -> Stop**


>> IMPORTANT : Gotcha!! : The hiccup here to remember is that, there have been changes to the shutdown system of red5. If you run-time doe snot shutdown in one go, try the same action after a few seconds. When the server has stopped, the run-time wills say so (label next to it). And dont worry about any errors you see it spitting in the console or via any dialogs. Just click ok on any dialogs shown.

<br>

##### SCREENCAST - B:

[![Alt text for your video](http://img.youtube.com/vi/amcq2gTcP80/maxresdefault.jpg)](http://www.youtube.com/watch?v=amcq2gTcP80&vq=hd72)








