# UI Framework / UIElement

The Mallet Engine provides a UI framework loosely based on Qt, it has a focus on dynamic layouts, allowing the game-developers to concentrate on the visual aspect.

The core of the UI framework is the _UIElement_ which provides access to user-input, and a draw delegate. The _UIElement_ does not do any rendering, you are expected to add _GUIComponents_.

Similar to Qt, _signal and slots_ play a heavy role, if you look at _UIElement_ any action that results in a change of state provides a _signal_, you can connect a _slot_ to a _signal_, this _slot_ will be called if the element receives the appropriate action.

    final UIElement element = new UIElement() ;
    UIElement.connect( element, element.positionChanged(), ( final UIElement _element ) ->
    {
        final Vector3 position = _element.getPosition() ;
        System.out.println( "Position changed: " + position ) ;
    } ) ;

_UIElement_ is typically extended to provide additional logic, for example _UILayout_ or to introduce new signals for a specialist use case (_UIButton_).

Setting the dimensions of a UIElement is not done in pixels, due to a pixel being a different size depending on the monitor, it is not a practical unit.

By default the Mallet Engine uses metric (centimetres) when setting dimensions. This can be changed to imperial (inches) within the config.

The engine will calculate the dpcm or dpi automatically based on the primary monitor, or you can override by calling _UIRatio.setGlobalRatio()_. If the user shifts to a different sized monitor the engine will not readjust.

## UILayout

_UILayout_ extends _UIElement_ and is probably the second most important class to to the UI framework.

It supports the concept of child elements, it manages each child's position, their area, and what input events they receive.

A _UILayout_ can be put into different _modes_ which is used to determine how its children are layed out within the space a _UILayout_ is given.

    1) VERTICAL, all elements are given an equal proportion of the height, and consume all of the width. Elements that have a minimum requirement are given that area first, then the rest is distributed. If an element is given more than their maximum, then the difference is distributed to the other elements.
    2) HORIZONTAL, all elements are given an equal proportion of the width, and consume all of the height. Elements that have a minimum requirement are given that area first, then the rest is distributed. If an element is given more than their maximum, then the difference is distributed to the other elements.
    3) GRID, using the elements minimum or maximum length fill out the area of the layout from left to right.
    4) FORM, not yet implemented.

Note: A _UILayout_ can be a child of another _UILayout_.

Note: If you want the child elements to go beyond the area provided by the layout, you might want to looks at _UIList_.

    final UILayout layout = new UILayout( ILayout.Type.VERTICAL ) ;

### Window Layout

For a _UILayout_ to organise its children it needs to have an area, by default it has an area of 0, unless specified by the developer. For the majority of uses cases the developer will want a _UILayout_ that sizes itself to the dimensions of the game window.

    final UILayout windowLayout = UIFactory.constructWindowLayout( ILayout.Type.VERTICAL ) ;

The above call creates a layout that will update its dimensions as the game window is changed.

## UIList

_UIList_ extends _UILayout_ it allows child elements to go beyond the scope of the list's view port. 

    1) VERTICAL, display the elements from top to bottom, can consume all the width, element will be given requested height if set, if element does not have a height greater than 0, then minimum height is used, if minimum is not set, then maximum height is used, if the element does not specify then the lists default item size is used.
    2) HORIZONTAL, display the elements from left to right, can consume all the height, element will be given requested width if set, if element does not have a width greater than 0, then minimum width is used, if minimum is not set, then maximum width is used, if the element does not specify then the lists default item size is used.
    3) GRID, *to add*
    4) FORM, not yet implemented.

Note: _GUIScrollbar_ can be added to a _UIList_ to visualise the _x_ and _y_ scrollbars.

# Meta

The UI framework provides a variety of ways to construct UIElements, the most important form is _Meta_ objects. A _Meta_ object contains all the base state that is required to construct that _UIElement_. Classes that extend _UIElement_ are expected to also extend _UIElement.Meta_.

    final UIElement.Meta meta = new UIElement.Meta() ;
    final UIElement element = UIGenerator.<UIElement>create( meta ) ;

    final UILayout.Meta meta = new UILayout.Meta() ;
    final UILayout layout = UIGenerator.<UILayout>create( meta ) ;

Meta objects are designed to be written out to file - the Mallet Engine currently supports _.jui_ - which can be read in and the meta objects recreated. Meta objects are a great intermediary layer.

# Components

A _UIElement_ can have custom logic attached to it - similar to _Entity_ - using _UIElement.Component_, the parent is passed to the component and you can attach slots to the signals.

If you wish to add visual elements extend _GUIComponent_ or one of the specialist components such as _GUIDraw_.

    final UIButton.Meta meta = new UIButton.Meta() ;
    final GUIPanelEdge.Meta edge = meta.addComponent( new GUIPanelEdge.Meta() ) ;
			
Components also support Meta objects, you can add these meta objects to the element meta and they will be created at the same time as the UI element.

As with _UIElement_, you should also extend _Component.Meta_ when extending _Component_.

# Entity / UIComponent

By default a _UIElement_ does not have all the information it needs to receive user-input, or display content to the screen, this needs to be provided to it. It is expected that the elements will be added to a _UIComponent_ which is given to an Entity. The _UIComponent_ will acquire the needed resources on behalf of the elements.

    // Create our entity that will store our UI.
    final Entity entity = new Entity( 1 ) ;
    final UIComponent ui = new UIComponent( entity ) ;

    // Create a button meta object
    // and add a graphical component.
    final UIButton.Meta buttonMeta = new UIButton.Meta() ;
    {
        final GUIPanelEdge.Meta edge = meta.addComponent( new GUIPanelEdge.Meta() ) ;
        // ... edge settings ...
    }

    final UILayout windowLayout = ui.<UILayout>addElement( UIFactory.createWindowLayout( ILayout.Type.VERTICAL ) ) ;
    final UILayout layout = windowLayout.<UILayout>addElement( UIGenerator.<UILayout>create( new UILayout.Meta() ) ) ;
    final UIButton button = layout.<UIButton>addElement( UIGenerator.<UIButton>create( buttonMeta ) ) ;

    UIElement.connect( button, button.released(), ( final UIButton _button ) ->
    {
        System.out.println( "Button Released!" ) ;
    } ) ;

    addEntity( entity ) ;