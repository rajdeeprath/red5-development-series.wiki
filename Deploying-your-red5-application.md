&nbsp;

Following the previous lessons, If you have created and tested your red5 application well enough you are probably ready to deploy your project to a red5 server and run it from there.

Just to be clear i wont be talking about various hosting options, cloud services etc. This lesson is just about deploying your completed red5 application on a red5 server and running it. For simplicity we wil be considering the application project "<strong>myapp</strong>" that we have been discussing all along in each lesson.

&nbsp;

<strong>Applications can be deployed to red5 in 2 ways:</strong>

&nbsp;
<ul>
 	<li>Deploying the entire application folder along with sub folders into the production red5 media server's <strong>webapps</strong> directory.</li>
</ul>
<ul>
 	<li>Packaging application into a war archive file and deploying it to red5 media server's <strong>webapps</strong> folder.</li>
</ul>
&nbsp;

In both case, once the application files have been deployed into red5's web-apps folder, you must restart red5 media server. In contrast to raw folders, a war package has an ability to auto-unpack on red5. We discuss this along this page.

&nbsp;
<h4><span style="text-decoration: underline;">DEPLOYING APPLICATION FOLDER TO RED5 MEDIA SERVER</span></h4>
&nbsp;

If you built your application use using an <strong>application template</strong>, or <strong>red5-plugin generated facet</strong> or <strong>the maven template</strong> and used a <strong>red5-rntime based local server to debug it</strong>, your application is already good to be deployed for production.

&nbsp;

<a href="http://flashvisions.com/wp-content/uploads/2016/09/myapp.png"><img class="alignnone wp-image-2800" src="http://flashvisions.com/wp-content/uploads/2016/09/myapp.png" alt="myapp" width="600" height="178" /></a>

&nbsp;

You can simply copy the <strong>myapp</strong> output folder from your <strong>RED5HOME/webapps</strong> and relocate it your production site <strong>RED5HOME/webapps. </strong>Finally restart the prod server for the application to run.

&nbsp;
<h4><span style="text-decoration: underline;">DEPLOYING APPLICATION WAR TO RED5 MEDIA SERVER</span></h4>
&nbsp;

A better and more professional way to deploy applications is to use the war format. The 'war' file format is like a simple archive packaging the content of the <strong>myapp </strong>application<strong>. </strong>All you need to do is select all files from the application's root and package them into a war archive. You can do this with any standard archiving software such as <strong>winzip / 7zip</strong>.

&nbsp;
<h4>SCREENCAST - PACKAGING RED5 APPLICATION AS WAR.</h4>
<iframe src="https://www.youtube.com/embed/LIoxMl2X5UM?VQ=HD720" width="560" height="315" frameborder="0" allowfullscreen="allowfullscreen"></iframe>

&nbsp;

On the production side, when you deploy a war package into the <strong>RED%HOME/webapp</strong> folder, the periodic process - Red5's <strong>WarDeployer</strong> service, will unpack the war and deploy the application to server.

This means you do not need to restart the media server. This is also known as <strong><span style="color: #0000ff;">Hot deployment</span></strong>!!. The war deployment service can be configured in <strong>RED5HOME/conf/red5.properties</strong> file by editing the value for the property - <strong>war.deploy.server.check.interval</strong>. The value presented here is in milliseconds. Set it to something shorter like <strong>15000</strong> or so if you want your application to be deployed sooner. This value is basically the <strong><span style="color: #ff0000;">periodic poll interval of the war deployment service</span></strong>.

[cc lang="XML" tab_size="2" lines="10"]
...
war.deploy.server.check.interval=600000
...
[/cc]

Save changes and close the file once done. And always remember to restart the server if you made configuration changes such as this.

&nbsp;
<h4><span style="text-decoration: underline;">SPECIAL NOTE FOR MAVEN USERS</span></h4>
&nbsp;

If you are using the <strong><a href="https://github.com/rajdeeprath/red5-development-series/tree/master/red5-maven-app/myapp">maven template</a></strong> to create your red5 application, you can use the <strong><a href="http://maven.apache.org/plugins/maven-war-plugin/">maven-war-plugin</a></strong>, to compile and package your application files into a war archive automatically. For more information and configuration options on <strong><a href="http://maven.apache.org/plugins/maven-war-plugin/">maven-war-plugin</a></strong>, you can check out <strong><a href="http://maven.apache.org/plugins/maven-war-plugin/">the official site</a></strong>. This is a standard and recommended practice for professional level development workflow.

<hr />

<h4 style="text-align: right;"><span style="color: #0000ff;"><a href="http://flashvisions.com/red5-development-series-debugging-a-red5-application/">PREVIOUS</a> | <a href="http://flashvisions.com/red5-development-series-index/">INDEX </a>| NEXT</span></h4>