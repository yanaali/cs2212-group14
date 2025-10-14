Virtual Pet Adventure
Your Digital Companion

CS2212 – Software Tools & Systems Programming
Western University – Fall 2024
Team 14

Project Overview

Virtual Pet Adventure is an interactive desktop simulation game where users care for a virtual pet by managing its health, sleep, hunger, and happiness.
Inspired by classic Tamagotchi-style games, this project is built using Java Swing and follows object-oriented design principles.
Players can feed, play, exercise, and visit the vet with their pet—all while managing time and limited resources to keep their companion happy and healthy.

Technologies Used

Java 17 (or Java 21 if applicable)

Java Swing (Graphical User Interface)

Maven (Build Automation)

Git (Version Control)

How to Build and Run
1. Building the Project

Clone the repository:

git clone https://github.com/YOUR-GROUP-URL/group14.git


Navigate to the project directory:

cd group14


Build the project using Maven:

mvn clean package


This command compiles the code and packages it into an executable JAR file, located in the target/ directory (typically named group14-1.0-SNAPSHOT.jar).

Note: Include this JAR file in your submission under a folder named built/.

2. Running the Game

Run the game using either the JAR file or Maven.

Option A – Using the JAR file:

java -jar built/group14-1.0-SNAPSHOT.jar


Option B – Using Maven (exec:java):

mvn exec:java -Dexec.mainClass="com.group14.virtualpet.Main"


Ensure that your system has the required Java version (Java 17 or higher).

Documentation
Javadoc Output

Generate the Javadoc by running:

mvn javadoc:javadoc


The generated HTML documentation will be located in the target/site/apidocs/ directory.
Zip the contents of this directory (e.g., javadoc.zip) and include it in your submission under a folder named docs/.

Testing Documentation

Export the Testing Documentation from your team’s GitLab Wiki (Testing section → Export as PDF).
Save it as TestingDocumentation.pdf and include it in your submission.

Parental Controls

Default Password: admin

The parental control screen allows setting playtime limits and reviving pets.
Follow the in-game instructions on the Parental Controls screen for more information.

Pet Types
Pet Type	Description	Difficulty
RoboFriend	Forgiving and easy to care for	Easy
MechaMate	Balanced stats and energy	Medium
Tech Titan	Demands high attention and strategy	Hard

Each pet has unique hunger rates, energy needs, and mood sensitivities.

File Structure
group14/
│
├── src/                     # Source code (Java packages)
│   └── com/group14/...
│
├── target/                  # Maven build output (includes JAR and Javadoc)
├── built/                   # Contains the executable JAR file
├── docs/                    # Contains the zipped Javadoc output
├── TestingDocumentation.pdf # Exported PDF from GitLab Wiki
├── pom.xml                  # Maven build file
├── README.md                # This README file
└── .gitignore               # Git ignore rules

Submission Package Includes

Repository ZIP: Source code, resources, pom.xml, .gitignore, and README.md

Built Executable: JAR file in the built/ folder

Javadoc Output: Zipped Javadoc in the docs/ folder

Testing Documentation: PDF from GitLab Wiki

Additional Instructions: Build and run instructions (as above)

Development Team

Pragalvha Sharma

Aaliyan Muhammad

Athul Charanthara

Krish Narula

Manan Joshi

Version

v1.0.0 – Final Build for Submission
