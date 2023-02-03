# How to set up the development environment for LABSim. 

Download and install the latest version of OpenJDK from https://adoptium.net/temurin/releases/?version=19 More detailed installation instructions are available at https://adoptium.net/docs/ . Make sure that the Java compiler is working and can be found on the system PATH. This can be verified by opening the command prompt (cmd in Windows search bar) and typing java -version and javac -version. Output should look like this: If not, restart the computer and try again. If still not found, go to System Properties and ensure that folder with Java is on the Path.

Download and install an integrated development environment of choice, e.g. IntelliJ https://www.jetbrains.com/idea/ 
Download and install GitHub Desktop from https://desktop.github.com/ or other preferred software for GitHub (optional). 
Make sure that you are signed in into your GitHub account in GitHub Desktop (username and password based authentication is no longer allowed) and can access the remote repositories. 
Clone the model from https://github.com/jasmineRepo/LABSim/. Select a specific branch which matches the country you are interested in. Clone the repository in GitHub Desktop, and then click the “Current branch” button and select correct branch.

Cloning the repository should create a new folder with labsim. This can be adjusted in the pop-up window that appears when cloning a repository.
Open intellij, go into File -> New -> Project from existing sources -> Choose the location of the labsim folder cloned from GitHub in the previous step -> Select Maven project if asked about the type of the project. 
If there are any errors and files underlined in red, right click on the name of the project and choose Maven -> reload project. It might take a few minutes for everything to update. 
To run LABSim, find a LABSimStart.java class:

In the top menu select Run -> Edit configurations. Verify that LABSimStart is listed as the main class.

You should be able to find a “Run LABSim Start” option in the Run menu now. Select it and the launcher window of LABSim should appear. The database will need to be rebuilt first, so select the fourth option, close UKMOD when it opens, then select UK from the list and 2011 as the start year, specify which policies should be used by filling in “Policy System Year” and “Policy Start Year” columns, then click “Build new Policy Schedule”. This will likely take a few minutes. The main window of LABSim should appear afterwards branch.

You can now run the model and edit associated code to make changes to the model structure. 