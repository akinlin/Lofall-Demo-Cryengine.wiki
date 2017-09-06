# Lofall Project Pipeline
The project pipeline is a system that outlines operations with the Cryengine in order to produce a game. The pipeline is a process that starts from asset and code creation through the QA and release process.  

**Pipeline Nodes**
* Development
* Design
* Source Control
* Builds
* QA
* Release

## Development  
Development for the Cryengine includes C++,C#,Lua,Python code. Source code files reside in the Code folder in the main root of the project folder. Development C++ and C# requires the use of Visual Studio.  

## Design  
Design is done using the tools Photoshop,Maya,3DS Max,MotionBlur,Flash and audio is done with WWise. All of these tools have plugins for Cryengine to export the file formats needed. Design files are exported to a .tiff file.  

## Source Control  
Source control is used to manage the resource files for project development. It manages file history and allows for concurrent development of resources. The Lofall Project Pipeline will use the Git source control hosted at Github (your soaking in it right now). Although Perforce has integrated support into all of these tools Git is easier and cheaper to set up for a small team.  

## Builds  
Builds are a system that generates executable files for testing and release. Jenkins? Will need to review what is needed and why.  

## QA  
QA is possibly the most important part of the pipeline process, unfortunately we will be sacrificing it easy in the Lofall Demo Pipeline due to any resources that can be tested, and lack of manpower. QA will be assumed by the team for the demo.  

## Release  
The release node is where final builds are produced for milestones. The Lofall Demo Project includes milestones that would need to have specific release builds delivered.