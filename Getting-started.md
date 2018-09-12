This guide will help you set up your first file and get you introduced to some basic Game Engine API. This guide works best for developers intending to create test cases to test out portions of code that they have been working on. If you have not yet cloned the repository please see [Cloning the repository](https://github.com/TimpanogosTechGroup/GameEngine/wiki/Cloning-the-repository). That guide will get you set up so you can start adding your features to the game engine.

There is no entry point written in the Game Engine as it is just an Engine. There should be a definite line between the Game Engine Code and your own Game code. To get started you must write this entry point and pass the control off to the Game Engine. To do this create a new C++ class, both the header and source code files (.h and .cpp), in this example we will be calling it StartApp. In the header file, you must include the Application class in the Game Engine code and add the header guards.

`#include "Application.h"`

Then publicly extend your class with the Application class.
`class StartApp : public Application`

The Application class has four methods, three of which are virtual and must be defined by you.

`	void initialize();
	void run();
	void shutdown();`

The function is called to so you can initialize the Game Engine and any other subsystems, resources and such are needed for your game. The run() function is primarily to start the main loop inside the Game Engine, essentially starting of the rendering and updating the game. Finally, the shutdown method will be called once the game is finished, in this function you will be doing some basic cleanup, delete pointers and shut down the game engine.

The last piece we need is to define the entry point or main method. Inside the main method you will create an instance of the class you have just written up and call the `launch();` function. This will hand over the process off to the game engine which in turn will call the initialize, run and shutdown methods.

Your final code should resemble something like this SartApp.h file

> #ifndef START_APP_H
>#define START_APP_H
>
>#include "Application.h"
>class StartApp :
>	public Application
>{
public:
	StartApp();
	~StartApp();

	void run();
	void initialize();
	void shutdown();
};

#endif

And this StartApp.cpp file (I have included memory management code in here)