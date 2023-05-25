RabbitMq ussage

API

    AGGREGATION => ServerDownEvent   => NOTIFICATION
    AGGREGATION => ServerUpEvent   => NOTIFICATION
    WORKSPACE   => UserAddedEvent => NOTIFICATION
    WORKSPACE   => ServerAddedEvent => NOTIFICATION
    WORKSPACE   => ServerRemovedrFromWorkspaceEvent => NOTIFICATION
    WORKSPACE   => UserRemovedFromWorkspaceEvent => NOTIFICATION