<h3><span style="text-decoration: underline;">INTRODUCTION TO CREATING AN APPLICATION</span></h3>
&nbsp;

So as i mentioned before, there are different ways to create a red5 application using eclipse and the downloaded red5 distribution. In this lesson, we shall cover all three ways, as each has its own advantage &amp; complexity. You may then select something that suits your development style and understanding out of the three ways.

<!--more-->

The first thing to understand is that a Red5 application is very much like a tomcat JEE application. So if you have experience with that you are already a step ahead. Even if you are not this lesson will still help you create a red5 application from ground-up.

&nbsp;
<h3>Different ways to create a Red5 web application.</h3>
&nbsp;
<ul>
 	<li>
<h4><a href="http://flashvisions.com/red5-development-series-creating-a-red5-application-using-a-application-template/">Using an existing application template</a>.</h4>
At the time of writing this, Red5 pro distributions come packaged with a application template to help you get started with red5 development. You can find the template at {<strong>RED5HOME/webapps/template</strong>). You can make a copy to this to get started with your own application. For the open source version , you can simple make a copy of the "<strong>live</strong>" application and work on that.(We will be seeing in details in a moment)</li>
 	<li>
<h3><a href="http://flashvisions.com/red5-development-series-creating-a-red5-application-using-the-red5-eclipse-plugin/">Using the red5-plugin for eclipse</a>. (Cranky Beginners)</h3>
An old but simplistic way to create a Red5 application with some hiccups. The red5 plugin comes with an application generation mechanism which prepares a red5 application structure for you to code into. This is not a recommended approach by many affluent red5 developers, but i find it very convenient and fast to get my application rolling with this as well.</li>
 	<li>
<h3><a href="http://flashvisions.com/red5-development-series-creating-a-red5-application-using-maven/">Using maven</a>.(Serious Developers)</h3>
Using maven and a maven application template (pom.xml based), might certainly not be for non java developers, but its not intended to be either. Maven based application development is for advance developers who have a good strong grasp of java and some bit of maven. Using maven makes it easier for you to add third party jars to your project, target specific red5 versions and do a whole lot more. Even the Red5 server project itself is a maven based project. so know maven will help you make changes to the server files as well (if you wish to tread that way).</li>
</ul>
&nbsp;

<hr />

<h4 style="text-align: right;"><span style="color: #0000ff;"><a href="http://flashvisions.com/red5-development-series-understanding-the-application-structure/">PREVIOUS </a>| <a href="http://flashvisions.com/red5-development-series-index/">INDEX </a>| <a href="http://flashvisions.com/red5-development-series-creating-a-red5-application-using-a-application-template/">NEXT</a></span></h4>