Welcome to the InMoov Project!

Get started by following the directions in the ReadMe. 
https://github.com/TheNergaL/inmoov-442/


To add a button to the plugin you will need to modify MVP/InMoovPlugin.cpp.
One way to create a button is to use the following format in the method initialize() 


`TB->addButton("MyButtonName")->sigClicked().connect(bind(&InMoovPlugin::MyFunctionName, this, myOffsetValue)); `

This will make a button appear in our plugin and set that button to activate your function when clicked. 

To manipulate the robot from clicking your button, the joint positions of the robot must be updated on each click.

One way to get and set these joint positions is to first access the bodyItems from the ItemTreeView.

`e.g. ItemList<BodyItem> bodyItems = ItemTreeView::mainInstance()->selectedItems<BodyItem>();`

Then iterate over the bodyItems and define a BodyPtr for each bodyItem.

`e.g. for(size_t i=0; i < bodyItems.size(); ++i){ BodyPtr body = bodyItems[i]->body(); }`

Then access the appropriate id for a particular link on the body by name. 

`e.g. int LLEG_HIP_Y = body->link("LLEG_HIP_Y")->jointId();`

Then use that id to specify which body joint to change the position of and change or read the position using the q() method of joints. 

`e.g. body->joint(LLEG_HIP_Y)->q() += dq;`

Note that joint names can be found by clicking on the robot's joints in the simulator, and that it may be useful to utilize a small offset value like 0.04 to move the joints. 

Finally, call notifyKinematicStateChange(true); on the particular body item that was just manipulated.
 
`e.g. bodyItems[i]->notifyKinematicStateChange(true);`

You can test your changes by copying InMoovPlugin.cpp to choreonoid/sample/MVP and following the Build and run Choreonoid instructions in the ReadMe.

For more advanced topics, please reference the official documentation for Choreonoid. 
http://www.choreonoid.org/en/manuals/latest/index.html

Happy Coding! 