# Entity

An _Entity_ is a container, you specify how many components the entity is to have and whether or not the entity allows internal communication between the components.

You must specify exactly how many components the entity will support, adding too many or too little is considered undefined behaviour.

An _Entity_ can initialise an internal _EventSystem_, this can be used by to communicate between components, this event-system is not accessible from outside the entity. 

    final Entity entity = new Entity( 2, Entity.AllowEvents.NO ) ;

The above entity requires two components and the internal event-system is not initialised.

Note: An entity can be updated in parallel with other entities. An entity and its components should *not* directly modify another entity and its components - you should use the _GameState_ event-system or a custom mechanism.

# Component

The base _Component_ constructor requires a parent entity and whether or not the component wishes to send/receive events from the parent event-system. If the parent entity is null then the system will crash.

A component by default will initialise an _EventController_, if _EventAllow.NO_ is passed into the component then the event-controller is not constructed.The event-controller will not receive events if the parent entity has events disabled.

    new Component( entity )
    {
        @Override
        public void update( final float _dt )
        {
            super.update( _dt ) ;
        }
    } ;

A component will be updated at the _GameState's_ timestep, the timestep is passed into _update(float)_.

Note: Remember to call _super.update(_dt)_ else undefined behaviour will occur.
Note: Components within an entity are *not* updated in parallel. However, a component should avoid modifying the state of another component, use the parent's event-system instead to communicate with another component.