NOTE 1: Red5 open source can be downloaded from its <a href="https://github.com/Red5/red5-server">github page</a>. Information pertaining to setup / installation is also provided on <a href="https://github.com/Red5/red5-server/">the same page.</a>.


NOTE 2: Red5 pro can be downloaded from its <a href="https://www.red5pro.com/docs/">official website</a>. Information pertaining to Red5pro setup / installation is also provided on <a href="https://www.red5pro.com/docs/">Red5pro official website</a>.

<!--more-->
<ul>
 	<li>
<h3><span style="font-weight: 400;">DOWNLOADING RED5 MEDIA SERVER : </span></h3>
You can obtain red5 open source media server from its GitHub repository: GITHUB PAGE:<a href="https://github.com/Red5/red5-server">https://github.com/Red5/red5-server</a>. This page is actively developed and maintained by the red5 team and posts all references to get your RED5 up and running.

* Always download the latest stable release from the GIT download page.

* Once you have downloaded the release archive use a unzip utility such as 7zip / WinZip to unpack the archive on your system.

* You should now be in a good position to install / run the Red5 media server on your system.

&nbsp;
<h4><a id="user-content-red5-system-requirements" class="anchor" href="https://github.com/rajdeeprath/red5-server/wiki/Obtaining-And-Installing-Red5#red5-system-requirements"></a>RED5 SYSTEM REQUIREMENTS - (To be reviewed and revised)</h4>
<div class="platformspec parbase compbase section">
<div class="LayoutRow LayoutCellSides LayoutSmallCellBottom">
<h3 class="TextH4 LayoutRow"></h3>
<ul class="Disc">
 	<li>Intel® Pentium® dual core processor or faster</li>
 	<li>64-bit operating systems: 4GB of RAM (8GB recommended)</li>
 	<li>1Gb Ethernet card recommended (multiple network cards and 10Gb card also supported)</li>
 	<li>Java 1.7 or greater is required to run Red5</li>
 	<li>OS: Windows , Linux, Macintosh</li>
 	<li>For Linux: Any standard distribution can be used, although Ubuntu is recommended.
<h4></h4>
<h4>RED5 ESSENTIAL CHECKLIST</h4>
</li>
 	<li>Java 1.7 or greater must be installed on your system and JAVA_HOME must be set.</li>
 	<li>PORTS:<span style="line-height: 1.5;">5080 (HTTP servlet), </span>1935 (RTMP service)</li>
 	<li>Flash player must be installed for running client-side demos (OPTIONAL)</li>
</ul>
</div>
</div>
<div class="platformspec parbase compbase section">

<hr />

</div>
&nbsp;
<h4></h4>
</li>
 	<li>
<h3><span style="font-weight: 400;">INSTALL &amp; RUN RED5 MEDIA SERVER :</span></h3>
You generally have 2 ways of running Red5 media server. The first one is to just run the server from the extracted archive and the other one is to install it ass a service on the system and run it.
<ul>
 	<li>
<h4>RUNNING RED5 FROM UNPACKED ARCHIVE :</h4>
<ul>
 	<li>Unpack the downloaded red5 archive package to an accessible (having sufficient permissions)  location on your system hard drive.</li>
 	<li>Navigate to Red5 root folder</li>
 	<li>Run red5-debug.sh / red5-debug.bat (Make sure you have read/write/execute permissions before executing the shell scripts)</li>
 	<li>If all requirements are met, you should be able to see the server booting up with detailed logging in the console.<span style="color: #ff0000;"><strong>NOTE: It is good to use red5-debug.x vs red5.x when trying out red5 for the first time or when developing an application. In debug mode Red5 will provide more detailed logging output to help capture errors. This is how we should use the server when developing applications.</strong></span></li>
</ul>
</li>
 	<li>
<h4>INSTALLING RED5 AS A SERVICE :</h4>
Installing  and running red5 as a service is preferred when you plan to deploy your application for production use.Once installed as a service, Red5 will start with the operating system and shut down with it.
<ul>
 	<li>WINDOWS: <strong>TO DO</strong></li>
 	<li>LINUX: Guide to installing red5 as a service on Linux platform is provided here: <a href="https://github.com/Red5/red5-server/wiki/Installation-on-Linux">https://github.com/Red5/red5-server/wiki/Installation-on-Linux</a></li>
</ul>
</li>
</ul>
</li>
</ul>

<hr />

<ul>
 	<li>
<h3><span style="font-weight: 400;">TEST INSTALLATION :</span></h3>
Once your bootstrap is complete and the server is running fine, you can verify the same by navigating to <strong>http://localhost:5080</strong> on the same system. If you went well you should be able to see the server home page.

[caption id="attachment_2644" align="alignnone" width="560"]<a href="http://flashvisions.com/wp-content/uploads/2016/09/bootstrap.png"><img class="wp-image-2644 size-large" src="http://flashvisions.com/wp-content/uploads/2016/09/bootstrap-1024x559.png" alt="bootstrap" width="560" height="306" /></a> RED5 BOOTSTRAP[/caption]

&nbsp;

[caption id="attachment_2645" align="alignnone" width="560"]<a href="http://flashvisions.com/wp-content/uploads/2016/09/red5-homepage.png"><img class="wp-image-2645 size-large" src="http://flashvisions.com/wp-content/uploads/2016/09/red5-homepage-1024x506.png" alt="red5-homepage" width="560" height="277" /></a> Red5 Home Page[/caption]

&nbsp;</li>
 	<li>Up till this point, we can be sure that the Red5 HTTP servlet is working. Now we must verify that the RTMP port is open and the RTMP service is working fine.It is more important for the RTMP service  to be working than the HTTP service otherwise RTMP client applications cannot connect to the media server. To verify RTMP service do the following.
<ul>
 	<li>Navigate to,  http://localhost:5080/demos/publisher.html in your browser (This is a demo application provided with red5 open source media server)</li>
 	<li>In the application UI, locate the "<strong>Location</strong>" field and change it to, <strong>rtmp://localhost/live</strong></li>
 	<li>Press "<strong>Connect</strong>" button next to it and watch the white console screen for logging.</li>
 	<li>If you see a <strong>NetConnection.Connect.Success</strong> message in the console then it means that your RTMP service is working fine.</li>
</ul>
</li>
</ul>
&nbsp;

[caption id="attachment_2647" align="alignnone" width="560"]<a href="http://flashvisions.com/wp-content/uploads/2016/09/publisher.png"><img class="wp-image-2647 size-large" src="http://flashvisions.com/wp-content/uploads/2016/09/publisher-1024x518.png" alt="publisher" width="560" height="283" /></a> Red5 RTMP service test using publisher demo[/caption]

<strong>EXPLANATION</strong> : Wondering what just happened ? No worries!. What we just did now was changing the RTMP service URL to point to a red5 application called "<strong>live</strong>". This application comes prepackaged with Red5 media server. In most cases, it is sufficient to just use this for streaming and data communication unless you have special needs and require you own custom application. To shutdown, the server execute the red5-shutdown.sh / red5-shutdown.bat file (from the same location as the red5-debug.x script)
A RTMP URL generally has 3 parts to it.:
<ul>
 	<li>RTMP: The protocol or the scheme</li>
 	<li>HOST: The host or IP where the media server is accessible (localhost)</li>
 	<li>APPLICATION: The red5 application to which we wish to connect to.(live). An application is technically called a <strong>SCOPE</strong>.A scope can have sub-scopes (like chat rooms). These are nothing but virtual demarcation for usability. All scopes, of course, share the same system resources.</li>
</ul>
&nbsp;

Hope you got your Red5 setup and ready to go. In the next episode, we shall cover some details on setting up a development environment to create our own custom red5 application.

&nbsp;

<hr />

<h4 style="text-align: right;"><span style="color: #0000ff;"><a href="http://flashvisions.com/red5-development-series-what-is-red5/">PREVIOUS</a> | <a href="http://flashvisions.com/red5-development-series-index/">INDEX </a>| <a href="http://flashvisions.com/red5-development-series-preparing-development-environment/">NEXT</a></span></h4>