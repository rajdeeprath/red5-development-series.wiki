By now you probably know how the different ways of creating  Red5 application. But what happens when you need to test your code, update it and again test it ? The actual real life development process includes a huge chunk of time spent on debugging your code. Red5 development is no different. If i may add, it is  more complex that your average java application , since ist a real-time media server application. But worry not, as in this section we will see how we can debug our code in a  red5 development process.

<!--more-->

There are two types of debugging methods (<strong>That's how i would classify</strong>) that can be used while developing red5 applications:

&nbsp;
<ul>
 	<li>
<h4>INTERNAL DEBUGGING :</h4>
Internal debugging would refer to creating a local server from within eclipse and debugging your application code against it.This method has been explained multiple times, in previous lessons. Simply jump back and go through it to understand the workflow of creating a Red5 runtime based local server in eclipse and debugging your code through it. This is the fastest way to debug a red5 application in my opinion. (<strong>As mentioned earlier, there are hiccups in stopping the server, but not that it its a show stopper</strong>.)

<span style="color: #0000ff;">Let us go over the steps for internal debugging once again:</span>
<ul>
 	<li>Ensure that you have <a href="https://github.com/Red5/red5-eclipse-plugin">red5-eclipse plugin</a> installed in your eclipse .</li>
 	<li>Create a Red5 server runtime from <strong>Windows =&gt; Preferences =&gt; Server =&gt; Runtime Environment (Explained in previous lessons)</strong></li>
 	<li>Create a local server using the Red5 runtime created</li>
 	<li>Add your red5 application to the local server</li>
 	<li>Run / Debug your application from the local server from within eclipse</li>
</ul>
</li>
</ul>
&nbsp;
<ul>
 	<li>
<h4>EXTERNAL DEBUGGING :</h4>
External debugging, also known as remote java debugging is the second way to debug red5 applications. Its definitely slower than the previous method but still widely used among experienced java developers. This topic is also well known across the internet, so i won't go into the depth of setting it up. Rather i am going to briefly discuss it and leave you with reference links which will help you get started.

The main advantage of external debugging (remote debugging)  is that you don't need any special setup for it.Your code could be running anywhere and you can still debug it in your local IDE.Remote debug port for Red5 is <strong>8787</strong>. So if you are on LAN / WAN and your code is not running on your machine, make sure the debug port is open and Red5 starts in debug mode (<strong>using red5-debug.sh / red5-debug.bat</strong>).

If you came here from the previous lessons, let me remind you that there were three ways of creating  a red5 application that we talked about:
<ul>
 	<li>
<h4><a href="http://flashvisions.com/red5-development-series-creating-a-red5-application-using-a-application-template/">Using an existing application template</a>.</h4>
</li>
 	<li>
<h3><a href="http://flashvisions.com/red5-development-series-creating-a-red5-application-using-the-red5-eclipse-plugin/">Using the red5-plugin for eclipse</a>.</h3>
</li>
 	<li>
<h3><a href="http://flashvisions.com/red5-development-series-creating-a-red5-application-using-maven/">Using maven</a>.</h3>
</li>
</ul>
</li>
</ul>
Irrespective of which approach you choose, remote debugging can be applicable to all of them.You just have to make sure that the build output of your project setup is deployed into <strong>red5 media server root =&gt; </strong>webapps folder.Once your application is deployed, you can run the server using the red5-debug.x file to get red5 started in debug mode.Then use your eclipse IDE to connect to Red5 and start debugging some code.

&nbsp;

<span style="color: #0000ff;">     Let us go over the steps for external debugging (Remote debugging)</span>:

&nbsp;
<ul>
 	<li>Build and deploy your application(and all inclusive files) into <strong>RED5HOME/webapps</strong> directory</li>
 	<li>Run red5 media server in debug mode, using red5-debug.sh / red5-debug.bat file (as per your OS platform)</li>
 	<li>Connect to Red5 media server instance using eclipse remote debug option, from Debug <strong>Configurations =&gt; Remote java application (double click to create new configuration)</strong></li>
</ul>
&nbsp;

<a href="http://flashvisions.com/wp-content/uploads/2016/09/debug-config-menu.png"><img class="wp-image-2764 alignnone" src="http://flashvisions.com/wp-content/uploads/2016/09/debug-config-menu.png" alt="debug-config-menu" width="600" height="182" /></a>

&nbsp;

&nbsp;

<a href="http://flashvisions.com/wp-content/uploads/2016/09/red5-app-remote-debug.png"><img class="alignnone size-large wp-image-2762" src="http://flashvisions.com/wp-content/uploads/2016/09/red5-app-remote-debug-1024x672.png" alt="red5-app-remote-debug" width="560" height="368" /></a>

&nbsp;
<ul>
 	<li>Click "<strong>Apply</strong>"</li>
 	<li>Click "<strong>Debug</strong>" to connect to the running server</li>
 	<li>You can now add breakpoints to your code and work with it</li>
</ul>
&nbsp;

&nbsp;

<iframe src="https://www.youtube.com/embed/B3wR-6g7wUE?vq=hd72" width="560" height="315" frameborder="0" allowfullscreen="allowfullscreen"></iframe>

[![SCREENCAST](http://img.youtube.com/vi/B3wR-6g7wUE/0.jpg)](https://www.youtube.com/watch?v=B3wR-6g7wUE&vq=hd72 "SCREENCAST")

**[ SCREENCAST - OPEN IN NEW WINDOW TO VIEW ]**

&nbsp;
<h4>     MUST VIEW<span style="color: #ff0000;"><strong> EXTERNAL REFERENCES !!</strong></span>:</h4>
<ul>
 	<li><a href="https://www.youtube.com/watch?v=fkai4P3a0_E">https://www.youtube.com/watch?v=fkai4P3a0_E</a> : Video on remote debugging by <a class="g-hovercard yt-uix-sessionlink spf-link " href="https://www.youtube.com/channel/UCgBq4RHI7XxY7wT6ueiVbsw" data-ytid="UCgBq4RHI7XxY7wT6ueiVbsw" data-sessionlink="itct=CDAQ4TkiEwifh-Wk4Y7PAhVEfGgKHcUHAe8o-B0">Dominick Accattato</a>.In fact, there are a lot more Red5 videos on the channel and you should explore those as well for a better understanding of red5.</li>
 	<li><a href="http://sziebert.net/posts/remote-debugging-red5-applications/">Remote Debugging Red5 Applications</a> : A nice article on Red5 remote debugging by <strong>Carl Sziebert</strong>.</li>
</ul>
&nbsp;

&nbsp;

<hr />

<h4 style="text-align: right;"><span style="color: #0000ff;"><a href="http://flashvisions.com/red5-development-series-creating-a-red5-application-using-maven/">PREVIOUS</a> | <a href="http://flashvisions.com/red5-development-series-index/">INDEX </a>| NEXT</span></h4>