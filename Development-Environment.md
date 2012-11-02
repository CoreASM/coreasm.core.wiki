## Code Conventions

### CheckStyle

We are following a modified version of Sun Java coding conventions. If you are contributing to the CoreASM, it is recommended that you install the [CheckStyle](http://checkstyle.sourceforge.net) plugin in your Eclipse environment and use it as a guidance to cleanup your code before submitting it to the repository. You can install CheckStyle using their update site: (http://eclipse-cs.sf.net/update)

We have created a CheckStyle configuration for CoreASM based on its default "Sun Checks (Eclipse)" configuration with some modification. The configuration file is 'checkstyle-coreasm.config.xml' and is located in the 'org.coreasm.parent' project. In order to import this configuration, follow these steps:

1. Open the Eclipse preferences window and then open CheckStyle preferences panel.
1. In the CheckStyle configuration panel, press the 'New...' button.
1. In the new window, change the type of the configuration to 'External Configuration File'.
1. Set the location of the file to that of the 'checkstyle-coreasm.config.xml' file, give the configuration the name 'CoreASM', and Press 'OK'.
1. Make the new configuration the default one by pressing the 'Set as Default' button.
1. Make sure that you _enable_ CheckStyle for your project. This can be done from the project properties.

### FindBugs

If you are contributing to the CoreASM, it is also recommended that you install the [FindBugs](http://findbugs.sourceforge.net) Eclipse plugin and check your code for potential bugs before submitting it to the CoreASM repository.

You can install the FindBugs Eclipse plugin from their update site: [http://findbugs.cs.umd.edu/eclipse]
