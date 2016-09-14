<h3><span style="text-decoration: underline;">USING THE RED5 ECLIPSE PLUGIN TO CREATE A RED5 APPLICATION</span></h3>
&nbsp;

The second way to create a red5 application is to use the red5-eclipse plugin. The plugin way is not recommended by a lot of high end developers but for starters it is a simple and elegant way to build your red5 application and debug it with control. that's not to say that you cant do complex apps using the plugin. I have worked on some complex code myself including database apps which had their foundation using this plugin.

<!--more-->

Using the red5-eclipse plugin has been quirky for many developers in the past. Mainly due to lack of information and lacking updates. But believe me when i say its not such a bad deal. The red5-eclipse plugin offers some nifty features such as:
<ul>
 	<li>Application generation</li>
 	<li>Smooth eclipse debugging</li>
 	<li>Auto building and publishing to red5 media server</li>
 	<li>Managing multiple virtual local servers for development (run-time)</li>
</ul>
You can select how you wish to use the plugin, whether you wish to let it do everything or do you wish to use it for debugging against the run-time only.

In this section i will explain how i use the plugin for both application generation, debugging and deployment. In the next section (For Serious developers), we will see how we can use the red5-eclipse plugin for debugging an application managed with maven.

To create a red5 application using the red5 plugin, follow the steps below :
<h4><strong><span style="text-decoration: underline;">START PROJECT SETUP
</span></strong></h4>
<ul>
 	<li>Create a new java <strong>"Dynamic Web Project"</strong></li>
 	<li>Give a name for your project such as - <strong>"myapp"</strong></li>
</ul>
<h4><strong><span style="text-decoration: underline;">CREATE A NEW RED5 RUNTIME</span></strong></h4>
<ul>
 	<li>Click on "New Run-time"</li>
 	<li>From the list of available run-times , click select <strong>"Infrared5=&gt;Red5 Server Runtime"</strong> and click <strong>"Next".</strong></li>
</ul>
<a href="http://flashvisions.com/wp-content/uploads/2016/09/red5-project-runtime-selection.png">     <img class="alignnone wp-image-2706" src="http://flashvisions.com/wp-content/uploads/2016/09/red5-project-runtime-selection.png" alt="red5-project-runtime-selection" width="600" height="447" /></a>
<ul>
 	<li>In the next screen browse and select the root of your Red5 server distribution located on your computer. Click <strong>"Next"</strong> when done.</li>
</ul>
<h4><strong><span style="text-decoration: underline;">COMPLETE PROJECT SETUP</span></strong></h4>
<ul>
 	<li>Select <strong>Dynamic web module version</strong> - <strong>2.5</strong> from the drop down</li>
 	<li>Next to the Configuration selector, click on <strong>"Modify"</strong> and select "<strong>Red5 Application Generation</strong>"</li>
 	<li>Click <strong>"Ok"</strong> to close the dialog and return to the project setup screen.</li>
</ul>
<a href="http://flashvisions.com/wp-content/uploads/2016/09/red5-project-configuration-completion.png">     <img class="alignnone wp-image-2707" src="http://flashvisions.com/wp-content/uploads/2016/09/red5-project-configuration-completion.png" alt="red5-project-configuration-completion" width="600" height="672" /></a>
<ul>
 	<li>Click <strong>"Finish"</strong> to compete setup and generate the project files.</li>
</ul>
At this point you should see a few errors (red markers)in eclipse saying the some class(s) could not be found. This is because the project hasn't been able to find the required red5 jars. We just have to help eclipse locate them.

<a href="http://flashvisions.com/wp-content/uploads/2016/09/project-error.png"><img class="alignnone size-large wp-image-2708" src="http://flashvisions.com/wp-content/uploads/2016/09/project-error-1024x197.png" alt="project-error" width="560" height="108" /></a>

<hr />

<h4></h4>
<h4><span style="text-decoration: underline;">CONFIGURE SYSTEM VARIABLE RED5HOME AND LOCATE JARS</span></h4>
<ul>
 	<li>Right click on the project and select <strong>"properties"</strong> to bring up properties dial<strong>og.</strong></li>
 	<li>Click on "<strong>Add Variable</strong>" and click "<strong>Configure Variables</strong><strong> =&gt; New</strong>"</li>
 	<li>In the dialog window, enter variable <strong>name</strong> as <strong>RED5HOME</strong> and <strong>Path</strong> as the <strong>path to red5 distribution root</strong>.</li>
 	<li>Click <strong>"Ok"</strong> to close the dialog.</li>
 	<li>Now in the "<strong>New Variable Classpath Entry</strong>", select <strong>RED5HOME</strong> entry and click "<strong>Extend...</strong>" to launch "<strong>Choose extensions to RED5HOME</strong>" dialog.</li>
 	<li>Select <strong>"red5-server.jar"</strong> and click ok close dialog</li>
 	<li>Similarly add the "<strong>/lib/red5-servercommon-1.0.x-RELEASE.jar</strong>" file as well starting at<strong> "Add Variable"</strong>.</li>
 	<li>Click "<strong>Ok"</strong> on any open dialog windows to close them and return to project work-space.</li>
 	<li>Your project should now be error free and you are well set to run your project</li>
</ul>
<strong>SCREEN CAST - A</strong>

<iframe src="https://www.youtube.com/embed/Vlj3VF8T7lU?vq=hd720" width="560" height="315" frameborder="0" allowfullscreen="allowfullscreen"></iframe>

Application code: <a href="https://github.com/rajdeeprath/red5-development-series/tree/master/red5-plugin-generated-app/myapp">https://github.com/rajdeeprath/red5-development-series/tree/master/red5-plugin-generated-app/myapp</a>
<h4><span style="text-decoration: underline;">RUNNING YOUR PROJECT</span></h4>
The biggest advantage of the plugin comes right here. You can easily run and debug your project from within eclipse without having to worry about the process flow.

<span style="text-decoration: underline;"><strong>WORKFLOW ADVANTAGES</strong></span>
<ol>
 	<li>You can compile and build your project from within eclipse, using project -&gt; clean</li>
 	<li>Your can publish the output to red5 server webapps from within eclipse</li>
 	<li>You can run and debug the code from within eclipse</li>
</ol>
<h4></h4>
<h4><span style="text-decoration: underline;">RUNNING YOUR CODE</span></h4>
<ul>
 	<li>From within your workspace, bring up the server view.
<strong>Window -&gt; Show View -&gt; Servers</strong></li>
 	<li>Right click the Servers View and do <strong>New -&gt; Server</strong></li>
 	<li>Make sure your Red5 runtime created earlier is selected, and Click <strong>"Next"</strong></li>
 	<li>In the next dialog fill in the relevant information. For linux / mac you would normally use the .sh scripts instead of the .bat ones.</li>
</ul>
<a href="http://flashvisions.com/wp-content/uploads/2016/09/new-local-server-setup.png">      <img class="alignnone wp-image-2710" src="http://flashvisions.com/wp-content/uploads/2016/09/new-local-server-setup.png" alt="new-local-server-setup" width="600" height="469" /></a>
<ul>
 	<li>Click <strong>"Finish"</strong> to complete setup.</li>
 	<li>Your local server is now ready for running your application.</li>
</ul>
<a href="http://flashvisions.com/wp-content/uploads/2016/09/new-local-server-setup.png">    </a>
<ul>
 	<li>Right click your new local server and click on <strong>"Add/Remove"</strong></li>
 	<li>Select your application and click on <strong>"Add"</strong></li>
 	<li>Click <strong>"Finish"</strong> to complete the step</li>
 	<li>This adds the application to the new local server</li>
</ul>
<a href="http://flashvisions.com/wp-content/uploads/2016/09/add-app-to-local-server.png">     <img class="alignnone wp-image-2711" src="http://flashvisions.com/wp-content/uploads/2016/09/add-app-to-local-server.png" alt="add-app-to-local-server" width="600" height="494" /></a>
<ul>
 	<li>Finally right click the local server run-time and select -&gt; Debug to start running the server with your code in it.</li>
 	<li>So stop the server : Right click and select -&gt; Stop
<h5></h5>
<h5><span style="color: #800080;">
IMPORTANT : Gotcha!! : The hiccup here to remember is that, there have been changes to the shutdown system of red5. If you run-time doe snot shutdown in one go, try the same action after a few seconds. When the server has stopped, the run-time wills say so (label next to it). And dont worry about any errors you see it spitting in the console or via any dialogs. Just click ok on any dialogs shown.</span></h5>
Your project files can be shared with others but they would probably need to have the plugin in their eclipse as well to be able to easily import your project.</li>
</ul>
<strong>SCREEN CAST - B</strong>

<iframe src="https://www.youtube.com/embed/amcq2gTcP80?vq=hd720" width="560" height="315" frameborder="0" allowfullscreen="allowfullscreen"></iframe>

&nbsp;

<hr />

<h4 style="text-align: right;"><span style="color: #0000ff;"><a href="http://flashvisions.com/red5-development-series-creating-a-red5-application-using-the-red5-eclipse-plugin/">PREVIOUS</a> | <a href="http://flashvisions.com/red5-development-series-index/">INDEX </a>| <a href="http://flashvisions.com/red5-development-series-creating-a-red5-application-using-maven/">NEXT</a></span></h4>