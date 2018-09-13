This guide will help you set up your first file and get you introduced to some basic Game Engine API. This guide works best for developers intending to create test cases to test out portions of code that they have been working on. If you have not yet cloned the repository please see [Cloning the repository](https://github.com/TimpanogosTechGroup/GameEngine/wiki/Cloning-the-repository). That guide will get you set up so you can start adding your features to the game engine.

There is no entry point written in the Game Engine as it is just an Engine. There should be a definite line between the Game Engine Code and your own Game code. To get started you must write this entry point and pass the control off to the Game Engine. To do this create a new C++ class, both the header and source code files (.h and .cpp), in this example we will be calling it StartApp. In the header file, you must include the Application class in the Game Engine code and add the header guards.

`#include "Application.h"`

Then publicly extend your class with the Application class.
`class StartApp : public Application`

The Application class has four methods, three of which are virtual and must be defined by you.

```	
        void initialize();
	void run();
	void shutdown();
```

The function is called to so you can initialize the Game Engine and any other subsystems, resources and such are needed for your game. The run() function is primarily to start the main loop inside the Game Engine, essentially starting of the rendering and updating the game. Finally, the shutdown method will be called once the game is finished, in this function you will be doing some basic cleanup, delete pointers and shut down the game engine.

The last piece we need is to define the entry point or main method. Inside the main method you will create an instance of the class you have just written up and call the `launch();` function. This will hand over the process off to the game engine which in turn will call the initialize, run and shutdown methods.

Your final code should resemble something like this SartApp.h file

```
#ifndef START_APP_H
#define START_APP_H

#include "Application.h"
class StartApp :
	public Application
{
public:
	StartApp();
	~StartApp();

	void run();
	void initialize();
	void shutdown();
};

#endif
```

And this StartApp.cpp file (I have included memory management code in here)

```
#include "StartApp.h"
#include "World.h"
#include "Logger.h"

// Memory detection
#ifdef _MSC_VER
#define _CRTDBG_MAP_ALLOC
#include <crtdbg.h>
#define VS_MEM_CHECK _CrtSetDbgFlag(_CRTDBG_ALLOC_MEM_DF | _CRTDBG_LEAK_CHECK_DF)
#endif

/*
	This constructor is for your own personal use

	WARNING WARNING WARNING WARNING
	Do not initialize subsystems here
	
*/
StartApp::StartApp()
{
}

/*
	Basic cleanup here, just make sure you don't have any memory leaks
	We can't do everything for you ;)
	That being said we do most of the heavy lifting for you.
*/
StartApp::~StartApp()
{
}

/*
	This function is designed to start up and initialize evrything
	There is a very specific order that the subsystems must be initialized in
	This function is designed to reduce the errors and manage the most important initialization for you

	First initialize the Game Engine and all the subsystems you will need

	Second initialize any other subsystems that are not initialized by the game engine
		These are game specific subsystems

	Third initialize the world and GUI manager etc. You can also load some resources, basic ones just for the gui

	Forth add GUI elemnts and load some resources. You can seperate the loading of resources
		You can either do it all here, and if you have done the Game Engine initialization properly
		You will have a loading screen, or you can create your own costum screen and load somewhere else
		Must load all essential resources here

	Fifth register proccess that need to take place, eg. final resource laoding
*/
void StartApp::initialize() {
	GameEngine::getInstance().initialize(GameEngine::GAME_ENGINE_ALL_SUBSYSTEMS);

	World* world = new World(); // Create a new world instance
	world->initialize(); // Initialize the world
	world->setActiveCamera(new Camera()); // Set the active camera, TODO create more controls to change camera etc.
	world->setCubeMap(AssetManager::LoadCubeMap("Texture\\cubemap\\morning")); // Load cube map and such into engine and set World's cubemap
	GameEngine::getInstance().setWorld(world); // Set the current world in Game Engine, will recieve updates, events, rendering calls etc.
	AssetManager::LoadModelFull("Caltrop"); // Load model into world
	world->addEntityToWorld(new RandomEntity("Caltrop")); // Add entity with model

	//Logger::Log<StartApp>(DEBUG, "Hello");
}

/*
	This passes the proccess to the Game Engine to run the main loop, it is called after the initialization
	Or you can direcrtly call all the rendering calls in the World and in the Renderer
	Have fun with that one hahahaha
*/
void StartApp::run() {
	GameEngine::getInstance().run();
}

void StartApp::shutdown() {
	GameEngine::getInstance().shudown();
	GameEngine::destroy();
}

/*
	This is the start up template script, this just creates a new StartApp instance
	And then hands over the proccess to the application.
	This function will then handle background proccess, and calls a few callback functions
	These call back functions can be used to start up the game engine and set up your game
*/
int main(int argc, char** argv) {

	VS_MEM_CHECK;
	
	StartApp app;
	app.launch();

	return 0;
}
```