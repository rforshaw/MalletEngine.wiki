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

_Note:_ At the moment the Template Project provides an Android _Activity_ but there is no build-system in place. The build-system only supports desktop at this moment.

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

Game-states are intended to be used to define clear separations. This may be the case of having a Server and Client state, or an Error reporting state.

The _Game State_ is considered very important, it is where you define your game and how everything is intended to work. A GameState can be set into two modes:

    1. Game Mode - continuously updates the game at the specified timestep and framerate.
    2. Application Mode - only updates when the user is interacting with it.

_Game State_ will run in _Game Mode_ by default.

The timestep is set to 15Hz and the framerate 60Hz. This can be changed with _setTimeStep(int)_ and _setFrameRate(int)_ but the defaults should be fine for the majority of use cases.

_initGame()_ is where you initialise your entities for a game.

    _system.addGameState( new GameState( "DEFAULT" )
    {
        public void initGame()
        {
            final Entity entity = new Entity( 1, Entity.AllowEvents.NO ) ;
            final RenderComponent render = new RenderComponent( entity ) ;
            addEntity( entity ) ;
        }
    } ) ;

_GameSettings_ is used to define the absolute bare minimum required to initialise the system. It defines the applications name, where the engine should look for the configuration file ('base/config.cfg') and the default windows and render viewport dimensions. You can pass all of these parameters into the constructor, but you'll most likely only change the application name. 