<h2>PREPARING FOR DEVELOPMENT</h2>
&nbsp;

Before starting this section i will assume you downloaded Red5 and got it running on your system using the latest stable archive release (Following the previous lesson follow-up). In this section, we will see how to prepare the red5 application development environment.

<!--more-->
<ul>
 	<li>
<h3>DOWNLOAD AND CONFIGURE MAVEN :</h3>
Red5 project is built and maintained using <a href="https://maven.apache.org/">Apache Maven</a>. Maven is a dependency managed build system. Any Red5 application that you build can use maven to pull red5 dependencies and build-deploy the final output in whatever form you wish. With maven, you will have to worry less about "what version of the library" to use when building against a particular version of Red5.

Download and install <a href="https://maven.apache.org/">Maven</a> on your system following instructions from its official site. Ensure that maven path is added to system environment <strong>PATH</strong>. To test your maven setup just open your console and try the maven <span style="color: #ff0000;"><strong>mvn</strong> </span>command.

[caption id="attachment_2657" align="alignnone" width="560"]<img class="wp-image-2657 size-large" src="http://flashvisions.com/wp-content/uploads/2016/09/mvn-1024x554.png" alt="mvn" width="560" height="303" /> Maven Test[/caption]

&nbsp;
<h5><strong><span style="color: #0000ff;">NOTE: Don't worry about the "ERROR" in the console, it just means maven is installed but it didn't find a project to work on. :)</span></strong></h5>
&nbsp;</li>
 	<li>
<h3><span style="font-weight: 400;"> DOWNLOAD DEVELOPMENT IDE - ECLIPSE:</span></h3>
Being  an open source platform, development for Red5 can be done with almost any open IDE. It is however recommended to use <a href="https://eclipse.org/">Eclipse</a> as a development IDE for Red5 application programming. Use a Red5 JEE based distribution preferably newer. I personally use eclipse Luna - Version: Luna Service Release 2 (4.4.2) : Build id: 20150219-0600). You can use luna or any newer version of Eclipse. At the time of writing this, Eclipse NEON is making waves out there.

<a href="http://flashvisions.com/wp-content/uploads/2016/09/eclipse-luna.png"><img class="alignnone wp-image-2659" src="http://flashvisions.com/wp-content/uploads/2016/09/eclipse-luna.png" alt="eclipse-luna" width="450" height="242" /></a>

&nbsp;</li>
 	<li>
<h3><span style="font-weight: 400;">INSTALL RED5-ECLIPSE PLUGIN</span></h3>
Red5 eclipse plugin was originally engineered by <a href="https://github.com/dominick">Dominick Accattato</a>. Its a little old now and a lot of people don't use/recommend it. However, personally i have had a great amount of success using it and it saves me a lot of development / debugging time. The Red5 eclipse plugin can be used to quickly publish your application to ared5 instance and debug pretty quickly. (with some 'cough', 'cough' quirks).

To install the Red5Plugin use eclipse's built in software installer. You can find all the information needed (<strong>step by step picture guide</strong>) to install the eclipse plugin from its <a href="https://github.com/Red5/red5-eclipse-plugin">GIT repository</a>.</li>
</ul>
&nbsp;

&nbsp;

In the next piece of this 'development series', we shall try to understand the Red5 application structure. This is an important part before we dive into coding an application. The different elements of the application structure will help understand how a red5 application works and how it is handled by the media server.

&nbsp;

<hr />

<h4 style="text-align: right;"><span style="color: #0000ff;"><a href="http://flashvisions.com/red5-development-series-getting-started-obtaining-red5-media-server/">PREVIOUS</a> | <a href="http://flashvisions.com/red5-development-series-index/">INDEX </a>| <a href="http://flashvisions.com/red5-development-series-understanding-the-application-structure/">NEXT</a></span></h4>