# Commands
The event system uses only console commands to be controlled. Its aim is to be practical and simple = little maintenance work.

![img](https://github.com/TheEndBoss-101/Teb-gm13b-Developer-Gui/tree/master/img/shared.png) ``Shared Command`` ![img](https://github.com/TheEndBoss-101/Teb-gm13b-Developer-Gui/tree/master/img/server.png) ``Server Command`` ![img](https://github.com/TheEndBoss-101/Teb-gm13b-Developer-Gui/tree/master/img/client.png) ``Client Command``

:white_medium_small_square: | Command | Arguments | Description | Options
------------ | ------------ | ------------- | ------------- | -------------
![img](https://i.imgur.com/sNwqGrO.png) | gm13_events_list | | Shows enabled and disabled events. |
![img](https://i.imgur.com/DEGvkBi.png) | gm13_events_render | [Event name] or [Options] | Renders the areas of an event. | ``all``: shows all events; ``none``: hides all events.
![img](https://i.imgur.com/DEGvkBi.png) | gm13_events_render_auto | [0 or 1] (Def. 0) | Renders events by default if on. |
![img](https://i.imgur.com/DEGvkBi.png) | gm13_events_render_list | | Shows a list of all renderable events and which ones are rendered. |
![img](https://i.imgur.com/DEGvkBi.png) | gm13_events_show_names | [0 or 1] (Def. 0) | Shows the name of events at locations close to where they occur. | 
![img](https://i.imgur.com/sNwqGrO.png) | gm13_events_toggle | [Event name] or [Options] | Enables or disables events and their respective memories. It's not possible to activate events that have incompatible memories active. | ``enabled``: toggles enabled events; ``disabled``: toggles disabled events.
![img](https://i.imgur.com/sNwqGrO.png) | gm13_memories_list | | Shows enabled and disabled memories. |
![img](https://i.imgur.com/sNwqGrO.png) | gm13_memories_print_logic | | Displays memory layers, useful for debugging only. |
![img](https://i.imgur.com/sNwqGrO.png) | gm13_memories_toggle | [Memory name] or [Options] | Enables or disables memories and their respective events. Turning off a memory will cause incompatible events to be loaded. | ``enabled``: toggles enabled events; ``disabled``: toggles disabled events.
![img](https://i.imgur.com/18cor6U.png) | gm13_reset | [Options] | Fully reset the map. | ``yes``: action confirmation.
![img](https://i.imgur.com/18cor6U.png) | gm13_tier | [Integer] | Changes the events tier. |

Warning: in game some commands are displaying arguments of others and gm13_events_render_list doesn't work well, this will be fixed.

# Extension Pack Commands
:white_medium_small_square: | Command | Arguments | Description | Options
------------ | ------------ | ------------- | ------------- | -------------
![img](https://i.imgur.com/DEGvkBi.png) | cgm13d_vgui | | Makes the developer gui pop up. |
![img](https://i.imgur.com/DEGvkBi.png) | cgm13d_devmode | | Toggles developer mode. |