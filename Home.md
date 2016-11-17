Welcome to the twoTabViews wiki which is destinated to developers!

Procedure to create a TabView: 

1) create a new project with a storyboard: three scenes are created
* Application scene
* Window Controller Scene
* View Controller Scene

The View Controller Scene contains:
* View Controller
* View
* FirstResponder

2) from the object library, add required control elements (for example a custom box) to the view, among them a container view which defines a region of a view controller that can include a child view controller. In the third view controller scene appears the container view and an embed segue to the View Controller. An additional View Controller Scene is shown in the object lists with a View Controller, a View and a First Responder. 

3) set the autolayout constraints and run the project. The new View Controller is unreachable because it has no entry points. We will use a custom View Controller and can delete the present auto-generated one.

4) select a Tab View Controller in the object library and drag it on the canvas. A Tab View Controller Scene with two View Controller Scenes is shown in the main.storyboard object list.

5) The Tab View Controller is also unreachable. We connect it to the container view using an embed segue: control-drag from the container view to the Tab View Controller. Select embed from the menu that pops up.

6) Now we arrange (alignment) the different views on the canvas and change the names of the two tabs and of the window. If we run the project, the window is displayed as expected and we can switch the content views with the tabs. Because the two views are empty, we don't see any difference.

7) If we add content to both views, for example a label with different text, the tab switching becomes noticeable when we run the project.

8) To manipulate the content of both views, we must create a new View Controller Class for each view. We go to File/New/File..., choose the OS X/Source/CocoaClass with the subclass NSViewController and click Next. We choose an intelligent name for the classes (for example NameController, where Name is the tab name), make sure that " ... create XIB ..." is not selected, click Next and save the class files.

9) We return to the main.storyboard, select the new views (one after another), click the blue circles at the view bar and change the class to the correct name in the Identity Inspector on the right.

10) To check the correct working of the new Controller Swift Classes, we add a button in both views, create related outlets in both classes to change the content. Run the project, it works as designed, except the layout adaptation fails when we resize the window. 

11) To set the correct auto-layout constraints for the new elements, we use the "Resolve Auto Layout" Button in the bottom bar of the main.storyboard and click the menu "Reset to suggested constraints". Existing constraints can be cleared in the same popup menu. Now the project works as expected, including the layout.

Note: To use the main.storyboard in another project, copy the file to the new project and check that it is listed in the Xcode "Build Phases - Copy Bundle Resources" section. You must then change the text of some menus which are showing the name of the original project. In the present case it's recommended to start with a completely new project and to repeat the above 11 steps.