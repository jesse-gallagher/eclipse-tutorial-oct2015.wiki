## That Java Thing, Part 1: The Java Problem in the Community

<p>Java has been a bugbear for the Domino community for a long time. Though Notes and Domino have presented a top-to-bottom (mostly) Java environment for years, the monumental inertia of the corporate development community, the platform's tortured history of insufficiently-fleshed-out Java hooks, and IBM's "pay no attention to that man behind the curtain" pitch with regard to the language created an environment where Java is often something for "other developers".</p>

<p>XPages represented a tremendous leap forward for development on the platform, ditching the completely-unique bizarre forms-based web-dev experience in favor of something much closer to modern web development. At the time, the unstructured, SSJS-heavy façade presented by Designer made a sort of sense: the switch to XPages was already a huge change for Domino developers, and making XPage development look sort of like classic Notes/Domino development was a spoonful of sugar with the medicine.</p>

<p>But the critical flaw of XPages development has never been fixed: there's no smooth path from "hello, world" to a well-structured complex application. SSJS, as implemented in XPages, is unsuitable to the task, while Designer's presentation of the Java layer ranges from "non-obvious" to "hostile". Still, IBM did a good job of presenting the <a href="http://www.wissel.net/blog/d6plinks/SHWL-8HHABV">next major tier</a> for XPages developers: writing Java first in the NSF and then in OSGi plugins. The problem has always been in figuring out how to get there.</p>

<p>This hurdle started out as an inconvenience just for those who wanted to figure out how the machine worked, but has grown into a significant problem for all Domino developers. While the XPages stack has remained relatively stagnant, the rest of the development world has raced forward, with new technologies giving rise to <a href="https://www.meteor.com">new frameworks</a> and <a href="https://blog.engineyard.com/2015/a-look-at-rails-5">transforming the old</a>. This is no discredit to the XPages team: they have consistently put in tremendous work across the board, but it's quite an industry to keep up with.</p>

<p>So we're in a tough spot now. The XPages platform isn't going away any time soon, but it's important for us as developers to progress. One option is to abandon ship entirely: pack up and move to some unrelated platform, leaving Domino behind entirely. But most of us, out of personal affection, professional acumen, or (primarily) business requirements, don't want to do that. Unfortunately, the path to improvement with Domino has only gotten more complicated with time. It began with learning about Java, OSGi, and Eclipse proper, but has since expanded to include a whole rogues gallaery of other technologies: Maven, Tycho, m2e, Jenkins, Git, Wink/JAX-RS, jQuery, Bootstrap, Angular, and on and on.</p>

<p>There's no time like the present, though. I've walked this path, and I want to help everyone else walk it too. To kick that off, this series is going to cover the process of creating a basic XPages plugin, making it a little more complex, converting it to Maven, and building it with Jenkins.</p>

<p>To kick things off, the next post will provide an introduction to the concept of OSGi and the parts of it that we need to know for Domino development. Things may seem weird along the way, but trust me: it's worthwhile.</p>

## That Java Thing, Part 2: Intro to OSGi

<p>OSGi once stood for "Open Services Gateway initiative", but that name slid from "impossibly vague" to "entirely obsolete" rather quickly. For our needs, OSGi is a mechanism for bringing sanity to the "big pile of Jars" that you might otherwise have in a large Java system. It provides a standardized way to describe the name of a library, its version, its dependencies, its capabilities, and its interactions with other libraries.</p>

<p>As Domino developers, we care about a subset of the OSGi concepts, primarily those related to creating and loading plugins. There is a handful of vital terms involved, some of which I've already been tossing around:</p>

<ul>
	<li><b>JAR</b>: a <b>J</b>ava <b>Ar</b>chive file is a ZIP file aimed at Java, generally containing classes and other resources (text files, images, and so forth). There are variants like "War" (<b>W</b>eb Application <b>Ar</b>chive) and "Ear" (<b>E</b>nterprise <b>Ar</b>chive), but they're all still ZIP files.</li>
	<li><b>Bundle</b>: A "bundle" is, in effect, OSGi's word for a JAR. It expands on a contained file called <code>META-INF/MANIFEST.MF</code> (so named because Java likes to be difficult sometimes) to define the description of the bundle: its name, version, and so forth.</li>
    <li><b>Plug-in</b>: This is basically the same thing as a bundle. Presumably, it technically refers to a specialized kind of bundle, but we can use the terms interchangeably. It also technically has that hyphen in it, but I often write it "plugin" anyway.</li>
    <li><b>Feature</b>: This excessively-vague term is OSGi's way of grouping plugins together into a single conceptual installable unit. For example, the main feature included in the Extension Library references ten distinct plugins.</li>
    <li><b>Update Site</b>: Update sites are to features what features are to plugins: a way to organize these features into a collection, either to install them all at once or to provide a pool of available software to install. Eclipse-the-IDE uses them extensively for the latter case. As Domino developers, we primarily use them to distribute libraries and install them into the server's Update Site NSF.</li>
    <li><b>Target Platform</b>: A target platform refers to the set of plugins available in a given environment, which is used to determine whether a given plugin has the dependencies it will need to run. In our case, the target platform is usually the XPages runtime environment, containing OSGi base plugins, Java servlet support plugins, and the XPages runtime plugins themselves (among others). Plugin development environments use these heavily.</li>
    <li><b>Extension Point</b>: An extension point is a way for a plugin to either declare that it can either provide or consume a given service. For example, you might have a plugin that says "I can make use of any plugin that provides a color" and then another that says "I can provide the color blue". By using extension points, the first plugin can find the other, even though it may have been developed entirely independently.</li>
    <li><b>Java EE</b>: Java Enterprise Edition (sometimes written J2EE thanks to Java's weird relationship with versions) is basically the standard "web server stuff" for Domino (though it covers other aspects). XPages is <em>sort of</em> like a Java EE environment, but the experience is distinct. Notably, a Java EE server is a general platform on which other web-dev toolkits - JSP, JSF, Vaadin, JAX-RS, and so forth - can run.</li>
</ul>

<p>With some of the basic terms in line, next I will move on to setting up an Eclipse environment to start development.</p>

## That Java Thing, Part 3: Eclipse Prep

<p>Before you dive into OSGi development, you'll need a proper development environment, and that usually means Eclipse. Domino Designer, being Eclipse-based, can technically do the job (and has the advantage of some of the setup being done), but it's so out-of-date at this point that it's not worth it. Newer Eclipse versions have improved noticeably, so it's best to grab a recent version. Currently, that means <a href="https://eclipse.org/mars/">Mars</a>, or Eclipse 4.5.1.</p>

<p>Before Eclipse, you'll need to install Java if you haven't already. To do that, go to <a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html">Oracle's site</a> and download the latest release for your platform. Once you install it and find out how many devices run Java, you can move on to installing Eclipse.</p>

<p>Head to the <a href="https://eclipse.org/downloads/">Eclipse download page</a> and download the "Eclipse IDE for Java EE Developers" for your platform. They've recently added an Installer at the top of the page, and that works as well, but adds some new wrinkles that haven't made it into common knowledge yet. For now, you may want to stick with the "...or download an Eclipse Package" section. The "bitness" (32 or 64) doesn't matter too much - you should generally match the bitness of your OS.</p>

<p>Once you have Eclipse installed and running ("installation" generally involves dragging the extracted ZIP file content somewhere), the next step is to teach Eclipse about the XPages artifacts. If you're running on Windows and have a local Domino server, the <a href="http://www.openntf.org/main.nsf/project.xsp?r=project/XPages%20SDK%20for%20Eclipse%20RCP">XPages SDK</a> may be your friend, though it hasn't been fully tested for Mars. If you are running on a non-Windows OS or otherwise don't want to go the full SDK route, there's a simpler route that lacks the automation and debugger integration.</p>

<p>Setting up the environment used to be something of a hassle, but it became much simpler ever since IBM released the <a href="http://www.openntf.org/main.nsf/project.xsp?r=project/IBM%20Domino%20Update%20Site%20for%20Build%20Management">Update Site for Build Management</a>. Originally made for Maven-development use (sort of), this Update Site also serves as a quick stop to pick up all of the dependencies you need for XPages development in one place.</p>

<p>To make use of the Update Site, download the file from OpenNTF, extract it, and then extract the <code>UpdateSite.zip</code> file contained therein. You should end up with a folder like this:</p>

<p><img src="notes/java-thing/domino-update-site.png" width="279" height="204" /></p>

<p>In Eclipse, go to the preferences ("Window" &rarr; "Preferences" on Windows or "Eclipse" &rarr; "Preferences" on a Mac), then go to "Plug-in Development" &rarr; "Target Platform":</p>

<p><img src="notes/java-thing/target-platform.png" width="630" height="596" /></p>

<p>Edit the existing platform and, in the "Locations" tab of the ensuing dialog, click "Add..." &rarr; "Directory" &rarr; "Next", browse to that extracted UpdateSite folder, and click "Next" to verify that it finds a bunch of plugins, and then "Finish". Now, you'll be able to reference XPages platform plugins in your projects.</p>

<p>At this point, Eclipse is set up for the essentials, but it may still be a good idea to set up an appropriate JVM for Domino development to make sure you have a consistent baseline and to avoid problems where newer Java releases added classes methods not avilable in Java 6. Fortunately, on Windows (and Linux?), a Notes installation comes with a JVM that does the job nicely. To add it, go back to preferences, then "Java" &rarr; "Installed JREs" &rarr; "Add...". Choose "Standard VM" &rarr; "Next", browse to the "jvm" folder in your Notes (or Domino) installation directory, name it something appropriate, and then click Finish:</p>

<p><img src="notes/java-thing/jvm.png" width="676" height="597" /></p>

<p>Now that Eclipse is set up, the next step will be to break ground on making an actual XPages plugin.</p>

## That Java Thing, Part 4: Starting An XSP Library

<p>To make a basic XPages library, we'll need to create the trio of OSGi projects: the plugin, the feature, and the update site. For a long time, the <a href="http://www.openntf.org/main.nsf/project.xsp?r=project/XSP%20Starter%20Kit">XSP Starter Kit</a> has been a great go-to starting point for this sort of thing. It definitely covers almost all of the potential ground, but it can be a bit overkill when you just want to put some classes in a shared place. So, for this exercise, we'll start from scratch.</p>

<p>But before we do that, we should create a Git first. This isn't required, but it's a good idea, and Git repositories are so "cheap", technically, that there's no reason not to. There are a number of ways to do it - you can create and manage them via the command line, via a dedicated tool like <a href="https://www.sourcetreeapp.com">SourceTree</a>, or via the embedded Git client in Eclipse. We'll do the latter here.</p>

<p>To work with Git repositories, first add the Git Repositories view to your Eclipse workspace by going to Windows &rarr; Show View &rarr; Other...:</p>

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

- Plugin, feature, update site
- XSP Starter Kit
- Plugin - com.example.xsp.plugin
	- Class extending AbstractXspLibrary
	- Create a few other classes
	- MANIFEST.MF - the central definition of the plugin (despite its weird name)
		- Export packages here
		- Target JavaSE-1.6
	- plugin.xml - though it SOUNDS central, it's only needed for hooking into defined extension points
		- Reference the library class
	- build.properties - Eclipse-specific (sort of) instruction set for what goes into the plugin
- Feature - com.example.xsp.feature
	- All it has to do is reference the plugin
- Update Site - com.example.xsp.update
	- Reference the feature
	- Build All

## Plugin Installation

- Point the Import Features of the NSF to the update site project
- Check the library in Designer
- Look at the Package Explorer view
- Make sure it works on the server - basic SSJS call to construct a demo object

## Small Aside (Optional): Source Bundles

- Secondary source feature

		bin.includes = feature.xml
		generate.feature@com.somecompany.xsplib.source = com.somecompany.xsplib.feature

## Diagnostics

- Log files
- Console
	- `tell http osgi ...`
	- Notes OSGi console (-RPARAMS -console)
	- `ss`, `diag`, `bundle`

## Expanding the Plugin: Jars

- Adding some jars
	- Drop inside a "lib" folder
	- Mark that folder as included in build.properties
	- Add it to the runtime classpath
	- Export the classes

## Expanding the Plugin: faces-config Contributions

- Managed bean
- Phase listener

## Expanding the Plugin: JAX-RS

- Look at Toby's series
- Single service, with its web.xml info
- This secretly serves as an introduction to JEE development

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