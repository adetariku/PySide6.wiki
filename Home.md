Welcome to the PySide6 wiki!
Example of creating a resource file and accessing with alias
1. Create A Resource File. You can create an XML file as shown below. Then save it with *.qrc name (test.qrc for example)
 ========================================
   <!DOCTYPE RCC><RCC version="1.0">
   <qresource prefix="/myResources">
   <file alias="Sunrise.png">images/state_sunrise.png</file>
   <file alias="Sunset.png">images/state_sunset.png</file>
   <file alias="Cheeryflower.png">images/state_cherryflower.png</file>
   </qresource>
   </RCC>
=========================================
Where images/state_*.png refer to the relative paths to images you want to convert to resources file.
And file alias used for calling the resources instead of the actual image's name.

2. convert the resource file to a python module. On the command-line type 
   <pyrcc5 test.qrc -o resources.py>

3. Access Resources( 2nd image resource, for example)
    :/myResources/Sunset.png 

4. References
    https://doc.qt.io/qt-5/resources.html
