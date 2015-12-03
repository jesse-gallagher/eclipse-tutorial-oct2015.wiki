## That Java Thing, Part 1: The Java Problem in the Community

<p>Java has been a bugbear for the Domino community for a long time. Though Notes and Domino have presented a top-to-bottom (mostly) Java environment for years, the monumental inertia of the corporate development community, the platform's tortured history of insufficiently-fleshed-out Java hooks, and IBM's "pay no attention to that man behind the curtain" pitch with regard to the language created an environment where Java is often something for "other developers".</p>

<p>XPages represented a tremendous leap forward for development on the platform, ditching the completely-unique bizarre forms-based web-dev experience in favor of something much closer to modern web development. At the time, the unstructured, SSJS-heavy fa&ccedil;ade presented by Designer made a sort of sense: the switch to XPages was already a huge change for Domino developers, and making XPage development look sort of like classic Notes/Domino development was a spoonful of sugar with the medicine.</p>

<p>But the critical flaw of XPages development has never been fixed: there's no smooth path from "hello, world" to a well-structured complex application. SSJS, as implemented in XPages, is unsuitable to the task, while Designer's presentation of the Java layer ranges from "non-obvious" to "hostile". Still, IBM did a good job of presenting the <a href="http://www.wissel.net/blog/d6plinks/SHWL-8HHABV">next major tier</a> for XPages developers: writing Java first in the NSF and then in OSGi plugins. The problem has always been in figuring out how to get there.</p>

<p>This hurdle started out as an inconvenience just for those who wanted to figure out how the machine worked, but has grown into a significant problem for all Domino developers. While the XPages stack has remained relatively stagnant, the rest of the development world has raced forward, with new technologies giving rise to <a href="https://www.meteor.com">new frameworks</a> and <a href="https://blog.engineyard.com/2015/a-look-at-rails-5">transforming the old</a>. This is no discredit to the XPages team: they have consistently put in tremendous work across the board, but it's quite an industry to keep up with.</p>

<p>So we're in a tough spot now. The XPages platform isn't going away any time soon, but it's important for us as developers to progress. One option is to abandon ship entirely: pack up and move to some unrelated platform, leaving Domino behind entirely. But most of us, out of personal affection, professional acumen, or (primarily) business requirements, don't want to do that. Unfortunately, the path to improvement with Domino has only gotten more complicated with time. It began with learning about Java, OSGi, and Eclipse proper, but has since expanded to include a whole rogues gallaery of other technologies: Maven, Tycho, m2e, Jenkins, Git, Wink/JAX-RS, jQuery, Bootstrap, Angular, and on and on.</p>

<p>There's no time like the present, though. I've walked this path, and I want to help everyone else walk it too. To kick that off, this series is going to cover the process of creating a basic XPages plugin, making it a little more complex, converting it to Maven, and building it with Jenkins.</p>

<p>To kick things off, the next post will provide an introduction to the concept of OSGi and the parts of it that we need to know for Domino development. Things may seem weird along the way, but trust me: it's worthwhile.</p>

## That Java Thing, Part 2: Intro to OSGi

<p>OSGi once stood for "Open Services Gateway initiative", but that name slid from "impossibly vague" to "entirely obsolete" rather quickly. For our needs, OSGi is a mechanism for bringing sanity to the "big pile of Jars" that you might otherwise have in a large Java system. It provides a standardized way to describe the name of a library, its version, its dependencies, its capabilities, and its interactions with other libraries. In this way, rather than just "commons-io-2.1.jar", you can conceptually deal with "I require org.apache.commons.io, version 2.0 or above" and the environment can suss out what that means based on what is installed.</p>

<p>As Domino developers, we care about a subset of the OSGi concepts, primarily those related to creating and loading plugins. There is a handful of vital terms involved, some of which I've already been tossing around:</p>

<ul>
	<li><b>JAR</b>: a <b>J</b>ava <b>Ar</b>chive file is a ZIP file aimed at Java, generally containing classes and other resources (text files, images, and so forth). There are variants like "War" (<b>W</b>eb Application <b>Ar</b>chive) and "Ear" (<b>E</b>nterprise <b>Ar</b>chive), but they're all still ZIP files.</li>
	<li><b>Bundle</b>: A "bundle" is, in effect, OSGi's word for a JAR. It expands on a contained file called <code>META-INF/MANIFEST.MF</code> (so named because Java likes to be difficult sometimes) to define the description of the bundle: its name, version, and so forth.</li>
    <li><b>Plug-in</b>: This is basically the same thing as a bundle. Presumably, it technically refers to a specialized kind of bundle, but we can use the terms interchangeably. It also technically has that hyphen in it, but I often write it "plugin" anyway.</li>
    <li><b>Feature</b>: This excessively-vague term is OSGi's way of grouping plugins together into a single conceptual installable unit. For example, the main feature included in the Extension Library references ten distinct plugins.</li>
    <li><b>Update Site</b>: Update sites are to features what features are to plugins: a way to organize these features into a collection, either to install them all at once or to provide a pool of available software to install. Eclipse-the-IDE uses them extensively for the latter case. As Domino developers, we primarily use them to distribute libraries and install them into the server's Update Site NSF.</li>
    <li><b>Target Platform</b>: A target platform refers to the set of plugins available in a given environment, which is used to determine whether a given plugin has the dependencies it will need to run. In our case, the target platform is usually the XPages runtime environment, containing OSGi base plugins, Java servlet support plugins, and the XPages runtime plugins themselves (among others). Plugin development environments use these heavily.</li>
    <li><b>Extension Point</b>: An extension point is a way for a plugin to either declare that it can either provide or consume a given service. For example, you might have a plugin that says "I can make use of any plugin that provides a color" and then another that says "I can provide the color blue". By using extension points, the first plugin can find the other, even though it may have been developed entirely independently.</li>
    <li><b>Java EE</b>: Java Enterprise Edition (sometimes written J2EE thanks to Java's weird relationship with versions) is basically the standard "web server stuff" for Domino (though it covers other aspects). XPages is <em>sort of</em> like a Java EE environment, but the experience is distinct. Notably, a Java EE server is a general platform on which other web-dev toolkits - JSP, JSF, Vaadin, JAX-RS, and so forth - can run. Java EE isn't inherently related to OSGi, but the two eventually bleed into each other with Domino and WebSphere.</li>
</ul>

<p>OSGi in general goes beyond that, and some other aspects may be useful down the line (such as interacting with the OSGi console), but for now it's enough to think of it as a set of decorations for your projects. With some of the basic terms in line, next I will move on to setting up an Eclipse environment to start development.</p>

## That Java Thing, Part 3: Eclipse Prep

<p>Before you dive into OSGi development, you'll need a proper development environment, and that usually means Eclipse. Domino Designer, being Eclipse-based, can technically do the job and has the advantage of some of the setup being done, but it's so out-of-date at this point that it's not worth it (believe me, I tried originally). Newer Eclipse versions have improved noticeably, so it's best to grab a recent version. Currently, that means <a href="https://eclipse.org/mars/">Mars</a>, or Eclipse 4.5.1.</p>

<p>Before Eclipse, you'll need to install Java if you haven't already. To do that, go to <a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html">Oracle's site</a> and download the latest release for your platform. Once you install it and find out how many devices run Java, you can move on to installing Eclipse.</p>

<p>Head to the <a href="https://eclipse.org/downloads/">Eclipse download page</a> and download the "Eclipse IDE for Java EE Developers" for your platform. They've recently added an Installer at the top of the page, and that works as well, but adds some new wrinkles that haven't made it into common knowledge yet. For now, you may want to stick with the "...or download an Eclipse Package" section. The "bitness" (32 or 64) doesn't matter too much - you should generally match the bitness of your OS.</p>

<p>Once you have Eclipse installed and running ("installation" generally involves dragging the extracted ZIP file content somewhere), the next step is to teach Eclipse about the XPages artifacts. If you're running on Windows and have a local Domino server, the <a href="http://www.openntf.org/main.nsf/project.xsp?r=project/XPages%20SDK%20for%20Eclipse%20RCP">XPages SDK</a> may be your friend, though it hasn't been fully tested for Mars. If you are running on a non-Windows OS or otherwise don't want to go the full SDK route, there's a quick route that lacks the automation and debugger integration.</p>

<p>Setting up the environment used to be something of a hassle, but it became much simpler ever since IBM released the <a href="http://www.openntf.org/main.nsf/project.xsp?r=project/IBM%20Domino%20Update%20Site%20for%20Build%20Management">Update Site for Build Management</a>. Primarily made for Maven-development use (sort of), this Update Site also serves as a quick stop to pick up all of the dependencies you need for XPages development in one place.</p>

<p>To make use of the Update Site, download the file from OpenNTF, extract it, and then extract the <code>UpdateSite.zip</code> file contained therein. You should end up with a folder like this:</p>

<p><img src="notes/java-thing/domino-update-site.png" width="279" height="204" /></p>

<p>In Eclipse, go to the preferences ("Window" &rarr; "Preferences" on Windows or "Eclipse" &rarr; "Preferences" on a Mac), then go to "Plug-in Development" &rarr; "Target Platform":</p>

<p><img src="notes/java-thing/target-platform.png" width="630" height="596" /></p>

<p>Edit the existing platform and, in the "Locations" tab of the ensuing dialog, click "Add..." &rarr; "Directory" &rarr; "Next", browse to that extracted UpdateSite folder, and click "Next" to verify that it finds a bunch of plugins, and then "Finish". Now, you'll be able to reference XPages platform plugins in your projects.</p>

<p>At this point, Eclipse is set up for the essentials, but it may still be a good idea to set up an appropriate JVM for Domino development to make sure you have a consistent baseline and to avoid problems where newer Java releases added classes methods not avilable in Java 6. Fortunately, on Windows (and Linux?), a Notes installation comes with a JVM that does the job nicely. To add it, go back to preferences, then "Java" &rarr; "Installed JREs" &rarr; "Add...". Choose "Standard VM" &rarr; "Next", browse to the "jvm" folder in your Notes (or Domino) installation directory, name it something appropriate, and then click Finish:</p>

<p><img src="notes/java-thing/jvm.png" width="676" height="597" /></p>

<p>On the Mac, you can get a similar Java release from <a href="https://support.apple.com/kb/DL1572?locale=en_US">Apple</a>, which nowadays will end up in <code>/Library/Java/JavaVirtualMachines</code> (older installers put it in <code>/System/Library/Java/JavaVirtualMachines</code>).

<p>Now that Eclipse is set up, the next step will be to break ground on making an actual XPages plugin.</p>

## That Java Thing, Part 4: Creating the Plugin

<p>To make a basic XPages library, we'll need to create the trio of OSGi projects: the plugin, the feature, and the update site. For a long time, the <a href="http://www.openntf.org/main.nsf/project.xsp?r=project/XSP%20Starter%20Kit">XSP Starter Kit</a> has been a great go-to starting point for this sort of thing. It definitely covers almost all of the potential ground, but it can be a bit overkill when you just want to put some classes in a shared place. So, for this exercise, we'll start from scratch.</p>

<p>But before we do that, we should create a Git first. This isn't required, but it's a good idea, and Git repositories are so "cheap", technically, that there's no reason not to. There are a number of ways to do it - you can create and manage them via the command line, via a dedicated tool like <a href="https://www.sourcetreeapp.com">SourceTree</a>, or via the embedded Git client in Eclipse. We'll do the latter here.</p>

<p>To work with Git repositories, first add the Git Repositories view (Eclipse's "view" refers to the panes you see in the window) to your Eclipse UI by going to Windows &rarr; Show View &rarr; Other...:</p>

<p><img src="notes/java-thing/show-view.png" width="317" height="444" /></p>

<p>Once you add it, you can click on "Create a new local Git repository" in the pane - I suggest creating a folder beneath the "git" folder in your home directory, for organizational purposes:</p>

<p><img src="notes/java-thing/create-repo.png" width="528" height="387" /></p>

<p>Now, on to creating an actual project. To do that, go to File &rarr; New &rarr; Project... and find "Plug-in Project" inside "Plug-in Development":</p>

<p><img src="notes/java-thing/new-project-1.png" width="540" height="511" /></p>

<p>In the form that shows up after you hit Next, fill in some project details:

<ul>
	<li>Set the project name to "com.example.xsp.plugin"</li>
    <li>Override the location with a folder inside the Git repository you created earlier (make sure to include the plugin name in the path, rather than using the top level of the Git repo)</li>
    <li>Change the source folder to "src/main/java" and output folder to "target/classes". These are nods towards Maven that aren't strictly required, but are a "may as well" thing.</li>
    <li>Set the target platform to "an OSGi framework" &rarr; "Equinox"</li>
</ul>

<p><img src="notes/java-thing/new-project-2.png" width="534" height="652" /></p>

<p>On the next page, the only change needed is to set the Execution Environment to "JavaSE-1.6" (at least until Domino gets a newer JVM):</p>

<p><img src="notes/java-thing/new-project-3.png" width="531" height="652" /></p>

<p>Then, click "Finish". It will ask you if you want to switch to the "Plug-in Development" perspective - "perspectives" are an Eclipse term for groupings+layouts of views for different purposes. You can choose either Yes or No, since the other perspective is very similar to the default J2EE perspective. If you choose "Yes", you'll have to re-add the Git Repositories view as above.</p>

<p>Once you've created the project, it's time to check it in to Git. Right-click on the Git repository in the Git Repositories view and choose "Commit...". The first time you do this, it will prompt you for a name and email address, which are pretty arbitrary, but it's good to keep them consistent across your Git presences. On the commit page, provide a useful message and click the "Select All" button (the middle one in the top right of the "Files" section) to include all of the newly-created files, and hit "Commit":</p>

<p><img src="notes/java-thing/git-commit.png" width="646" height="649" /></p>

<p>Now that the plugin's skeleton is in place, the next post will cover some details about it and how to turn it into an XSP Library.</p>

## That Java Thing, Part 4: Expanding the Plugin

<p>In the last post, we created an empty plugin project for our XPages library. Today, we'll flesh that plugin out a bit and add the actual XSP hooks.</p>

<p>The first step is to start filling in some details in the plugin's Manifest file, which is the core description of what the plugin does and what it requires in its environment. To begin with, open the MANIFEST.MF file in the META-INF folder of your project and check the "This plug-in is a singleton" checkbox:</p>

<p><img src="notes/java-thing/singleton.png" width="468" height="232" /></p>

<p>During one of the steps later, Eclipse would have yelled at us to do that anyway. This checkbox means that the plugin expects to be the only one of its kind active on the server. This is because it will contribute to the XSP Library extension point, and it should prevent duplicate contributions of the same library from different versions.</p>

<p>Next, go to the Dependencies tab of the Manifest editor, click "Add..." in the "Required Plug-ins" section on the left, and add "com.ibm.xsp.core":</p>

<p><img src="notes/java-thing/dependency.png" width="597" height="505" /></p>

<p>Do the same with "com.ibm.commons":</p>

<p><img src="notes/java-thing/required-plugins.png" width="467" height="218" /></p>

<p>Now, save and close the Manifest. The next step is to fix up a minor problem I forgot about in the last post: the base package name. By default, the base package is named after the plugin project, which means it now contains a redundant "plugin" part. That's not a <em>problem</em> per se, but it's not needed, and this will be a good introduction to Eclipse refactoring.</p>

<p>Expand the "src/main/java" (or "src" if you left it as the default) package folder within the project, then right-click on "com.example.xsp.plugin" and choose "Refactor" &rarr; "Rename...". Change the name to "com.example.xsp", make sure "Update references" is checked, check "Update fully qualified names in non-Java text files", and click "Preview". This should list a couple changes - Eclipse looks for references to the class in both Java and non-Java files to try to cover all of the bases. In a larger project, there may still be lingering references elsewhere, but in this case it does everything for us. Click "OK".</p>

<p>It's possible that there may be a small detour at this point. On my machine, I noticed a strange problem in Eclipse after making this change: it set the output folder of the project to a nonsense directory within the source. To make sure this isn't happening, double-click on <code>build.properties</code> and go to the "build.properties" tab. Make sure the "output.." line reads <code>output.. = target/classes</code> (or <code>output.. = bin</code> if you left the defaults). This is the file that controls many of the compilation settings for the plugin, and this specifically specifies the location for the compiled Java classes.</p>

<p>Now, time to expand the Activator a bit. Expand "com.example.xsp" and open the "Activator.java" file. The Activator class is an optional but there-by-default class that provides a couple hooks during the lifecycle of the plugin. For XSP libraries, there's usually not too much going on here, but it can serve as a useful coordinating and debugging point.</p>

<p>One such potential use is a centralized logger configuration. At least for now, we'll just use the basic JVM logging classes, since "proper" OSGi logging is <a href="https://encrypted.google.com/search?hl=en&q=osgi%20logging">a whole thing</a>. With the addition of a logging property and initialization message, the Activator looks like this:</p>

<pre class="brush: java">package com.example.xsp;

import java.util.logging.Level;
import java.util.logging.Logger;

import org.osgi.framework.BundleActivator;
import org.osgi.framework.BundleContext;

public class Activator implements BundleActivator {

	private static BundleContext context;
	
	public static final Logger log = Logger.getLogger(Activator.class.getPackage().getName());
	static {
		log.setLevel(Level.FINEST);
	}

	static BundleContext getContext() {
		return context;
	}

	/*
	 * (non-Javadoc)
	 * @see org.osgi.framework.BundleActivator#start(org.osgi.framework.BundleContext)
	 */
	public void start(BundleContext bundleContext) throws Exception {
		Activator.context = bundleContext;
		
		if(log.isLoggable(Level.INFO)) {
			log.info("Starting Example XPages Library");
		}
	}

	/*
	 * (non-Javadoc)
	 * @see org.osgi.framework.BundleActivator#stop(org.osgi.framework.BundleContext)
	 */
	public void stop(BundleContext bundleContext) throws Exception {
		Activator.context = null;
	}

}</pre>

<p>The <code>static</code> block that sets the log level is a good trick to know about: that block executes once, when the class is first loaded. It's distinct from a contructor, which turns each time a new object of the class is created. It may help to think of the static portions of a class (the properties, methods, and this block) as a sort of special singleton version of the class created by the runtime. This sort of thing is non-obvious to new Java developers, but it starts to make sense after you do it for a while.</p>

<p>With the Activator in place, the next step is the actual XPages library class, which provides the specific details about the plugin's XSP interactions. Right-click on the "com.example.xsp" package and choose "New" &rarr; "Class" (if "Class" doesn't appear in that list, choose "Other" and then find "Class" within the "Java" folder). In the "New Java Class" dialog, click "Browse..." in the "Superclass" line around the middle, and look for the class <code>AbstractXspLibrary</code>:</p>

<p><img src="notes/java-thing/abstractxsplibrary.png" width="599" height="170" /></p>

<p>Set the class name to "Example Library" and leave everything else as the defaults:</p>

<p><img src="notes/java-thing/new-java-class.png" width="537" height="639" /></p>

<p>When creating the class, it will fill in a single required method: <code>getLibraryId()</code>. This method's job is to return a string that should be unique across XPages libraries, and which will show up as the library's identifier in Designer. By convention, this is related to the Java reverse-DNS name you're using, plus a suffix like ".library":</p>

<pre class="brush: java">@Override
public String getLibraryId() {
	return Activator.class.getPackage().getName() + ".library";
}</pre>

<p>There are a number of other methods, though, that are worth overriding in a normal plugin, related to the plugin setup, the other XSP libraries it depends on, and its versioning. This is a reasonable baseline for a modern XPages library that will use the Extension Library:</p>

<pre class="brush: java">package com.example.xsp;

import java.util.logging.Level;
import java.util.logging.Logger;

import com.ibm.xsp.library.AbstractXspLibrary;

public class ExampleLibrary extends AbstractXspLibrary {
	
	private static final Logger log = Activator.log;
	
	static {
		if(log.isLoggable(Level.FINE)) {
			log.fine(ExampleLibrary.class.getName() + &quot; loaded&quot;);
		}
	}

	@Override
	public String getLibraryId() {
		return Activator.class.getPackage().getName() + &quot;.library&quot;;
	}

	@Override
	public String getPluginId() {
		return Activator.getContext().getBundle().getSymbolicName();
	}
	
	@Override
	public String getTagVersion() {
		return &quot;1.0.0&quot;;
	}
	
	@Override
	public String[] getDependencies() {
		return new String[] {
				&quot;com.ibm.xsp.core.library&quot;,
				&quot;com.ibm.xsp.extsn.library&quot;,
				&quot;com.ibm.xsp.domino.library&quot;,
				&quot;com.ibm.xsp.designer.library&quot;,
				&quot;com.ibm.xsp.extlib.library&quot;
		};
	}
	
	@Override
	public boolean isGlobalScope() {
		return false;
	}
}</pre>

<p>With that class in place, there's one final step for making this plugin a proper XSP library: the extension point. Extension points are how the XPages runtime knows which plugins provide libraries like this. Open the MANIFEST.MF file again and click on "Extensions" on the right side of the first page:</p>

<p><img src="notes/java-thing/extensions.png" width="477" height="131" /></p>

<p>Eclipse will ask you if you want to show the hidden Extensions panel, which you do. On that tab, click "Add..." and choose "com.ibm.commons.Extension":</p>

<p><img src="notes/java-thing/extension.png" width="522" height="701" /></p>

<p>Once added, there will be two fields on the right side. In "type", enter "com.ibm.xsp.Library". In "class", click "Browse" and search for the name of the library created earlier, "com.example.xsp.ExampleLibrary". Once this is added, you should be able to click on the "plugin.xml" tab in the editor and see something like this:</p>

<pre class="brush: xml">&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;?&gt;
&lt;?eclipse version=&quot;3.4&quot;?&gt;
&lt;plugin&gt;
   &lt;extension
         point=&quot;com.ibm.commons.Extension&quot;&gt;
      &lt;service
            class=&quot;com.example.xsp.ExampleLibrary&quot;
            type=&quot;com.ibm.xsp.Library&quot;&gt;
      &lt;/service&gt;
   &lt;/extension&gt;

&lt;/plugin&gt;</pre>

<p>There will also be a file named "plugin.xml" in your project.</p>

<p>After all that, we have a functional basis for our plugin. There are definitely a lot of things to remember in this process, but they start to make a sort of sense the more you do it.</p>

<p>With that set, commit your changes, where you can see the moved Activator file and the addition of the Library stuff:</p>

<p><img src="notes/java-thing/git-commit-2.png" width="638" height="640" /></p>

<p>In the next post, we'll create the feature and update-site projects needed to actually install this plugin in Designer and Domino.</p>

## That Java Thing, Part 6: Creating the Feature and Update Site

<p>The last post covered turning our nascent plugin into a proper XPages library, so now it's time to fill in the remaining pieces to get it installed.</p>

<p>To do that, we'll need a feature and an update site. The feature will point to our plugin - in a more-complicated setup, this could point to several related plugins, but we'll just need the one. The update site will do similarly, referencing the feature in a way that Eclipse-type platforms know about.</p>

<p>Go to File &rarr; New and choose "Feature Project" within "Plug-in Development":</p>

<p><img src="notes/java-thing/new-feature-1.png" width="524" height="505" /></p>

<p>Hit "Next" and fill out the feature details:</p>

<ul>
	<li>Set the project name to "com.example.xsp.feature"</li>
    <li>Override the location with a folder inside the Git repository (remembering to include the feature name in the path, to avoid placing it in the top-level folder)</li>
    <li>Pick a feature name, such as "Example XSP Library Feature"</li>
</ul>

<p><img src="notes/java-thing/new-feature-2.png" width="517" height="526" /></p>

<p>Click "Next", find and check "com.example.xsp.plugin" in the list of plugins to include in the feature, and click "Finish":</p>

<p><img src="notes/java-thing/new-feature-3.png" width="522" height="526" /></p>

<p>That's about it for the feature. Next up: the update site. As before, go to File &rarr; New and choose "Update Site Project" within "Plug-in Development":</p>

<p><img src="notes/java-thing/new-update-site-1.png" width="519" height="500" /></p>

<p>There's not much configuration to do for this one: just name it "com.example.xsp.update" and override its location to be within your Git repository:</p>

<p><img src="notes/java-thing/new-update-site-2.png" width="516" height="498" /></p>

<p>Once the update site is created, click "Add Feature.." in the site.xml editor and add the new "com.example.xsp.feature" project:</p>

<p><img src="notes/java-thing/new-update-site-3.png" width="464" height="179" /></p>

<p>One last optional step is to set up a category in the update site, which will help organization on the server. To do that, click "New Category" and give it a name and ID. Then, drag the feature in the list onto the category to add it to the group:</p>

<p><img src="notes/java-thing/managing-the-site.png" width="463" height="250" /></p>

<p>Now the update site definition is set up, and the next step is to click "Build All" to have Eclipse package your plugin inside the update site. That will create a number of files within your update site project, which are the actual artifacts we need:</p>

<p><img src="notes/java-thing/build-results.png" width="343" height="157" /></p>

<p>Next is to install the library into Designer. Launch Notes, then Designer (the sequence is important to avoid a bug with NSF update sites, so I stick to this habit), and open Preferences. In there, go to the "Domino Designer" section and check "Enable Eclipse plug-in install":</p>

<p><img src="notes/java-thing/designer-prefs.png" width="429" height="178" /></p>

<p>Hit "OK" to close the preferences and then go to File &rarr; Application &rarr; Install. In the dialog that pops up (sometimes there's a lengthy delay before it does for some reason), select "Search for new features to install" and click "Next". On the next pane, choose "Add Folder Location..." and browse to the update site project:</p>

<p><img src="notes/java-thing/add-folder-location.png" width="278" height="258" /></p>

<p>The next dialog will prompt for a name, and for now the default will do. Click "OK" in this dialog and "Finish" in the main one. If all goes well, that should bring up another dialog after a couple of seconds, which will allow you to select the feature:</p>

<p><img src="notes/java-thing/update.png" width="592" height="535" /></p>

<p>Click "Next" and then "Finish". As it installs, you'll get a prompt to install the unsigned plugin, so select "Install this plug-in" and click "OK". Designer will do its thing and then display a small toast window in the bottom right asking if you want to restart now. It at least used to be the case that clicking this didn't do a proper restart (presumably due to the Notes stuff), so I still avoid clicking it. Instead, close Notes and Designer, and then relaunch them (Notes first again).</p>

<p>Now, to see that everything is working, open an existing application in Designer (or make a new one), go to Application Configuration &rarr; Xsp Properties &rarr; Page Generation tab, and look for "com.example.xsp.library" in the "XPage Libraries" section:</p>

<p><img src="notes/java-thing/xpage-libraries.png" width="394" height="241" /></p>

<p>If it's <em>not</em> there, something went wrong. Unfortunately, debugging this sort of thing can get hairy, so it'd probably be best to ask me or someone else knowledgable about plugins for assistance for now.</p>

<p>Assuming it <em>did</em> work, though: great! Next up is the installation on the server. This is a whole tutorial on its own, and fortunately <a href="http://www-10.lotus.com/ldd/ddwiki.nsf/xpAPIViewer.xsp?lookupName=XPages+Extensibility+API#action=openDocument&res_title=XPages_Extension_Library_Deployment&content=apicontent">IBM has done the job for me</a>. The upshot of those instructions is:</p>

<ul>
	<li>Create a database on the server using the "Eclipse Update Site" template (updatesite.ntf) and clean up the ACL to something appropriate. To see the template, make sure to click "Show advanced templates".</li>
    <li>Import <code>com.example.xsp.update</code> by using the "Import Local Update Site" option and pointing to its site.xml file</li>
    <li>Set the notes.ini property "OSGI_HTTP_DYNAMIC_BUNDLES" on the server to point to the file name of that update site</li>
    <li>Restart HTTP or the entire server</li>
</ul>

<p>Once HTTP or the server is restarted, you can test to see if it's working by creating an application on the server that has the library checked in the Xsp Properties page as above, and then visiting an XPage in it with a browser. If it's working, it will load normally; otherwise, it will complain about the application relying on a missing library.</p>

<p>So that covers the build and installation cycle! There's one last change to make in the projects before we commit them to Git. The update site project produces tons of Jar files - two for every "Build All" click - and there's no need to check them into the repository. This is a job for a <code>.gitignore</code> file, which we'll put in the update site project because we don't want to ignore intentional Jars later - Git ignore files cascade hierarchically. Right-click on the update site project in Eclipse and choose New &rarr; File:</p>

<p><img src="notes/java-thing/gitignore.png" width="669" height="70" /></p>

<p>Name the file ".gitignore" (with the starting dot) and click "Finish". The file contents should be a single line:</p>

<pre class="brush: plain">*.jar</pre>

<p>Now, go to commit the changes to the repository, and you should be able to see the projects and Git ignore file we created, but not the Jars:</p>

<p><img src="notes/java-thing/git-commit-3.png" width="634" height="642" /></p>

<p>Now that we have the library built and deployed to the server, the next step will be to actually make it useful, by adding some Java code and accessing it from the XPages application.</p>

## That Java Thing, Part 7: Adding a Managed Bean to the Plugin

<p>For today's step, we'll deal more with the meat of the task: putting your own code in the plugin. There are a lot of options for what a plugin can provide, ranging from just storing classes to be accessed from elsewhere to being full-on OSGi web applications. Adding a managed bean certainly falls on the simpler side of this spectrum, but it's also one of the most common uses. These steps should also be very familiar if you've created a managed bean in an XPages NSF before.</p>

<p>Before we get started, it will be useful later to access Extension Library code from this plugin, so there's a quick detour. In order to allow the plugin to "see" ExtLib code, the appropriate ExtLib plugin needs to be added as a dependency. Go to the MANIFEST.MF file's "Dependencies" tab and add <code>com.ibm.xsp.extlib</code> to the list:</p>

<p><img src="notes/java-thing/required-plugins-2.png" width="478" height="183" /></p>

<p>Now, create a new class with an appropriate name by right-clicking on the <code>src/main/java</code> folder and selecting New &rarr; Class as before. Set its package to "com.example.xsp.beans" and its name to "ExampleBean". You don't <em>have</em> to name your bean classes with "Bean", but sometimes it makes sense. Make sure to add the <code>java.io.Serializable</code> interface via the "Add..." button in that section.</p>

<p><img src="notes/java-thing/managed-bean-1.png" width="534" height="638" /></p>

<p>When you create the class, Eclipse will put a squiggly underline beneath the class name, indicating that it has a warning for you. If you hover your cursor over it (or hit Ctrl-1 while the cursor is on the line), you'll get more information and an option to fix it:</p>

<p><img src="notes/java-thing/managed-bean-2.png" width="698" height="153" /></p>

<p>What this message is talking about has to do with serialization - the process of storing the Java object outside of memory and retrieving it later - and is something that would come up more in applications that intentionally store data long-term. For a thorough explanation of this and many other things, I can't recommend <a href="http://www.amazon.com/dp/0321356683">Effective Java</a> enough. For our purposes as XPages developers, though, it's fine to pick the "default" option - we want more classes Serializable than other Java apps, but we care less about their long-term storage.</p>

<p>Next, add a basic "getter" method that returns a String we can see later, as well as a static method to retrieve the bean from the XPages environment from Java:</p>

<pre class="brush: java">package com.example.xsp.beans;

import java.io.Serializable;

import javax.faces.context.FacesContext;

import com.ibm.xsp.extlib.util.ExtLibUtil;

public class ExampleBean implements Serializable {
	private static final long serialVersionUID = 1L;
	
	public static ExampleBean get() {
		return (ExampleBean)ExtLibUtil.resolveVariable(FacesContext.getCurrentInstance(), &quot;exampleBean&quot;);
	}

	public String getFoo() {
		return &quot;hello from &quot; + getClass().getSimpleName();
	}
}</pre>

<p>Now, in order to make this a managed bean, well have to add a local faces-config file. These files have the same format as the one in the NSF. There's another nod towards Maven here: we'll put the XML file in a separate "resources" folder in the project, which is where Maven expects to find this sort of thing. Right-click the project and choose New &rarr; Source Folder:</p>

<p><img src="notes/java-thing/new-source-folder.png" width="632" height="260" /></p>

<p>Name it "src/main/resources":</p>

<p><img src="notes/java-thing/new-source-folder-2.png" width="521" height="438" /></p>

<p>Right-click on this newly-created source folder and choose New &rarr; Other, and within the dialog choose "File" from the "General" section:</p>

<p><img src="notes/java-thing/beans-file-1.png" width="520" height="500" /></p>

<p>On the next screen, name the file "beans.xml" and click Finish:</p>

<p><img src="notes/java-thing/beans-file-2.png" width="518" height="606" /></p>

<p>Most likely, Eclipse will open the file on the "Design" tab, which is pretty useless for this - it's better to switch to the "Source" tab. In this file, fill in the basic faces-config structure and an entry for the managed bean:</p>

<pre class="brush: xml">&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;?&gt;
&lt;faces-config&gt;
	&lt;managed-bean&gt;
		&lt;managed-bean-name&gt;exampleBean&lt;/managed-bean-name&gt;
		&lt;managed-bean-class&gt;com.example.xsp.beans.ExampleBean&lt;/managed-bean-class&gt;
		&lt;managed-bean-scope&gt;view&lt;/managed-bean-scope&gt;
	&lt;/managed-bean&gt;
&lt;/faces-config&gt;</pre>

<p>Now that we have this file, we have to tell the XPages runtime to actually use it as a faces-config file. To do that, go back to the ExampleLibrary class and implement the <code>getFacesConfigFiles</code> method, which lists the XML files from the plugin to contribute to the environment:</p>

<pre class="brush: java">@Override
public String[] getFacesConfigFiles() {
	return new String[] {
			&quot;beans.xml&quot;
	};
}</pre>

<p>The "@Override" bit above the method is indicating to the compiler that you are intentionally overriding a method declared in the superclass or interface - this is to help you ensure that you keep the method names correct for any code calling them.</p>

<p>Now, there are two minor remaining items to take care of before we deploy: exposing the class to Java code elsewhere and making sure the newly-created source folder is included in the build.</p>

<p>To do the former, open up the MANIFEST.MF file and go to the "Runtime" tab. Here, we can list the Java packages that should be available to code within the application (or other plugins). Since we'll want to have code that accesses the bean directly, add the "com.example.xsp.beans" package to the "Exported Packages" list:</p>

<p><img src="notes/java-thing/exported-packages.png" width="500" height="189" /></p>

<p>This is important to do for any new package that is going to be accessed externally.</p>

<p>Next, go to the "build.properties" tab of the MANIFEST.MF editor (or open the build.properties file directly) and add the <code>src/main/resources</code> folder to the list of source folders:</p>

<pre class="brush: plain">source.. = src/main/java/,\
           src/main/resources/
output.. = target/classes
bin.includes = META-INF/,\
               .,\
               plugin.xml</pre>

<p>The syntax of this file takes a little getting used to - the backslashes on many lines indicate that the next line should also be part of the same definition, but is split up for legibility.</p>

<p>With that, we're all set on this side. Head over to the site.xml file in the update site project and click "Build All" to build a new version of the plugin. Once that's done, go to the Update Site NSF for the server and import the new build, and then <code>restart task http</code> on the server console. Similarly, use the File &rarr; Application &rarr; Install routine in Designer to install the new version of the plugin there, and relaunch Notes.</p>

<p>Now that the bean is installed, you can test it out to make sure it's working by creating a new XPage in an app on the server with this content on the "Source" tab:</p>

<pre class="brush: xml">&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;?&gt;
&lt;xp:view xmlns:xp=&quot;http://www.ibm.com/xsp/core&quot;&gt;
	&lt;xp:text value=&quot;#{exampleBean.foo}&quot;/&gt;
&lt;/xp:view&gt;</pre>

<p>When you launch the page in a browser, it should say "hello from ExampleBean". To try out the static <code>get()</code> method we created, change the XPage source to:</p>

<pre class="brush: xml">&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;?&gt;
&lt;xp:view xmlns:xp=&quot;http://www.ibm.com/xsp/core&quot;&gt;
	&lt;xp:text&gt;&lt;xp:this.value&gt;&lt;![CDATA[#{javascript:
		&quot;the bean says: &quot; + com.example.xsp.beans.ExampleBean.get().getFoo()
	}]]&gt;&lt;/xp:this.value&gt;&lt;/xp:text&gt;
&lt;/xp:view&gt;</pre>

<p>When you view that, you should see basically the same thing, prefixed with "the bean says: ". Whenever I make a change to test something that should have the same visual result, I like to toss in a small variation to make sure that my changes did, in fact, take effect.</p>

<p>For a lot of cases, this step may be all you need - many XPage libraries consist primarily as storehouses for Java classes and a few managed beans. The next couple steps are going to deal with some variations on this, plus some nice-to-haves.</p>

## That Java Thing, Part 8: Source Bundles

<p>Before anything else today, Eric McCormick reminding that yesterday's post missed the final step: committing the changes. So, let's take care of that right now. On my side, since my Windows VM is also being accessed from the Mac side, it's worthwhile to add a <code>.gitignore</code> file to the root of the repo to keep out all the <code>.DS_Store</code> nonsense. <a href="https://github.com/github/gitignore/blob/master/Java.gitignore">GitHub's Java gitignore</a> is a good start, though skipping the part about ignoring Jar files. In your text editor of choice, create a new file named ".gitignore" in the root directory of the Git repository, with this content:</p>

<pre class="brush: plain">._*
Thumbs.db
.DS_Store

*.class

# Mobile Tools for Java (J2ME)
.mtj.tmp/

# Package Files #
#*.jar
*.war
*.ear

# virtual machine crash logs, see http://www.java.com/en/download/help/error_hotspot.xml
hs_err_pid*</pre>

<p>Then commit the files:</p>

<p><img src="notes/java-thing/git-commit-4.png" width="634" height="640" /></p>

<p>Now, on to today's topic: adding a source bundle. This is a small topic, but will be very useful as you work down the line. As it stands right now, even though you have access to the source code of your plugin, Designer doesn't, and that means that you don't have nice parameter names, inline Javadoc, or viewable source when working with your classes in an actual XPages application. Since XSP libraries are almost always open-source or internal-use-only, including a source bundle is the fastest way to achieve all of these.</p>

<p>The way to do this is pretty non-obvious, but not complex once you know what to do. The work will be done with a new feature project, so go to File &rarr; New &rarr; Other and then "Feature Project" within "Plug-in Development". This should be set up very similarly to the original feature:</p>

<ul>
	<li>Set the project name to "com.example.xsp.source.feature"</li>
    <li>Override the location with a folder inside the Git repository</li>
    <li>Pick a variant on your original feature name, so "Example XSP Library Source Feature"</li>
</ul>

<p><img src="notes/java-thing/source-feature.png" width="517" height="524" /></p>

<p>Unlike before, however, we <em>don't</em> want to select any plugins on the next pane - instead, just hit "Finish". This feature is going to use some Eclipse trickery to automatically generate a "source" version of the existing feature. Once the project is created, open its <code>feature.xml</code> file and go to the "feature.xml" tab. On there, add a bit of XML to manually specify the non-existent source plugin (I've left out the "description", "copyright", and "license" blocks, which are required even if just stubs):</p>

<pre class="brush: xml">&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;?&gt;
&lt;feature
      id=&quot;com.example.xsp.source.feature&quot;
      label=&quot;Example XSP Library Source Feature&quot;
      version=&quot;1.0.0.qualifier&quot;&gt;

   &lt;!-- *snip * --&gt;

	&lt;includes
         id=&quot;com.example.xsp.plugin.source&quot;
         version=&quot;0.0.0&quot;/&gt;
&lt;/feature&gt;</pre>

<p>Then, go to the "build.properties" tab and add a second line to tell Eclipse's builder to generate the source plugin:</p>

<pre class="brush: plain">bin.includes = feature.xml
generate.feature@com.example.xsp.plugin.source = com.example.xsp.feature</pre>

<p>Next, open the <code>site.xml</code> file in the update site project and add the new feature to the "Managing the Site" section:</p>

<p><img src="notes/java-thing/source-feature-2.png" width="458" height="246" /></p>

<p>Now, save and "Build All". Then, go back to Designer and install the latest version from the update site, which should now have a second feature listed:</p>

<p><img src="notes/java-thing/source-feature-3.png" width="593" height="535" /></p>

<p>When you install that and relaunch Notes/Designer, you'll be able to access the source of your plugin. To see this in action, open your application in Designer and then go to the "Package Explorer" view (you may have to add it via Window &rarr; Show Eclipse Views &rarr; Package Explorer). Find your NSF's project and expand the "Plug-in Dependencies" category. Towards the bottom, you should see the example plugin Jar file - expand that and double-click on one of the classes:</p>

<p><img src="notes/java-thing/source-feature-4.png" width="306" height="88" /></p>

<p><img src="notes/java-thing/source-feature-5.png" width="305" height="127" /></p>

<p>If all went well, you should see the source to the original class, instead of Eclipse's incomprehensible bytecode dump. Additionally, now, when you access these classes from Java code inside your NSF, you'll get improved inline help, with correct parameter names and Javadoc (if you actually write the Javadoc).</p>

<p>The next step will be another small but useful topic: adding some third-party Jars to your plugin, either to use internally or to expose to your XPages applications.</p>

## That Java Thing, Part 9: Expanding the Plugin - Jars

<p>So it appears that I once again forgot to commit my changes. Well, consider this a cautionary tale, but we can still salvage the situation a bit by committing the previous changes before embarking on an unrelated modification - it's that mixing of different changes that can cause trouble in a source control repository.</p>

<p><img src="notes/java-thing/git-commit-5.png" width="634" height="642" /></p>

<p>For today's post, we'll add a third-party Jar to our plugin in order to use it internally and provide it to external applications (and we'll cover why those are distinct things).</p>

<p>The Jar we'll use is <a href="https://commons.apache.org/proper/commons-lang/">Apache Commons Lang</a>, because it's a nice simple case without complicated dependencies. Embedding it inside a plugin is actually not the <em>ideal</em> deployment strategy for this, since it already contains OSGi metadata, but this setup is often the most expedient.</p>

<p>To start, <a href="http://commons.apache.org/proper/commons-lang/download_lang.cgi">download the latest binary release from their site</a> and extract the Zip. Now, in Eclipse, right-click the "com.example.xsp.plugin" project, choose New &rarr; Folder, and name it "lib". Then, right-click that new folder and choose "Import...":</p>

<p><img src="notes/java-thing/jar-file-1.png" width="441" height="273" /></p>

<p>Then, choose "File System" from within "General":</p>

<p><img src="notes/java-thing/jar-file-2.png" width="517" height="242" /></p>

<p>On the next pane, browse to the extracted folder and, within Eclipse's file-picker list, choose the binary Jar:</p>

<p><img src="notes/java-thing/jar-file-3.png" width="614" height="618" /></p>

<p>Next, we have to make sure that this Jar file gets included in the final build and is available to classes within the Jar. To do that, open the <code>META-INF/MANIFEST.MF</code> file and go to the "Runtime" tab. In the "Classpath" section, click "Add...", and find the newly-added file:</p>

<p><img src="notes/java-thing/jar-file-4.png" width="423" height="329" /></p>

<p>This does two things: it adds it to the plugin's internal classpath (specified in the <code>MANIFEST.MF</code> file) and, as a convenience in Eclipse, adds the file to <code>build.properties</code> (which controls what is included in the build). If you go to the "build.properties" tab, it should look something like this:</p>

<pre class="brush: plain">source.. = src/main/java/,\
           src/main/resources/
output.. = target/classes/
bin.includes = META-INF/,\
               .,\
               plugin.xml,\
               lib/commons-lang3-3.4.jar</pre>

<p>You should also see the Jar within your project list - being at the top level with this "jar of bits" icon means that Eclipse knows that it is included in the project's classpath:</p>

<p><img src="notes/java-thing/jar-file-5.png" width="303" height="255" /></p>

<p>At this point, the Jar's classes are available for use inside the plugin itself, but not exposed to the outside world. So we could add a method like this to the <code>ExampleBean</code> class and then call it from an XPage:</p>

<pre class="brush: java">/**
 * @return the Java home directory path according to Apache Commons Lang
 */
public String getJavaHome() {
	return org.apache.commons.lang3.SystemUtils.getJavaHome().getAbsolutePath();
}</pre>

<p>As an aside, sometimes Designer doesn't quite obey the normal rules of OSGi visibility, but Domino does, so you can fall into a trap with packages that aren't marked as visible but are still accessible in Designer.</p>

<p>Sometimes we <em>do</em> want to make these classes visible to downstream users, such as when the point of including the Jar is to distribute a set of foundational libraries used across apps. To do this, go back to the <code>MANIFEST.MF</code> file's "Runtime" tab. Now, click the "Add..." in the "Exported Packages" section. You should see all of the Apache commons packages - select them and click OK:</p>

<p><img src="notes/java-thing/jar-file-6.png" width="502" height="336" /></p>

<p>Now, when you build and install this plugin, the classes will be directly available in your XPages applications. This can be a good way to take a handful of Jars you may have sitting around in your <code>jvm/lib/ext</code> folder and distribute them in a better way. It's not the <em>best</em> way, since it misses some OSGi advantages like source and Javadoc for the embedded classes, but it can be much simpler than doing it "right".</p>

<p>Now, commit the changes for today:</p>

<p><img src="notes/java-thing/git-commit-6.png" width="634" height="640" /></p>

<p>In the next post, we'll add some web resources to the plugin and make them available in a theme and able to participate in resource aggregation.</p>

## Expanding the Plugin: Serving Resources

<p>After sharing code, one of the handiest uses of a plugin is sharing web resources - stylesheets, JavaScript files, and so forth. This process is similar to the last couple steps in that, though it is not very complicated on the whole, it's pretty non-obvious how to get around to doing it.</p>

<p>To start with, we'll create some resources to serve up. Expand the <code>src/main/resources</code> folder in your project (it will be slightly more useful to use the "normal" folder version and not the source folder with the brown package icon, due to Eclipse's UI) and go to New &rarr; Other, then pick "Folder" within "General". Name the folder "web":</p>

<p><img src="notes/java-thing/resources-1.png" width="518" height="606" /></p>

<p>The create within it a folder named "example", and within that folders named "css" and "js":</p>

<p><img src="notes/java-thing/resources-5.png" width="204" height="144" /></p>

<p>Then, populate it with some files - I created a basic stylesheet named "style.css" and a JavaScript file name "script.js" and placed them within the <code>css</code> and <code>js</code> folders, respectively. It doesn't matter what they contain, as long as it's something you can test later; you could also drag in any files you have from the filesystem.</p>

<p>As a side note, as I did this, creating folders within the hierarchy, Eclipse got a bit wonky about refreshing the list, presumably because of the combined source/normal folder nature of <code>src/main/resources</code>. This inconvenience is a concession to the way m2e, the Maven integrator for Eclipse, will act later - it makes this folder a source folder automatically, so we may as well get used to it.</p>

<p>Next, create a theme file within <code>src/main/resources</code> directly (which is to say, not in the <code>web</code> folder) and name it "example.theme". When you create it, Eclipse will likely have trouble opening up an editor: it will try to use one from the OS, which will almost definitely be invalid. Instead, right-click the file and choose Open With &rarr; Text Editor:</p>

<p><img src="notes/java-thing/resources-2.png" width="671" height="237" /></p>

<p>Set its contents to:</p>

<pre class="brush: xml">&lt;theme extends=&quot;webstandard&quot; xmlns:xsi=&quot;http://www.w3.org/2001/XMLSchema-instance&quot; xsi:noNamespaceSchemaLocation=&quot;platform:/plugin/com.ibm.designer.domino.stylekits/schema/stylekit.xsd&quot; &gt;
	&lt;resources&gt;
		&lt;styleSheet href=&quot;/.ibmxspres/.extlib/example/css/style.css&quot;/&gt;
		&lt;script clientSide=&quot;true&quot; src=&quot;/.ibmxspres/.extlib/example/js/script.js&quot;/&gt;
	&lt;/resources&gt;
&lt;/theme&gt;</pre>

<p>Those paths look so weird because we'll be piggybacking on the ExtLib's resource-provider system.</p>

<p>Now, back to Java to create the classes that will provide these resources to the platform. Because it's less terrifying, we'll start with the <code>StyleKitFactory</code>, which provides the theme to the server. Right-click on <code>src/main/java</code> and create a new Java class:</p>

<ul>
	<li>Set its package to "com.example.xsp.theme"</li>
    <li>Set its name to "ExampleStyleKitFactory"</li>
    <li>Add two interfaces: <code>com.ibm.xsp.stylekit.StyleKitFactory</code> and <code>com.ibm.xsp.stylekit.StyleKitListFactory</code>. The former will provide the theme to the server, while the latter will tell Designer about the name it can use</li>
</ul>

<p><img src="notes/java-thing/resources-3.png" width="534" height="637" /></p>

<p>Set the class contents to this:</p>

<pre class="brush: java">package com.example.xsp.theme;

import java.io.InputStream;
import java.util.Arrays;
import java.util.List;

import com.ibm.xsp.stylekit.StyleKitFactory;
import com.ibm.xsp.stylekit.StyleKitListFactory;

public class ExampleStyleKitFactory implements StyleKitFactory, StyleKitListFactory {

	private static final String[] THEMES = {
		&quot;example&quot; //$NON-NLS-1$
	};
	private static final List&lt;String&gt; THEMES_LIST = Arrays.asList(THEMES);
	
	@Override
	public String[] getThemeIds() {
		return THEMES;
	}

	@Override
	public InputStream getThemeAsStream(String themeId, int scope) {
		if (scope == StyleKitFactory.STYLEKIT_GLOBAL) {
			if (THEMES_LIST.contains(themeId)) {
				return getThemeFromBundle(themeId + &quot;.theme&quot;); //$NON-NLS-1$
			}
		}
		return null;
	}

	@Override
	public InputStream getThemeFragmentAsStream(String themeId, int scope) {
		return null;
	}
	
	private InputStream getThemeFromBundle(final String fileName) {
		ClassLoader cl = getClass().getClassLoader();
		return cl.getResourceAsStream(fileName);
	}
}</pre>

<p>There's quite a bit going on here! Some of it is due to the nature of the task and some of it comes from my own built-up habits that come in handy as the class grows. Towards the top of the class, <code>THEMES</code> contains an array of theme names known by the plugin - in this case, just the one, but it's good to have this standardized. <code>THEMES_LIST</code> contains a <code>List</code> wrapper around that array for programmatic convenience later.</p>

<p>The <code>getThemeIds</code> method is from <code>StyleKitListFactory</code> and is used by Designer to generate its list of available themes in the GUI. Implementing this interface isn't required, but it's a cross-the-Ts sort of thing.</p>

<p>The remaining methods implement <code>StyleKitFactory</code>, which provides the server with the theme data itself. <code>getThemeAsStream</code> is called by the runtime when it's searching for a theme requested by the app, so it contains a couple checks to make sure that the request is indeed intended for a plugin-based (global) theme with a name that this plugin knows about. It then uses a small utility method, <code>getThemeFromBundle</code>, to get the theme as an <code>InputStream</code> from the plugin's internal filesystem. Technically, this could be anything - it could construct the theme on the fly, fetch it from a URL, or get it from anywhere else, as long as it returns an <code>InputStream</code>, but this version is the most common.</p>

<p><code>getThemeFragmentAsStream</code> is an interesting beast. The Extension Library <a href="https://github.com/OpenNTF/XPagesExtensionLibrary/blob/002179f4e755795c3f00510da72843ecb0c2357f/extlib/lwp/product/runtime/eclipse/plugins/com.ibm.xsp.theme.bootstrap/src/com/ibm/xsp/theme/bootstrap/themes/StyleKitFactory.java#L39">uses it to hook in extra theme info</a> for its Bootstrap themes on the fly. This is presumably useful for ad-hoc theme hierarchies and avoiding the theme-inheritance cap, but we don't have any need for it here.</p>

<p>Finally, the "$NON-NLS-1$" comment business is because I've developed a habit of enabling Eclipse's translated-strings warnings - the comments denote to the IDE that the hard-coded strings on those lines are not intended to be translated. You can ignore those if you so desire.</p>

<p>Moving on, now it's time to set up our resource provider, which will serve up the web resources. Before that, we'll take a minor detour back to the <code>Activator</code> class to fix up a method signature. Add "public" to the <code>getContext</code> method:</p>

<pre class="brush: java">public static BundleContext getContext() {
	return context;
}</pre>

<p>Now, we're going to implement the resource-loading class, modeled after <a href="https://github.com/OpenNTF/XPagesExtensionLibrary/blob/002179f4e755795c3f00510da72843ecb0c2357f/extlib/lwp/product/runtime/eclipse/plugins/com.ibm.xsp.theme.bootstrap/src/com/ibm/xsp/theme/bootstrap/minifier/Loader.java">the one from Bootstrap4XPages</a>. Create a new class:</p>

<ul>
	<li>Set its package to "com.example.xsp.minifier"</li>
    <li>Set its name to "ExampleLoader"</li>
    <li>Set its superclass to <code>com.ibm.xsp.extlib.minifier.ExtLibLoaderExtension</code></li>
</ul>

<p><img src="notes/java-thing/resources-4.png" width="534" height="637" /></p>

<p>This class will have three methods of importance to us: <code>getOSGiBundle</code> (which is obligatory), <code>loadCSSShortcuts</code>, and <code>getResourceURL</code>:</p>

<pre class="brush: java">package com.example.xsp.minifier;

import java.net.URL;

import javax.servlet.http.HttpServletRequest;

import org.osgi.framework.Bundle;

import com.example.xsp.Activator;
import com.ibm.commons.util.DoubleMap;
import com.ibm.xsp.extlib.minifier.ExtLibLoaderExtension;
import com.ibm.xsp.extlib.util.ExtLibUtil;

public class ExampleLoader extends ExtLibLoaderExtension {
	
	private static final String[] LIBRARY_RESOURCE_NAMESPACES = {
		&quot;example&quot; //$NON-NLS-1$
	};

	@Override
	public Bundle getOSGiBundle() {
		return Activator.getContext().getBundle();
	}

	@Override
	public void loadCSSShortcuts(DoubleMap&lt;String, String&gt; aliases, DoubleMap&lt;String, String&gt; prefixes) {
		if(prefixes != null) {
			for(int i = 0; i &lt; LIBRARY_RESOURCE_NAMESPACES.length; i++) {
				String namespace = LIBRARY_RESOURCE_NAMESPACES[i];
				prefixes.put(&quot;9T0a&quot; + i, &quot;/.ibmxspres/.extlib/&quot; + namespace); //$NON-NLS-1$ //$NON-NLS-2$
			}
		}
	}
	
	@Override
	public URL getResourceURL(HttpServletRequest request, String name) {
		for(String namespace : LIBRARY_RESOURCE_NAMESPACES) {
			if(name.startsWith(namespace)) {
				String path = &quot;/web/&quot; + name; //$NON-NLS-1$
				return ExtLibUtil.getResourceURL(getOSGiBundle(), path);
			}
		}
		return null;
	}
}</pre>

<p>Once again, there's a lot going on, but you can see some general similarities to the theme provider. The <code>getOSGiBundle</code> method makes use of the <code>Activator.getContext</code> method we just modified, while the other two methods use the same sort of "internal array of Strings" pattern as before to make it easy to add more entries to the list down the line.</p>

<p>Things are a little strange in the <code>loadCSSShortcuts</code> method. The goal of this method is to provide the shorthand codes used in the minified URLs for resources, and so each plugin should make sure to provide unique ones. However, I don't know of any coordinated enforcer class that does this "making sure" for us, so you kind of just have to make up a unique string of characters that <em>should</em> be unique. Here, I picked "9T0a" as the base, just because they usually look like that.</p>

<p>The <code>getResourceURL</code> method is a little simpler, and is the equivalent of the earlier <code>getThemeAsStream</code> - given the incoming request for a resource name, it checks to see if it falls within its bailiwick and, if so, uses a method to provide a URL to the server environment.</p>

<p>These methods, like the ones in the theme provider, can be generally used as a "just drop them in the plugin" sort of thing without modification. There are other potential tweaks you can make, but it's probably best to keep it simple.</p>

<p>There's <em>two more steps</em> to getting these classes working. The theme provider needs to be registered in the <code>plugin.xml</code> and the resource loader needs to be added in the <code>Activator</code>. First, for the theme provider. Add another extension point entry to the <code>plugin.xml</code>:</p>

<p><img src="notes/java-thing/resources-6.png" width="935" height="207" /></p>

<p>Your plugin.xml source should look something like:</p>

<pre class="brush: xml">&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;?&gt;
&lt;?eclipse version=&quot;3.4&quot;?&gt;
&lt;plugin&gt;
   &lt;extension
         point=&quot;com.ibm.commons.Extension&quot;&gt;
      &lt;service
            class=&quot;com.example.xsp.ExampleLibrary&quot;
            type=&quot;com.ibm.xsp.Library&quot;&gt;
      &lt;/service&gt;
   &lt;/extension&gt;
   &lt;extension
         point=&quot;com.ibm.commons.Extension&quot;&gt;
      &lt;service
            class=&quot;com.example.xsp.theme.ExampleStyleKitFactory&quot;
            type=&quot;com.ibm.xsp.stylekit.StyleKitFactory&quot;&gt;
      &lt;/service&gt;
   &lt;/extension&gt;

&lt;/plugin&gt;</pre>

<p>For the loader, open the <code>Activator</code> class and add a new line to the <code>start</code> method to add the resource loader to the ExtLib's bank. The class should now look like:</p>

<pre class="brush: java">package com.example.xsp;

import java.util.logging.Level;
import java.util.logging.Logger;

import org.osgi.framework.BundleActivator;
import org.osgi.framework.BundleContext;

import com.example.xsp.minifier.ExampleLoader;
import com.ibm.xsp.extlib.minifier.ExtLibLoaderExtension;

public class Activator implements BundleActivator {

	private static BundleContext context;
	
	public static final Logger log = Logger.getLogger(Activator.class.getPackage().getName());
	static {
		log.setLevel(Level.FINEST);
	}

	public static BundleContext getContext() {
		return context;
	}

	/*
	 * (non-Javadoc)
	 * @see org.osgi.framework.BundleActivator#start(org.osgi.framework.BundleContext)
	 */
	public void start(BundleContext bundleContext) throws Exception {
		Activator.context = bundleContext;
		
		if(log.isLoggable(Level.INFO)) {
			log.info(&quot;Starting Example XPages Library&quot;);
		}
		
		ExtLibLoaderExtension.getExtensions().add(new ExampleLoader());
	}

	/*
	 * (non-Javadoc)
	 * @see org.osgi.framework.BundleActivator#stop(org.osgi.framework.BundleContext)
	 */
	public void stop(BundleContext bundleContext) throws Exception {
		Activator.context = null;
	}
}</pre>

<p>Now to see if all this work has paid off: build the update site and install it in Designer and Domino. When you relaunch Designer and open the "Xsp Properties" page of the NSF you're working with, you should see the "example" theme in the list of options (as long as you have a recent ExtLib release installed in Designer - the capability was added post-9.0.1):</p>

<p><img src="notes/java-thing/resources-7.png" width="355" height="161" /></p>

<p>Additionally, when you open the app on the web, you should see your CSS and JS files included. One final note about these resources: though the URLs in the theme start with "/.ibmxspres/.extlib/example", URLs references from non-XSP files (say, referencing font files from with CSS) should start instead with "/xsp/.ibmxspres/.extlib/example". The XPages runtime adds that "/xsp" when generating URLs for pages, but it doesn't do any such processing for static references.</p>

<p>So... that was more complicated than it seemed at the start! Still, once it's in place, it's all pretty much "set it and forget it" - in the future, you can add files and themes more easily, just adjusting the static arrays in the appropriate classes as necessary.</p>

<p>Finally, commit the changes and take a relaxing breath.</p>

<p><img src="notes/java-thing/git-commit-7.png" width="636" height="641" /></p>

## That Java Thing, Part 11: Diagnostics

<p>Though my surprisingly-packed schedule the last few weeks caused a hiatus, it's time to retun to this series with a quick description of some of the diagnostic tools available to you when doing plugin development (outside of connecting the debugger, which I may do eventually).</p>

<p>The primary tool in your "what the heck is going on?" toolbox should be the <a href="http://www.openntf.org/main.nsf/project.xsp?r=project/XPages%20Log%20File%20Reader">XPages Log File Reader</a>. This app does a wonderful job providing a web UI for the important diagnostic files you'll likely need to see during plugin development (or normal XPages development as well). Even if you have control over the server and could see the files on the filesystem, having them in one UI is invaluable. By looking through the available tabs and pages, you can usually track down <em>some</em> error message related to your problem. So, if you don't have this installed currently, make a point of adding it.</p>

<p>Your other best friend will be the oddly-named <a href="http://www.amazon.com/gp/product/B0073DQPZ6">XPages Portable Command Guide</a>. Its purpose isn't as immediately clear as <a href="http://www.amazon.com/dp/0133373371">Mastering XPages</a>, but it contains valuable nuggets of wisdom. In particular, for the purposes of developing plugins, it describes how to use the OSGi console commands.</p>

<p>By running <code>tell http osgi</code> followed by an appropriate command on the Domino server console, you can find out a bunch of important diagnostic state information about installed plugins. Things are a little obtuse in there, but eventually you learn enough to glean what you'll need to know. There are three primary commands I use: <code>ss</code>, <code>diag</code>, and <code>bundle</code>.</p>

<p>The <code>ss</code> command allows you to see a status summary of plugins matching a given name prefix. So, for example, if you run it for "com.example", you should get a listing like this:</p>

<pre class="brush: plain">[1140:00D0-15DC] 12/01/2015 07:44:05 AM  Remote console command issued by Jesse Gallagher/IKSG: tell http osgi ss com.example
[0FA8:0002-0C54] 12/01/2015 07:44:05 AM  Framework is launched.
[0FA8:0002-0C54] 12/01/2015 07:44:05 AM  id State       Bundle
[0FA8:0002-0C54] 12/01/2015 07:44:05 AM  79 RESOLVED    com.example.xsp.plugin.source_1.0.0.201511121147
[0FA8:0002-0C54] 12/01/2015 07:44:05 AM  83 ACTIVE      com.example.xsp.plugin_1.0.0.201511121147</pre>

<p>The "State" column's values are states from the <a href="http://eclipsesource.com/blogs/2013/01/23/how-to-track-lifecycle-changes-of-osgi-bundles/">OSGi lifecycle</a>, and it's worthwhile to at least read the list on that page. The gist of it is that "INSTALLED" is bad (though one step better than not being listed at all), while "RESOLVED" means "working but not yet activated", "&lt;&lt;LAZY&gt;&gt; means it is waiting to be used (like an XSP library), and "ACTIVE" means all is well (probably). This can be a very useful tool for seeing whether or not a plugin is properly on the server at all, and then whether there is an issue.</p>

<p>The <code>diag</code> command is the next level to drill down into when you want to get information about a misbehaving plugin. If you pass the full name of a plugin (not just the prefix), it will tell you if there are any missing dependencies. Running it on the example plugin, you should get something like this:</p>

<pre class="brush: plain">[1140:00D0-0D3C] 12/01/2015 08:18:41 AM  Remote console command issued by Jesse Gallagher/IKSG: tell http osgi diag com.example.xsp.plugin
[0FA8:0002-0C54] 12/01/2015 08:18:41 AM  initial@osginsf:osgi-dev.nsf/D3A3F506C30EFAB585257EFB005C40D1/com.example.xsp.plugin_1.0.0.201511121147.jar [83]
[0FA8:0002-0C54] 12/01/2015 08:18:41 AM    No unresolved constraints.</pre>

<p>If, however, the plugin has a dependency that is unfulfilled (like this arbitrary one I added for this purpose), you'll get a different message:</p>

<pre class="brush: plain">[1140:00D0-140C] 12/01/2015 08:26:36 AM  Remote console command issued by Jesse Gallagher/IKSG: tell http osgi diag com.example.xsp.plugin
[0D50:0002-112C] 12/01/2015 08:26:36 AM  initial@osginsf:osgi-dev.nsf/EE0B673EB07C7AC985257F0E0049B171/com.example.xsp.plugin_1.0.0.201512010823.jar [12]
[0D50:0002-112C] 12/01/2015 08:26:36 AM    Direct constraints which are unresolved:
[0D50:0002-112C] 12/01/2015 08:26:36 AM      Missing required bundle org.eclipse.egit.mylyn.ui_4.0.3.</pre>

<p>A slight variant of that situation is when there is an optional bundle that is missing, and this is usually fine. For example, it's common to see XPages plugins that have dependencies on "com.ibm.notes.java.api", which is the nicely-packaged version of the <code>lotus.domino</code> classes, but which is not actually on the server (since it uses Notes.jar directly). In that situation, the message is similar, but not a problem:</p>

<pre class="brush: plain">[1140:00D0-0B70] 12/01/2015 08:29:57 AM  Remote console command issued by Jesse Gallagher/IKSG: tell http osgi diag com.example.xsp.plugin
[0E18:0002-15A4] 12/01/2015 08:29:57 AM  initial@osginsf:osgi-dev.nsf/FB1CC2377927985185257F0E0049F6E8/com.example.xsp.plugin_1.0.0.201512010827.jar [12]
[0E18:0002-15A4] 12/01/2015 08:29:57 AM    Direct constraints which are unresolved:
[0E18:0002-15A4] 12/01/2015 08:29:57 AM      Missing optionally required bundle com.ibm.notes.java.api_9.0.1.</pre>

<p>The final command is much more verbose and usually the least useful: <code>bundle</code>. What this does is to spit out a feed of pertinent information about the plugin. The first section of it looks like this:</p>

<pre class="brush: plain">[1140:00D0-0AF0] 12/01/2015 08:32:10 AM  Remote console command issued by Jesse Gallagher/IKSG: tell http osgi bundle com.example.xsp.plugin
[0E18:0002-15A4] 12/01/2015 08:32:11 AM  initial@osginsf:osgi-dev.nsf/FB1CC2377927985185257F0E0049F6E8/com.example.xsp.plugin_1.0.0.201512010827.jar [12]
[0E18:0002-15A4] 12/01/2015 08:32:11 AM    Id=12, Status=&lt;&lt;LAZY&gt;&gt;    Data Root=C:\Program Files\IBM\Domino\data\domino\workspace\.config\org.eclipse.osgi\bundles\12\data
[0E18:0002-15A4] 12/01/2015 08:32:11 AM    No registered services.
[0E18:0002-15A4] 12/01/2015 08:32:11 AM    No services in use.
[0E18:0002-15A4] 12/01/2015 08:32:11 AM    Exported packages
[0E18:0002-15A4] 12/01/2015 08:32:11 AM      com.example.xsp.beans; version=&quot;0.0.0&quot;[exported]
[0E18:0002-15A4] 12/01/2015 08:32:11 AM      org.apache.commons.lang3; version=&quot;0.0.0&quot;[exported]
[0E18:0002-15A4] 12/01/2015 08:32:11 AM      org.apache.commons.lang3.builder; version=&quot;0.0.0&quot;[exported]
[0E18:0002-15A4] 12/01/2015 08:32:11 AM      org.apache.commons.lang3.concurrent; version=&quot;0.0.0&quot;[exported]
[0E18:0002-15A4] 12/01/2015 08:32:11 AM      org.apache.commons.lang3.event; version=&quot;0.0.0&quot;[exported]
[0E18:0002-15A4] 12/01/2015 08:32:11 AM      org.apache.commons.lang3.exception; version=&quot;0.0.0&quot;[exported]
[0E18:0002-15A4] 12/01/2015 08:32:11 AM      org.apache.commons.lang3.math; version=&quot;0.0.0&quot;[exported]
[0E18:0002-15A4] 12/01/2015 08:32:11 AM      org.apache.commons.lang3.mutable; version=&quot;0.0.0&quot;[exported]
[0E18:0002-15A4] 12/01/2015 08:32:11 AM      org.apache.commons.lang3.reflect; version=&quot;0.0.0&quot;[exported]
[0E18:0002-15A4] 12/01/2015 08:32:11 AM      org.apache.commons.lang3.text; version=&quot;0.0.0&quot;[exported]
[0E18:0002-15A4] 12/01/2015 08:32:11 AM      org.apache.commons.lang3.text.translate; version=&quot;0.0.0&quot;[exported]
[0E18:0002-15A4] 12/01/2015 08:32:11 AM      org.apache.commons.lang3.time; version=&quot;0.0.0&quot;[exported]
[0E18:0002-15A4] 12/01/2015 08:32:11 AM      org.apache.commons.lang3.tuple; version=&quot;0.0.0&quot;[exported]
[0E18:0002-15A4] 12/01/2015 08:32:11 AM    Imported packages
[0E18:0002-15A4] 12/01/2015 08:32:11 AM      org.osgi.framework; version=&quot;1.4.0&quot;&lt;System Bundle [0]&gt;
[0E18:0002-15A4] 12/01/2015 08:32:11 AM      com.ibm.designer.runtime; version=&quot;0.0.0&quot;&lt;update@../../shared/eclipse/plugins/com.ibm.xsp.core_9.0.1.20150605-1000/ [256]&gt;</pre>

<p>The "Exported packages" part is usually the most useful: it lets you ensure that the packages you think are being exported are indeed being exported. This won't tell you for sure that all of the classes <em>in</em> those packages are present and working, but it's a start.</p>

<p>The "Imported packages" section, which can run for hundreds of lines, is very verbose, but is potentially useful if you want to track down why code in your plugin that interacts with the outside is misbehaving. Perhaps it hasn't found the right dependent package at runtime, or perhaps the version of the other plugin it's using is not what you expect.</p>

<p>One word of warning about the <code>bundle</code> command: it can very easily display more information than Administrator's remote console will show you, so it's useful to look at the server console directly or the logs for everything. Fortunately, the last couple of lines relate to permission setup, which is not usually useful for this need.</p>

<hr />

<p>These commands so far have applied to the Domino server, but they also apply to Notes/Designer. To see the OSGi console, though, you need to <a href="http://www-01.ibm.com/support/docview.wss?uid=swg21304955">launch Notes specially</a>, with "-RPARAMS -console" in the command line. I keep a second shortcut on my Start menu around for this purpose. When you launch it, there will be quite a bit of noise in there, since Eclipse is a very chatty thing, but it can be invaluable in a pinch. When using this console, since it's the OSGi console directly and not routed through a server task, you can drop the <code>tell http osgi</code> prefix to the commands and just do things like <code>ss com.example</code> directly.</p>

<p>The client also has useful diagnostic logs, though there's no handy XPages application to go along with it (unless it happens to run in the local web preview, I guess). Instead, if you go to Help &rarr; Support in Designer, you have a couple options to view log and trace information. If you're working on a plugin and don't see it in the Xsp Properties page list, this is the place to check.</p>

<hr />

<p>In the next couple of posts, we'll add a little more code to the plugin, diving into using JAX-RS to serve web services, before marching towards Maven-ization.</p>


## That Java Thing, Part 12: Expanding the Plugin - JAX-RS

<p>A couple of months back, <a href="https://tobysamples.wordpress.com/2015/04/28/jax-rs-or-the-way-to-do-rest-in-domino-part-1/">Toby Samples wrote a series on using Wink in Domino</a>. I'm not going to cover all of that ground here, but it's still worth dipping into the topic a bink, as writing REST services in an OSGi plugin is a great way to not only add capabilities to your XPages apps, but to also start making your data (and programming skills) more accessible from other platforms.</p>

<p>There are two main terms to know here: "JAX-RS" and "Wink".</p>

<p>JAX-RS stands for "<a href="https://en.wikipedia.org/wiki/Java_API_for_RESTful_Web_Services">Java API for RESTful Web Services</a>. If you're observant, you may notice that there's no "X" in that phrase. This is because the "JAX" part is sort of a legacy hanger-on from the common "JAX" prefix used in <a href="https://en.wikipedia.org/wiki/Java_API_for_XML_Web_Services">JAX-WS</a> and the <a href="https://en.wikipedia.org/wiki/Java_XML">other Java XML APIs</a>... even though JAX-RS doesn't necessarily involve any XML. In any event, JAX-RS is a specification for a way to write RESTful web services in Java with (mostly) inline configuration using annotations.</p>

<p><a href="https://en.wikipedia.org/wiki/Apache_Wink">Apache Wink</a> is a specific implementation of this standard. For the most part, with these Java standards, the actual implementation shouldn't matter too much, but there are always edge cases. In any event, Wink has historically been the preferred method of doing this on Domino by virtue of the fact that the ExtLib's DAS is built on it and so it ships with Domino, along with some IBM support code.</p>

<p>Setting up JAX-RS services is pretty similar to the addition of the XSP Library and theme provider: we'll need to create the Java classes and add some configuration to the <code>plugin.xml</code>. In this case, we'll do it in reverse, starting with the configuration first before diving into the servlet class.</p>

<p>There are actually two ways to proceed here. In the past, I've <a href="https://github.com/jesse-gallagher/XPages-Scaffolding/blob/748443fb92cf4d98da279bf7dbc4539d8c9bdde0/frostillicus.framework/frostillicus.framework.plugin/plugin.xml#L29">added servlets directly to the <code>plugin.xml</code> file</a>. This works fine, but Toby's series took a different and more-interesting route: instead of having the plugin provide a servlet alone, it provides a web application which in turn contains a servlet. Doing it this way brings the configuration more in line with what you'd see in a non-OSGi Java web application.</p>

<p>To start with, we'll need to add dependencies on four more plugins. Open the <code>META-INF/MANIFEST.MF</code> file, go to the "Dependencies" tab, and add "org.apache.wink", "com.ibm.domino.osgi.core", "org.eclipse.equinox.http.registry", and "com.ibm.wink":</p>

<p><img src="notes/java-thing/jax-rs-1.png" width="457" height="211" /></p>

<p>The <code>plugin.xml</code> addition is pretty similar to the services we added before, but with some different tags. We're going to add another extension point to the list, along with a couple lines of configuration. With a minor cleanup to the previous lines, the result should look like this:</p>

<pre class="brush: xml">&lt;?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;?&gt;
&lt;?eclipse version=&quot;3.4&quot;?&gt;
&lt;plugin&gt;
	&lt;extension point=&quot;com.ibm.commons.Extension&quot;&gt;
		&lt;service class=&quot;com.example.xsp.ExampleLibrary&quot; type=&quot;com.ibm.xsp.Library&quot;/&gt;
	&lt;/extension&gt;
	&lt;extension point=&quot;com.ibm.commons.Extension&quot;&gt;
		&lt;service class=&quot;com.example.xsp.theme.ExampleStyleKitFactory&quot; type=&quot;com.ibm.xsp.stylekit.StyleKitFactory&quot;/&gt;
	&lt;/extension&gt;
	&lt;extension point=&quot;org.eclipse.equinox.http.registry.servlets&quot;&gt;
		&lt;servlet alias=&quot;/examplerest&quot; class=&quot;com.example.xsp.servlet.ExampleServlet&quot;&gt;
			&lt;init-param name=&quot;applicationConfigLocation&quot; value=&quot;/WEB-INF/exampleapplication&quot;/&gt;
			&lt;init-param name=&quot;propertiesLocation&quot; value=&quot;/WEB-INF/exampleservlet.properties&quot;/&gt;
			&lt;init-param name=&quot;DisableHttpMethodCheck&quot; value=&quot;true&quot;/&gt;
		&lt;/servlet&gt;
	&lt;/extension&gt;
&lt;/plugin&gt;</pre>

<p>The code inside of the extension point is sort of a compressed version of the kind of <a href="https://docs.oracle.com/cd/E13222_01/wls/docs92/webapp/configureservlet.html">servlet configuration you see in JEE's <code>web.xml</code> file</a>.</p>

<p>This is actually an area where Toby's series and these instructions diverge. In <a href="https://tobysamples.wordpress.com/2015/06/23/jax-rs-or-the-way-to-do-rest-in-domino-part-2/">his series</a>, he used a different extension point - <code>com.ibm.pvc.webcontainer.application</code> - to provide his servlet as part of a full web application. That is a very interesting route as well, and opens the door to <a href="http://www.intec.co.uk/from-xpages-to-web-app-part-seven-osgi-application-development-introduction/">broader Java application development</a>. Either one will get the job done, but the "just the servlet" route saves a bit of cognitive overhead for now.</p>

<p>Now, to create the files mentioned in the configuration. In the <code>src/main/resources</code> folder, create a folder named <code>WEB-INF</code> and add the <code>exampleapplication</code> and <code>exampleservlet.properties</code> files, both plain text:</p>

<p><img src="notes/java-thing/jax-rs-2.png" width="384" height="327" /></p>

<p>The <code>exampleservlet.properties</code> file can be left blank for now. It's there to provide Wink-specific initialization properties that are useful as you get further into it, but are not needed now.</p>

<p>The <code>exampleapplication</code> file lists the classes that will provide the individual REST resources, one per line. For now, we'll just have one:</p>

<pre class="brush: plain">com.example.xsp.servlet.HelloWorldResource</pre>

<p>With the configuration set up, it's time to create two Java classes. First, create a new class named "ExampleServlet" in the "com.example.xsp.servlet" package and have it extend "com.ibm.domino.services.AbstractRestServlet":</p>

<p><img src="notes/java-thing/jax-rs-3.png" width="535" height="636" /></p>

<p>This class doesn't actually need to do anything other than exist for our purposes, but it can be a useful point for hooking in behavior that occurs for each servlet request. The actual code will go in the "HelloWorldResource" class mentioned in the application file. So create that class in the "com.example.xsp.servlet" package. Unlike the previous class, this one doesn't need to extend anything:</p>

<p><img src="notes/java-thing/jax-rs-4.png" width="533" height="637" /></p>

<p>This one contains the core of our business logic (such as it is):</p>

<pre class="brush: java">package com.example.xsp.servlet;

import javax.ws.rs.GET;
import javax.ws.rs.Path;
import javax.ws.rs.PathParam;
import javax.ws.rs.Produces;
import javax.ws.rs.QueryParam;
import javax.ws.rs.core.Context;
import javax.ws.rs.core.MediaType;
import javax.ws.rs.core.Response;
import javax.ws.rs.core.UriInfo;

import lotus.domino.NotesException;
import lotus.domino.Session;
import lotus.domino.Database;

import com.ibm.commons.util.StringUtil;
import com.ibm.commons.util.io.json.JsonJavaObject;
import com.ibm.domino.osgi.core.context.ContextInfo;

@Path(&quot;/helloworld/{id}&quot;)
public class HelloWorldResource {
	
	@GET
	@Produces(MediaType.APPLICATION_JSON)
    public Response get(
    		@Context UriInfo context, @PathParam(&quot;id&quot;) String id, @QueryParam(&quot;echo&quot;) String echo
    		) throws NotesException {
    	JsonJavaObject json = new JsonJavaObject();
    	
    	json.put(&quot;payload&quot;, &quot;Hello world&quot;);
    	Session session = ContextInfo.getUserSession();
    	if (session != null) {
    		json.put(&quot;userName&quot;, session.getEffectiveUserName());
    	}
    	Database database = ContextInfo.getUserDatabase();
    	if(database != null) {
    		json.put(&quot;databaseFilePath&quot;, database.getFilePath());
    	}
    	if(StringUtil.isNotEmpty(echo)) {
    		json.put(&quot;echo&quot;, echo);
    	}
    	if(StringUtil.isNotEmpty(id)) {
    		json.put(&quot;id&quot;, id);
    	}
    	
    	return Response.ok(json.toString()).build();
    }
}</pre>

<p>There are quite a few things going on here! Let's start with the JAX-RS annotations. JAX-RS, like other "new-era" Java APIs, using annotations heavily in order to put configuration inline and cut down on the number and size of the previous giant blobs of XML. They look a bit unusual if you haven't encountered Java annotations before, but their intent here is hopefully clear.</p>

<p>At the top, the <code>@Path(&quot;/helloworld/{id}&quot;)</code> annotation indicates that this class is hooked into "/helloworld" within our servlet, and moreover also expects a path parameter that it will refer to as "id". Then, the <code>@GET</code> annotation indicates that our <code>get</code> method will respond to that HTTP method (the name of the method is arbitrary - it could be "foobar" and still work). The <code>@Produces(MediaType.APPLICATION_JSON)</code> annotation further indicates that the method will supply JSON. There are other ways to accomplish this if the method may return different content types, but we know it's always JSON here.</p>

<p>Inside the method signature, there's a bit more magic going on. We're never going to call this method in any code ourselves, but instead Wink is going to inspect it and its parameter list in order to provide what it requests. By annotating the first parameter with <code>@Context</code>, we're telling Wink that we want to have that populated with the context information for the servlet - this is similar to <code>ExternalContext</code> from XSP development. This object isn't actually used in the example (and could be removed), but I've found that it's handy to have it consistently there. The other two parameters use <code>@PathParam(&quot;id&quot;)</code> and <code>@QueryParam(&quot;echo&quot;)</code> to extract the "id" parameter we specified earlier as well as look for "echo=..." in the query string.</p>

<p>The method itself uses <a href="https://frostillic.us/blog/posts/EF0B875453B3CFC285257D570072F78F">IBM's JSON library</a> to produce a simple JSON object containing the information we passed in, as well as some Domino-specific stuff, using the class <code>ContextInfo</code>. This class is sort of like the equivalent of <code>ExtLibUtil</code> for Equinox servlets, at least when it comes to getting access to the current session and database. <code>ExtLibUtil</code> itself, though available, doesn't function properly in a servlet, and so we use this instead. The current session is straightforward enough and works like you'd expect, but the current database is interesting. When you register a servlet via this method, it becomes available not only via "yourserver.com/examplerest", but also within each NSF, like "yourserver.com/foo.nsf/examplerest". By default, that will just provide the same results, but, if your code uses <code>ContextInfo.getCurrentDatabase()</code>, you can get the database the URL is requesting. This is how DAS does its thing, and it allows you to write a servlet that can operate in a contextually-appropriate way in each database.</p>

<p>So phew! Now that this is all written, you can build your update site and deploy it to the server. After restarting HTTP, you should be able to go to a URL like "http://yourserver.com/foo.nsf/examplerest/helloworld/someid?echo=hey", and see a result like this:</p>

<pre class="brush: plain">{
	"echo": "Hey",
	"userName": "CN=Jesse Gallagher/O=IKSG",
	"id": "someid",
	"databaseFilePath": "foo.nsf",
	"payload": "Hello world"
}</pre>

<p>To finish, it's time to commit the changes.</p>

<p><img src="notes/java-thing/jax-rs-5.png" width="637" height="641" /></p>

<p>Next up, it will be time to start taking the plunge into Maven. Don't worry; it'll be fun!</p>

## Introduction to Maven

- Overview of Tycho's role, setting aside the wrath
- Creating the `settings.xml` file to point to `notes-platform`
- Why it's useful to know: introduces the concept of a non-Eclipse build descriptor, assists in build automation, and kicks you into learning tons more

## Maven-izing the Project

- https://frostillic.us/blog/posts/A0DEED3D06DCA87285257DA8005541CF
- Move the projects into a new parent folder - com.example.xsp
- Create the parent's pom.xml
	- Overview of all the many Tycho plugins
- Create the small pom files for the three other projects
- mvn install

## Have Jenkins Build It