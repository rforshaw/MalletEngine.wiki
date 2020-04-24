# Overview

How the game-engine and game related logic is initialised upon start is dependent on the platform, a traditional desktop application (Windows, Linux, and Mac) only requires a _main()_, while Android expects an _Activity_ to be overridden.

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

To deal with the variance that can crop u between each platform game-logic is defined within a I

The Mallet Engine was designed to make the initialisation of the game-engine sub-systems a relatively painless experience for developers who are interested in developing their game with the default sub-systems, however, it was also designed to allow advanced developers who are unsatisfied with the defaults to use a custom implementation without getting in the way of game-logic.

Another important aspect was to ensure that game-engine initialisation did not mingle with game-logic initialisation. The Starter Interface along with Game Loader was devised to allow a developer to keep game-logic initialisation constant irrespective of platform and the sub-systems being used.

# Main

The Mallet Engine requires very little from main as a desktop application, it requires a Desktop Starter implementation to be constructed and then subsequently initialised. Calling init() should kick-off the engines game-loop and begin running the developers game-logic.

    package com.linxonline.mallet.main.desktop ;

    public final class DesktopTestMain
    {
    	public static void main( String _args[] )
    	{
    		final DesktopTestStarter starter = new DesktopTestStarter() ;
    		starter.init() ;
    	}
    }

# Desktop Starter

For most developers developing a desktop application using the Mallet Engine will require Desktop Starter to be implemented, Desktop Starter allows the developer to choose which sub-systems and what file-system they wish to use, for most developers this will be GLDefaultSystem, and DesktopFileSystem.

    package com.linxonline.mallet.main.desktop ;

    public class DesktopTestStarter extends DesktopStarter
    {
    	/**
    		Specify the backend systems to be used.
    		Use OpenGL & OpenAL - GLDefaultSystem.
    		Use the DesktopFileSystem for the file system.
    	*/
    	public DesktopTestStarter()
    	{
    		super( new GLDefaultSystem(), new DesktopFileSystem() ) ;
    	}

    	@Override
    	protected GameLoader getGameLoader()
    	{
    		return new GameTestLoader() ;
    	}
    }

# Game Loader

    package com.linxonline.mallet.game.test ;

    /**
    	Example on how to implement the Game Loader class.
    	Initialise your Game States and add them to the 
    	Game System passed in. Remember to tell the Game System
    	what is the default-state!
    */
    public final class GameTestLoader extends GameLoader
    {
    	public GameTestLoader() {}

    	@Override
    	public void loadGame( final GameSystem _system )
    	{
    		_system.addGameState( new GameState( "DEFAULT" )
    		{
    			public void initGame()			// Called when state is started
    			{
    				renderTextureExample() ;
    			}

    			/**
    				Add a texture and render directly to the renderer
    			**/
    			public void renderTextureExample()
    			{
                                ...
    			}
    		} ) ;

    		_system.setDefaultGameState( "DEFAULT" ) ;		// Define what Game State should be run first
    	}
    }