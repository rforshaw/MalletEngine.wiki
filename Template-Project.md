# Overview

How the game-engine is initialised upon start is dependent on the platform, a traditional desktop application (Windows, Linux, and Mac) only requires a _main()_, while Android expects an _Activity_ to be overridden.

    public class Main
    {
	    public static void main( String _args[] )
	    {
		    final DesktopStarter starter = new DesktopStarter( new TemplateLoader() ) ;
		    starter.run() ;
	    }
    }

The _DesktopStarter_ initialises the core-systems of the Mallet Engine, it decides how, and what systems will be used, for example whether the engine will use OpenGL, or Vulkan for its rendering system. The _TemplateLoader_ is an implementation of _IGameLoader_ it defines the game-logic, while the starter may change between different platforms, the loader should not.

At the moment the Template Project provides an Android Activity but there is no build-system in place. The build-system only support desktop at this moment in time.

    public class TemplateLoader implements IGameLoader
    {
	    public TemplateLoader() {}

	    @Override
	    public void loadGame( final IGameSystem _system )
	    {
		    _system.addGameState( new GameState( "DEFAULT" )
		    {
			    public void initGame()
			    {
				// Start Here
			    }
		    } ) ;

		    _system.setDefaultGameState( "DEFAULT" ) ;		// Define what Game State should be run first
	    }

	    @Override
	    public GameSettings getGameSettings()
	    {
		    return new GameSettings( "Mallet Engine - Template" ) ;
	    }
    }

The Mallet Engine builds upon the concept of game-states each state deals with a particular aspect. Only one game-state is allowed to run at a time and a game-state can transition to another state when it is needed. The majority of games are not expected to have a lot of states, and there is a chance your game may only have one.

The _GameState_ is considered very important, it is where you define your game and how everything is intended to work. A GameState can be set into two modes:

    1. Game Mode - continuously updates the game at the specified timestep and framerate.
    2. Application Mode - only updates when the user is interacting with it.

