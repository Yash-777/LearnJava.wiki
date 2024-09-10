#### [Eclipse Packaging Project (EPP) Releases](https://www.eclipse.org/downloads/packages/release) <sup>[Build Types](https://download.eclipse.org/eclipse/downloads/build_types.html)(`P,M,I,S, and R`)</sup>

Eclipse is a Java-based application and, as such, requires a Java Runtime Environment or Java Development Kit (JRE or JDK) in order to run.

[Eclipse/Installation](https://wiki.eclipse.org/Eclipse/Installation/)

 * [`Eclipse 4.28 (2023-06)`](https://www.eclipse.org/downloads/packages/release/2023-06) A `Java 17 or newer JRE/JDK is required, LTS release are preferred` to run all Eclipse 2023-06 packages based on Eclipse 4.28
 * [Eclipse 4.18 (2020-12)](https://wiki.eclipse.org/Eclipse/Installation/#Eclipse_4.18_.282020-12.29), [`2020‑12 R`](https://www.eclipse.org/downloads/packages/release/2020-12/r/eclipse-ide-enterprise-java-developers)
 * [Eclipse 4.8 (Photon)](https://wiki.eclipse.org/Eclipse/Installation/#Eclipse_4.8_.28Photon.29)
 * [Eclipse 4.7 (Oxygen)](https://wiki.eclipse.org/Eclipse/Installation/#Eclipse_4.7_.28Oxygen.29)
 * [Eclipse 4.6 (Neon)](https://wiki.eclipse.org/Eclipse/Installation/#Eclipse_4.6_.28Neon.29)
 * [Eclipse 4.5 (Mars)](https://wiki.eclipse.org/Eclipse/Installation/#Eclipse_4.5_.28Mars.29)
 * [Eclipse 4.4 (Luna)](https://wiki.eclipse.org/Eclipse/Installation/#Eclipse_4.4_.28Luna.29)
 * [Eclipse 4.3 (Kepler)](https://wiki.eclipse.org/Eclipse/Installation/#Eclipse_4.3_.28Kepler.29)

> HINT:  In order to use Eclipse we need to set `JAVA_HOME` environment variable with Java runtime environment (JRE). Latest packages come with a JRE.

----

#### Spring Tool Suite [`4`](https://spring.io/tools/), [`3.9.12`](https://dist.springsource.com/release/STS/index.html)
```
Spring new Starter Project
App -> R.c -> Spring - Add Starter

App -> R.c -> Run as - Spring Boot application
App -> R.c -> Run as - Run configuration - Spring Boot application Arguments[--server.port=0] Dynamically assign the port at runtime

applicaiton.properties -> R.C Open with Generic Editor
```

> Monitor HTTP requests and responses using [TCP/IP Monitor in Eclipse/STS](https://www.codejava.net/ides/eclipse/monitoring-http-requests-and-responses-using-tcpip-monitor-in-eclipse)

```
show View->TCP/IP Monitor view->: Property->Add Property
	Local Monitoring Port:9999[Host:www.eclipse.org Port:80 Type:HTTP] Start
		Chrome:localhost:9999 Redirect:www.eclipse.org  PROXY:Monitor all N/W calls
	Local Monitoring Port:9999[Host:www.eclipse.org Port:80 Type:HTTP] Start
	Chrome:localhost:9999 Redirect:www.eclipse.org
```

![image](https://user-images.githubusercontent.com/17373064/205982519-011f704c-2f62-4e08-adaa-e4437743702c.png)

Boot Dashboard
```
 - SpringBootApp[8080] - R.C Duplicate Config to run new instance with different port
 - SpringBootApp - R.C Open Config - Change Name:8082 with Arguments[--server.port=8082] Apply, close, Restart server
```

----

#### [List of key bindings](https://help.eclipse.org/latest/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Freference%2Fref-keybindings.htm)

**Extract Local Variable**:	Starts the Extract Variable refactoring dialog. Creates a new variable assigned to the expression currently selected and replaces the selection with a reference to the new variable. This refactoring is available on text selections that resolve to local variables. You can use Expand Selection from the Edit menu to get a valid selection range. `https://www.codejava.net/ides/eclipse/8-eclipse-shortcut-keys-for-code-refactoring`

```
EclipseMenu -> Refactor -> Extract local variable
Alt + Shift + L
```

Increase Eclipse toolbar icon size<br/>
Tweaking SWT's auto-scaling: VM argument in [`eclipse.ini`](https://www.eclipse.org/eclipse/news/4.6/platform.php#swt-autoscale-tweaks) `-Dswt.autoScale=false`

following added in the eclipse.ini file, making the icons normal:
```
-Dswt.enable.autoScale=true
-Dswt.autoScale=180
-Dswt.autoScale.method=nearest
```

---

#### Project Explorer [[Nested/Hierarchical view of projects and Packages](https://blogs.eclipse.org/post/wayne-beaton/nestedhierarchical-view-projects)

Hierarchical view of projects can be triggered from the Project Explorer view menu, under the Projects Presentation item.

![](https://www.eclipse.org/eclipse/news/4.5/M5/images/nested-projects-menu.png)

#### Eclipse Plugins

> S**onar Qube** <sup>[My Git Wiki](https://github.com/Yash-777/sonar-java/wiki)</sup>, making Code Analyzers - Quality software comes from quality code

> [**FindBugs**](https://marketplace.eclipse.org/content/findbugs-eclipse-plugin)

FindBugs (as a project) is dead, but development continues under a new name: SpotBugs.

[How to run Findbugs in eclipse?](https://www.vogella.com/tutorials/Findbugs/article.html#:~:text=3.3.-,Configure%20automatic%20FindBugs%20run,Select%20FindBugs%20Run%20automatically.): 
Configure automatic FindBugs run. You can configure that FindBugs should run automatically for a selected project. For this right-click on a project and select Properties from the popup menu. Select FindBugs Run automatically.

> [**SpotBugs**](https://marketplace.eclipse.org/content/spotbugs-eclipse-plugin)
SpotBugs is a program which uses static analysis to look for bugs in Java code. SpotBugs is open source (LGPL).

> [**PMD Automated Code Review**](https://eclipse-pmd.github.io/)

[PMD](https://pmd.github.io/latest/pmd_userdocs_tools.html) is a source code analyzer. It finds common programming flaws like unused variables, empty catch blocks, unnecessary object creation, and so forth. It supports Java, JavaScript, Salesforce.com Apex and Visualforce, PLSQL, Apache Velocity, XML, XSL.

Additionally it includes CPD, the copy-paste-detector. CPD finds duplicated code in Java, C, C++, C#, Groovy, PHP, Ruby, Fortran, JavaScript, PLSQL, Apache Velocity, Scala, Objective C, Matlab, Python, Go, Swift and Salesforce.com Apex and Visualforce.

Activate with [Java Rules](https://pmd.github.io/latest/pmd_rules_java.html) 

Use the property dialog of your project(s) to activate eclipse-pmd.

 * If you don't already have a PMD rule set then [create a new one](https://pmd.github.io/pmd-6.25.0/pmd_userdocs_making_rulesets.html).
 * Open the property dialog of your project.
 * Select the PMD property page.
 * Check the Enable PMD for this project checkbox.
 * Add one or more rule sets by clicking the Add... button.
 * Close the property dialog. Your project will now be analysed by PMD.
 * If you have another project where you want to activate eclipse-pmd, continue with step 2.



---

### _**`To pick the latest modified project name in eclipse, By eclipse server Runtime.`**_

_Note: Select project and press **`CTRL + SHIFT + R`** to open Resource and search for files._
*  `org.eclipse.wst.common.component` and then change the deploy name.
* `org.eclipse.wst.common.project.facet.core.xml` to change [`project facets`](https://stackoverflow.com/a/31374694/5081877).

In Eclipse follow the below specified details. We have to change the hidden [prefs](http://stackoverflow.com/a/2179961/5081877) of project.

> D:\Yashwanth\MyProject\.settings\org.eclipse.wst.common.component. <sup>eclipse [bug id 180741](https://bugs.eclipse.org/bugs/show_bug.cgi?id=180741), [stackoverflow](https://stackoverflow.com/a/55336591/5081877)</sup>

When you rename the web application form `MyOLDProject` to `MyProject`. You need to make changes as follows.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project-modules id="moduleCoreId" project-version="1.5.0">
    <wb-module deploy-name="MyOLDProject"> <!-- Dynamic Web Module 3.0 -->
        <wb-resource deploy-path="/" source-path="/WebContent" tag="defaultRootSource"/>
        <wb-resource deploy-path="/WEB-INF/classes" source-path="/src/main/java"/>
        <wb-resource deploy-path="/WEB-INF/classes" source-path="/src/main/resources"/>
        <wb-resource deploy-path="/WEB-INF/classes" source-path="/src/test/java"/>
        <property name="context-root" value="MyOLDProject"/>
        <property name="java-output-path" value="/MyProject/target/classes"/>
    </wb-module>
</project-modules>
```

Tomcat Server - Add or Remove Projects - MyProject(MyOLDProject). To Solve the above problem change in the above file.
![](https://i.stack.imgur.com/dESLv.png)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project-modules id="moduleCoreId" project-version="1.5.0">
    <wb-module deploy-name="MyProject"> <!-- Dynamic Web Module 2.3 -->
        <wb-resource deploy-path="/" source-path="/target/m2e-wtp/web-resources"/>
        <wb-resource deploy-path="/" source-path="/src/main/webapp" tag="defaultRootSource"/>
        <wb-resource deploy-path="/WEB-INF/classes" source-path="/src/main/java"/>
        <wb-resource deploy-path="/WEB-INF/classes" source-path="/src/main/resources"/>
        <wb-resource deploy-path="/WEB-INF/classes" source-path="/src/test/java"/>
        <property name="java-output-path" value="/MyProject/target/classes"/>
        <property name="context-root" value="MyProject"/>
    </wb-module>
</project-modules>
```

> D:\Yashwanth\MyProject\.settings\org.eclipse.wst.common.project.facet.core.xml
```xml
<?xml version="1.0" encoding="UTF-8"?>
<faceted-project>
  <runtime name="Apache Tomcat v7.0"/>
  <fixed facet="wst.jsdt.web"/>
  <installed facet="jst.web" version="2.3"/>
  <installed facet="wst.jsdt.web" version="1.0"/>
  <installed facet="java" version="1.8"/>
</faceted-project>
```

---

### _Change [Tomcat](https://tomcat.apache.org/index.html) Title_

_In order to changed the title that appears on the top of the Tomcat-console._

_Tomcat-[Installation ](https://www.apache.org/dist/tomcat/) [Path](http://mirror.fibergrid.in/apache/tomcat/)/bin/catalina.bat_
```bat
  :doStart « if "%TITLE%" == "" set TITLE=Chenge the title Tomcat
```

-----

### _Removing Startup WORK SPACE_

* **From File:** Go to specified location then Select and Remove work-spaces names which you what to delete.
``` 
 Eclipse-Installation Path\configuration\.settings\org.eclipse.ui.ide.prefs
  [MAX_RECENT_WORKSPACES=7
   RECENT_WORKSPACES=WORKSPACE1\nWORKSPACE2\nWORKSPACE3]
```	
* **Through IDE:**
```
   Windows → Preferences → General « Startup and Shutown « Workspaces
       → list of Recent WORK SPACE-Names are available, select one from it and click on [Remove] button.
```

-----

### _Eclipse Tomcat Server Creation Problem_

In Eclipse if you can't create another instance for Tomcat server of any version, then. 
 1. Close Eclipse.
 2. from this location {workspace-directory}/.metadata/.plugins/org.eclipse.core.runtime/.settings delete the following two files:
`org.eclipse.wst.server.core.prefs`
`org.eclipse.jst.server.tomcat.core.prefs`
 3. Restart Eclipse

-----

### _Select external Web Browser_

_Through IDE either you can select any of the listed browsers or you can create New by providing → Browser name and Installation location._
```
Location: Windows → Preferences → General → Web Browser « use external web browser
```

-----

### _Show Line Numbers_

1) From File: From this file org.eclipse.ui.editors.prefs change property values to true.
```
File Location → [work space\.metadata\.plugins\org.eclipse.core.runtime\.settings\org.eclipse.ui.editors.prefs]
& its Property values →

lineNumberRuler=true
showWhitespaceCharacters=true
```
2) Through IDE Window → Preferences → General « Editors « Text Editors [Check/UN check] Show line Numbers.
```
 CTRL + F10 then N - Show or Hide line Numbers
```

-----

### _Enable | Disable Spell Checker_

_Form this below location where you can enable or disable [spell checking](http://help.eclipse.org/luna/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Freference%2Fref-36.htm) by checkbox._

-----

### _Toggle Mark Occurrences_

_<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+O is to organize imports, & <kbd>Alt</kbd>+<kbd>Shift</kbd>+O is to Toggle Mark Occurances._

 - _ToolBar: You can simply use the "**Toggle Mark Occurrences**" icon on the tool bar or you can use keyboard short cut <kbd>alt</kbd>+<kbd>shift</kbd>+<kbd>O</kbd>.<br/><br/>_

![Tool Bar](http://i.stack.imgur.com/vY3bp.jpg)

 - _Preferences Window: **`Window > Preferences > Java > Editor > Mark Occurrences`**. Enable `"Mark occurrences of the selected element in the current file"` and click <kbd>Apply</kbd>.<br/><br/>_

![preferences window](http://i.stack.imgur.com/Ysfo3.png)

-----

#### Plugins

* **EGit - Git Integration**: 
```javascript
http://marketplace.eclipse.org/content/egit-git-integration-eclipse
```
	
* **Subclipse** support for Subversion: 
```javascript
http://marketplace.eclipse.org/content/subclipse
```

* **TestNG**
```javascript
http://marketplace.eclipse.org/content/testng-eclipse
```

* **Android Development Tools**
```javascript
http://marketplace.eclipse.org/content/android-development-tools-eclipse
``` 

-----

#### Runnable Jar file Specifications

After deleting files - Restart the Eclipse IDE to avail changes.

Launch Jar files « 
```
${WORKSPACE}/.metadata/.plugins/org.eclipse.debug.core/.launches/ Delete all the .class LAUNCH Files
```
If changes not happens means it picked form history files so delete all of them and restart the eclipse.
```
${WORKSPACE}/.metadata/.plugins/org.eclipse.jdt.core/
```

Export Destination «
```xml
<!-- ${WORKSPACE}/.metadata/.plugins/org.eclipse.jdt.ui/dialog_settings.xml -->

<section name="FatJarPackageWizard">
	<item value="${WORKSPACE}" key="FatJarPackageWizardPage.ANTSCRIPT_LOCATION"/>
	<!-- Launch Jar files Default Value -->
	<item value="ClassName - ProjectName" key="FatJarPackageWizardPage.LAUNCH_CONFIGURATION_SELECTION_NAME"/>
	<!-- Launch Jar files Default Value -->
	<item value="D:\Ruunable.jar" key="FatJarPackageWizardPage.DESTINATION_PATH_SELECTION"/>
	<item value="false" key="FatJarPackageWizardPage.ANTSCRIPT_SAVE"/>
	<item value="1" key="FatJarPackageWizardPage.LIBRARY_HANDLING"/>
	<list key="FatJarPackageWizardPage.DESTINATION_NAMES_ID">
		<item value="D:\Ruunable.jar"/>
		<item value="D:\Normal.jar"/>
	</list>
	<list key="FatJarPackageWizardPage.ANTSCRIPT_LOCATION_HISTORY">
		<item value="${WORKSPACE}.xml"/>
		<item value=".xml"/>
	</list>
</section>
```


-----

#### WorkSpace assigned Java versions list and its related jar files is maintained in `.install.xml` and `libraryInfos.xml` files.
>  ${WORKSPACE}\.metadata\.plugins\org.eclipse.jdt.launching/.
```xml
<!-- install.xml -->
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<dirs>
<entry loc="C:\Program Files\Java\jdk1.6.0_45" stamp="1486642691624"/>
<entry loc="C:\Program Files\Java\jre1.8.0_91" stamp="1484748800139"/>
</dirs>

<!-- libraryInfos.xml -->
<libraryInfos>
	<libraryInfo home="C:\Program Files\Java\jdk1.6.0_45" version="1.6.0_45">
		<bootpath>
		<entry path="C:\Program Files\Java\jdk1.6.0_45\jre\lib\resources.jar"/>
		<entry path="C:\Program Files\Java\jdk1.6.0_45\jre\lib\rt.jar"/>
		<entry path="C:\Program Files\Java\jdk1.6.0_45\jre\lib\sunrsasign.jar"/>
		<entry path="C:\Program Files\Java\jdk1.6.0_45\jre\lib\jsse.jar"/>
		<entry path="C:\Program Files\Java\jdk1.6.0_45\jre\lib\jce.jar"/>
		<entry path="C:\Program Files\Java\jdk1.6.0_45\jre\lib\charsets.jar"/>
		<entry path="C:\Program Files\Java\jdk1.6.0_45\jre\lib\modules\jdk.boot.jar"/>
		<entry path="C:\Program Files\Java\jdk1.6.0_45\jre\classes"/>
		</bootpath>
	<extensionDirs>
		<entry path="C:\Program Files\Java\jdk1.6.0_45\jre\lib\ext"/>
		<entry path="C:\WINDOWS\Sun\Java\lib\ext"/>
	</extensionDirs>
	<endorsedDirs>
		<entry path="C:\Program Files\Java\jdk1.6.0_45\jre\lib\endorsed"/>
	</endorsedDirs>
	</libraryInfo>
	<!-- Jre * version jars list -->
<libraryInfos>
```
