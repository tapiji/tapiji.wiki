#summary A quick guide to getting started with TapiJI Tools.
#labels Featured,Phase-Deploy

<wiki:toc max_depth="3" />

= Installation =
This guide outlines the basic steps that are necessary for installing TapiJI on your local Eclipse installation.

== Prerequisites ==

The TapiJI tools plug-in contributes to the Eclipse IDE for Java developers and requires at least:
 * An *Eclipse* installation in version *3.6 or higher*
 * The Eclipse [http://www.eclipse.org/jdt/ Java development tools] (JDT)
 

= Getting Started =

The TapiJI Tools directly integrate into the Eclipse IDE for Java developers for making Internationalization easier to handle and to increase the quality of the resulting product. On the one hand, Internationalization represents a powerful concept for building multilingual applications in a very effective way. But, in practice these advantages are often lost based on the fact that: 
 # Internationalization introduces additional complexity into the initial development cycle 
 # Internationalized products are hard to keep up-to-date 

Typical faults, for example, are hard coding of constant string literals, the reuse of externalized strings within different contexts and incomplete internationalized program sections. For solving these problems, TapiJI contributes the following categories of general as well as context-sensitive helps:
 * On-the-fly coding assistance
  * Auto-completion of Resource-Bundle identifiers and keys
  * In-code inspection of resource translations
  * Reporting of broken Internationalizations
  * Rich Quick-fix assistance for removing the reported problems
 * Resource-Bundle view
 * Resource-Bundle editor
 * Wizard for creating a new Resource-Bundle

In this document, we want to provide an overview of our Tooling on the hand of a small example program. The following sections guide you step by step to a fully internationalized demo application. For keeping the example simple, we will start with an application that prints multiple lines of text to standard output.

== Create a new project ==

Let us start with creating a new Java Project, named *InfoTool*. Therefore, we invoke the *New Java Project* wizard (*File* > *New* > *Java Project*), fill the _project name_ property with *InfoTool* and continue by clicking the *Finish* Button. This step is illustrated within the following Screenshot.

http://web.student.tuwien.ac.at/~e0525939/TapiJI/images/NewProjectWizard.png

The previously described actions result in an empty Java Project. Our demo program is small enough to be implemented within a single class.  Therefore, our next step is to create a new Java Class named `InfoTool` by invoking the *New Class wizard* (*File* > *New* > *Class*) and selecting the main generation option. This step is demonstrated within the following Sceenshot.

http://web.student.tuwien.ac.at/~e0525939/TapiJI/images/NewClassWizard.png

This step results in an empty Class `InfoTool` that is placed within the project’s default package. Now, we are finished with preparing a project for our demo application.

== Create a Resource Bundle ==
Java already provides a rich set of Internationalization mechanisms. The goal of the *InfoTool* program is to print multiple information strings to standard output. Therefore, it is necessary to export all static string literals into a Resource-Bundle that can be easily translated by professional translators. Based on their, Resource-Bundles are distributed across multiple property files and each property file contains the translations for a specific country.

The Java development tools (JDT) doesn’t provide mechanisms for creation and editing of Resource-Bundles. The traditional way of editing them in Eclipse is the use of the Property-File editor. This editor is not really optimal since its primary job is to edit configuration properties. It therefore is not aware of multi-lingual aspects of Resource-Bundles and doesn’t consider aspects like handling of none-ASCII characters, different text-directionalities, the translation of long text-fragments as well as simultaneous loading of all property files of a Resource-Bundle.

TapiJI makes this step easier, by contributing a Resource-Bundle wizard as well as a separate Resource-Bundle editor to the Eclipse IDE. Let us demonstrate their functionality on the hand of our demo application. *InfoTool* prints two string to standard output. The first line is the Info header that contains the text '`InfoTool – Our demo application`'. This string will be managed within a Resource-Bundle named `messages`.

Creating the necessary Resource-Bundle is accomplished in the following steps:
 # Execute the new element wizard (*New* > *Other*), select the Resource-Bundle node (*ResourceBundle* > *ResourceBundle*) and click onto the *Next* button. 
   http://web.student.tuwien.ac.at/~e0525939/TapiJI/images/NewWizard.png
 # Specify the target folder `\InfoTool\src` for generating the Resource-Bundle into the project’s default package.
 # Change the *basename* property from `ApplicationResources` to `messages`
 # Specify the target Locales `[Default]`, `German` and `English` by selecting the appropriate Locale in the Locales dropdown and clicking the *Add* button.
 # Click onto the *Finish* button for generating the Resource-Bundle

After clicking the Finish button, the corresponding property files are generated and opened within the TapiJI provided Resource-Bundle editor. This editor allows you to:
 * *C* reate / *R* ead / *U* pdate / *D* elete resources
 * Copy / Paste resources
 * Rename resource keys
 * Comment / Uncomment translations
 * Detect incompletely translated resources

The following Illustration gives an overview of the different editor sections:

http://web.student.tuwien.ac.at/~e0525939/TapiJI/images/ResourceBundleEditor_introduced.png

For continuing our demo application, we add the Info header text into the newly generated Resource-Bundle. Therefore, we need to specify the key ‘info.text’ within the *key edit field* and click the *Add* button. Next, select the generated resource within the resource keys tree and specify the appropriate resource translations:
 * Default: '`InfoTool – Our demo app`'
 * German: '`InfoTool – Unsere Demo Anwendung`'
 * English: '`InfoTool – Our demo application`'

The result of this step is illustrated within the following Screenshot: 

http://web.student.tuwien.ac.at/~e0525939/TapiJI/images/ResourceBundleEditor_withInfoText.png

== Creating an internationalized program ==
In this section, we want to give an overview of the utilities that are provided by the Tools plug-in. The functionality of the *InfoTool* application covers the output of two strings to the console:
 * `InfoTool – Our demo application`
 * `This program is used to illustrate the functionality of the TapiJI Tools plug-in`

The first of these both strings is already part of our Resource-Bundle '`msg`’ and is available under the key ‘`info.text`’. For getting an overview of the Resource-Bundle content you can use the TapiJI provided Resource-Bundle view.

=== Resource-Bundle view ===
Let us take a look at the Resource-Bundle view (*Window* > *Show View* > *Other* > *Internationalization* > *Resource-Bundle*). After opening the view, it docks onto the bottom section of the Eclipse IDE and contains empty sections for _filtering_ and _browsing_ of resources. To open the Resource-Bundle ‘`msg`’, we need to click the action ‘Resource-Bundle …’ within the view’s pull-down menu (see the following screenshot).

http://web.student.tuwien.ac.at/~e0525939/TapiJI/images/ResourceBundleSelector.png

After opening the ‘`msg`’ Resource-Bundle, previously inserted resource ‘info.text’ appears within the views content section.

http://web.student.tuwien.ac.at/~e0525939/TapiJI/images/ResourceBundleViewWithOpenRB.png

This view offers a lightweight tool for resource management and provides similar functionality like the Resource-Bundle editor. (see section [TapiJITools#Create_a_Resource_Bundle Create a Resource Bundle]). It is displayed within a small section of the IDE, can be placed on any dockable window location and can be hidden if it is not needed any more. The  overall functionality of the Resource-Bundle view covers:
 * *C* reate / *R* ead / *U* pdate / *D* elete Resource-Bundle entries
 * Re-organizing Resource subtrees (via Drag&Drop)
 * Mouse Drop support for creating new Resource-Bundle entires
 * Mouse Drag support for exporting Resource-Bundle keys
 * Filtering Resource-Bundle entries:
  * Fuzzy matching based on the _Levenshtein distance_
  * Exact matching
  * Result highlighting
 * Sorting
 * Highlighting of incomplete translations
 * In-place resource editing 

=== Coding assistance ===
The primary vision and motivation behind TapiJI is to assist developers directly during the initial development phase to perform high quality Internationalization work. For this reason the Tools plug-in directly integrates into the Eclipse integrated Java editor as well as the WTP provided JSF/XHTML editor. In the near future it is planned to provide an open concept based on extension points for allowing third parties to extend support to other editors too. 

Next, we want to continue in our example by printing the Resource-Bundle entry ‘`info.text`’ onto standard output. Therefore, we need to open the previously generated Class ‘`InfoText`’ within the Java editor, type the string ‘`sysout`’ into the main function and call the auto-completion (Strg + Space). In the subsequently opening completion proposal, we select the option _‘sysout – print to standard out’_ and press enter. This action results in the method call `System.out.println ()`. For printing the header text, place the cursor to the position of the first argument of the `println` method and again invoke the auto-completion function (Strg + Space). This time, we select the completion proposal _‘Insert reference to a localized string literal’_. The following screenshot shows the subsequently opening Resource selection dialog. 

http://web.student.tuwien.ac.at/~e0525939/TapiJI/images/ResourceSelectionDialog.png

The Resource selection dialog allows you to select the resource that should be referenced. For this reason we select the Resource-Bundle ‘`msg`’, select the key ‘`info.text`’ and continue by clicking the OK button. This action results in a culture neutral reference to a translatable, culture-sensitive string literal (see the following source code listing). 

{{{
import java.util.ResourceBundle;
public class Main {

	static ResourceBundle msgref = ResourceBundle.getBundle("msg");

	public static void main(String args[]) {
		System.out.println(msgref.getString("info.text"));
	}
	
}
}}}

According to your system Locale settings, execution of the *InfoTool* class will result in the output ‘`InfoTool – Our demo app`’, ‘`InfoTool – Unsere Demo Anwendung`’ or ‘`InfoTool – Our demo application`’.

Now, let us print the second string ‘`This program is used to illustrate the functionality of the TapiJI Tools plug-in`’ to standard output:
 # Specify again the method invocation `System.out.println()`
 # Place the cursor at the position of the `println` method's first argument
 # Select the option _'Create a new localized string literal'_
   http://web.student.tuwien.ac.at/~e0525939/TapiJI/images/CreateNewStringLiteral.png
 # In the subsequently opening editor, we specify
  # *Key*: `info.body`
  # *Resource-Bundle*: `msg`
  # *Text*: '`This program is used to illustrate the functionality of the TapiJI Tools plug-in`' 
  # *Language (Country)*: `[default]`
 # Click the OK button

http://web.student.tuwien.ac.at/~e0525939/TapiJI/images/CreateResourceDialog.png

This dialog performs two actions. First it exports a new string literal into the Resource-Bundle '`msg`' and associates it with the key '`info.body'`. In a second step a reference to this resource is inserted into the source code. The result of this step is illustrated within the following source code listing:

{{{
import java.util.ResourceBundle;
public class Main {

	static ResourceBundle msgref = ResourceBundle.getBundle("msg");

	public static void main(String args[]) {
		System.out.println(msgref.getString("info.text"));
		System.out.println(msgref.getString("info.body"));
	}
	
}
}}}

Great, it is done! Our minimal example ends on this point. It has shown ownly a small subset of the features of the TapiJI Tools. For completeness, we want to provide an extended feature overview in the following sections.

= Feature overview =
This section provides a short outline of the features that are provided by the Tools plug-in.

== Auto-Completion ==
TapiJI's auto-completion assistance integrates into the Eclipse Java editor as well as the WTP provided JSF/XHTML editor. For both editors the following set of context-sensitive smart helps is implemented:
 * Select Resource-Bundle ids / keys
   http://web.student.tuwien.ac.at/~e0525939/TapiJI/images/AutoCompleteRBKey.png

 * Export constant string literals
   http://web.student.tuwien.ac.at/~e0525939/TapiJI/images/ExportConstantString.png

 * Create new Resource-Bundle entries
   http://web.student.tuwien.ac.at/~e0525939/TapiJI/images/NewResource.png

 * Insert Resource-Bundle reference
   http://web.student.tuwien.ac.at/~e0525939/TapiJI/images/NewReference.png

== Error Reporting ==
Internationalization problems are hard to detect during testing. Based on this reason such faults are found very late and are expensive to correct. To address this problem, the Tools plug-in marks Internationalization problems directly within source code and report them as _Warnings_ to the Eclipse problems view.

The tools plug-in reports the following set of Internationalization errors:
 * Hard-coded constant string literals
   http://web.student.tuwien.ac.at/~e0525939/TapiJI/images/HardCodedLiteral.png

 * Broken Resource-Bundle references
   http://web.student.tuwien.ac.at/~e0525939/TapiJI/images/BrokenReferenceRB.png

 * Broken references to Resource-Bundle entries
   http://web.student.tuwien.ac.at/~e0525939/TapiJI/images/BrokenReference.png

== Quick Fixes ==
In addition to reporting of Internationalization problems, the TapiJI Tools provide a rich set of quick fixes for solving all types of previously specified Internationalization errors.