* http://plantuml.com

* http://plantuml.com/commons.html

* https://avono-support.atlassian.net/wiki/display/PUML/Confluence+PlantUML+Plugin

* https://testpypi.python.org/pypi/pyplantuml

* https://github.com/satishgoda/pyplantuml

## Installation on Windows

* http://plantuml.com/graphvizdot.html

Environment variable had to be wrapped in double quotes

    GRAPHVIZ_DOT "E:\Program Files (x86)\Graphviz2.38\bin\dot.exe"

Upon launching the About dialog in the plantuml GUI

    Loaded from jar:file:/E:/visualization/plantuml.8043.jar!/  
    The environment variable GRAPHVIZ_DOT has been set to E:\Program Files (x86)\Graphviz2.38\bin\dot.exe 
    Dot executable is E:\Program Files (x86)\Graphviz2.38\bin\dot.exe 
    Dot version: dot - graphviz version 2.38.0 (20140413.2041) 
    Installation seems OK. 
    
    File generation OK  
    Java(TM) SE Runtime Environment Java HotSpot(TM) 64-Bit Server VM 
    1.8.0_91-b15 
    Windows 8.1 
    Processors: 4

## Using PlantUML

Running the following command or clicking an icon will launch the GUI mode of PlantUML.

    java -jar plantuml.jar

Point to a directory that contains the PlantUML files that you want to be converted to images.

PlantUML will scan the specified directories and automatically generate images.

You can continue to edit the text files and watch in wonder as PlantUML updates the diagrams (after you save the text file!).

By adding the following command in vim, exiting insert mode is saving the buffer, thus updating the image
http://stackoverflow.com/questions/6991638/how-to-auto-save-a-file-every-1-second-in-vim

    autocmd CursorHold,CursorHoldI,InsertLeave * silent! wall

Even with a single file containing multiple blocks of plantuml diagram definitions, the runtime will generate multiple images!

Input file:

    sequence_ABC.txt

File content:

    @startuml
    title page 1
    hide footbox
    
    actor A
    actor B 
    
    participant C
    
    A -> B : Apple
    B -> C : Boy
    C --> A : Cat
    C --> B : Cat
    @enduml
    
    @startuml
    title page 2
    A -> C
    B -> C
    @enduml

Output files:

    sequence_ABC.png
    sequence_ABC_001.png