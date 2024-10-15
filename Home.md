# Summary

| Members                                                                                               | Descriptions                                                                                                                                                                                               |
| ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `namespace `[`LE`](#namespace_l_e)                                                                    |
| `namespace `[`LE::GUI`](#namespace_l_e_1_1_g_u_i)                                                     |
| `namespace `[`LE::Shapes`](#namespace_l_e_1_1_shapes)                                                 |
| `class `[`AsioNetworkModule`](#class_asio_network_module)                                             | A class that implements the [INetworkModule](#class_i_network_module) interface.                                                                                                                           |
| `class `[`Broker`](#class_broker)                                                                     | Manages topics and messages in a multi-threaded environment.                                                                                                                                               |
| `class `[`Client`](#class_client)                                                                     |
| `class `[`ClientBroker`](#class_client_broker)                                                        | A class that handles client-side network communication.                                                                                                                                                    |
| `class `[`LE::Color::ColorError`](#class_l_e_1_1_color_1_1_color_error)                               | Exception class for color-related errors.                                                                                                                                                                  |
| `class `[`ComponentArray`](#class_component_array)                                                    | [ComponentArray](#class_component_array) class.                                                                                                                                                            |
| `class `[`ComponentManager`](#class_component_manager)                                                | [ComponentManager](#class_component_manager) class.                                                                                                                                                        |
| `class `[`ComponentManagerError`](#class_component_manager_error)                                     | [ComponentManagerError](#class_component_manager_error) class.                                                                                                                                             |
| `class `[`Ecs`](#class_ecs)                                                                           | The [Ecs](#class_ecs) class is the main class of the ECS system. It is responsible for creating and destroying entities, and adding and removing components from entities.                                 |
| `class `[`LE::Engine::EngineError`](#class_l_e_1_1_engine_1_1_engine_error)                           | The [EngineError](#class_l_e_1_1_engine_1_1_engine_error) class represents an exception that can be thrown in the [Engine](#class_l_e_1_1_engine) class.                                                   |
| `class `[`EntityManager`](#class_entity_manager)                                                      | The [EntityManager](#class_entity_manager) class is responsible for creating and destroying entities The [EntityManager](#class_entity_manager) class is responsible for creating and destroying entities. |
| `class `[`EntityManagerError`](#class_entity_manager_error)                                           | [EntityManagerError](#class_entity_manager_error) class.                                                                                                                                                   |
| `class `[`LE::EventManager::EventManagerError`](#class_l_e_1_1_event_manager_1_1_event_manager_error) | A custom exception class for handling errors specific to the [EventManager](#class_l_e_1_1_event_manager).                                                                                                 |
| `class `[`LE::GUI::Font::FontError`](#class_l_e_1_1_g_u_i_1_1_font_1_1_font_error)                    | Exception class for font-related errors.                                                                                                                                                                   |
| `class `[`GameClock`](#class_game_clock)                                                              |
| `class `[`GameScene`](#class_game_scene)                                                              |
| `class `[`IClient`](#class_i_client)                                                                  |
| `class `[`IComponentArray`](#class_i_component_array)                                                 | [IComponentArray](#class_i_component_array) class.                                                                                                                                                         |
| `class `[`IListenerTCP`](#class_i_listener_t_c_p)                                                     |
| `class `[`IListenerUDP`](#class_i_listener_u_d_p)                                                     |
| `class `[`INetworkModule`](#class_i_network_module)                                                   | Abstract base class for network modules.                                                                                                                                                                   |
| `class `[`IServer`](#class_i_server)                                                                  |
| `class `[`ISession`](#class_i_session)                                                                | Interface for [Session](#class_session) communication.                                                                                                                                                     |
| `class `[`ListenerTCP`](#class_listener_t_c_p)                                                        | Manages TCP Listeners for the server.                                                                                                                                                                      |
| `class `[`ListenerUDP`](#class_listener_u_d_p)                                                        | Manages a UDP Listener for network communication.                                                                                                                                                          |
| `class `[`LoaderLib`](#class_loader_lib)                                                              | Responsible for dynamically loading network and core modules.                                                                                                                                              |
| `class `[`LoaderLibError`](#class_loader_lib_error)                                                   | Exception class for loader errors.                                                                                                                                                                         |
| `class `[`LE::Matrix::MatrixError`](#class_l_e_1_1_matrix_1_1_matrix_error)                           | Represents an error that can occur in the [Matrix](#class_l_e_1_1_matrix) class.                                                                                                                           |
| `class `[`Message`](#class_message)                                                                   | A class representing a message with an ECS ID and a topic name.                                                                                                                                            |
| `class `[`MyContainer`](#class_my_container)                                                          |
| `class `[`MyParentContainer`](#class_my_parent_container)                                             |
| `class `[`MyScene`](#class_my_scene)                                                                  |
| `class `[`PackUnpack`](#class_pack_unpack)                                                            |
| `class `[`Render2DSystem`](#class_render2_d_system)                                                   | A render 2D system.                                                                                                                                                                                        |
| `class `[`ResponsibilityChain`](#class_responsibility_chain)                                          |
| `class `[`LE::Scene::SceneError`](#class_l_e_1_1_scene_1_1_scene_error)                               | Exception class for scene-related errors.                                                                                                                                                                  |
| `class `[`LE::SceneManager::SceneManagerError`](#class_l_e_1_1_scene_manager_1_1_scene_manager_error) | A custom exception class for handling errors specific to the [SceneManager](#class_l_e_1_1_scene_manager).                                                                                                 |
| `class `[`Server`](#class_server)                                                                     |
| `class `[`ServerBroker`](#class_server_broker)                                                        | A class that extends [Broker](#class_broker) to manage server-side network communication.                                                                                                                  |
| `class `[`Session`](#class_session)                                                                   | Manages a session using Boost.Asio.                                                                                                                                                                        |
| `class `[`SessionManager`](#class_session_manager)                                                    |
| `class `[`LE::Shader::ShaderError`](#class_l_e_1_1_shader_1_1_shader_error)                           | The [ShaderError](#class_l_e_1_1_shader_1_1_shader_error) class represents an error that can occur during shader compilation.                                                                              |
| `class `[`System`](#class_system)                                                                     | The [System](#class_system) class is the base.                                                                                                                                                             |
| `class `[`SystemManager`](#class_system_manager)                                                      | The [SystemManager](#class_system_manager) class is responsible for registering systems and entities The [SystemManager](#class_system_manager) class is responsible for registering systems and entities. |
| `class `[`SystemManagerError`](#class_system_manager_error)                                           | [SystemManagerError](#class_system_manager_error) class This class is used to throw errors related to the [SystemManager](#class_system_manager).                                                          |
| `class `[`Topic`](#class_topic)                                                                       | A class that represents a topic which holds a queue of messages.                                                                                                                                           |
| `class `[`LE::Vector2::Vector2Error`](#class_l_e_1_1_vector2_1_1_vector2_error)                       | An exception class for [Vector2](#class_l_e_1_1_vector2) errors.                                                                                                                                           |
| `class `[`LE::Vector3::Vector3Error`](#class_l_e_1_1_vector3_1_1_vector3_error)                       |
| `class `[`LE::Vector4::Vector4Error`](#class_l_e_1_1_vector4_1_1_vector4_error)                       |
| `class `[`LE::Window::WindowError`](#class_l_e_1_1_window_1_1_window_error)                           | Exception class for window-related errors.                                                                                                                                                                 |
| `struct `[`_Entity`](#struct___entity)                                                                |
| `struct `[`Body`](#struct_body)                                                                       |
| `struct `[`Box`](#struct_box)                                                                         | A box component.                                                                                                                                                                                           |
| `struct `[`LE::GUI::Font::Character`](#struct_l_e_1_1_g_u_i_1_1_font_1_1_character)                   | [Character](#struct_l_e_1_1_g_u_i_1_1_font_1_1_character) representation for the font.                                                                                                                     |
| `struct `[`Header`](#struct_header)                                                                   |
| `struct `[`Health`](#struct_health)                                                                   |
| `struct `[`HitBox`](#struct_hit_box)                                                                  | A hit box component.                                                                                                                                                                                       |
| `struct `[`HurtBox`](#struct_hurt_box)                                                                | A hurt box component.                                                                                                                                                                                      |
| `struct `[`Motion`](#struct_motion)                                                                   | A motion component.                                                                                                                                                                                        |
| `struct `[`Position`](#struct_position)                                                               |
| `struct `[`Request`](#struct_request)                                                                 |
| `struct `[`SpriteComponent`](#struct_sprite_component)                                                | A sprite component.                                                                                                                                                                                        |
| `struct `[`GameClock::TimedCallback`](#struct_game_clock_1_1_timed_callback)                          |
| `struct `[`TransformComponent`](#struct_transform_component)                                          |
| `struct `[`UpdateEcs`](#struct_update_ecs)                                                            |

# namespace `LE`

## Summary

| Members                                                                   | Descriptions                                                                                                  |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `enum `[`Type`](#_event_manager_8hpp_1a6a38d5ec26795c109be9ba947245eef4)  | Represents the type of an event.                                                                              |
| `enum `[`Input`](#_event_manager_8hpp_1a86857615d58faee7e56423da77db2c6f) | Represents the input source of an event.                                                                      |
| `class `[`LE::Clock`](#class_l_e_1_1_clock)                               | The [Clock](#class_l_e_1_1_clock) class provides methods to restart the clock and get the elapsed time.       |
| `class `[`LE::Color`](#class_l_e_1_1_color)                               | The [Color](#class_l_e_1_1_color) class represents a color in RGBA format.                                    |
| `class `[`LE::Engine`](#class_l_e_1_1_engine)                             | The [Engine](#class_l_e_1_1_engine) class is responsible for managing the game engine's core functionalities. |
| `class `[`LE::Error`](#class_l_e_1_1_error)                               | The [Error](#class_l_e_1_1_error) class represents an exception that can be thrown in the Lion engine.        |
| `class `[`LE::EventManager`](#class_l_e_1_1_event_manager)                | Manages events within the application.                                                                        |
| `class `[`LE::Matrix`](#class_l_e_1_1_matrix)                             | A class for representing a matrix.                                                                            |
| `class `[`LE::Scene`](#class_l_e_1_1_scene)                               | Abstract base class representing a scene in the graphical system.                                             |
| `class `[`LE::SceneManager`](#class_l_e_1_1_scene_manager)                | Manages scenes within the application.                                                                        |
| `class `[`LE::Shader`](#class_l_e_1_1_shader)                             | The [Shader](#class_l_e_1_1_shader) class is responsible for managing OpenGL shaders.                         |
| `class `[`LE::Vector2`](#class_l_e_1_1_vector2)                           | A 2D vector class template.                                                                                   |
| `class `[`LE::Vector3`](#class_l_e_1_1_vector3)                           | A 3D vector class template.                                                                                   |
| `class `[`LE::Vector4`](#class_l_e_1_1_vector4)                           | A 4D vector class template.                                                                                   |
| `class `[`LE::Window`](#class_l_e_1_1_window)                             | The [Window](#class_l_e_1_1_window) class is responsible for creating and managing a graphical window.        |
| `struct `[`LE::Key`](#struct_l_e_1_1_key)                                 | Represents a key event.                                                                                       |
| `struct `[`LE::Status`](#struct_l_e_1_1_status)                           | Represents the status of an operation.                                                                        |

## Members

#### `enum `[`Type`](#_event_manager_8hpp_1a6a38d5ec26795c109be9ba947245eef4)

| Values        | Descriptions |
| ------------- | ------------ |
| PRESSED       |
| RELEASED      |
| JUST_PRESSED  |
| JUST_RELEASED |

Represents the type of an event.

The Type enum represents the type of an event, such as a key press or release. It includes the following values:

- PRESSED: The key is currently pressed.

- RELEASED: The key is currently released.

- JUST_PRESSED: The key was just pressed.

- JUST_RELEASED: The key was just released.

#### `enum `[`Input`](#_event_manager_8hpp_1a86857615d58faee7e56423da77db2c6f)

| Values          | Descriptions |
| --------------- | ------------ |
| KEYBOARD        |
| MOUSE           |
| JOYSTICK_BUTTON |
| JOYSTICK_AXIS   |

Represents the input source of an event.

The Input enum represents the input source of an event, such as a keyboard or mouse. It includes the following values:

- KEYBOARD: The event is from a keyboard.

- MOUSE: The event is from a mouse.

- JOYSTICK_BUTTON: The event is from a joystick button.

- JOYSTICK_AXIS: The event is from a joystick axis.

# class `LE::Clock`

The [Clock](#class_l_e_1_1_clock) class provides methods to restart the clock and get the elapsed time.

The [Clock](#class_l_e_1_1_clock) class uses the high-resolution clock from the <chrono> library to measure time intervals.

## Summary

| Members                                                                                                    | Descriptions                                                            |
| ---------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `public  `[`Clock`](#class_l_e_1_1_clock_1a1ae994eca63459eb75f21d6e045d5bd2)`()`                           | Default constructor for [Clock](#class_l_e_1_1_clock).                  |
| `public  `[`~Clock`](#class_l_e_1_1_clock_1ad961d2a29a53e1df4c475e79d1b42bc6)`()`                          | Destructor for [Clock](#class_l_e_1_1_clock).                           |
| `public std::size_t `[`restart`](#class_l_e_1_1_clock_1aaef7d50a48ead6f90d0e08d022e486e9)`()`              | Restarts the clock and returns the elapsed time since the last restart. |
| `public std::size_t `[`getElapsedTime`](#class_l_e_1_1_clock_1a39f1220e55d866162405c021491bc99a)`() const` | Gets the elapsed time since the last restart.                           |

## Members

#### `public  `[`Clock`](#class_l_e_1_1_clock_1a1ae994eca63459eb75f21d6e045d5bd2)`()`

Default constructor for [Clock](#class_l_e_1_1_clock).

#### `public  `[`~Clock`](#class_l_e_1_1_clock_1ad961d2a29a53e1df4c475e79d1b42bc6)`()`

Destructor for [Clock](#class_l_e_1_1_clock).

#### `public std::size_t `[`restart`](#class_l_e_1_1_clock_1aaef7d50a48ead6f90d0e08d022e486e9)`()`

Restarts the clock and returns the elapsed time since the last restart.

#### Returns

The elapsed time in milliseconds.

#### `public std::size_t `[`getElapsedTime`](#class_l_e_1_1_clock_1a39f1220e55d866162405c021491bc99a)`() const`

Gets the elapsed time since the last restart.

#### Returns

The elapsed time in milliseconds.

# class `LE::Color`

The [Color](#class_l_e_1_1_color) class represents a color in RGBA format.

The [Color](#class_l_e_1_1_color) class provides functionalities for creating and managing colors in RGBA format. The color values are stored as floats in the range [0, 1], to be compatible with OpenGL.

## Summary

| Members                                                                                                                                  | Descriptions                                                                      |
| ---------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `public float `[`_r`](#class_l_e_1_1_color_1aa3e2ab4892ac790dc910fbbf6194ef55)                                                           | Gets the red value of the color.                                                  |
| `public float `[`_g`](#class_l_e_1_1_color_1a29a3321214386f7fb56a4590545a6f42)                                                           | Gets the green value of the color.                                                |
| `public float `[`_b`](#class_l_e_1_1_color_1a8beaafa12fc1706168e71fdd620bf0f2)                                                           | Gets the blue value of the color.                                                 |
| `public float `[`_a`](#class_l_e_1_1_color_1a2f5fad8283b03bc11291d18b3cbf29d1)                                                           | Gets the alpha value of the color.                                                |
| `public  `[`Color`](#class_l_e_1_1_color_1a20168cc1450a507dc52d1ba707f7c9fc)`()`                                                         | Constructs a [Color](#class_l_e_1_1_color) object with default values (red).      |
| `public  `[`Color`](#class_l_e_1_1_color_1a5d2acb3a69d1b50a4b6680fbc381a1f7)`(UseMode mode,float r,float g,float b,float a)`             | Constructs a [Color](#class_l_e_1_1_color) object with the specified RGBA values. |
| `public  `[`Color`](#class_l_e_1_1_color_1aa3b3b3782d1021647f6e7bf31474a6c6)`(unsigned int hex,float a)`                                 | Constructs a [Color](#class_l_e_1_1_color) object with the specified hex value.   |
| `public  `[`~Color`](#class_l_e_1_1_color_1ac746d830b5a40124c12b94b308a2ad22)`()`                                                        | Destructor for the [Color](#class_l_e_1_1_color) object.                          |
| `public void `[`set`](#class_l_e_1_1_color_1a8a547dc01b72058ce0dfb47e27404068)`(UseMode mode,float r,float g,float b,float a)`           | Sets the RGBA values of the color.                                                |
| `public void `[`set`](#class_l_e_1_1_color_1ae86a685ed3ddaaae96caf62cb9f9b083)`(unsigned int hex,float a)`                               | Sets the RGBA values of the color.                                                |
| `public `[`Vector4`](#class_l_e_1_1_vector4)`< float > `[`toVector4`](#class_l_e_1_1_color_1aeba7ed5b1413cec0426ac7ed725301ea)`() const` | Gets the RGBA values of the color as a [Vector4](#class_l_e_1_1_vector4).         |
| `enum `[`UseMode`](#class_l_e_1_1_color_1ac063fbff39081c61ffcfe8689e32594a)                                                              |

## Members

#### `public float `[`_r`](#class_l_e_1_1_color_1aa3e2ab4892ac790dc910fbbf6194ef55)

Gets the red value of the color.

#### Returns

The red value.

#### `public float `[`_g`](#class_l_e_1_1_color_1a29a3321214386f7fb56a4590545a6f42)

Gets the green value of the color.

#### Returns

The green value.

#### `public float `[`_b`](#class_l_e_1_1_color_1a8beaafa12fc1706168e71fdd620bf0f2)

Gets the blue value of the color.

#### Returns

The blue value.

#### `public float `[`_a`](#class_l_e_1_1_color_1a2f5fad8283b03bc11291d18b3cbf29d1)

Gets the alpha value of the color.

#### Returns

The alpha value.

#### `public  `[`Color`](#class_l_e_1_1_color_1a20168cc1450a507dc52d1ba707f7c9fc)`()`

Constructs a [Color](#class_l_e_1_1_color) object with default values (red).

#### `public  `[`Color`](#class_l_e_1_1_color_1a5d2acb3a69d1b50a4b6680fbc381a1f7)`(UseMode mode,float r,float g,float b,float a)`

Constructs a [Color](#class_l_e_1_1_color) object with the specified RGBA values.

#### Parameters

- `mode` The mode to use (CHAR or FLOAT).

- `r` The red value.

- `g` The green value.

- `b` The blue value.

- `a` The alpha value (default is 1.0).

#### `public  `[`Color`](#class_l_e_1_1_color_1aa3b3b3782d1021647f6e7bf31474a6c6)`(unsigned int hex,float a)`

Constructs a [Color](#class_l_e_1_1_color) object with the specified hex value.

#### Parameters

- `hex` The hex value.

- `a` The alpha value (default is 1.0).

#### `public  `[`~Color`](#class_l_e_1_1_color_1ac746d830b5a40124c12b94b308a2ad22)`()`

Destructor for the [Color](#class_l_e_1_1_color) object.

#### `public void `[`set`](#class_l_e_1_1_color_1a8a547dc01b72058ce0dfb47e27404068)`(UseMode mode,float r,float g,float b,float a)`

Sets the RGBA values of the color.

#### Parameters

- `mode` The mode to use (CHAR or FLOAT).

- `r` The red value.

- `g` The green value.

- `b` The blue value.

- `a` The alpha value (default is 1.0).

#### `public void `[`set`](#class_l_e_1_1_color_1ae86a685ed3ddaaae96caf62cb9f9b083)`(unsigned int hex,float a)`

Sets the RGBA values of the color.

#### Parameters

- `hex` The hex value.

- `a` The alpha value (default is 1.0).

#### `public `[`Vector4`](#class_l_e_1_1_vector4)`< float > `[`toVector4`](#class_l_e_1_1_color_1aeba7ed5b1413cec0426ac7ed725301ea)`() const`

Gets the RGBA values of the color as a [Vector4](#class_l_e_1_1_vector4).

#### `enum `[`UseMode`](#class_l_e_1_1_color_1ac063fbff39081c61ffcfe8689e32594a)

| Values | Descriptions |
| ------ | ------------ |
| FLOAT  |
| CHAR   |

# class `LE::Engine`

The [Engine](#class_l_e_1_1_engine) class is responsible for managing the game engine's core functionalities.

The [Engine](#class_l_e_1_1_engine) class is a singleton, ensuring that only one instance of the engine exists throughout the application.

## Summary

| Members                                                                                                                                                                                | Descriptions                                                               |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `public  `[`Engine`](#class_l_e_1_1_engine_1a0edd7d3599fd95d26c787ec141180d21)`(const `[`Engine`](#class_l_e_1_1_engine)` & engine) = delete`                                          | Deleted copy constructor for the [Engine](#class_l_e_1_1_engine) class.    |
| `public `[`Engine`](#class_l_e_1_1_engine)`&`[`operator=`](#class_l_e_1_1_engine_1af012b5e8871884ebe5df977ca3fbc37d)`(const `[`Engine`](#class_l_e_1_1_engine)` & engine) = delete`    | Deleted assignment operator for the [Engine](#class_l_e_1_1_engine) class. |
| `public void `[`run`](#class_l_e_1_1_engine_1a2b392f58fe6d77dc1f34b20e25701465)`(bool throwError)`                                                                                     | Runs the engine.                                                           |
| `public void `[`runWithDebug`](#class_l_e_1_1_engine_1aa019b3daf27d67a49db8b493d0af7afc)`()`                                                                                           | Runs the engine with debug information.                                    |
| `public void `[`debug`](#class_l_e_1_1_engine_1a0fef957b623c93811c0c4b7e7c9a7ec5)`(const std::string & message)`                                                                       | Outputs debug information.                                                 |
| `public void `[`addScene`](#class_l_e_1_1_engine_1ad1c525604271386c21ffd6f3b7c7b58d)`(const std::string & sceneName,const std::shared_ptr< `[`Scene`](#class_l_e_1_1_scene)` > scene)` | Adds a scene to the engine.                                                |
| `public void `[`removeScene`](#class_l_e_1_1_engine_1a4bd7f61e42736e9c0be61e91a0a8aa59)`(const std::string & sceneName)`                                                               | Removes a scene from the engine.                                           |
| `public void `[`throwError`](#class_l_e_1_1_engine_1a93e768762eb3d6e5b7f8d59b5c2284ca)`(const `[`LE::Error`](#class_l_e_1_1_error)` & error)`                                          | Throws an error.                                                           |
| `public void `[`setConfig`](#class_l_e_1_1_engine_1a914dd64e78a507b9f765bcc25f5c2095)`(std::function< void()> func)`                                                                   | Sets the configuration function.                                           |

## Members

#### `public  `[`Engine`](#class_l_e_1_1_engine_1a0edd7d3599fd95d26c787ec141180d21)`(const `[`Engine`](#class_l_e_1_1_engine)` & engine) = delete`

Deleted copy constructor for the [Engine](#class_l_e_1_1_engine) class.

#### `public `[`Engine`](#class_l_e_1_1_engine)`&`[`operator=`](#class_l_e_1_1_engine_1af012b5e8871884ebe5df977ca3fbc37d)`(const `[`Engine`](#class_l_e_1_1_engine)` & engine) = delete`

Deleted assignment operator for the [Engine](#class_l_e_1_1_engine) class.

#### `public void `[`run`](#class_l_e_1_1_engine_1a2b392f58fe6d77dc1f34b20e25701465)`(bool throwError)`

Runs the engine.

#### Parameters

- `throwError` A boolean flag indicating whether to throw an error.

#### `public void `[`runWithDebug`](#class_l_e_1_1_engine_1aa019b3daf27d67a49db8b493d0af7afc)`()`

Runs the engine with debug information.

#### `public void `[`debug`](#class_l_e_1_1_engine_1a0fef957b623c93811c0c4b7e7c9a7ec5)`(const std::string & message)`

Outputs debug information.

#### Parameters

- `message` The debug message to output.

#### `public void `[`addScene`](#class_l_e_1_1_engine_1ad1c525604271386c21ffd6f3b7c7b58d)`(const std::string & sceneName,const std::shared_ptr< `[`Scene`](#class_l_e_1_1_scene)` > scene)`

Adds a scene to the engine.

#### Parameters

- `scene` A shared pointer to the scene to add.

- `sceneName` The name of the scene to add.

#### `public void `[`removeScene`](#class_l_e_1_1_engine_1a4bd7f61e42736e9c0be61e91a0a8aa59)`(const std::string & sceneName)`

Removes a scene from the engine.

#### Parameters

- `sceneName` The name of the scene to remove.

#### `public void `[`throwError`](#class_l_e_1_1_engine_1a93e768762eb3d6e5b7f8d59b5c2284ca)`(const `[`LE::Error`](#class_l_e_1_1_error)` & error)`

Throws an error.

#### Parameters

- `error` The error to throw.

This function is use to throw an error from the [Engine](#class_l_e_1_1_engine) class only if the throwError flag is set to true.

#### `public void `[`setConfig`](#class_l_e_1_1_engine_1a914dd64e78a507b9f765bcc25f5c2095)`(std::function< void()> func)`

Sets the configuration function.

This function is used to set a configuration function that will be called before the engine starts running.

#### Parameters

- `func` The configuration function to set.

# class `LE::Error`

```
class LE::Error
  : public std::exception
```

The [Error](#class_l_e_1_1_error) class represents an exception that can be thrown in the Lion engine.

This class inherits from std::exception and provides a custom error message.

## Summary

| Members                                                                                                            | Descriptions                                                                         |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `public inline  `[`Error`](#class_l_e_1_1_error_1ab2ed200b714e9dbd8d9be341d80673b5)`(const std::string & message)` | Constructs an [Error](#class_l_e_1_1_error) object with the specified error message. |
| `public inline  `[`~Error`](#class_l_e_1_1_error_1ab8aaaeb48f9cf75bf2082257d2f3d79d)`()`                           | Destructor for the [Error](#class_l_e_1_1_error) object.                             |
| `public inline const char * `[`what`](#class_l_e_1_1_error_1a703b8c91de5adb8ffc5bb13f0695bc10)`() const`           | Returns a C-style string representing the error message.                             |
| `protected std::string `[`_message`](#class_l_e_1_1_error_1a40b6560d4ecb9100fbc5e80a3c6a168c)                      | The error message.                                                                   |

## Members

#### `public inline  `[`Error`](#class_l_e_1_1_error_1ab2ed200b714e9dbd8d9be341d80673b5)`(const std::string & message)`

Constructs an [Error](#class_l_e_1_1_error) object with the specified error message.

#### Parameters

- `message` The error message.

#### `public inline  `[`~Error`](#class_l_e_1_1_error_1ab8aaaeb48f9cf75bf2082257d2f3d79d)`()`

Destructor for the [Error](#class_l_e_1_1_error) object.

#### `public inline const char * `[`what`](#class_l_e_1_1_error_1a703b8c91de5adb8ffc5bb13f0695bc10)`() const`

Returns a C-style string representing the error message.

#### Returns

A C-style string representing the error message.

#### `protected std::string `[`_message`](#class_l_e_1_1_error_1a40b6560d4ecb9100fbc5e80a3c6a168c)

The error message.

# class `LE::EventManager`

Manages events within the application.

The [EventManager](#class_l_e_1_1_event_manager) class is responsible for managing events within the application, including registering event listeners and polling for events. It maintains a collection of event listeners and dispatches events to the appropriate listeners.

This class uses the [EventManagerError](#class_l_e_1_1_event_manager_1_1_event_manager_error) custom exception class to handle errors specific to event management.

**See also**: [EventManagerError](#class_l_e_1_1_event_manager_1_1_event_manager_error)

## Summary

| Members                                                                                                                                                                                                                                                         | Descriptions                                                           |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `public  `[`EventManager`](#class_l_e_1_1_event_manager_1a7d2c5d07fdf7dd50b58c59bf09ad9a38)`()`                                                                                                                                                                 | Constructs a new [EventManager](#class_l_e_1_1_event_manager) object.  |
| `public  `[`~EventManager`](#class_l_e_1_1_event_manager_1ac23ebd8c0e3e9be117cfbd940761865a)`()`                                                                                                                                                                | Destructor for the [EventManager](#class_l_e_1_1_event_manager) class. |
| `public `[`Status`](#struct_l_e_1_1_status)` `[`addEventListener`](#class_l_e_1_1_event_manager_1aaf949fa9b9b05bddae7ff8a6be6c8b21)`(const `[`LE::Key`](#struct_l_e_1_1_key)` & key,std::function< void(`[`LE::Engine`](#class_l_e_1_1_engine) \*)`> callback)` | Adds an event listener for the specified key.                          |
| `public void `[`removeEventListener`](#class_l_e_1_1_event_manager_1a15175e83f17a1f5705114632404448ef)`(const `[`LE::Key`](#struct_l_e_1_1_key)` & key,std::function< void(`[`LE::Engine`](#class_l_e_1_1_engine) \*)`> callback)`                              | Removes an event listener for the specified key.                       |
| `public void `[`pollEvents`](#class_l_e_1_1_event_manager_1ac3a727ad982963977588658203f40cef)`()`                                                                                                                                                               | Polls for events and dispatches them to the appropriate listeners.     |

## Members

#### `public  `[`EventManager`](#class_l_e_1_1_event_manager_1a7d2c5d07fdf7dd50b58c59bf09ad9a38)`()`

Constructs a new [EventManager](#class_l_e_1_1_event_manager) object.

#### `public  `[`~EventManager`](#class_l_e_1_1_event_manager_1ac23ebd8c0e3e9be117cfbd940761865a)`()`

Destructor for the [EventManager](#class_l_e_1_1_event_manager) class.

#### `public `[`Status`](#struct_l_e_1_1_status)` `[`addEventListener`](#class_l_e_1_1_event_manager_1aaf949fa9b9b05bddae7ff8a6be6c8b21)`(const `[`LE::Key`](#struct_l_e_1_1_key)` & key,std::function< void(`[`LE::Engine`](#class_l_e_1_1_engine) \*)`> callback)`

Adds an event listener for the specified key.

This method adds an event listener for the specified key, which will be called whenever the key event occurs. The callback function will be passed a pointer to the [Engine](#class_l_e_1_1_engine) object.

#### Parameters

- `key` The key to listen for.

- `callback` The callback function to be called when the key event occurs.

#### Returns

A [Status](#struct_l_e_1_1_status) object indicating the success or failure of the operation.

#### `public void `[`removeEventListener`](#class_l_e_1_1_event_manager_1a15175e83f17a1f5705114632404448ef)`(const `[`LE::Key`](#struct_l_e_1_1_key)` & key,std::function< void(`[`LE::Engine`](#class_l_e_1_1_engine) \*)`> callback)`

Removes an event listener for the specified key.

This method removes an event listener for the specified key, which will no longer be called when the key event occurs.

#### Parameters

- `key` The key to remove the event listener for.

- `callback` The callback function to be removed.

#### `public void `[`pollEvents`](#class_l_e_1_1_event_manager_1ac3a727ad982963977588658203f40cef)`()`

Polls for events and dispatches them to the appropriate listeners.

# class `LE::Matrix`

A class for representing a matrix.

The [Matrix](#class_l_e_1_1_matrix) class represents a matrix with the specified width and height.

#### Parameters

- `WIDTH` The width of the matrix.

- `HEIGHT` The height of the matrix.

- `T` The type of the elements in the matrix.

The width and height must be greater than 0.

The type T must be an arithmetic type.

## Summary

| Members                                                                                                                                                                                                                        | Descriptions                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| `public inline  `[`Matrix`](#class_l_e_1_1_matrix_1abf63b5474bd6e13e7300e3e9ae92dd81)`()`                                                                                                                                      | Constructs a [Matrix](#class_l_e_1_1_matrix) object with all elements set to 0.                   |
| `public inline  `[`Matrix`](#class_l_e_1_1_matrix_1a2020adeb24c80f78cab3a25696567e77)`(std::array< std::array< T, WIDTH >, HEIGHT > & matrix)`                                                                                 | Constructs a [Matrix](#class_l_e_1_1_matrix) object with the specified elements.                  |
| `public inline  `[`Matrix`](#class_l_e_1_1_matrix_1acf6e4901079b1cfbb960bce94035604c)`(T values)`                                                                                                                              |
| `public inline  `[`Matrix`](#class_l_e_1_1_matrix_1a245c62a5119dbfb2d61be5bcfe9d3caf)`(glm::mat< WIDTH, HEIGHT, T > matrix)`                                                                                                   | Constructs a [Matrix](#class_l_e_1_1_matrix) object from a glm::mat.                              |
| `public inline  `[`Matrix`](#class_l_e_1_1_matrix_1a958c0856af8dd91d8a37d774c1239eb8)`(T f)`                                                                                                                                   | Constructs a [Matrix](#class_l_e_1_1_matrix) object with all elements set to the specified value. |
| `public  `[`~Matrix`](#class_l_e_1_1_matrix_1abfc0168fb92628e8d1a3e14a6f6fa986)`() = default`                                                                                                                                  | Destroys the [Matrix](#class_l_e_1_1_matrix) object.                                              |
| `public inline int `[`getWidth`](#class_l_e_1_1_matrix_1a0ca70ed706ba86180950f502e52985ed)`() const`                                                                                                                           | Returns the width of the matrix.                                                                  |
| `public inline int `[`getHeight`](#class_l_e_1_1_matrix_1a1ff1850f51f82e85c65db052f9067ea6)`() const`                                                                                                                          | Returns the height of the matrix.                                                                 |
| `public inline T * `[`value_ptr`](#class_l_e_1_1_matrix_1ad76fcd11c825ea1ff0dd7285178b69f6)`() const`                                                                                                                          | Returns the values of the matrix.                                                                 |
| `public inline `[`Matrix`](#class_l_e_1_1_matrix)`< HEIGHT, WIDTH, T > `[`transpose`](#class_l_e_1_1_matrix_1a9aa965f0dd4473b07cc678845806e2d0)`() const`                                                                      | Returns the transpose of the matrix.                                                              |
| `public inline double `[`determinant`](#class_l_e_1_1_matrix_1ab86b7dd10a12eb7d0aabb88a3f4ac751)`() const`                                                                                                                     | Returns the determinant of the matrix.                                                            |
| `public inline glm::mat< WIDTH, HEIGHT, T > `[`toGlm`](#class_l_e_1_1_matrix_1a95d4961a3dfb70b1ba03b013aa6e3729)`() const`                                                                                                     | Returns the [Matrix](#class_l_e_1_1_matrix) as a glm::mat.                                        |
| `public inline `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > `[`operator+`](#class_l_e_1_1_matrix_1aff938d07d93323a9f603f5c61075f4ec)`(const `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > & other) const` | Returns the sum of all elements in the matrix.                                                    |
| `public inline void `[`operator+=`](#class_l_e_1_1_matrix_1a09decdf64c0f099a43cc8dd7bfee494e)`(const `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > & other)`                                                         | Adds the specified matrix to this matrix.                                                         |
| `public inline `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > `[`operator-`](#class_l_e_1_1_matrix_1a5d104d320edb64d0ecb11b40e9d2de3e)`(const `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > & other) const` | Returns the difference of all elements in the matrix.                                             |
| `public inline `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > `[`operator-`](#class_l_e_1_1_matrix_1aa198aefeba4849041f54d8338c22c05b)`() const`                                                                      | Returns a matrix with all elements negated.                                                       |
| `public inline void `[`operator-=`](#class_l_e_1_1_matrix_1a2f7d87ff01ac33205c761004b695feba)`(const `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > & other)`                                                         | Subtracts the specified matrix from this matrix.                                                  |
| `public inline `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > `[`operator*`](#class_l_e_1_1_matrix_1a349c4c5422974a36200596462c488cb5)`(const `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > & other) const` | Returns the product of all elements in the matrix.                                                |
| `public inline void `[`operator*=`](#class_l_e_1_1_matrix_1a685c050a85c2864ab20245da630fd8fb)`(const `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > & other)`                                                         | Multiplies the specified matrix with this matrix.                                                 |
| `public inline `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > `[`operator*`](#class_l_e_1_1_matrix_1a898885ec93895031a824ebeadba614e5)`(double scalar) const`                                                         | Returns the product of all elements in the matrix.                                                |
| `public inline void `[`operator*=`](#class_l_e_1_1_matrix_1a8bed57297a907a5c4abebe9c83f26fcf)`(double scalar)`                                                                                                                 | Multiplies the specified scalar with this matrix.                                                 |
| `public inline `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > `[`operator/`](#class_l_e_1_1_matrix_1a4e3b4b48054ae20172820e57ef656d70)`(double scalar) const`                                                         | Returns the quotient of all elements in the matrix.                                               |
| `public inline void `[`operator/=`](#class_l_e_1_1_matrix_1aced81cdb44239bbd08f9df22118a535c)`(double scalar)`                                                                                                                 | Divides the specified scalar with this matrix.                                                    |
| `public inline bool `[`operator==`](#class_l_e_1_1_matrix_1ad888e86ca0b1c789bbbca1338008891f)`(const `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > & other) const`                                                   | Checks if the matrix is equal to the specified matrix.                                            |
| `public inline bool `[`operator!=`](#class_l_e_1_1_matrix_1ae3b0e4a035fdf66b00ec32df5af6aaa0)`(const `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > & other) const`                                                   | Checks if the matrix is not equal to the specified matrix.                                        |
| `public inline std::array< T, WIDTH > `[`operator[]`](#class_l_e_1_1_matrix_1ad435c68ec9915711b9e98ad83cf0e3ad)`(int pos) const`                                                                                               | Returns the element at the specified position.                                                    |
| `public inline std::array< T, WIDTH > & `[`operator[]`](#class_l_e_1_1_matrix_1a0c97bec0d53d76b66bfdff27bf91e92c)`(int pos)`                                                                                                   | Returns the element at the specified position.                                                    |

## Members

#### `public inline  `[`Matrix`](#class_l_e_1_1_matrix_1abf63b5474bd6e13e7300e3e9ae92dd81)`()`

Constructs a [Matrix](#class_l_e_1_1_matrix) object with all elements set to 0.

The constructor initializes all elements of the matrix to 0.

#### `public inline  `[`Matrix`](#class_l_e_1_1_matrix_1a2020adeb24c80f78cab3a25696567e77)`(std::array< std::array< T, WIDTH >, HEIGHT > & matrix)`

Constructs a [Matrix](#class_l_e_1_1_matrix) object with the specified elements.

The constructor initializes the matrix with the specified elements.

#### Parameters

- `matrix` The elements to initialize the matrix with.

#### `public inline  `[`Matrix`](#class_l_e_1_1_matrix_1acf6e4901079b1cfbb960bce94035604c)`(T values)`

#### `public inline  `[`Matrix`](#class_l_e_1_1_matrix_1a245c62a5119dbfb2d61be5bcfe9d3caf)`(glm::mat< WIDTH, HEIGHT, T > matrix)`

Constructs a [Matrix](#class_l_e_1_1_matrix) object from a glm::mat.

The constructor initializes the matrix from a glm::mat.

#### Parameters

- `matrix` The glm::mat to initialize the matrix with.

#### `public inline  `[`Matrix`](#class_l_e_1_1_matrix_1a958c0856af8dd91d8a37d774c1239eb8)`(T f)`

Constructs a [Matrix](#class_l_e_1_1_matrix) object with all elements set to the specified value.

The constructor initializes all elements of the matrix to the specified value.

#### Parameters

- `f` The value to initialize the matrix with.

#### `public  `[`~Matrix`](#class_l_e_1_1_matrix_1abfc0168fb92628e8d1a3e14a6f6fa986)`() = default`

Destroys the [Matrix](#class_l_e_1_1_matrix) object.

#### `public inline int `[`getWidth`](#class_l_e_1_1_matrix_1a0ca70ed706ba86180950f502e52985ed)`() const`

Returns the width of the matrix.

The function returns the width of the matrix.

#### `public inline int `[`getHeight`](#class_l_e_1_1_matrix_1a1ff1850f51f82e85c65db052f9067ea6)`() const`

Returns the height of the matrix.

The function returns the height of the matrix.

#### `public inline T * `[`value_ptr`](#class_l_e_1_1_matrix_1ad76fcd11c825ea1ff0dd7285178b69f6)`() const`

Returns the values of the matrix.

The function returns the values of the matrix as a pointer to a C-style array.

#### Returns

The values of the matrix.

The caller is responsible for freeing the memory allocated for the array using delete[].

#### `public inline `[`Matrix`](#class_l_e_1_1_matrix)`< HEIGHT, WIDTH, T > `[`transpose`](#class_l_e_1_1_matrix_1a9aa965f0dd4473b07cc678845806e2d0)`() const`

Returns the transpose of the matrix.

The function returns the transpose of the matrix.

#### Returns

The transpose of the matrix.

#### `public inline double `[`determinant`](#class_l_e_1_1_matrix_1ab86b7dd10a12eb7d0aabb88a3f4ac751)`() const`

Returns the determinant of the matrix.

The function returns the determinant of the matrix.

#### Returns

The determinant of the matrix.

#### `public inline glm::mat< WIDTH, HEIGHT, T > `[`toGlm`](#class_l_e_1_1_matrix_1a95d4961a3dfb70b1ba03b013aa6e3729)`() const`

Returns the [Matrix](#class_l_e_1_1_matrix) as a glm::mat.

#### Returns

The [Matrix](#class_l_e_1_1_matrix) as a glm::mat.

#### `public inline `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > `[`operator+`](#class_l_e_1_1_matrix_1aff938d07d93323a9f603f5c61075f4ec)`(const `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > & other) const`

Returns the sum of all elements in the matrix.

#### Parameters

- `other` The matrix to add to this matrix.

#### Returns

The sum of all elements in the matrix.

#### `public inline void `[`operator+=`](#class_l_e_1_1_matrix_1a09decdf64c0f099a43cc8dd7bfee494e)`(const `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > & other)`

Adds the specified matrix to this matrix.

#### Parameters

- `other` The matrix to add to this matrix.

#### `public inline `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > `[`operator-`](#class_l_e_1_1_matrix_1a5d104d320edb64d0ecb11b40e9d2de3e)`(const `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > & other) const`

Returns the difference of all elements in the matrix.

#### Parameters

- `other` The matrix to subtract from this matrix.

#### Returns

The difference of all elements in the matrix.

#### `public inline `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > `[`operator-`](#class_l_e_1_1_matrix_1aa198aefeba4849041f54d8338c22c05b)`() const`

Returns a matrix with all elements negated.

#### Returns

A matrix with all elements negated.

#### `public inline void `[`operator-=`](#class_l_e_1_1_matrix_1a2f7d87ff01ac33205c761004b695feba)`(const `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > & other)`

Subtracts the specified matrix from this matrix.

#### Parameters

- `other` The matrix to subtract from this matrix.

#### `public inline `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > `[`operator*`](#class_l_e_1_1_matrix_1a349c4c5422974a36200596462c488cb5)`(const `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > & other) const`

Returns the product of all elements in the matrix.

#### Parameters

- `other` The matrix to multiply with this matrix.

#### Returns

The product of all elements in the matrix.

#### `public inline void `[`operator*=`](#class_l_e_1_1_matrix_1a685c050a85c2864ab20245da630fd8fb)`(const `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > & other)`

Multiplies the specified matrix with this matrix.

#### Parameters

- `other` The matrix to multiply with this matrix.

#### `public inline `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > `[`operator*`](#class_l_e_1_1_matrix_1a898885ec93895031a824ebeadba614e5)`(double scalar) const`

Returns the product of all elements in the matrix.

#### Parameters

- `scalar` The scalar to multiply with this matrix.

#### Returns

The product of all elements in the matrix.

#### `public inline void `[`operator*=`](#class_l_e_1_1_matrix_1a8bed57297a907a5c4abebe9c83f26fcf)`(double scalar)`

Multiplies the specified scalar with this matrix.

#### Parameters

- `scalar` The scalar to multiply with this matrix.

#### `public inline `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > `[`operator/`](#class_l_e_1_1_matrix_1a4e3b4b48054ae20172820e57ef656d70)`(double scalar) const`

Returns the quotient of all elements in the matrix.

#### Parameters

- `scalar` The scalar to divide with this matrix.

#### Returns

The quotient of all elements in the matrix.

#### `public inline void `[`operator/=`](#class_l_e_1_1_matrix_1aced81cdb44239bbd08f9df22118a535c)`(double scalar)`

Divides the specified scalar with this matrix.

#### Parameters

- `scalar` The scalar to divide with this matrix.

#### `public inline bool `[`operator==`](#class_l_e_1_1_matrix_1ad888e86ca0b1c789bbbca1338008891f)`(const `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > & other) const`

Checks if the matrix is equal to the specified matrix.

The function checks if the matrix is equal to the specified matrix.

#### Parameters

- `other` The matrix to compare with.

#### Returns

True if the matrix is equal to the specified matrix, false otherwise.

#### `public inline bool `[`operator!=`](#class_l_e_1_1_matrix_1ae3b0e4a035fdf66b00ec32df5af6aaa0)`(const `[`Matrix`](#class_l_e_1_1_matrix)`< WIDTH, HEIGHT, T > & other) const`

Checks if the matrix is not equal to the specified matrix.

The function checks if the matrix is not equal to the specified matrix.

#### Parameters

- `other` The matrix to compare with.

#### Returns

True if the matrix is not equal to the specified matrix, false otherwise.

#### `public inline std::array< T, WIDTH > `[`operator[]`](#class_l_e_1_1_matrix_1ad435c68ec9915711b9e98ad83cf0e3ad)`(int pos) const`

Returns the element at the specified position.

The function returns the element at the specified position.

#### Parameters

- `pos` The position of the element.

#### Returns

The element at the specified position.

#### Exceptions

- `[MatrixError](#class_l_e_1_1_matrix_1_1_matrix_error)` if the position is out of bounds.

#### `public inline std::array< T, WIDTH > & `[`operator[]`](#class_l_e_1_1_matrix_1a0c97bec0d53d76b66bfdff27bf91e92c)`(int pos)`

Returns the element at the specified position.

The function returns the element at the specified position.

#### Parameters

- `pos` The position of the element.

#### Returns

The element at the specified position.

#### Exceptions

- `[MatrixError](#class_l_e_1_1_matrix_1_1_matrix_error)` if the position is out of bounds.

# class `LE::Scene`

Abstract base class representing a scene in the graphical system.

The [Scene](#class_l_e_1_1_scene) class provides an interface for managing scenes, including playing and stopping them. It also includes error handling specific to scenes.

## Summary

| Members                                                                                                                                                     | Descriptions                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `public std::shared_ptr< `[`Ecs`](#class_ecs)`>`[`_ecs`](#class_l_e_1_1_scene_1a685cce0d17871a43089dbf653e137530)                                           | Shared pointer to an ECS (Entity Component [System](#class_system)) instance. |
| `public std::shared_ptr< `[`LE::GUI::Manager`](#class_l_e_1_1_g_u_i_1_1_manager)`>`[`_guiManager`](#class_l_e_1_1_scene_1a26dfdfea459e3f360dba279843905d34) | Shared pointer to the GUI Manager instance.                                   |
| `public std::shared_ptr< `[`LE::EventManager`](#class_l_e_1_1_event_manager)`>`[`_eventManager`](#class_l_e_1_1_scene_1af7aa4d57b5f6ef794aa47db8b376812c)   | Shared pointer to the Event Manager instance.                                 |
| `public  `[`Scene`](#class_l_e_1_1_scene_1a0a7c319afa11ce023a6a769098c63a99)`()`                                                                            | Default constructor for [Scene](#class_l_e_1_1_scene).                        |
| `public virtual  `[`~Scene`](#class_l_e_1_1_scene_1adf753e5ae0267b67efbd38e68da8a686)`() = default`                                                         | Virtual destructor for [Scene](#class_l_e_1_1_scene).                         |
| `public void `[`play`](#class_l_e_1_1_scene_1aadab2311b67cf8c91080f7ca80d3d665)`()`                                                                         | Pure virtual function to play the scene.                                      |
| `public void `[`draw`](#class_l_e_1_1_scene_1af5d25aaaf934f29ac5bda644aa1ac6a2)`()`                                                                         | Function to draw the scene.                                                   |
| `public void `[`stop`](#class_l_e_1_1_scene_1af8b5b81dab98324cdc32169b95294ece)`()`                                                                         | Pure virtual function to stop the scene.                                      |
| `public void `[`init`](#class_l_e_1_1_scene_1adb81881ce34cd570ba1cab54d96fb6c3)`()`                                                                         | Function to initialize the scene.                                             |

## Members

#### `public std::shared_ptr< `[`Ecs`](#class_ecs)`>`[`_ecs`](#class_l_e_1_1_scene_1a685cce0d17871a43089dbf653e137530)

Shared pointer to an ECS (Entity Component [System](#class_system)) instance.

This member variable holds a shared pointer to an ECS instance, which is used to manage entities and components within the scene. Shared pointer to the ECS instance.

#### `public std::shared_ptr< `[`LE::GUI::Manager`](#class_l_e_1_1_g_u_i_1_1_manager)`>`[`_guiManager`](#class_l_e_1_1_scene_1a26dfdfea459e3f360dba279843905d34)

Shared pointer to the GUI Manager instance.

#### `public std::shared_ptr< `[`LE::EventManager`](#class_l_e_1_1_event_manager)`>`[`_eventManager`](#class_l_e_1_1_scene_1af7aa4d57b5f6ef794aa47db8b376812c)

Shared pointer to the Event Manager instance.

#### `public  `[`Scene`](#class_l_e_1_1_scene_1a0a7c319afa11ce023a6a769098c63a99)`()`

Default constructor for [Scene](#class_l_e_1_1_scene).

#### `public virtual  `[`~Scene`](#class_l_e_1_1_scene_1adf753e5ae0267b67efbd38e68da8a686)`() = default`

Virtual destructor for [Scene](#class_l_e_1_1_scene).

#### `public void `[`play`](#class_l_e_1_1_scene_1aadab2311b67cf8c91080f7ca80d3d665)`()`

Pure virtual function to play the scene.

This function must be implemented by derived classes to define the behavior when the scene is played.

#### `public void `[`draw`](#class_l_e_1_1_scene_1af5d25aaaf934f29ac5bda644aa1ac6a2)`()`

Function to draw the scene.

This function is used to draw the scene. It is implemented by the base class to draw the GUI elements of the scene.

#### `public void `[`stop`](#class_l_e_1_1_scene_1af8b5b81dab98324cdc32169b95294ece)`()`

Pure virtual function to stop the scene.

This function must be implemented by derived classes to define the behavior when the scene is stopped.

#### `public void `[`init`](#class_l_e_1_1_scene_1adb81881ce34cd570ba1cab54d96fb6c3)`()`

Function to initialize the scene.

This function is used to initialize the scene. It is implemented by the base class to initialize the GUI elements of the scene.

# class `LE::SceneManager`

Manages scenes within the application.

The [SceneManager](#class_l_e_1_1_scene_manager) class is responsible for managing the lifecycle of scenes, including playing, stopping, and switching between scenes. It maintains a collection of scenes and tracks the current and previous scenes.

This class uses the [SceneManagerError](#class_l_e_1_1_scene_manager_1_1_scene_manager_error) custom exception class to handle errors specific to scene management.

**See also**: [SceneManagerError](#class_l_e_1_1_scene_manager_1_1_scene_manager_error)

## Summary

| Members                                                                                                                                                                            | Descriptions                                                           |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `public  `[`SceneManager`](#class_l_e_1_1_scene_manager_1a01212af68739ebd8c25b39a98a663207)`()`                                                                                    | Constructs a new [SceneManager](#class_l_e_1_1_scene_manager) object.  |
| `public  `[`~SceneManager`](#class_l_e_1_1_scene_manager_1a12ae75e4e6f28b65d157bea55347afbf)`()`                                                                                   | Destructor for the [SceneManager](#class_l_e_1_1_scene_manager) class. |
| `public void `[`play`](#class_l_e_1_1_scene_manager_1ad49d9cd81f3361a307adfc357e9fb18d)`()`                                                                                        | Starts playing the default scene.                                      |
| `public void `[`play`](#class_l_e_1_1_scene_manager_1a3d07ba4d6d0c71bd17b077b90f3b5e52)`(const std::string & sceneName)`                                                           | Starts playing the specified scene.                                    |
| `public void `[`stop`](#class_l_e_1_1_scene_manager_1a596be2cf35f37c78d613336928a5b8c7)`()`                                                                                        | Stops the currently playing scene.                                     |
| `public std::shared_ptr< `[`Scene`](#class_l_e_1_1_scene)`>`[`getCurrentScene`](#class_l_e_1_1_scene_manager_1ae5ccdfada6a2f4a5b17b34770d60dca2)`() const`                         | Gets the current scene.                                                |
| `public std::shared_ptr< `[`Scene`](#class_l_e_1_1_scene)`>`[`getPreviousScene`](#class_l_e_1_1_scene_manager_1a6b1e5fc621a6e9c55a71a623737b0ec5)`() const`                        | Gets the previous scene.                                               |
| `public void `[`addScene`](#class_l_e_1_1_scene_manager_1a0dcfc942f1ded1b9f998b7f714fe9831)`(std::shared_ptr< `[`Scene`](#class_l_e_1_1_scene)` > scene,const std::string & name)` | Adds a new scene to the [SceneManager](#class_l_e_1_1_scene_manager).  |
| `public void `[`removeScene`](#class_l_e_1_1_scene_manager_1a5fbd05592d41728f2a7250c2afb39b5e)`(const std::string & sceneName)`                                                    | Removes a scene from the [SceneManager](#class_l_e_1_1_scene_manager). |
| `public void `[`selectScene`](#class_l_e_1_1_scene_manager_1a274dc42d6109fdfe0083779f82c115e0)`(const std::string & sceneName)`                                                    | Selects a scene to play.                                               |
| `public void `[`init`](#class_l_e_1_1_scene_manager_1ab0bd62f90666770526012a6ee35b0a9f)`()`                                                                                        | Initializes the [SceneManager](#class_l_e_1_1_scene_manager).          |

## Members

#### `public  `[`SceneManager`](#class_l_e_1_1_scene_manager_1a01212af68739ebd8c25b39a98a663207)`()`

Constructs a new [SceneManager](#class_l_e_1_1_scene_manager) object.

This constructor initializes the [SceneManager](#class_l_e_1_1_scene_manager), setting up any necessary resources or configurations required for managing scenes within the application.

#### `public  `[`~SceneManager`](#class_l_e_1_1_scene_manager_1a12ae75e4e6f28b65d157bea55347afbf)`()`

Destructor for the [SceneManager](#class_l_e_1_1_scene_manager) class.

This destructor is responsible for cleaning up resources and performing any necessary cleanup when a [SceneManager](#class_l_e_1_1_scene_manager) object is destroyed.

#### `public void `[`play`](#class_l_e_1_1_scene_manager_1ad49d9cd81f3361a307adfc357e9fb18d)`()`

Starts playing the default scene.

This method initiates the playback of the default scene configured in the scene manager. It should be called when no specific scene needs to be specified.

#### `public void `[`play`](#class_l_e_1_1_scene_manager_1a3d07ba4d6d0c71bd17b077b90f3b5e52)`(const std::string & sceneName)`

Starts playing the specified scene.

This method initiates the playback of a scene identified by its name. It should be called when a specific scene needs to be played.

#### Parameters

- `sceneName` The name of the scene to play. This should match the name of a scene that has been previously added to the scene manager.

#### `public void `[`stop`](#class_l_e_1_1_scene_manager_1a596be2cf35f37c78d613336928a5b8c7)`()`

Stops the currently playing scene.

This method halts the playback of the current scene. It should be called when the scene needs to be stopped, either to switch to another scene or to end playback entirely.

#### `public std::shared_ptr< `[`Scene`](#class_l_e_1_1_scene)`>`[`getCurrentScene`](#class_l_e_1_1_scene_manager_1ae5ccdfada6a2f4a5b17b34770d60dca2)`() const`

Gets the current scene.

#### Returns

A shared pointer to the currently playing scene.

#### `public std::shared_ptr< `[`Scene`](#class_l_e_1_1_scene)`>`[`getPreviousScene`](#class_l_e_1_1_scene_manager_1a6b1e5fc621a6e9c55a71a623737b0ec5)`() const`

Gets the previous scene.

#### Returns

A shared pointer to the previously played scene.

#### `public void `[`addScene`](#class_l_e_1_1_scene_manager_1a0dcfc942f1ded1b9f998b7f714fe9831)`(std::shared_ptr< `[`Scene`](#class_l_e_1_1_scene)` > scene,const std::string & name)`

Adds a new scene to the [SceneManager](#class_l_e_1_1_scene_manager).

This method adds a new scene to the [SceneManager](#class_l_e_1_1_scene_manager), making it available for playback. The scene is identified by a unique name, which can be used to reference the scene when playing or stopping it.

#### Parameters

- `scene` A shared pointer to the scene to add.

- `name` The name to associate with the scene. This name should be unique and used to reference the scene when playing or stopping it.

#### `public void `[`removeScene`](#class_l_e_1_1_scene_manager_1a5fbd05592d41728f2a7250c2afb39b5e)`(const std::string & sceneName)`

Removes a scene from the [SceneManager](#class_l_e_1_1_scene_manager).

This method removes a scene from the [SceneManager](#class_l_e_1_1_scene_manager), making it unavailable for playback. The scene is identified by its name, which should match the name of the scene that was previously added to the [SceneManager](#class_l_e_1_1_scene_manager).

#### Parameters

- `sceneName` The name of the scene to remove.

#### `public void `[`selectScene`](#class_l_e_1_1_scene_manager_1a274dc42d6109fdfe0083779f82c115e0)`(const std::string & sceneName)`

Selects a scene to play.

This method selects a scene to play based on its name. If the scene is not found in the [SceneManager](#class_l_e_1_1_scene_manager), an exception is thrown.

#### Parameters

- `sceneName` The name of the scene to play.

#### `public void `[`init`](#class_l_e_1_1_scene_manager_1ab0bd62f90666770526012a6ee35b0a9f)`()`

Initializes the [SceneManager](#class_l_e_1_1_scene_manager).

This method initializes the [SceneManager](#class_l_e_1_1_scene_manager), setting up any necessary resources or configurations required for managing scenes within the application.

# class `LE::Shader`

The [Shader](#class_l_e_1_1_shader) class is responsible for managing OpenGL shaders.

The [Shader](#class_l_e_1_1_shader) class provides functionalities for compiling and using OpenGL shaders.

All shaders files are stored in `client/assets/shaders/`.

## Summary

| Members                                                                                                                                                                                                                            | Descriptions                                                                                                                           |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `public  `[`Shader`](#class_l_e_1_1_shader_1aadcf9f214619e3be06c792e1c39f9748)`()`                                                                                                                                                 | Construct a new [Shader](#class_l_e_1_1_shader) object This constructor will create a default shader and then call the compile method. |
| `public  `[`Shader`](#class_l_e_1_1_shader_1a8fb6195d66d486122b4c8a920d676c3c)`(const std::string & vertexPath,const std::string & fragmentPath)`                                                                                  | Construct a new [Shader](#class_l_e_1_1_shader) object This constructor will call the compile method with the content of the files.    |
| `public  `[`~Shader`](#class_l_e_1_1_shader_1a53d590b921baa6d0d01b2e1386e1813d)`()`                                                                                                                                                |
| `public void `[`use`](#class_l_e_1_1_shader_1ae0650935ec0a86b3785cd214b48585df)`()`                                                                                                                                                | Use the shader This method will call glUseProgram with the shader ID.                                                                  |
| `public unsigned int `[`getID`](#class_l_e_1_1_shader_1a33aefd7dc7fefee053a09ae008196113)`() const`                                                                                                                                | Get the ID of the shader.                                                                                                              |
| `public void `[`setBool`](#class_l_e_1_1_shader_1aecb6634e806b2bce1a797453f60ede04)`(const std::string & name,bool value) const`                                                                                                   | Set a bool uniform value in the shader.                                                                                                |
| `public void `[`setDouble`](#class_l_e_1_1_shader_1abeca61880feae8c3e0c5f611c2fbb854)`(const std::string & name,double value) const`                                                                                               | Set a double uniform value in the shader.                                                                                              |
| `public void `[`setFloat`](#class_l_e_1_1_shader_1a6e143e289f8947c2072e4b6cc98f06a7)`(const std::string & name,float value) const`                                                                                                 | Set a float uniform value in the shader.                                                                                               |
| `public void `[`setInt`](#class_l_e_1_1_shader_1ae25e9ad2e0e7ff98f039d80d0e7c02c1)`(const std::string & name,int value) const`                                                                                                     | Set a signed int uniform value in the shader.                                                                                          |
| `public template<>` <br/>`void `[`setVec2`](#class_l_e_1_1_shader_1a5c4f25436e76572cb483ff9030c86afc)`(const std::string & name,const `[`LE::Vector2`](#class_l_e_1_1_vector2)`< T > & value) const`                               | Set a vec2 uniform value in the shader.                                                                                                |
| `public template<>` <br/>`void `[`setVec3`](#class_l_e_1_1_shader_1a85415ad00dd02a96712f6e82c3d3b21c)`(const std::string & name,const `[`LE::Vector3`](#class_l_e_1_1_vector3)`< T > & value) const`                               | Set a vec3 uniform value in the shader.                                                                                                |
| `public template<>` <br/>`void `[`setVec4`](#class_l_e_1_1_shader_1a75f7d6c27fe797238d5d2306aabbdd89)`(const std::string & name,const `[`LE::Vector4`](#class_l_e_1_1_vector4)`< T > & value) const`                               | Set a vec4 uniform value in the shader.                                                                                                |
| `public template<>` <br/>`inline void `[`setMat`](#class_l_e_1_1_shader_1aea1d8332baab5b80cfb00fc59ac022a4)`(const std::string & name,const `[`LE::Matrix`](#class_l_e_1_1_matrix)`< DIMENSION, DIMENSION, float > & value) const` | Set a mat uniform value in the shader.                                                                                                 |
| `public void `[`compile`](#class_l_e_1_1_shader_1a2baa93ee03b3fa07cd5d5e25811219c1)`(const std::string & vertexSource,const std::string & fragmentSource)`                                                                         | Compile the shader.                                                                                                                    |
| `public template<>` <br/>`void `[`setVec2`](#class_l_e_1_1_shader_1ae606ccb751266b001673aebb3297bb78)`(const std::string & name,const `[`LE::Vector2`](#class_l_e_1_1_vector2)`< bool > & value) const`                            |
| `public template<>` <br/>`void `[`setVec2`](#class_l_e_1_1_shader_1af98df7beb4d6476a99be9ad132c7f7c1)`(const std::string & name,const `[`LE::Vector2`](#class_l_e_1_1_vector2)`< double > & value) const`                          |
| `public template<>` <br/>`void `[`setVec2`](#class_l_e_1_1_shader_1a6cf3a5c16f1e5ca5741772944265ee54)`(const std::string & name,const `[`LE::Vector2`](#class_l_e_1_1_vector2)`< float > & value) const`                           |
| `public template<>` <br/>`void `[`setVec2`](#class_l_e_1_1_shader_1a51362ef07949d129ecdab14cfa0424a9)`(const std::string & name,const `[`LE::Vector2`](#class_l_e_1_1_vector2)`< int > & value) const`                             |
| `public template<>` <br/>`void `[`setVec3`](#class_l_e_1_1_shader_1a8042be08e13c214d008244cb4d11ed4e)`(const std::string & name,const `[`LE::Vector3`](#class_l_e_1_1_vector3)`< bool > & value) const`                            |
| `public template<>` <br/>`void `[`setVec3`](#class_l_e_1_1_shader_1a7706dcd4cf08aa5abf66b258bcf6409e)`(const std::string & name,const `[`LE::Vector3`](#class_l_e_1_1_vector3)`< double > & value) const`                          |
| `public template<>` <br/>`void `[`setVec3`](#class_l_e_1_1_shader_1a08817db9e23a3c4131f76137af72a4ff)`(const std::string & name,const `[`LE::Vector3`](#class_l_e_1_1_vector3)`< float > & value) const`                           |
| `public template<>` <br/>`void `[`setVec3`](#class_l_e_1_1_shader_1a9d4d1b65e899e5c6c125d3514d3afe96)`(const std::string & name,const `[`LE::Vector3`](#class_l_e_1_1_vector3)`< int > & value) const`                             |
| `public template<>` <br/>`void `[`setVec4`](#class_l_e_1_1_shader_1a59fbe37de5bac0b15ffbab5a2f1d1be9)`(const std::string & name,const `[`LE::Vector4`](#class_l_e_1_1_vector4)`< bool > & value) const`                            |
| `public template<>` <br/>`void `[`setVec4`](#class_l_e_1_1_shader_1aa7b85a3db86f474335364cf78860342b)`(const std::string & name,const `[`LE::Vector4`](#class_l_e_1_1_vector4)`< double > & value) const`                          |
| `public template<>` <br/>`void `[`setVec4`](#class_l_e_1_1_shader_1ae1f2dd377afc7e1b2fbb60d1743a97da)`(const std::string & name,const `[`LE::Vector4`](#class_l_e_1_1_vector4)`< float > & value) const`                           |
| `public template<>` <br/>`void `[`setVec4`](#class_l_e_1_1_shader_1a31d741a4f3d71ca55a20beed276a7c27)`(const std::string & name,const `[`LE::Vector4`](#class_l_e_1_1_vector4)`< int > & value) const`                             |

## Members

#### `public  `[`Shader`](#class_l_e_1_1_shader_1aadcf9f214619e3be06c792e1c39f9748)`()`

Construct a new [Shader](#class_l_e_1_1_shader) object This constructor will create a default shader and then call the compile method.

#### Exceptions

- `[ShaderError](#class_l_e_1_1_shader_1_1_shader_error)` if the shader compilation or linking failed.

#### `public  `[`Shader`](#class_l_e_1_1_shader_1a8fb6195d66d486122b4c8a920d676c3c)`(const std::string & vertexPath,const std::string & fragmentPath)`

Construct a new [Shader](#class_l_e_1_1_shader) object This constructor will call the compile method with the content of the files.

#### Parameters

- `vertexPath` Path to the vertex shader file

- `fragmentPath` Path to the fragment shader file

#### Exceptions

- `[ShaderError](#class_l_e_1_1_shader_1_1_shader_error)` if the shader compilation or linking failed.

#### `public  `[`~Shader`](#class_l_e_1_1_shader_1a53d590b921baa6d0d01b2e1386e1813d)`()`

#### `public void `[`use`](#class_l_e_1_1_shader_1ae0650935ec0a86b3785cd214b48585df)`()`

Use the shader This method will call glUseProgram with the shader ID.

This method should be called before drawing anything.

#### `public unsigned int `[`getID`](#class_l_e_1_1_shader_1a33aefd7dc7fefee053a09ae008196113)`() const`

Get the ID of the shader.

#### Returns

unsigned int The ID of the shader

#### `public void `[`setBool`](#class_l_e_1_1_shader_1aecb6634e806b2bce1a797453f60ede04)`(const std::string & name,bool value) const`

Set a bool uniform value in the shader.

#### Parameters

- `name` The name of the uniform

- `value` The value of the uniform

#### `public void `[`setDouble`](#class_l_e_1_1_shader_1abeca61880feae8c3e0c5f611c2fbb854)`(const std::string & name,double value) const`

Set a double uniform value in the shader.

#### Parameters

- `name` The name of the uniform

- `value` The value of the uniform

#### `public void `[`setFloat`](#class_l_e_1_1_shader_1a6e143e289f8947c2072e4b6cc98f06a7)`(const std::string & name,float value) const`

Set a float uniform value in the shader.

#### Parameters

- `name` The name of the uniform

- `value` The value of the uniform

#### `public void `[`setInt`](#class_l_e_1_1_shader_1ae25e9ad2e0e7ff98f039d80d0e7c02c1)`(const std::string & name,int value) const`

Set a signed int uniform value in the shader.

#### Parameters

- `name` The name of the uniform

- `value` The value of the uniform

#### `public template<>` <br/>`void `[`setVec2`](#class_l_e_1_1_shader_1a5c4f25436e76572cb483ff9030c86afc)`(const std::string & name,const `[`LE::Vector2`](#class_l_e_1_1_vector2)`< T > & value) const`

Set a vec2 uniform value in the shader.

#### Parameters

- `name` The name of the uniform

- `value` The value of the uniform

#### `public template<>` <br/>`void `[`setVec3`](#class_l_e_1_1_shader_1a85415ad00dd02a96712f6e82c3d3b21c)`(const std::string & name,const `[`LE::Vector3`](#class_l_e_1_1_vector3)`< T > & value) const`

Set a vec3 uniform value in the shader.

#### Parameters

- `name` The name of the uniform

- `value` The value of the uniform

#### `public template<>` <br/>`void `[`setVec4`](#class_l_e_1_1_shader_1a75f7d6c27fe797238d5d2306aabbdd89)`(const std::string & name,const `[`LE::Vector4`](#class_l_e_1_1_vector4)`< T > & value) const`

Set a vec4 uniform value in the shader.

#### Parameters

- `name` The name of the uniform

- `value` The value of the uniform

#### `public template<>` <br/>`inline void `[`setMat`](#class_l_e_1_1_shader_1aea1d8332baab5b80cfb00fc59ac022a4)`(const std::string & name,const `[`LE::Matrix`](#class_l_e_1_1_matrix)`< DIMENSION, DIMENSION, float > & value) const`

Set a mat uniform value in the shader.

#### Parameters

- `name` The name of the uniform

- `value` The value of the uniform

#### Parameters

- `DIMENSION` The dimension of the matrix

The matrix must be square

#### `public void `[`compile`](#class_l_e_1_1_shader_1a2baa93ee03b3fa07cd5d5e25811219c1)`(const std::string & vertexSource,const std::string & fragmentSource)`

Compile the shader.

#### Parameters

- `vertexSource` The source code of the vertex shader

- `fragmentSource` The source code of the fragment shader

#### Exceptions

- `[ShaderError](#class_l_e_1_1_shader_1_1_shader_error)` if the shader compilation or linking failed.

#### `public template<>` <br/>`void `[`setVec2`](#class_l_e_1_1_shader_1ae606ccb751266b001673aebb3297bb78)`(const std::string & name,const `[`LE::Vector2`](#class_l_e_1_1_vector2)`< bool > & value) const`

#### `public template<>` <br/>`void `[`setVec2`](#class_l_e_1_1_shader_1af98df7beb4d6476a99be9ad132c7f7c1)`(const std::string & name,const `[`LE::Vector2`](#class_l_e_1_1_vector2)`< double > & value) const`

#### `public template<>` <br/>`void `[`setVec2`](#class_l_e_1_1_shader_1a6cf3a5c16f1e5ca5741772944265ee54)`(const std::string & name,const `[`LE::Vector2`](#class_l_e_1_1_vector2)`< float > & value) const`

#### `public template<>` <br/>`void `[`setVec2`](#class_l_e_1_1_shader_1a51362ef07949d129ecdab14cfa0424a9)`(const std::string & name,const `[`LE::Vector2`](#class_l_e_1_1_vector2)`< int > & value) const`

#### `public template<>` <br/>`void `[`setVec3`](#class_l_e_1_1_shader_1a8042be08e13c214d008244cb4d11ed4e)`(const std::string & name,const `[`LE::Vector3`](#class_l_e_1_1_vector3)`< bool > & value) const`

#### `public template<>` <br/>`void `[`setVec3`](#class_l_e_1_1_shader_1a7706dcd4cf08aa5abf66b258bcf6409e)`(const std::string & name,const `[`LE::Vector3`](#class_l_e_1_1_vector3)`< double > & value) const`

#### `public template<>` <br/>`void `[`setVec3`](#class_l_e_1_1_shader_1a08817db9e23a3c4131f76137af72a4ff)`(const std::string & name,const `[`LE::Vector3`](#class_l_e_1_1_vector3)`< float > & value) const`

#### `public template<>` <br/>`void `[`setVec3`](#class_l_e_1_1_shader_1a9d4d1b65e899e5c6c125d3514d3afe96)`(const std::string & name,const `[`LE::Vector3`](#class_l_e_1_1_vector3)`< int > & value) const`

#### `public template<>` <br/>`void `[`setVec4`](#class_l_e_1_1_shader_1a59fbe37de5bac0b15ffbab5a2f1d1be9)`(const std::string & name,const `[`LE::Vector4`](#class_l_e_1_1_vector4)`< bool > & value) const`

#### `public template<>` <br/>`void `[`setVec4`](#class_l_e_1_1_shader_1aa7b85a3db86f474335364cf78860342b)`(const std::string & name,const `[`LE::Vector4`](#class_l_e_1_1_vector4)`< double > & value) const`

#### `public template<>` <br/>`void `[`setVec4`](#class_l_e_1_1_shader_1ae1f2dd377afc7e1b2fbb60d1743a97da)`(const std::string & name,const `[`LE::Vector4`](#class_l_e_1_1_vector4)`< float > & value) const`

#### `public template<>` <br/>`void `[`setVec4`](#class_l_e_1_1_shader_1a31d741a4f3d71ca55a20beed276a7c27)`(const std::string & name,const `[`LE::Vector4`](#class_l_e_1_1_vector4)`< int > & value) const`

# class `LE::Vector2`

A 2D vector class template.

This class represents a 2D vector with x and y components.

#### Parameters

- `T` The type of the vector components.

The template parameter T must be an arithmetic type.

## Summary

| Members                                                                                                                                                                                                    | Descriptions                                                                               |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `public T `[`x`](#class_l_e_1_1_vector2_1ad55b3482e73dc5c3c67c783b5baa0dec)                                                                                                                                | The x component of the vector.                                                             |
| `public T `[`y`](#class_l_e_1_1_vector2_1ac6dff7064a9af806ba113ba956189b1d)                                                                                                                                | The y component of the vector.                                                             |
| `public inline  `[`Vector2`](#class_l_e_1_1_vector2_1a2b6861e69a3fea72fa88db360eafd89e)`()`                                                                                                                | Constructs a [Vector2](#class_l_e_1_1_vector2) object with default x and y components.     |
| `public inline  `[`Vector2`](#class_l_e_1_1_vector2_1a6b973050d80f6caa223152a0326a02c2)`(const T & x,const T & y)`                                                                                         | Constructs a [Vector2](#class_l_e_1_1_vector2) object with specified x and y components.   |
| `public inline  `[`Vector2`](#class_l_e_1_1_vector2_1a5515129c2d93a5136fe2cf843cd83c31)`(const glm::vec2 & vec)`                                                                                           | Constructs a [Vector2](#class_l_e_1_1_vector2) object from the specified glm::vec2 object. |
| `public  `[`~Vector2`](#class_l_e_1_1_vector2_1ab1132abfdda58539cd201fac33276a16)`() = default`                                                                                                            | Destructor for the [Vector2](#class_l_e_1_1_vector2) object.                               |
| `public inline double `[`length`](#class_l_e_1_1_vector2_1a6f2c1f6ac7f11a82413c2625a0a370a0)`() const`                                                                                                     | Returns the length of the vector.                                                          |
| `public inline double `[`distance`](#class_l_e_1_1_vector2_1a9a50a39aa890af26a9fbae329337313b)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & other) const`                                           | Returns the distance between this vector and another vector.                               |
| `public inline double `[`dot`](#class_l_e_1_1_vector2_1a3895240c039ce11740f89422648993aa)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & other) const`                                                | Returns the dot product of this vector and another vector.                                 |
| `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`cross`](#class_l_e_1_1_vector2_1a5a678af1a336c427dfdeba29df739f4e)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & other) const`          | Returns the cross product of this vector and another vector.                               |
| `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`normalize`](#class_l_e_1_1_vector2_1ac1a2c182a9c4f9497380456e112b84e6)`() const`                                                              | Returns the normalized vector.                                                             |
| `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`faceForward`](#class_l_e_1_1_vector2_1a5a79ee8dd90181b3ca2c719a32fdb83b)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & n) const`        | Returns the face forward vector.                                                           |
| `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`reflect`](#class_l_e_1_1_vector2_1afae9eed7fefb89640832b65a9992ddab)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & n) const`            | Returns the reflection vector.                                                             |
| `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`refract`](#class_l_e_1_1_vector2_1a62fbb695971a1ad0e44bad7481ae4588)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & n,double eta) const` | Returns the refraction vector.                                                             |
| `public inline glm::vec2 `[`toGlmVec2`](#class_l_e_1_1_vector2_1aa46ab114e85aa639fceae38df9af9fa8)`() const`                                                                                               | Returns the [Vector2](#class_l_e_1_1_vector2) object as a glm::vec2 object.                |
| `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`operator+`](#class_l_e_1_1_vector2_1acf6e693f554006d7d754595ba3b08be0)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & other) const`      | Returns the sum of this vector and another vector.                                         |
| `public inline void `[`operator+=`](#class_l_e_1_1_vector2_1a9b6ba05543d6e1b6b04ddbe065f13268)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & other)`                                                 | Adds another vector to this vector.                                                        |
| `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`operator-`](#class_l_e_1_1_vector2_1ab315420dba1268cd9d66593f9d377c55)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & other) const`      | Returns the difference between this vector and another vector.                             |
| `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`operator-`](#class_l_e_1_1_vector2_1a7da6b07660dddc2232e4a5e2ca29bac5)`() const`                                                              | Negates this vector.                                                                       |
| `public inline void `[`operator-=`](#class_l_e_1_1_vector2_1a1b2decbe08a1d0484af7c81cb64ffac4)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & other)`                                                 | Subtracts another vector from this vector.                                                 |
| `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`operator*`](#class_l_e_1_1_vector2_1af3506113e61fb7826557eeb085364b51)`(const T & scalar) const`                                              | Returns the product of this vector and a scalar.                                           |
| `public inline void `[`operator*=`](#class_l_e_1_1_vector2_1a06da575a6722da392c4133b0545aebca)`(const T & scalar)`                                                                                         | Multiplies this vector by a scalar.                                                        |
| `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`operator/`](#class_l_e_1_1_vector2_1acb3f8ce74cf04300d402e69af34912ad)`(const T & scalar) const`                                              | Returns the division of this vector by a scalar.                                           |
| `public inline void `[`operator/=`](#class_l_e_1_1_vector2_1a86d9e1337f5a13b9fe4dbb77bbbb478b)`(const T & scalar)`                                                                                         | Divides this vector by a scalar.                                                           |
| `public inline bool `[`operator==`](#class_l_e_1_1_vector2_1a741308b3c206822826d1ec52a74a7fd1)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & other) const`                                           | Returns true if this vector is equal to another vector.                                    |
| `public inline bool `[`operator!=`](#class_l_e_1_1_vector2_1afe4379967c666388e7c95f1e642133d0)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & other) const`                                           | Returns true if this vector is not equal to another vector.                                |
| `public inline T & `[`operator[]`](#class_l_e_1_1_vector2_1aaf1ad31371b6421d4e1598d87cca0021)`(int index)`                                                                                                 | Returns the component of the vector at the specified index.                                |
| `public inline const T & `[`operator[]`](#class_l_e_1_1_vector2_1a598bd16a133a51e02463fde5cfc7a2ce)`(int index) const`                                                                                     | Returns the component of the vector at the specified index.                                |

## Members

#### `public T `[`x`](#class_l_e_1_1_vector2_1ad55b3482e73dc5c3c67c783b5baa0dec)

The x component of the vector.

#### `public T `[`y`](#class_l_e_1_1_vector2_1ac6dff7064a9af806ba113ba956189b1d)

The y component of the vector.

#### `public inline  `[`Vector2`](#class_l_e_1_1_vector2_1a2b6861e69a3fea72fa88db360eafd89e)`()`

Constructs a [Vector2](#class_l_e_1_1_vector2) object with default x and y components.

The default x and y components are set to 0.

#### `public inline  `[`Vector2`](#class_l_e_1_1_vector2_1a6b973050d80f6caa223152a0326a02c2)`(const T & x,const T & y)`

Constructs a [Vector2](#class_l_e_1_1_vector2) object with specified x and y components.

#### Parameters

- `x` The x component of the vector.

- `y` The y component of the vector.

#### `public inline  `[`Vector2`](#class_l_e_1_1_vector2_1a5515129c2d93a5136fe2cf843cd83c31)`(const glm::vec2 & vec)`

Constructs a [Vector2](#class_l_e_1_1_vector2) object from the specified glm::vec2 object.

#### Parameters

- `vec` The glm::vec2 object.

#### `public  `[`~Vector2`](#class_l_e_1_1_vector2_1ab1132abfdda58539cd201fac33276a16)`() = default`

Destructor for the [Vector2](#class_l_e_1_1_vector2) object.

#### `public inline double `[`length`](#class_l_e_1_1_vector2_1a6f2c1f6ac7f11a82413c2625a0a370a0)`() const`

Returns the length of the vector.

#### Returns

The length of the vector.

#### `public inline double `[`distance`](#class_l_e_1_1_vector2_1a9a50a39aa890af26a9fbae329337313b)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & other) const`

Returns the distance between this vector and another vector.

#### Parameters

- `other` The other vector.

#### Returns

The distance between this vector and the other vector.

#### `public inline double `[`dot`](#class_l_e_1_1_vector2_1a3895240c039ce11740f89422648993aa)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & other) const`

Returns the dot product of this vector and another vector.

#### Parameters

- `other` The other vector.

#### Returns

The dot product of this vector and the other vector.

#### `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`cross`](#class_l_e_1_1_vector2_1a5a678af1a336c427dfdeba29df739f4e)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & other) const`

Returns the cross product of this vector and another vector.

#### Parameters

- `other` The other vector.

#### Returns

The cross product of this vector and the other vector.

#### `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`normalize`](#class_l_e_1_1_vector2_1ac1a2c182a9c4f9497380456e112b84e6)`() const`

Returns the normalized vector.

#### Returns

The normalized vector.

#### `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`faceForward`](#class_l_e_1_1_vector2_1a5a79ee8dd90181b3ca2c719a32fdb83b)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & n) const`

Returns the face forward vector.

#### Parameters

- `n` The normal vector.

#### Returns

The face forward vector.

#### `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`reflect`](#class_l_e_1_1_vector2_1afae9eed7fefb89640832b65a9992ddab)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & n) const`

Returns the reflection vector.

#### Parameters

- `n` The normal vector.

#### Returns

The reflection vector.

#### `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`refract`](#class_l_e_1_1_vector2_1a62fbb695971a1ad0e44bad7481ae4588)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & n,double eta) const`

Returns the refraction vector.

#### Parameters

- `n` The normal vector.

- `eta` The refraction index.

#### `public inline glm::vec2 `[`toGlmVec2`](#class_l_e_1_1_vector2_1aa46ab114e85aa639fceae38df9af9fa8)`() const`

Returns the [Vector2](#class_l_e_1_1_vector2) object as a glm::vec2 object.

#### Returns

The [Vector2](#class_l_e_1_1_vector2) object as a glm::vec2 object.

#### `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`operator+`](#class_l_e_1_1_vector2_1acf6e693f554006d7d754595ba3b08be0)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & other) const`

Returns the sum of this vector and another vector.

#### Parameters

- `other` The other vector.

#### Returns

The sum of this vector and the other vector.

#### `public inline void `[`operator+=`](#class_l_e_1_1_vector2_1a9b6ba05543d6e1b6b04ddbe065f13268)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & other)`

Adds another vector to this vector.

#### Parameters

- `other` The other vector.

#### `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`operator-`](#class_l_e_1_1_vector2_1ab315420dba1268cd9d66593f9d377c55)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & other) const`

Returns the difference between this vector and another vector.

#### Parameters

- `other` The other vector.

#### Returns

The difference between this vector and the other vector.

#### `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`operator-`](#class_l_e_1_1_vector2_1a7da6b07660dddc2232e4a5e2ca29bac5)`() const`

Negates this vector.

#### Returns

The negated vector.

#### `public inline void `[`operator-=`](#class_l_e_1_1_vector2_1a1b2decbe08a1d0484af7c81cb64ffac4)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & other)`

Subtracts another vector from this vector.

#### Parameters

- `other` The other vector.

#### `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`operator*`](#class_l_e_1_1_vector2_1af3506113e61fb7826557eeb085364b51)`(const T & scalar) const`

Returns the product of this vector and a scalar.

#### Parameters

- `scalar` The scalar.

#### Returns

The product of this vector and the scalar.

#### `public inline void `[`operator*=`](#class_l_e_1_1_vector2_1a06da575a6722da392c4133b0545aebca)`(const T & scalar)`

Multiplies this vector by a scalar.

#### Parameters

- `scalar` The scalar.

#### `public inline `[`Vector2`](#class_l_e_1_1_vector2)`< T > `[`operator/`](#class_l_e_1_1_vector2_1acb3f8ce74cf04300d402e69af34912ad)`(const T & scalar) const`

Returns the division of this vector by a scalar.

#### Parameters

- `scalar` The scalar.

#### Returns

The division of this vector by the scalar.

#### `public inline void `[`operator/=`](#class_l_e_1_1_vector2_1a86d9e1337f5a13b9fe4dbb77bbbb478b)`(const T & scalar)`

Divides this vector by a scalar.

#### Parameters

- `scalar` The scalar.

#### `public inline bool `[`operator==`](#class_l_e_1_1_vector2_1a741308b3c206822826d1ec52a74a7fd1)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & other) const`

Returns true if this vector is equal to another vector.

#### Parameters

- `other` The other vector.

#### Returns

True if this vector is equal to the other vector, false otherwise.

#### `public inline bool `[`operator!=`](#class_l_e_1_1_vector2_1afe4379967c666388e7c95f1e642133d0)`(const `[`Vector2`](#class_l_e_1_1_vector2)`< T > & other) const`

Returns true if this vector is not equal to another vector.

#### Parameters

- `other` The other vector.

#### Returns

True if this vector is not equal to the other vector, false otherwise.

#### `public inline T & `[`operator[]`](#class_l_e_1_1_vector2_1aaf1ad31371b6421d4e1598d87cca0021)`(int index)`

Returns the component of the vector at the specified index.

#### Parameters

- `index` The index of the component.

#### Returns

The component of the vector at the specified index.

#### Exceptions

- `[Vector2Error](#class_l_e_1_1_vector2_1_1_vector2_error)` if the index is out of range.

#### `public inline const T & `[`operator[]`](#class_l_e_1_1_vector2_1a598bd16a133a51e02463fde5cfc7a2ce)`(int index) const`

Returns the component of the vector at the specified index.

#### Parameters

- `index` The index of the component.

#### Returns

The component of the vector at the specified index.

#### Exceptions

- `[Vector2Error](#class_l_e_1_1_vector2_1_1_vector2_error)` if the index is out of range.

# class `LE::Vector3`

A 3D vector class template.

This class represents a 3D vector with x, y, and z components.

#### Parameters

- `T` The type of the components of the vector.

The template parameter T must be an arithmetic type.

## Summary

| Members                                                                                                                                                                                                    | Descriptions                                                                                |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `public T `[`x`](#class_l_e_1_1_vector3_1a479fd03136778ec76a61be9610b3907e)                                                                                                                                | The x component of the vector.                                                              |
| `public T `[`y`](#class_l_e_1_1_vector3_1a89ac85c995b6a38ac1dc5136ed24c2c4)                                                                                                                                | The y component of the vector.                                                              |
| `public T `[`z`](#class_l_e_1_1_vector3_1a8ebc3b0000ed601eadb8133658821a79)                                                                                                                                | The z component of the vector.                                                              |
| `public inline  `[`Vector3`](#class_l_e_1_1_vector3_1af38c57b208c114da0ce4e49fe2b5142c)`()`                                                                                                                | Constructs a [Vector3](#class_l_e_1_1_vector3) object with default x, y and z components.   |
| `public inline  `[`Vector3`](#class_l_e_1_1_vector3_1a62975be567aa2578aa51287ef8bf994d)`(const T & x,const T & y,const T & z)`                                                                             | Constructs a [Vector3](#class_l_e_1_1_vector3) object with specified x, y and z components. |
| `public inline  `[`Vector3`](#class_l_e_1_1_vector3_1ae5555fd883669ae5ae8a8e9b00a37f58)`(const glm::vec3 & vec)`                                                                                           | Constructs a [Vector3](#class_l_e_1_1_vector3) object from the specified glm::vec3 object.  |
| `public inline  `[`~Vector3`](#class_l_e_1_1_vector3_1aed4aa761203137859c8ea9e0c25a53b4)`()`                                                                                                               | Destructor for the [Vector3](#class_l_e_1_1_vector3) object.                                |
| `public inline double `[`length`](#class_l_e_1_1_vector3_1a62bdedd5cf0ca85e1e059f74586a77ae)`() const`                                                                                                     | Returns the length of the vector.                                                           |
| `public inline double `[`distance`](#class_l_e_1_1_vector3_1aaab2554016e3718cd307f5ba2770664c)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & other) const`                                           | Returns the distance between this vector and another vector.                                |
| `public inline double `[`dot`](#class_l_e_1_1_vector3_1a2825df2a127d675b0e2122f4bae66ed1)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & other) const`                                                | Returns the dot product of this vector and another vector.                                  |
| `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`cross`](#class_l_e_1_1_vector3_1ae075e1d18e5d0370a1b454cb384994ad)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & other) const`          | Returns the cross product of this vector and another vector.                                |
| `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`normalize`](#class_l_e_1_1_vector3_1a6650c91950ed692371f9a461830f3c69)`() const`                                                              | Returns the normalized version of this vector.                                              |
| `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`faceForward`](#class_l_e_1_1_vector3_1a7bacfc8c0ff9c519228b3155b79510de)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & n) const`        | Returns the face forward vector.                                                            |
| `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`reflect`](#class_l_e_1_1_vector3_1a5a91d470a6737c11dc7fbcd1316bb530)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & n) const`            | Returns the reflection vector.                                                              |
| `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`refract`](#class_l_e_1_1_vector3_1aa8e25f565d9bec7350e965f7830e9986)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & n,double eta) const` | Returns the refraction vector.                                                              |
| `public inline glm::vec3 `[`toGlmVec3`](#class_l_e_1_1_vector3_1ab995e835ae0394893cd7ee2f093ed563)`() const`                                                                                               | Returns the [Vector3](#class_l_e_1_1_vector3) object as a glm::vec3 object.                 |
| `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`operator+`](#class_l_e_1_1_vector3_1adec61f3fd0b99ee3ba4670ae4f6bee3b)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & other) const`      | Returns the sum of this vector and another vector.                                          |
| `public inline void `[`operator+=`](#class_l_e_1_1_vector3_1a213080da372e67e8c01a59dedae08c05)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & other)`                                                 | Adds another vector to this vector.                                                         |
| `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`operator-`](#class_l_e_1_1_vector3_1aa6ae17e3f52b0caacb6e03454a06118b)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & other) const`      | Returns the difference of this vector and another vector.                                   |
| `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`operator-`](#class_l_e_1_1_vector3_1a6a39ec69bef902738db9a06ee4d3f483)`() const`                                                              | Negate this vector.                                                                         |
| `public inline void `[`operator-=`](#class_l_e_1_1_vector3_1a46cf043423811e2626f93d93e386bd5b)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & other)`                                                 | Subtracts another vector from this vector.                                                  |
| `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`operator*`](#class_l_e_1_1_vector3_1ac3a0795639e776c8234deb4858ba491b)`(const T & scalar) const`                                              | Returns the product of this vector and a scalar.                                            |
| `public inline void `[`operator*=`](#class_l_e_1_1_vector3_1a0cab1102fd6a573de6671c6ce898e102)`(const T & scalar)`                                                                                         | Multiplies this vector by a scalar.                                                         |
| `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`operator/`](#class_l_e_1_1_vector3_1a230d7f6ef75915bfbc995587fc6fea1c)`(const T & scalar) const`                                              | Returns the division of this vector by a scalar.                                            |
| `public inline void `[`operator/=`](#class_l_e_1_1_vector3_1aa19bc1925d4aab63d803935e06355b05)`(const T & scalar)`                                                                                         | Divides this vector by a scalar.                                                            |
| `public inline bool `[`operator==`](#class_l_e_1_1_vector3_1a4c61dd456cb4174bde591fe43c1f1fca)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & other) const`                                           | Returns true if this vector is equal to another vector.                                     |
| `public inline bool `[`operator!=`](#class_l_e_1_1_vector3_1a065b421d2baf2768ad3bda3cfd374db8)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & other) const`                                           | Returns true if this vector is not equal to another vector.                                 |
| `public inline T & `[`operator[]`](#class_l_e_1_1_vector3_1a75451bf9555859f3240a913016b86431)`(int index)`                                                                                                 | Returns the component of the vector at the specified index.                                 |
| `public inline const T & `[`operator[]`](#class_l_e_1_1_vector3_1a8ce45cbf3361787255c290625dcd47b2)`(int index) const`                                                                                     | Returns the component of the vector at the specified index.                                 |

## Members

#### `public T `[`x`](#class_l_e_1_1_vector3_1a479fd03136778ec76a61be9610b3907e)

The x component of the vector.

#### `public T `[`y`](#class_l_e_1_1_vector3_1a89ac85c995b6a38ac1dc5136ed24c2c4)

The y component of the vector.

#### `public T `[`z`](#class_l_e_1_1_vector3_1a8ebc3b0000ed601eadb8133658821a79)

The z component of the vector.

#### `public inline  `[`Vector3`](#class_l_e_1_1_vector3_1af38c57b208c114da0ce4e49fe2b5142c)`()`

Constructs a [Vector3](#class_l_e_1_1_vector3) object with default x, y and z components.

The default x, y and z components are set to 0.

#### `public inline  `[`Vector3`](#class_l_e_1_1_vector3_1a62975be567aa2578aa51287ef8bf994d)`(const T & x,const T & y,const T & z)`

Constructs a [Vector3](#class_l_e_1_1_vector3) object with specified x, y and z components.

#### Parameters

- `x` The x component of the vector.

- `y` The y component of the vector.

- `z` The z component of the vector.

#### `public inline  `[`Vector3`](#class_l_e_1_1_vector3_1ae5555fd883669ae5ae8a8e9b00a37f58)`(const glm::vec3 & vec)`

Constructs a [Vector3](#class_l_e_1_1_vector3) object from the specified glm::vec3 object.

#### Parameters

- `vec` The glm::vec3 object.

#### `public inline  `[`~Vector3`](#class_l_e_1_1_vector3_1aed4aa761203137859c8ea9e0c25a53b4)`()`

Destructor for the [Vector3](#class_l_e_1_1_vector3) object.

#### `public inline double `[`length`](#class_l_e_1_1_vector3_1a62bdedd5cf0ca85e1e059f74586a77ae)`() const`

Returns the length of the vector.

#### Returns

The length of the vector.

#### `public inline double `[`distance`](#class_l_e_1_1_vector3_1aaab2554016e3718cd307f5ba2770664c)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & other) const`

Returns the distance between this vector and another vector.

#### Parameters

- `other` The other vector.

#### Returns

The distance between this vector and the other vector.

#### `public inline double `[`dot`](#class_l_e_1_1_vector3_1a2825df2a127d675b0e2122f4bae66ed1)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & other) const`

Returns the dot product of this vector and another vector.

#### Parameters

- `other` The other vector.

#### Returns

The dot product of this vector and the other vector.

#### `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`cross`](#class_l_e_1_1_vector3_1ae075e1d18e5d0370a1b454cb384994ad)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & other) const`

Returns the cross product of this vector and another vector.

#### Parameters

- `other` The other vector.

#### Returns

The cross product of this vector and the other vector.

#### `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`normalize`](#class_l_e_1_1_vector3_1a6650c91950ed692371f9a461830f3c69)`() const`

Returns the normalized version of this vector.

#### Returns

The normalized version of this vector.

#### `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`faceForward`](#class_l_e_1_1_vector3_1a7bacfc8c0ff9c519228b3155b79510de)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & n) const`

Returns the face forward vector.

#### Parameters

- `n` The normal vector.

#### Returns

The face forward vector.

#### `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`reflect`](#class_l_e_1_1_vector3_1a5a91d470a6737c11dc7fbcd1316bb530)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & n) const`

Returns the reflection vector.

#### Parameters

- `n` The normal vector.

#### Returns

The reflection vector.

#### `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`refract`](#class_l_e_1_1_vector3_1aa8e25f565d9bec7350e965f7830e9986)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & n,double eta) const`

Returns the refraction vector.

#### Parameters

- `n` The normal vector.

- `eta` The refraction index.

#### `public inline glm::vec3 `[`toGlmVec3`](#class_l_e_1_1_vector3_1ab995e835ae0394893cd7ee2f093ed563)`() const`

Returns the [Vector3](#class_l_e_1_1_vector3) object as a glm::vec3 object.

#### Returns

The [Vector3](#class_l_e_1_1_vector3) object as a glm::vec3 object.

#### `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`operator+`](#class_l_e_1_1_vector3_1adec61f3fd0b99ee3ba4670ae4f6bee3b)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & other) const`

Returns the sum of this vector and another vector.

#### Parameters

- `other` The other vector.

#### Returns

The sum of this vector and the other vector.

#### `public inline void `[`operator+=`](#class_l_e_1_1_vector3_1a213080da372e67e8c01a59dedae08c05)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & other)`

Adds another vector to this vector.

#### Parameters

- `other` The other vector.

#### `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`operator-`](#class_l_e_1_1_vector3_1aa6ae17e3f52b0caacb6e03454a06118b)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & other) const`

Returns the difference of this vector and another vector.

#### Parameters

- `other` The other vector.

#### Returns

The difference of this vector and the other vector.

#### `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`operator-`](#class_l_e_1_1_vector3_1a6a39ec69bef902738db9a06ee4d3f483)`() const`

Negate this vector.

#### Returns

The negated vector.

#### `public inline void `[`operator-=`](#class_l_e_1_1_vector3_1a46cf043423811e2626f93d93e386bd5b)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & other)`

Subtracts another vector from this vector.

#### Parameters

- `other` The other vector.

#### `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`operator*`](#class_l_e_1_1_vector3_1ac3a0795639e776c8234deb4858ba491b)`(const T & scalar) const`

Returns the product of this vector and a scalar.

#### Parameters

- `scalar` The scalar.

#### Returns

The product of this vector and the scalar.

#### `public inline void `[`operator*=`](#class_l_e_1_1_vector3_1a0cab1102fd6a573de6671c6ce898e102)`(const T & scalar)`

Multiplies this vector by a scalar.

#### Parameters

- `scalar` The scalar.

#### `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`operator/`](#class_l_e_1_1_vector3_1a230d7f6ef75915bfbc995587fc6fea1c)`(const T & scalar) const`

Returns the division of this vector by a scalar.

#### Parameters

- `scalar` The scalar.

#### Returns

The division of this vector by the scalar.

#### `public inline void `[`operator/=`](#class_l_e_1_1_vector3_1aa19bc1925d4aab63d803935e06355b05)`(const T & scalar)`

Divides this vector by a scalar.

#### Parameters

- `scalar` The scalar.

#### `public inline bool `[`operator==`](#class_l_e_1_1_vector3_1a4c61dd456cb4174bde591fe43c1f1fca)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & other) const`

Returns true if this vector is equal to another vector.

#### Parameters

- `other` The other vector.

#### Returns

True if this vector is equal to the other vector, false otherwise.

#### `public inline bool `[`operator!=`](#class_l_e_1_1_vector3_1a065b421d2baf2768ad3bda3cfd374db8)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & other) const`

Returns true if this vector is not equal to another vector.

#### Parameters

- `other` The other vector.

#### Returns

True if this vector is not equal to the other vector, false otherwise.

#### `public inline T & `[`operator[]`](#class_l_e_1_1_vector3_1a75451bf9555859f3240a913016b86431)`(int index)`

Returns the component of the vector at the specified index.

#### Parameters

- `index` The index of the component.

#### Returns

The component of the vector at the specified index.

#### Exceptions

- `Vector2Error` if the index is out of range.

#### `public inline const T & `[`operator[]`](#class_l_e_1_1_vector3_1a8ce45cbf3361787255c290625dcd47b2)`(int index) const`

Returns the component of the vector at the specified index.

#### Parameters

- `index` The index of the component.

#### Returns

The component of the vector at the specified index.

#### Exceptions

- `Vector2Error` if the index is out of range.

# class `LE::Vector4`

A 4D vector class template.

This class represents a 4D vector with x, y, z and w components.

#### Parameters

- `T` The type of the components of the vector.

The template parameter T must be an arithmetic type.

## Summary

| Members                                                                                                                                                                                                    | Descriptions                                                                                   |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `public T `[`x`](#class_l_e_1_1_vector4_1ad9e6ae2fbe94a2faad82317e02b7f8a7)                                                                                                                                | The x component of the vector.                                                                 |
| `public T `[`y`](#class_l_e_1_1_vector4_1aac6bc8c488ff2309e72302eb2c0e620b)                                                                                                                                | The y component of the vector.                                                                 |
| `public T `[`z`](#class_l_e_1_1_vector4_1a42c29bbb1e9077ef8b3d988a424a56c3)                                                                                                                                | The z component of the vector.                                                                 |
| `public T `[`w`](#class_l_e_1_1_vector4_1af8778d1ade7e629ea0ac14232e2c6522)                                                                                                                                | The w component of the vector.                                                                 |
| `public inline  `[`Vector4`](#class_l_e_1_1_vector4_1ad6e8992223a358a86af7080f658b8ba6)`()`                                                                                                                | Constructs a [Vector4](#class_l_e_1_1_vector4) object with default x, y, z and w components.   |
| `public inline  `[`Vector4`](#class_l_e_1_1_vector4_1ac3bde7a0601263c221c23df9b889dbd6)`(const T & x,const T & y,const T & z,const T & w)`                                                                 | Constructs a [Vector4](#class_l_e_1_1_vector4) object with specified x, y, z and w components. |
| `public inline  `[`Vector4`](#class_l_e_1_1_vector4_1a2862a417359a49786b274a9ee9b0eb88)`(const glm::vec4 & vec)`                                                                                           | Constructs a [Vector4](#class_l_e_1_1_vector4) object from the specified glm::vec4 object.     |
| `public inline  `[`~Vector4`](#class_l_e_1_1_vector4_1abad65435b3648af2a42a3120fa53cd15)`()`                                                                                                               | Destructor for the [Vector4](#class_l_e_1_1_vector4) object.                                   |
| `public inline double `[`length`](#class_l_e_1_1_vector4_1a4f29fef48843d687e279ce54b6df11b0)`() const`                                                                                                     | Returns the length of the vector.                                                              |
| `public inline double `[`distance`](#class_l_e_1_1_vector4_1af1f7e795a8a0c8bac9c46d81482ce788)`(const `[`Vector4`](#class_l_e_1_1_vector4)`< T > & other) const`                                           | Returns the distance between this vector and another vector.                                   |
| `public inline double `[`dot`](#class_l_e_1_1_vector4_1aafb596e5202d5930ea457eaa6e522365)`(const `[`Vector4`](#class_l_e_1_1_vector4)`< T > & other) const`                                                | Returns the dot product of this vector and another vector.                                     |
| `public inline `[`Vector4`](#class_l_e_1_1_vector4)`< T > `[`cross`](#class_l_e_1_1_vector4_1a13c12bedc66addd584f5695e45e7bebe)`(const `[`Vector4`](#class_l_e_1_1_vector4)`< T > & other) const`          | Returns the cross product of this vector and another vector.                                   |
| `public inline `[`Vector4`](#class_l_e_1_1_vector4)`< T > `[`normalize`](#class_l_e_1_1_vector4_1a7355d07cee152d612c2c74d83f297509)`() const`                                                              | Normalizes the vector.                                                                         |
| `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`faceForward`](#class_l_e_1_1_vector4_1a99c46c41f507a34e0a2a65c7dbb513ef)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & n) const`        | Returns the face forward vector.                                                               |
| `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`reflect`](#class_l_e_1_1_vector4_1a0e78097358c71ac8df7c51676f31ff1a)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & n) const`            | Returns the reflection vector.                                                                 |
| `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`refract`](#class_l_e_1_1_vector4_1ae2418de92ab2a2d525bdd622458fd8b7)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & n,double eta) const` | Returns the refraction vector.                                                                 |
| `public inline glm::vec4 `[`toGlmVec4`](#class_l_e_1_1_vector4_1af3263abc0e14645aacfb74dd5e2ff35b)`() const`                                                                                               | Returns the [Vector4](#class_l_e_1_1_vector4) object as a glm::vec4 object.                    |
| `public inline `[`Vector4`](#class_l_e_1_1_vector4)`< T > `[`operator+`](#class_l_e_1_1_vector4_1a3f27b6d708de3777729bacb5c9dd8ee8)`(const `[`Vector4`](#class_l_e_1_1_vector4)`< T > & other) const`      | Returns the sum of this vector and another vector.                                             |
| `public inline void `[`operator+=`](#class_l_e_1_1_vector4_1a1e96cf919520d13554a87f6c0216b617)`(const `[`Vector4`](#class_l_e_1_1_vector4)`< T > & other)`                                                 | Adds another vector to this vector.                                                            |
| `public inline `[`Vector4`](#class_l_e_1_1_vector4)`< T > `[`operator-`](#class_l_e_1_1_vector4_1aa8367a442ad61c4bf056857c6d62c962)`(const `[`Vector4`](#class_l_e_1_1_vector4)`< T > & other) const`      | Returns the difference of this vector and another vector.                                      |
| `public inline `[`Vector4`](#class_l_e_1_1_vector4)`< T > `[`operator-`](#class_l_e_1_1_vector4_1adef9576221d782e200fb0d7ba2914bb1)`() const`                                                              | Negate this vector.                                                                            |
| `public inline void `[`operator-=`](#class_l_e_1_1_vector4_1a6bc70f5d8cdc78c71c10435eda1d767c)`(const `[`Vector4`](#class_l_e_1_1_vector4)`< T > & other)`                                                 | Subtracts another vector from this vector.                                                     |
| `public inline `[`Vector4`](#class_l_e_1_1_vector4)`< T > `[`operator*`](#class_l_e_1_1_vector4_1af9bda12b7c86aab9f4d71af7d5296b10)`(const T & scalar) const`                                              | Returns the product of this vector and a scalar.                                               |
| `public inline void `[`operator*=`](#class_l_e_1_1_vector4_1ac777e415c808e7f6aa598a4c65acc306)`(const T & scalar)`                                                                                         | Multiplies this vector by a scalar.                                                            |
| `public inline `[`Vector4`](#class_l_e_1_1_vector4)`< T > `[`operator/`](#class_l_e_1_1_vector4_1a72fc86e86394076dfab0d3105bf42c33)`(const T & scalar) const`                                              | Returns the division of this vector by a scalar.                                               |
| `public inline void `[`operator/=`](#class_l_e_1_1_vector4_1a1c8d764d56cf9dd37972a4051b3cf5fa)`(const T & scalar)`                                                                                         | Divides this vector by a scalar.                                                               |
| `public inline bool `[`operator==`](#class_l_e_1_1_vector4_1a6fb75820286c722daaee1ad37bc39f8f)`(const `[`Vector4`](#class_l_e_1_1_vector4)`< T > & other) const`                                           | Returns true if this vector is equal to another vector.                                        |
| `public inline bool `[`operator!=`](#class_l_e_1_1_vector4_1ab3ee46ac61d8865c12a8469cbf736ca1)`(const `[`Vector4`](#class_l_e_1_1_vector4)`< T > & other) const`                                           | Returns true if this vector is not equal to another vector.                                    |
| `public inline T & `[`operator[]`](#class_l_e_1_1_vector4_1a5754a66518a1d65f78534de167811715)`(int index)`                                                                                                 | Returns the component of the vector at the specified index.                                    |
| `public inline T & `[`operator[]`](#class_l_e_1_1_vector4_1aa637ebd5993ee39a4c1b0d2a02adbad9)`(int index) const`                                                                                           | Returns the component of the vector at the specified index.                                    |

## Members

#### `public T `[`x`](#class_l_e_1_1_vector4_1ad9e6ae2fbe94a2faad82317e02b7f8a7)

The x component of the vector.

#### `public T `[`y`](#class_l_e_1_1_vector4_1aac6bc8c488ff2309e72302eb2c0e620b)

The y component of the vector.

#### `public T `[`z`](#class_l_e_1_1_vector4_1a42c29bbb1e9077ef8b3d988a424a56c3)

The z component of the vector.

#### `public T `[`w`](#class_l_e_1_1_vector4_1af8778d1ade7e629ea0ac14232e2c6522)

The w component of the vector.

#### `public inline  `[`Vector4`](#class_l_e_1_1_vector4_1ad6e8992223a358a86af7080f658b8ba6)`()`

Constructs a [Vector4](#class_l_e_1_1_vector4) object with default x, y, z and w components.

The default x and y components are set to 0.

#### `public inline  `[`Vector4`](#class_l_e_1_1_vector4_1ac3bde7a0601263c221c23df9b889dbd6)`(const T & x,const T & y,const T & z,const T & w)`

Constructs a [Vector4](#class_l_e_1_1_vector4) object with specified x, y, z and w components.

#### Parameters

- `x` The x component of the vector.

- `y` The y component of the vector.

- `z` The z component of the vector.

- `w` The w component of the vector.

#### `public inline  `[`Vector4`](#class_l_e_1_1_vector4_1a2862a417359a49786b274a9ee9b0eb88)`(const glm::vec4 & vec)`

Constructs a [Vector4](#class_l_e_1_1_vector4) object from the specified glm::vec4 object.

#### Parameters

- `vec` The glm::vec4 object.

#### `public inline  `[`~Vector4`](#class_l_e_1_1_vector4_1abad65435b3648af2a42a3120fa53cd15)`()`

Destructor for the [Vector4](#class_l_e_1_1_vector4) object.

#### `public inline double `[`length`](#class_l_e_1_1_vector4_1a4f29fef48843d687e279ce54b6df11b0)`() const`

Returns the length of the vector.

#### Returns

The length of the vector.

#### `public inline double `[`distance`](#class_l_e_1_1_vector4_1af1f7e795a8a0c8bac9c46d81482ce788)`(const `[`Vector4`](#class_l_e_1_1_vector4)`< T > & other) const`

Returns the distance between this vector and another vector.

#### Parameters

- `other` The other vector.

#### Returns

The distance between this vector and the other vector.

#### `public inline double `[`dot`](#class_l_e_1_1_vector4_1aafb596e5202d5930ea457eaa6e522365)`(const `[`Vector4`](#class_l_e_1_1_vector4)`< T > & other) const`

Returns the dot product of this vector and another vector.

#### Parameters

- `other` The other vector.

#### Returns

The dot product of this vector and the other vector.

#### `public inline `[`Vector4`](#class_l_e_1_1_vector4)`< T > `[`cross`](#class_l_e_1_1_vector4_1a13c12bedc66addd584f5695e45e7bebe)`(const `[`Vector4`](#class_l_e_1_1_vector4)`< T > & other) const`

Returns the cross product of this vector and another vector.

#### Parameters

- `other` The other vector.

#### Returns

The cross product of this vector and the other vector.

#### `public inline `[`Vector4`](#class_l_e_1_1_vector4)`< T > `[`normalize`](#class_l_e_1_1_vector4_1a7355d07cee152d612c2c74d83f297509)`() const`

Normalizes the vector.

#### Returns

The normalized vector.

#### `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`faceForward`](#class_l_e_1_1_vector4_1a99c46c41f507a34e0a2a65c7dbb513ef)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & n) const`

Returns the face forward vector.

#### Parameters

- `n` The normal vector.

#### Returns

The face forward vector.

#### `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`reflect`](#class_l_e_1_1_vector4_1a0e78097358c71ac8df7c51676f31ff1a)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & n) const`

Returns the reflection vector.

#### Parameters

- `n` The normal vector.

#### Returns

The reflection vector.

#### `public inline `[`Vector3`](#class_l_e_1_1_vector3)`< T > `[`refract`](#class_l_e_1_1_vector4_1ae2418de92ab2a2d525bdd622458fd8b7)`(const `[`Vector3`](#class_l_e_1_1_vector3)`< T > & n,double eta) const`

Returns the refraction vector.

#### Parameters

- `n` The normal vector.

- `eta` The refraction index.

#### `public inline glm::vec4 `[`toGlmVec4`](#class_l_e_1_1_vector4_1af3263abc0e14645aacfb74dd5e2ff35b)`() const`

Returns the [Vector4](#class_l_e_1_1_vector4) object as a glm::vec4 object.

#### Returns

The [Vector4](#class_l_e_1_1_vector4) object as a glm::vec4 object.

#### `public inline `[`Vector4`](#class_l_e_1_1_vector4)`< T > `[`operator+`](#class_l_e_1_1_vector4_1a3f27b6d708de3777729bacb5c9dd8ee8)`(const `[`Vector4`](#class_l_e_1_1_vector4)`< T > & other) const`

Returns the sum of this vector and another vector.

#### Parameters

- `other` The other vector.

#### Returns

The sum of this vector and the other vector.

#### `public inline void `[`operator+=`](#class_l_e_1_1_vector4_1a1e96cf919520d13554a87f6c0216b617)`(const `[`Vector4`](#class_l_e_1_1_vector4)`< T > & other)`

Adds another vector to this vector.

#### Parameters

- `other` The other vector.

#### `public inline `[`Vector4`](#class_l_e_1_1_vector4)`< T > `[`operator-`](#class_l_e_1_1_vector4_1aa8367a442ad61c4bf056857c6d62c962)`(const `[`Vector4`](#class_l_e_1_1_vector4)`< T > & other) const`

Returns the difference of this vector and another vector.

#### Parameters

- `other` The other vector.

#### Returns

The difference of this vector and the other vector.

#### `public inline `[`Vector4`](#class_l_e_1_1_vector4)`< T > `[`operator-`](#class_l_e_1_1_vector4_1adef9576221d782e200fb0d7ba2914bb1)`() const`

Negate this vector.

#### Returns

The negated vector.

#### `public inline void `[`operator-=`](#class_l_e_1_1_vector4_1a6bc70f5d8cdc78c71c10435eda1d767c)`(const `[`Vector4`](#class_l_e_1_1_vector4)`< T > & other)`

Subtracts another vector from this vector.

#### Parameters

- `other` The other vector.

#### `public inline `[`Vector4`](#class_l_e_1_1_vector4)`< T > `[`operator*`](#class_l_e_1_1_vector4_1af9bda12b7c86aab9f4d71af7d5296b10)`(const T & scalar) const`

Returns the product of this vector and a scalar.

#### Parameters

- `scalar` The scalar.

#### Returns

The product of this vector and the scalar.

#### `public inline void `[`operator*=`](#class_l_e_1_1_vector4_1ac777e415c808e7f6aa598a4c65acc306)`(const T & scalar)`

Multiplies this vector by a scalar.

#### Parameters

- `scalar` The scalar.

#### `public inline `[`Vector4`](#class_l_e_1_1_vector4)`< T > `[`operator/`](#class_l_e_1_1_vector4_1a72fc86e86394076dfab0d3105bf42c33)`(const T & scalar) const`

Returns the division of this vector by a scalar.

#### Parameters

- `scalar` The scalar.

#### Returns

The division of this vector by the scalar.

#### `public inline void `[`operator/=`](#class_l_e_1_1_vector4_1a1c8d764d56cf9dd37972a4051b3cf5fa)`(const T & scalar)`

Divides this vector by a scalar.

#### Parameters

- `scalar` The scalar.

#### `public inline bool `[`operator==`](#class_l_e_1_1_vector4_1a6fb75820286c722daaee1ad37bc39f8f)`(const `[`Vector4`](#class_l_e_1_1_vector4)`< T > & other) const`

Returns true if this vector is equal to another vector.

#### Parameters

- `other` The other vector.

#### Returns

True if this vector is equal to the other vector, false otherwise.

#### `public inline bool `[`operator!=`](#class_l_e_1_1_vector4_1ab3ee46ac61d8865c12a8469cbf736ca1)`(const `[`Vector4`](#class_l_e_1_1_vector4)`< T > & other) const`

Returns true if this vector is not equal to another vector.

#### Parameters

- `other` The other vector.

#### Returns

True if this vector is not equal to the other vector, false otherwise.

#### `public inline T & `[`operator[]`](#class_l_e_1_1_vector4_1a5754a66518a1d65f78534de167811715)`(int index)`

Returns the component of the vector at the specified index.

#### Parameters

- `index` The index of the component.

#### Returns

The component of the vector at the specified index.

#### Exceptions

- `Vector2Error` if the index is out of range.

#### `public inline T & `[`operator[]`](#class_l_e_1_1_vector4_1aa637ebd5993ee39a4c1b0d2a02adbad9)`(int index) const`

Returns the component of the vector at the specified index.

#### Parameters

- `index` The index of the component.

#### Returns

The component of the vector at the specified index.

#### Exceptions

- `Vector2Error` if the index is out of range.

# class `LE::Window`

The [Window](#class_l_e_1_1_window) class is responsible for creating and managing a graphical window.

The [Window](#class_l_e_1_1_window) class provides functionalities for rendering scenes and handling window events.

## Summary

| Members                                                                                                                                          | Descriptions                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `public  `[`Window`](#class_l_e_1_1_window_1aea5bf7651b2a11f1f2a66386ef1c8837)`(const std::string & title,std::size_t width,std::size_t height)` | Constructs a [Window](#class_l_e_1_1_window) object with the specified title, width, and height. |
| `public  `[`~Window`](#class_l_e_1_1_window_1a86acbf11f1ba1605c3be1c1b38171c09)`()`                                                              | Destructor for the [Window](#class_l_e_1_1_window) object.                                       |
| `public void `[`render`](#class_l_e_1_1_window_1a146ff957480c5c25562511512d510ba6)`(std::shared_ptr< `[`Scene`](#class_l_e_1_1_scene)` > scene)` | Renders the specified scene in the window.                                                       |
| `public bool `[`isOpen`](#class_l_e_1_1_window_1ad2e4e728d73e6bbc090e7e770ac45e6a)`()`                                                           | Checks if the window is open.                                                                    |
| `public void `[`close`](#class_l_e_1_1_window_1a70330c9b2fe40cd644e380c32c0745fe)`()`                                                            | Close the window.                                                                                |
| `public void `[`setFramerateLimit`](#class_l_e_1_1_window_1a914ea4e40a923055811b653fdcec876f)`(std::size_t limit)`                               | Sets the frame rate limit for the window.                                                        |
| `public void `[`clear`](#class_l_e_1_1_window_1a6524a040fe62e63b6d5cdc9a6e5f3e59)`()`                                                            | Clears the window to the specified color.                                                        |
| `public void `[`setClearColor`](#class_l_e_1_1_window_1ae5fa4966a04c4130a8ae581f4ffd13fb)`(`[`Color`](#class_l_e_1_1_color)` * color)`           | Sets the clear color for the window.                                                             |
| `public GLFWwindow * `[`getWindow`](#class_l_e_1_1_window_1a1c982e992d188e06bef76568fda775d3)`()`                                                | Gets the GLFW window pointer.                                                                    |

## Members

#### `public  `[`Window`](#class_l_e_1_1_window_1aea5bf7651b2a11f1f2a66386ef1c8837)`(const std::string & title,std::size_t width,std::size_t height)`

Constructs a [Window](#class_l_e_1_1_window) object with the specified title, width, and height.

#### Parameters

- `title` The title of the window.

- `width` The width of the window.

- `height` The height of the window.

#### `public  `[`~Window`](#class_l_e_1_1_window_1a86acbf11f1ba1605c3be1c1b38171c09)`()`

Destructor for the [Window](#class_l_e_1_1_window) object.

#### `public void `[`render`](#class_l_e_1_1_window_1a146ff957480c5c25562511512d510ba6)`(std::shared_ptr< `[`Scene`](#class_l_e_1_1_scene)` > scene)`

Renders the specified scene in the window.

#### Parameters

- `scene` A shared pointer to the scene to be rendered.

#### `public bool `[`isOpen`](#class_l_e_1_1_window_1ad2e4e728d73e6bbc090e7e770ac45e6a)`()`

Checks if the window is open.

#### Returns

True if the window is open, false otherwise.

#### `public void `[`close`](#class_l_e_1_1_window_1a70330c9b2fe40cd644e380c32c0745fe)`()`

Close the window.

#### `public void `[`setFramerateLimit`](#class_l_e_1_1_window_1a914ea4e40a923055811b653fdcec876f)`(std::size_t limit)`

Sets the frame rate limit for the window.

#### Parameters

- `limit` The frame rate limit.

#### `public void `[`clear`](#class_l_e_1_1_window_1a6524a040fe62e63b6d5cdc9a6e5f3e59)`()`

Clears the window to the specified color.

#### Parameters

- `color` The color to clear the window to (default is black).

#### `public void `[`setClearColor`](#class_l_e_1_1_window_1ae5fa4966a04c4130a8ae581f4ffd13fb)`(`[`Color`](#class_l_e_1_1_color)` * color)`

Sets the clear color for the window.

#### Parameters

- `color` The color to set as the clear color.

#### `public GLFWwindow * `[`getWindow`](#class_l_e_1_1_window_1a1c982e992d188e06bef76568fda775d3)`()`

Gets the GLFW window pointer.

#### Returns

The GLFW window pointer.

# struct `LE::Key`

Represents a key event.

The [Key](#struct_l_e_1_1_key) struct represents a key event, including the input source, key code, and event type. It includes the following values:

- input: The input source of the event.

- key: The key code of the event.

- type: The type of the event.

- \_alreadyPressed: A boolean value indicating whether the key was already pressed.

## Summary

| Members                                                                                                                                         | Descriptions |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| `public `[`Input`](#_event_manager_8hpp_1a86857615d58faee7e56423da77db2c6f)` `[`input`](#struct_l_e_1_1_key_1a858af223257903f1f44a87db61b9aaee) |
| `public int `[`key`](#struct_l_e_1_1_key_1aaac50c7a80c137d1c42d35ce2dbf3b96)                                                                    |
| `public `[`Type`](#_event_manager_8hpp_1a6a38d5ec26795c109be9ba947245eef4)` `[`type`](#struct_l_e_1_1_key_1ad0eea4ace8db9bd84e5f5928b1a159dd)   |
| `public bool `[`_alreadyPressed`](#struct_l_e_1_1_key_1a9fcf89cdb72c2a3f415c360a00424bfa)                                                       |

## Members

#### `public `[`Input`](#_event_manager_8hpp_1a86857615d58faee7e56423da77db2c6f)` `[`input`](#struct_l_e_1_1_key_1a858af223257903f1f44a87db61b9aaee)

#### `public int `[`key`](#struct_l_e_1_1_key_1aaac50c7a80c137d1c42d35ce2dbf3b96)

#### `public `[`Type`](#_event_manager_8hpp_1a6a38d5ec26795c109be9ba947245eef4)` `[`type`](#struct_l_e_1_1_key_1ad0eea4ace8db9bd84e5f5928b1a159dd)

#### `public bool `[`_alreadyPressed`](#struct_l_e_1_1_key_1a9fcf89cdb72c2a3f415c360a00424bfa)

# struct `LE::Status`

Represents the status of an operation.

The [Status](#struct_l_e_1_1_status) struct represents the status of an operation, such as success or failure. It includes the following values:

- success: A boolean value indicating whether the operation was successful.

- message: A string message providing additional information about the operation.

## Summary

| Members                                                                                     | Descriptions |
| ------------------------------------------------------------------------------------------- | ------------ |
| `public bool `[`success`](#struct_l_e_1_1_status_1a6e321bf1799a222576bc4d3c6b2fa750)        |
| `public std::string `[`message`](#struct_l_e_1_1_status_1a68597a446d7ca475d50ddb8b0804abe6) |

## Members

#### `public bool `[`success`](#struct_l_e_1_1_status_1a6e321bf1799a222576bc4d3c6b2fa750)

#### `public std::string `[`message`](#struct_l_e_1_1_status_1a68597a446d7ca475d50ddb8b0804abe6)

# namespace `LE::GUI`

## Summary

| Members                                                                  | Descriptions                                                                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| `class `[`LE::GUI::Button`](#class_l_e_1_1_g_u_i_1_1_button)             | The [Button](#class_l_e_1_1_g_u_i_1_1_button) class represents a button in the GUI.                                       |
| `class `[`LE::GUI::Component`](#class_l_e_1_1_g_u_i_1_1_component)       | Abstract base class representing a GUI component.                                                                         |
| `class `[`LE::GUI::Container`](#class_l_e_1_1_g_u_i_1_1_container)       | Abstract base class representing a GUI container.                                                                         |
| `class `[`LE::GUI::Font`](#class_l_e_1_1_g_u_i_1_1_font)                 | The [Font](#class_l_e_1_1_g_u_i_1_1_font) class is responsible for managing fonts in the graphical system.                |
| `class `[`LE::GUI::Interactable`](#class_l_e_1_1_g_u_i_1_1_interactable) | Interface for interactable GUI objects.                                                                                   |
| `class `[`LE::GUI::Manager`](#class_l_e_1_1_g_u_i_1_1_manager)           | The [Manager](#class_l_e_1_1_g_u_i_1_1_manager) class is responsible for managing GUI components in the graphical system. |
| `class `[`LE::GUI::Text`](#class_l_e_1_1_g_u_i_1_1_text)                 | The [Text](#class_l_e_1_1_g_u_i_1_1_text) class is responsible for managing text in the graphical system.                 |
| `class `[`LE::GUI::TextField`](#class_l_e_1_1_g_u_i_1_1_text_field)      |

# class `LE::GUI::Button`

```
class LE::GUI::Button
  : public LE::GUI::Interactable
```

The [Button](#class_l_e_1_1_g_u_i_1_1_button) class represents a button in the GUI.

The [Button](#class_l_e_1_1_g_u_i_1_1_button) class is a subclass of the [Interactable](#class_l_e_1_1_g_u_i_1_1_interactable) class and represents a button in the GUI.

## Summary

| Members                                                                                                                                                                                                                                                    | Descriptions                                                        |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `public  `[`Button`](#class_l_e_1_1_g_u_i_1_1_button_1a5162f93dfbaa582e73df6040c426f8d0)`(float x,float y,float width,float height,const std::string & content,`[`Color`](#class_l_e_1_1_color)` * bgColor,`[`Color`](#class_l_e_1_1_color)` * textColor)` | Constructs a new [Button](#class_l_e_1_1_g_u_i_1_1_button) object.  |
| `public  `[`~Button`](#class_l_e_1_1_g_u_i_1_1_button_1ad0648a8aa6e3aac2946e2b66b82416e0)`()`                                                                                                                                                              | Destructor for the [Button](#class_l_e_1_1_g_u_i_1_1_button) class. |
| `public virtual void `[`draw`](#class_l_e_1_1_g_u_i_1_1_button_1ac3327e82a335d4a459e2a5af1d20a9aa)`()`                                                                                                                                                     | Function to draw the button.                                        |

## Members

#### `public  `[`Button`](#class_l_e_1_1_g_u_i_1_1_button_1a5162f93dfbaa582e73df6040c426f8d0)`(float x,float y,float width,float height,const std::string & content,`[`Color`](#class_l_e_1_1_color)` * bgColor,`[`Color`](#class_l_e_1_1_color)` * textColor)`

Constructs a new [Button](#class_l_e_1_1_g_u_i_1_1_button) object.

This constructor initializes the [Button](#class_l_e_1_1_g_u_i_1_1_button) object with the specified position, size, content, background color, and text color.

#### Parameters

- `x` The x-coordinate of the button.

- `y` The y-coordinate of the button.

- `width` The width of the button.

- `height` The height of the button.

- `content` The content of the button.

- `bgColor` The background color of the button.

- `textColor` The text color of the button.

#### `public  `[`~Button`](#class_l_e_1_1_g_u_i_1_1_button_1ad0648a8aa6e3aac2946e2b66b82416e0)`()`

Destructor for the [Button](#class_l_e_1_1_g_u_i_1_1_button) class.

#### `public virtual void `[`draw`](#class_l_e_1_1_g_u_i_1_1_button_1ac3327e82a335d4a459e2a5af1d20a9aa)`()`

Function to draw the button.

This function is responsible for rendering the button on the screen.

# class `LE::GUI::Component`

Abstract base class representing a GUI component.

The [Component](#class_l_e_1_1_g_u_i_1_1_component) class provides an interface for managing GUI components, including drawing and initialization. It also includes error handling specific to GUI components.

## Summary

| Members                                                                                                                   | Descriptions                                                                             |
| ------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `public virtual  `[`~Component`](#class_l_e_1_1_g_u_i_1_1_component_1a0c69a5edb8c2ae95a1b53bbbdca0d140)`() = default`     |
| `public void `[`draw`](#class_l_e_1_1_g_u_i_1_1_component_1a2b34bb1d7a1ee0bc056153029322668d)`()`                         | Pure virtual function to draw the component.                                             |
| `public inline size_t `[`getId`](#class_l_e_1_1_g_u_i_1_1_component_1af07f67dd2aca864949d20e2990542952)`() const`         | Function that returns the component's ID.                                                |
| `public void `[`init`](#class_l_e_1_1_g_u_i_1_1_component_1a0b2ec695c65d4603eaef505d669702e3)`()`                         | Virtual function to initialize the component.                                            |
| `public inline void `[`setPos`](#class_l_e_1_1_g_u_i_1_1_component_1a50f3c47cd47d6cc8d0ae72b5b0a67f5c)`(float x,float y)` | Function to set the component's position.                                                |
| `public inline float `[`getWidth`](#class_l_e_1_1_g_u_i_1_1_component_1afd10acaaafda16e5647ccf1a762ed301)`() const`       | Function to set the component's width.                                                   |
| `public inline float `[`getHeight`](#class_l_e_1_1_g_u_i_1_1_component_1a7329c028765e186cc701a9c5e7e9ff55)`() const`      | Function to set the component's height.                                                  |
| `public inline float `[`getX`](#class_l_e_1_1_g_u_i_1_1_component_1ab5a0e13d35e0ed06f6781755338872b7)`() const`           | Function to get the component's X position.                                              |
| `public inline float `[`getY`](#class_l_e_1_1_g_u_i_1_1_component_1ad4b786b97e6848a167ce2b18fb196590)`() const`           | Function to get the component's Y position.                                              |
| `protected size_t `[`_id`](#class_l_e_1_1_g_u_i_1_1_component_1a99df4dae55b0caa0efd321b461cb69b4)                         |
| `protected float `[`_x`](#class_l_e_1_1_g_u_i_1_1_component_1ab08c324101cef450f2f73698d053e8f6)                           | The component's ID. Unique for each component. The component's X position on the screen. |
| `protected float `[`_y`](#class_l_e_1_1_g_u_i_1_1_component_1a8d0cdaaa73e1e655a7b3a81d2e277b48)                           | The component's Y position on the screen.                                                |
| `protected float `[`_width`](#class_l_e_1_1_g_u_i_1_1_component_1a735796143e38d1c6751636ee93ba10ca)                       | The component's width.                                                                   |
| `protected float `[`_height`](#class_l_e_1_1_g_u_i_1_1_component_1a062bde575539d8a69e850eb6c406b8dd)                      | The component's height.                                                                  |

## Members

#### `public virtual  `[`~Component`](#class_l_e_1_1_g_u_i_1_1_component_1a0c69a5edb8c2ae95a1b53bbbdca0d140)`() = default`

#### `public void `[`draw`](#class_l_e_1_1_g_u_i_1_1_component_1a2b34bb1d7a1ee0bc056153029322668d)`()`

Pure virtual function to draw the component.

This function is responsible for rendering the component on the screen.

This function is pure virtual and must be implemented by derived classes.

#### `public inline size_t `[`getId`](#class_l_e_1_1_g_u_i_1_1_component_1af07f67dd2aca864949d20e2990542952)`() const`

Function that returns the component's ID.

This function returns the ID of the component.

#### Returns

The component's ID.

#### `public void `[`init`](#class_l_e_1_1_g_u_i_1_1_component_1a0b2ec695c65d4603eaef505d669702e3)`()`

Virtual function to initialize the component.

This function is responsible for initializing the component before engine rendering.

This function is pure virtual and must be implemented by derived classes.

#### `public inline void `[`setPos`](#class_l_e_1_1_g_u_i_1_1_component_1a50f3c47cd47d6cc8d0ae72b5b0a67f5c)`(float x,float y)`

Function to set the component's position.

This function sets the X and Y position of the component on the screen.

#### Parameters

- `x` The X position of the component.

- `y` The Y position of the component.

#### `public inline float `[`getWidth`](#class_l_e_1_1_g_u_i_1_1_component_1afd10acaaafda16e5647ccf1a762ed301)`() const`

Function to set the component's width.

This function sets the width of the component.

#### Parameters

- `width` The width of the component.

#### `public inline float `[`getHeight`](#class_l_e_1_1_g_u_i_1_1_component_1a7329c028765e186cc701a9c5e7e9ff55)`() const`

Function to set the component's height.

This function sets the height of the component.

#### Parameters

- `height` The height of the component.

#### `public inline float `[`getX`](#class_l_e_1_1_g_u_i_1_1_component_1ab5a0e13d35e0ed06f6781755338872b7)`() const`

Function to get the component's X position.

This function returns the X position of the component.

#### Returns

The X position of the component.

#### `public inline float `[`getY`](#class_l_e_1_1_g_u_i_1_1_component_1ad4b786b97e6848a167ce2b18fb196590)`() const`

Function to get the component's Y position.

This function returns the Y position of the component.

#### Returns

The Y position of the component.

#### `protected size_t `[`_id`](#class_l_e_1_1_g_u_i_1_1_component_1a99df4dae55b0caa0efd321b461cb69b4)

#### `protected float `[`_x`](#class_l_e_1_1_g_u_i_1_1_component_1ab08c324101cef450f2f73698d053e8f6)

The component's ID. Unique for each component. The component's X position on the screen.

#### `protected float `[`_y`](#class_l_e_1_1_g_u_i_1_1_component_1a8d0cdaaa73e1e655a7b3a81d2e277b48)

The component's Y position on the screen.

#### `protected float `[`_width`](#class_l_e_1_1_g_u_i_1_1_component_1a735796143e38d1c6751636ee93ba10ca)

The component's width.

#### `protected float `[`_height`](#class_l_e_1_1_g_u_i_1_1_component_1a062bde575539d8a69e850eb6c406b8dd)

The component's height.

# class `LE::GUI::Container`

```
class LE::GUI::Container
  : public LE::GUI::Component
```

Abstract base class representing a GUI container.

The [Container](#class_l_e_1_1_g_u_i_1_1_container) class provides an interface for managing GUI containers, including adding and removing children components. It also includes error handling specific to GUI containers.

## Summary

| Members                                                                                                                                                             | Descriptions                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| `public virtual  `[`~Container`](#class_l_e_1_1_g_u_i_1_1_container_1ab1ffb707dc40c0c1cb5585219d3cf32e)`() = default`                                               | Constructs a new [Container](#class_l_e_1_1_g_u_i_1_1_container) object. |
| `public void `[`addChildren`](#class_l_e_1_1_g_u_i_1_1_container_1a03e6a433ea57838710353f226406593e)`(`[`Component`](#class_l_e_1_1_g_u_i_1_1_component)` * child)` | Function to add a child component to the container.                      |
| `public void `[`removeChildren`](#class_l_e_1_1_g_u_i_1_1_container_1a3f986cbca391e838f4c783be7e2241b2)`(unsigned int id)`                                          | Function to remove a child component from the container.                 |
| `public virtual void `[`draw`](#class_l_e_1_1_g_u_i_1_1_container_1aab08c8973207036f0c9bdd2b12e6296f)`()`                                                           | Function to draw the container.                                          |
| `public virtual void `[`init`](#class_l_e_1_1_g_u_i_1_1_container_1a4bc6327682feaa73439df23b63b00ed4)`()`                                                           | Function to initialize the container.                                    |
| `protected std::vector< `[`Component`](#class_l_e_1_1_g_u_i_1_1_component)`* >`[`_children`](#class_l_e_1_1_g_u_i_1_1_container_1a3f7f374e97c456a70887467280f9c853) | The container's children components. Similar to React components.        |
| `protected `[`Shapes::Shape`](#class_l_e_1_1_shapes_1_1_shape)`*`[`_background`](#class_l_e_1_1_g_u_i_1_1_container_1aa650f73d5d5cc88702bd12744f88544f)             | The container's background.                                              |
| `protected float `[`_initialWidth`](#class_l_e_1_1_g_u_i_1_1_container_1affd381b85c0dde0f386d1e04ba113bd7)                                                          | The container's initial width.                                           |

## Members

#### `public virtual  `[`~Container`](#class_l_e_1_1_g_u_i_1_1_container_1ab1ffb707dc40c0c1cb5585219d3cf32e)`() = default`

Constructs a new [Container](#class_l_e_1_1_g_u_i_1_1_container) object.

This constructor initializes the [Container](#class_l_e_1_1_g_u_i_1_1_container), setting up any necessary resources or configurations required for managing GUI containers within the application.

#### `public void `[`addChildren`](#class_l_e_1_1_g_u_i_1_1_container_1a03e6a433ea57838710353f226406593e)`(`[`Component`](#class_l_e_1_1_g_u_i_1_1_component)` * child)`

Function to add a child component to the container.

This function adds a child component to the container.

#### Parameters

- `child` The child component to add.

#### `public void `[`removeChildren`](#class_l_e_1_1_g_u_i_1_1_container_1a3f986cbca391e838f4c783be7e2241b2)`(unsigned int id)`

Function to remove a child component from the container.

This function removes a child component from the container.

#### Parameters

- `id` The ID of the child component to remove.

#### `public virtual void `[`draw`](#class_l_e_1_1_g_u_i_1_1_container_1aab08c8973207036f0c9bdd2b12e6296f)`()`

Function to draw the container.

This function is responsible for rendering the container on the screen.

#### `public virtual void `[`init`](#class_l_e_1_1_g_u_i_1_1_container_1a4bc6327682feaa73439df23b63b00ed4)`()`

Function to initialize the container.

This function is responsible for initializing the container before engine rendering.

#### `protected std::vector< `[`Component`](#class_l_e_1_1_g_u_i_1_1_component)`* >`[`_children`](#class_l_e_1_1_g_u_i_1_1_container_1a3f7f374e97c456a70887467280f9c853)

The container's children components. Similar to React components.

#### `protected `[`Shapes::Shape`](#class_l_e_1_1_shapes_1_1_shape)`*`[`_background`](#class_l_e_1_1_g_u_i_1_1_container_1aa650f73d5d5cc88702bd12744f88544f)

The container's background.

#### `protected float `[`_initialWidth`](#class_l_e_1_1_g_u_i_1_1_container_1affd381b85c0dde0f386d1e04ba113bd7)

The container's initial width.

# class `LE::GUI::Font`

The [Font](#class_l_e_1_1_g_u_i_1_1_font) class is responsible for managing fonts in the graphical system.

The [Font](#class_l_e_1_1_g_u_i_1_1_font) class provides functionalities for loading and rendering fonts in the graphical system.

## Summary

| Members                                                                                                                                                                  | Descriptions                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| `public std::map< char, `[`Character`](#struct_l_e_1_1_g_u_i_1_1_font_1_1_character)`>`[`_characters`](#class_l_e_1_1_g_u_i_1_1_font_1afc272ebcc7cb0611519dccc44917ca86) |
| `public `[`Shader`](#class_l_e_1_1_shader)`*`[`_shader`](#class_l_e_1_1_g_u_i_1_1_font_1a4c66b14678cf2758388634c564c98337)                                               |
| `public bool `[`_initialized`](#class_l_e_1_1_g_u_i_1_1_font_1a3d593ddc17e7650da130a0d78286d464)                                                                         |
| `public  `[`Font`](#class_l_e_1_1_g_u_i_1_1_font_1abea8a2d68b156973fffba11bc5e5414a)`(unsigned int height,const std::string & fontPath,unsigned int width)`              | Constructs a new [Font](#class_l_e_1_1_g_u_i_1_1_font) object.   |
| `public  `[`~Font`](#class_l_e_1_1_g_u_i_1_1_font_1a2d84a1effe581cfcb10ab3def29a768f)`()`                                                                                | Destructor for the [Font](#class_l_e_1_1_g_u_i_1_1_font) object. |
| `public void `[`init`](#class_l_e_1_1_g_u_i_1_1_font_1a77c425f65b12901b1f31aaffa6ad8c4d)`()`                                                                             | Loads the font.                                                  |

## Members

#### `public std::map< char, `[`Character`](#struct_l_e_1_1_g_u_i_1_1_font_1_1_character)`>`[`_characters`](#class_l_e_1_1_g_u_i_1_1_font_1afc272ebcc7cb0611519dccc44917ca86)

#### `public `[`Shader`](#class_l_e_1_1_shader)`*`[`_shader`](#class_l_e_1_1_g_u_i_1_1_font_1a4c66b14678cf2758388634c564c98337)

#### `public bool `[`_initialized`](#class_l_e_1_1_g_u_i_1_1_font_1a3d593ddc17e7650da130a0d78286d464)

#### `public  `[`Font`](#class_l_e_1_1_g_u_i_1_1_font_1abea8a2d68b156973fffba11bc5e5414a)`(unsigned int height,const std::string & fontPath,unsigned int width)`

Constructs a new [Font](#class_l_e_1_1_g_u_i_1_1_font) object.

This constructor initializes the [Font](#class_l_e_1_1_g_u_i_1_1_font) object with the specified height and font path.

#### Parameters

- `height` The height of the font.

- `fontPath` The path to the font file.

- `width` The width of the font.

#### `public  `[`~Font`](#class_l_e_1_1_g_u_i_1_1_font_1a2d84a1effe581cfcb10ab3def29a768f)`()`

Destructor for the [Font](#class_l_e_1_1_g_u_i_1_1_font) object.

#### `public void `[`init`](#class_l_e_1_1_g_u_i_1_1_font_1a77c425f65b12901b1f31aaffa6ad8c4d)`()`

Loads the font.

This function loads the font from the specified font file.

This function must be called before rendering text with the font. But it has to be called right after the window is created.

# class `LE::GUI::Interactable`

```
class LE::GUI::Interactable
  : public LE::GUI::Container
```

Interface for interactable GUI objects.

## Summary

| Members                                                                                                                     | Descriptions                                                                    |
| --------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `public virtual  `[`~Interactable`](#class_l_e_1_1_g_u_i_1_1_interactable_1a740c216693425d8b0b51538bb4b4d72e)`() = default` | Destructor for the [Interactable](#class_l_e_1_1_g_u_i_1_1_interactable) class. |
| `public void `[`OnClick`](#class_l_e_1_1_g_u_i_1_1_interactable_1ad5dbb0550369771be47f994a9b052059)`()`                     | Function called when the object is clicked.                                     |
| `public void `[`OnHover`](#class_l_e_1_1_g_u_i_1_1_interactable_1a7b13affc399938c4c118e7203a3563d4)`()`                     | Function called when the object is hovered.                                     |
| `public void `[`OnUnhover`](#class_l_e_1_1_g_u_i_1_1_interactable_1aa3040e096bcfe2dfd1eb85e3de9e4b23)`()`                   | Function called when the object is unhovered.                                   |
| `public bool `[`isHover`](#class_l_e_1_1_g_u_i_1_1_interactable_1ab0671e48bffd2c4a91860496a33b7d21)`()`                     | Function to check if the object is hovered.                                     |

## Members

#### `public virtual  `[`~Interactable`](#class_l_e_1_1_g_u_i_1_1_interactable_1a740c216693425d8b0b51538bb4b4d72e)`() = default`

Destructor for the [Interactable](#class_l_e_1_1_g_u_i_1_1_interactable) class.

#### `public void `[`OnClick`](#class_l_e_1_1_g_u_i_1_1_interactable_1ad5dbb0550369771be47f994a9b052059)`()`

Function called when the object is clicked.

#### `public void `[`OnHover`](#class_l_e_1_1_g_u_i_1_1_interactable_1a7b13affc399938c4c118e7203a3563d4)`()`

Function called when the object is hovered.

#### `public void `[`OnUnhover`](#class_l_e_1_1_g_u_i_1_1_interactable_1aa3040e096bcfe2dfd1eb85e3de9e4b23)`()`

Function called when the object is unhovered.

#### `public bool `[`isHover`](#class_l_e_1_1_g_u_i_1_1_interactable_1ab0671e48bffd2c4a91860496a33b7d21)`()`

Function to check if the object is hovered.

#### Returns

true if the object is hovered, false otherwise.

# class `LE::GUI::Manager`

```
class LE::GUI::Manager
  : public LE::GUI::Container
```

The [Manager](#class_l_e_1_1_g_u_i_1_1_manager) class is responsible for managing GUI components in the graphical system.

The [Manager](#class_l_e_1_1_g_u_i_1_1_manager) class provides functionalities for managing GUI components in the graphical system.

## Summary

| Members                                                                                                                              | Descriptions                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| `public  `[`Manager`](#class_l_e_1_1_g_u_i_1_1_manager_1a815c94cd87d56daf1a731dd749c22e8e)`(unsigned int width,unsigned int height)` | Constructs a new [Manager](#class_l_e_1_1_g_u_i_1_1_manager) object.   |
| `public  `[`~Manager`](#class_l_e_1_1_g_u_i_1_1_manager_1af8854048ed18b222db271ebfdbccd7a6)`()`                                      | Destructor for the [Manager](#class_l_e_1_1_g_u_i_1_1_manager) object. |
| `public virtual void `[`init`](#class_l_e_1_1_g_u_i_1_1_manager_1a10028d0ef12faf0e15c88b7b3571c3cb)`()`                              | Function to draw the manager.                                          |

## Members

#### `public  `[`Manager`](#class_l_e_1_1_g_u_i_1_1_manager_1a815c94cd87d56daf1a731dd749c22e8e)`(unsigned int width,unsigned int height)`

Constructs a new [Manager](#class_l_e_1_1_g_u_i_1_1_manager) object.

This constructor initializes the [Manager](#class_l_e_1_1_g_u_i_1_1_manager) object with the specified width and height.

The `height` and `width` parameters are in pixels (`px`) and represent the size of the screen.

#### Parameters

- `width` The width of the manager.

- `height` The height of the manager.

#### `public  `[`~Manager`](#class_l_e_1_1_g_u_i_1_1_manager_1af8854048ed18b222db271ebfdbccd7a6)`()`

Destructor for the [Manager](#class_l_e_1_1_g_u_i_1_1_manager) object.

#### `public virtual void `[`init`](#class_l_e_1_1_g_u_i_1_1_manager_1a10028d0ef12faf0e15c88b7b3571c3cb)`()`

Function to draw the manager.

This function is responsible for rendering the manager on the screen.

# class `LE::GUI::Text`

```
class LE::GUI::Text
  : public LE::GUI::Component
```

The [Text](#class_l_e_1_1_g_u_i_1_1_text) class is responsible for managing text in the graphical system.

The [Text](#class_l_e_1_1_g_u_i_1_1_text) class provides functionalities for loading and rendering text in the graphical system.

## Summary

| Members                                                                                                                                                                                                                                                   | Descriptions                                                                    |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `public  `[`Text`](#class_l_e_1_1_g_u_i_1_1_text_1a436de3801af8a481f23baef9c54e2988)`(unsigned int id,const std::string & fontPath,unsigned int fontHeight,const std::string & content,`[`Color`](#class_l_e_1_1_color)` * color,unsigned int fontWidth)` | Constructs a new [Text](#class_l_e_1_1_g_u_i_1_1_text) object (GUI).            |
| `public  `[`~Text`](#class_l_e_1_1_g_u_i_1_1_text_1a9e8a26701a3dfe5e6b2201d58692c785)`()`                                                                                                                                                                 | Destructor for the [Text](#class_l_e_1_1_g_u_i_1_1_text) object.                |
| `public virtual void `[`draw`](#class_l_e_1_1_g_u_i_1_1_text_1af954028e83ca90e5f04cf01cd981559c)`()`                                                                                                                                                      | Function to draw the text.                                                      |
| `public virtual void `[`init`](#class_l_e_1_1_g_u_i_1_1_text_1afcd3d6c0eb9c79588aadbdcb80305bda)`()`                                                                                                                                                      | Function to initialize the text.                                                |
| `public void `[`setContent`](#class_l_e_1_1_g_u_i_1_1_text_1a94456e964274961d0af4b2ddec973f93)`(const std::string & content)`                                                                                                                             |
| `public std::string `[`getContent`](#class_l_e_1_1_g_u_i_1_1_text_1a2c4f2b7aa3538acb3ad667e064cda09c)`() const`                                                                                                                                           |
| `protected std::string `[`_content`](#class_l_e_1_1_g_u_i_1_1_text_1a5ca97423477c5612ba9d03eb4ce77e5c)                                                                                                                                                    |
| `protected `[`LE::GUI::Font`](#class_l_e_1_1_g_u_i_1_1_font)`*`[`_font`](#class_l_e_1_1_g_u_i_1_1_text_1af32ec51dda38c231f73a69abe470c1bc)                                                                                                                | The text content.                                                               |
| `protected GLuint `[`_VAO`](#class_l_e_1_1_g_u_i_1_1_text_1aea01a95ae0a4e8e09926dd550a16f9c4)                                                                                                                                                             | The text font.                                                                  |
| `protected GLuint `[`_VBO`](#class_l_e_1_1_g_u_i_1_1_text_1ac88bb53459c081b6e14dd7ac0fad38f5)                                                                                                                                                             | Vertex Array Object where the [Text](#class_l_e_1_1_g_u_i_1_1_text) is drawn.   |
| `protected `[`Color`](#class_l_e_1_1_color)`*`[`_color`](#class_l_e_1_1_g_u_i_1_1_text_1ad6b0cd04c76cde74fcc71a7b3d63aa8f)                                                                                                                                | Vertex Buffer Object where the [Text](#class_l_e_1_1_g_u_i_1_1_text) is stored. |

## Members

#### `public  `[`Text`](#class_l_e_1_1_g_u_i_1_1_text_1a436de3801af8a481f23baef9c54e2988)`(unsigned int id,const std::string & fontPath,unsigned int fontHeight,const std::string & content,`[`Color`](#class_l_e_1_1_color)` * color,unsigned int fontWidth)`

Constructs a new [Text](#class_l_e_1_1_g_u_i_1_1_text) object (GUI).

This constructor initializes the [Text](#class_l_e_1_1_g_u_i_1_1_text) object with the specified ID, font path, font height, and content.

#### Parameters

- `id` The ID of the text.

- `fontPath` The path to the font file.

- `fontHeight` The height of the font.

- `content` The content of the text. (Default: "Hello World !")

- `fontWidth` The width of the font. (Default: 0)

The `fontHeight` and `fontWidth` parameters are in pixels (`px`) and represent the size of the font.

#### `public  `[`~Text`](#class_l_e_1_1_g_u_i_1_1_text_1a9e8a26701a3dfe5e6b2201d58692c785)`()`

Destructor for the [Text](#class_l_e_1_1_g_u_i_1_1_text) object.

#### `public virtual void `[`draw`](#class_l_e_1_1_g_u_i_1_1_text_1af954028e83ca90e5f04cf01cd981559c)`()`

Function to draw the text.

This function is responsible for rendering the text on the screen.

#### `public virtual void `[`init`](#class_l_e_1_1_g_u_i_1_1_text_1afcd3d6c0eb9c79588aadbdcb80305bda)`()`

Function to initialize the text.

This function is responsible for initializing the text before engine rendering.

#### `public void `[`setContent`](#class_l_e_1_1_g_u_i_1_1_text_1a94456e964274961d0af4b2ddec973f93)`(const std::string & content)`

#### `public std::string `[`getContent`](#class_l_e_1_1_g_u_i_1_1_text_1a2c4f2b7aa3538acb3ad667e064cda09c)`() const`

#### `protected std::string `[`_content`](#class_l_e_1_1_g_u_i_1_1_text_1a5ca97423477c5612ba9d03eb4ce77e5c)

#### `protected `[`LE::GUI::Font`](#class_l_e_1_1_g_u_i_1_1_font)`*`[`_font`](#class_l_e_1_1_g_u_i_1_1_text_1af32ec51dda38c231f73a69abe470c1bc)

The text content.

#### `protected GLuint `[`_VAO`](#class_l_e_1_1_g_u_i_1_1_text_1aea01a95ae0a4e8e09926dd550a16f9c4)

The text font.

#### `protected GLuint `[`_VBO`](#class_l_e_1_1_g_u_i_1_1_text_1ac88bb53459c081b6e14dd7ac0fad38f5)

Vertex Array Object where the [Text](#class_l_e_1_1_g_u_i_1_1_text) is drawn.

#### `protected `[`Color`](#class_l_e_1_1_color)`*`[`_color`](#class_l_e_1_1_g_u_i_1_1_text_1ad6b0cd04c76cde74fcc71a7b3d63aa8f)

Vertex Buffer Object where the [Text](#class_l_e_1_1_g_u_i_1_1_text) is stored.

# class `LE::GUI::TextField`

```
class LE::GUI::TextField
  : public LE::GUI::Interactable
```

## Summary

| Members                                                                                                                                                                                                                                                                 | Descriptions                                                             |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| `public  `[`TextField`](#class_l_e_1_1_g_u_i_1_1_text_field_1a3622ce620ca9533c1996d8e8e9dc864e)`(float x,float y,float width,float height,const std::string & label,`[`LE::Color`](#class_l_e_1_1_color)` * bgColor,`[`LE::Color`](#class_l_e_1_1_color)` * textColor)` | Construct a new [TextField](#class_l_e_1_1_g_u_i_1_1_text_field) object. |
| `public  `[`~TextField`](#class_l_e_1_1_g_u_i_1_1_text_field_1ab6b26aaca767231af231676020744450)`()`                                                                                                                                                                    | Destroy the [TextField](#class_l_e_1_1_g_u_i_1_1_text_field) object.     |
| `public void `[`setMaxChars`](#class_l_e_1_1_g_u_i_1_1_text_field_1aa449e4b7d81e788b5ea309078690954c)`(unsigned int maxChars)`                                                                                                                                          | Set the max chars of the text field. (default: 18)                       |
| `public virtual void `[`draw`](#class_l_e_1_1_g_u_i_1_1_text_field_1ae2662e9506bd105603be5aad7cc6741a)`()`                                                                                                                                                              | Draw the text field.                                                     |
| `public virtual void `[`init`](#class_l_e_1_1_g_u_i_1_1_text_field_1a81c457642c213fd185bc1cbf22dd30fa)`()`                                                                                                                                                              | Initialize the text field.                                               |
| `public virtual void `[`OnClick`](#class_l_e_1_1_g_u_i_1_1_text_field_1a91afd8446e3fa81c2e6aa3bfb718498f)`()`                                                                                                                                                           | Function called when the text field is clicked.                          |
| `public virtual void `[`OnHover`](#class_l_e_1_1_g_u_i_1_1_text_field_1ab6a6a85033f396ff338910a47f270af5)`()`                                                                                                                                                           | Function called when the text field is hovered.                          |
| `public virtual void `[`OnUnhover`](#class_l_e_1_1_g_u_i_1_1_text_field_1a8dfe05c818373f8a72a069d1daa87869)`()`                                                                                                                                                         | Function called when the text field is unhovered.                        |
| `protected `[`LE::GUI::Text`](#class_l_e_1_1_g_u_i_1_1_text)`*`[`_label`](#class_l_e_1_1_g_u_i_1_1_text_field_1a8e7db523ae8dea2651525775e5df91d5)                                                                                                                       |
| `protected `[`LE::GUI::Text`](#class_l_e_1_1_g_u_i_1_1_text)`*`[`_content`](#class_l_e_1_1_g_u_i_1_1_text_field_1a6e6344422dbfbd463d2d697c833edc3b)                                                                                                                     |
| `protected bool `[`_focused`](#class_l_e_1_1_g_u_i_1_1_text_field_1a5aec294213818e6ee5436282f19980b9)                                                                                                                                                                   |
| `protected unsigned int `[`_maxChars`](#class_l_e_1_1_g_u_i_1_1_text_field_1aecb5381ca7707bf465c8bdfa2cb0988d)                                                                                                                                                          |

## Members

#### `public  `[`TextField`](#class_l_e_1_1_g_u_i_1_1_text_field_1a3622ce620ca9533c1996d8e8e9dc864e)`(float x,float y,float width,float height,const std::string & label,`[`LE::Color`](#class_l_e_1_1_color)` * bgColor,`[`LE::Color`](#class_l_e_1_1_color)` * textColor)`

Construct a new [TextField](#class_l_e_1_1_g_u_i_1_1_text_field) object.

The [TextField](#class_l_e_1_1_g_u_i_1_1_text_field) is composed of:

- A label

- A content

The Content is editable and can be focused by clicking on it. The [TextField](#class_l_e_1_1_g_u_i_1_1_text_field) width is automatically resized to the largest child width (label or content).

#### Parameters

- `x` The x position of the text field

- `y` The y position of the text field

- `width` The width of the text field

- `height` The height of the text field

- `label` The label of the text field

- `bgColor` The background color of the text field

- `textColor` The text color of the text field

#### `public  `[`~TextField`](#class_l_e_1_1_g_u_i_1_1_text_field_1ab6b26aaca767231af231676020744450)`()`

Destroy the [TextField](#class_l_e_1_1_g_u_i_1_1_text_field) object.

#### `public void `[`setMaxChars`](#class_l_e_1_1_g_u_i_1_1_text_field_1aa449e4b7d81e788b5ea309078690954c)`(unsigned int maxChars)`

Set the max chars of the text field. (default: 18)

#### Parameters

- `maxChars` The max chars of the text field

#### `public virtual void `[`draw`](#class_l_e_1_1_g_u_i_1_1_text_field_1ae2662e9506bd105603be5aad7cc6741a)`()`

Draw the text field.

Inherited from the [Component](#class_l_e_1_1_g_u_i_1_1_component) class

#### `public virtual void `[`init`](#class_l_e_1_1_g_u_i_1_1_text_field_1a81c457642c213fd185bc1cbf22dd30fa)`()`

Initialize the text field.

Inherited from the [Component](#class_l_e_1_1_g_u_i_1_1_component) class

#### `public virtual void `[`OnClick`](#class_l_e_1_1_g_u_i_1_1_text_field_1a91afd8446e3fa81c2e6aa3bfb718498f)`()`

Function called when the text field is clicked.

Inherited from the [Interactable](#class_l_e_1_1_g_u_i_1_1_interactable) class

Override this function to add custom behavior when the text field is clicked

#### `public virtual void `[`OnHover`](#class_l_e_1_1_g_u_i_1_1_text_field_1ab6a6a85033f396ff338910a47f270af5)`()`

Function called when the text field is hovered.

Inherited from the [Interactable](#class_l_e_1_1_g_u_i_1_1_interactable) class

Override this function to add custom behavior when the text field is hovered

#### `public virtual void `[`OnUnhover`](#class_l_e_1_1_g_u_i_1_1_text_field_1a8dfe05c818373f8a72a069d1daa87869)`()`

Function called when the text field is unhovered.

Inherited from the [Interactable](#class_l_e_1_1_g_u_i_1_1_interactable) class.

Override this function to add custom behavior when the text field is unhovered

#### `protected `[`LE::GUI::Text`](#class_l_e_1_1_g_u_i_1_1_text)`*`[`_label`](#class_l_e_1_1_g_u_i_1_1_text_field_1a8e7db523ae8dea2651525775e5df91d5)

#### `protected `[`LE::GUI::Text`](#class_l_e_1_1_g_u_i_1_1_text)`*`[`_content`](#class_l_e_1_1_g_u_i_1_1_text_field_1a6e6344422dbfbd463d2d697c833edc3b)

#### `protected bool `[`_focused`](#class_l_e_1_1_g_u_i_1_1_text_field_1a5aec294213818e6ee5436282f19980b9)

#### `protected unsigned int `[`_maxChars`](#class_l_e_1_1_g_u_i_1_1_text_field_1aecb5381ca7707bf465c8bdfa2cb0988d)

# namespace `LE::Shapes`

## Summary

| Members                                                                | Descriptions                                                                                              |
| ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `class `[`LE::Shapes::Rectangle`](#class_l_e_1_1_shapes_1_1_rectangle) | The [Rectangle](#class_l_e_1_1_shapes_1_1_rectangle) class is responsible for managing OpenGL rectangles. |
| `class `[`LE::Shapes::Shape`](#class_l_e_1_1_shapes_1_1_shape)         | The [Shape](#class_l_e_1_1_shapes_1_1_shape) class is an abstract base class for managing OpenGL shapes.  |
| `class `[`LE::Shapes::Triangle`](#class_l_e_1_1_shapes_1_1_triangle)   | The [Triangle](#class_l_e_1_1_shapes_1_1_triangle) class is responsible for managing OpenGL triangles.    |

# class `LE::Shapes::Rectangle`

```
class LE::Shapes::Rectangle
  : public LE::Shapes::Shape
```

The [Rectangle](#class_l_e_1_1_shapes_1_1_rectangle) class is responsible for managing OpenGL rectangles.

The [Rectangle](#class_l_e_1_1_shapes_1_1_rectangle) class provides functionalities for drawing and moving OpenGL rectangles.

## Summary

| Members                                                                                                                                                                               | Descriptions                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| `public  `[`Rectangle`](#class_l_e_1_1_shapes_1_1_rectangle_1a97739e3dbca810a8601c5fe127afac6f)`(float width,float height,float x,float y,`[`Color`](#class_l_e_1_1_color)` * color)` | Construct a new [Rectangle](#class_l_e_1_1_shapes_1_1_rectangle) object. |
| `public  `[`~Rectangle`](#class_l_e_1_1_shapes_1_1_rectangle_1a830397fc7390a4823114d7e72615fa05)`()`                                                                                  | Destroy the [Rectangle](#class_l_e_1_1_shapes_1_1_rectangle) object.     |
| `public virtual void `[`move`](#class_l_e_1_1_shapes_1_1_rectangle_1afc2dcc9324a33bdd19474b43dc0318dd)`(`[`Vector3`](#class_l_e_1_1_vector3)`< float > offset)`                       | Move the rectangle by the given offset.                                  |
| `public virtual void `[`draw`](#class_l_e_1_1_shapes_1_1_rectangle_1a6ae8f1d3dc22d3040266e9d30fa4e36b)`()`                                                                            | Draw the rectangle.                                                      |
| `public virtual void `[`init`](#class_l_e_1_1_shapes_1_1_rectangle_1a62373953d36557b3ba3166ca3614c9e9)`()`                                                                            | Initialize the rectangle.                                                |
| `public virtual void `[`resize`](#class_l_e_1_1_shapes_1_1_rectangle_1a3372549e4fe8efc584edd5d1f843ba69)`(float width,float height)`                                                  | Resize the rectangle.                                                    |

## Members

#### `public  `[`Rectangle`](#class_l_e_1_1_shapes_1_1_rectangle_1a97739e3dbca810a8601c5fe127afac6f)`(float width,float height,float x,float y,`[`Color`](#class_l_e_1_1_color)` * color)`

Construct a new [Rectangle](#class_l_e_1_1_shapes_1_1_rectangle) object.

#### Parameters

- `width` The width of the rectangle

- `height` The height of the rectangle

- `x` The x position of the rectangle

- `y` The y position of the rectangle

#### `public  `[`~Rectangle`](#class_l_e_1_1_shapes_1_1_rectangle_1a830397fc7390a4823114d7e72615fa05)`()`

Destroy the [Rectangle](#class_l_e_1_1_shapes_1_1_rectangle) object.

#### `public virtual void `[`move`](#class_l_e_1_1_shapes_1_1_rectangle_1afc2dcc9324a33bdd19474b43dc0318dd)`(`[`Vector3`](#class_l_e_1_1_vector3)`< float > offset)`

Move the rectangle by the given offset.

#### Parameters

- `offset` The offset to move the rectangle by

#### `public virtual void `[`draw`](#class_l_e_1_1_shapes_1_1_rectangle_1a6ae8f1d3dc22d3040266e9d30fa4e36b)`()`

Draw the rectangle.

#### `public virtual void `[`init`](#class_l_e_1_1_shapes_1_1_rectangle_1a62373953d36557b3ba3166ca3614c9e9)`()`

Initialize the rectangle.

#### `public virtual void `[`resize`](#class_l_e_1_1_shapes_1_1_rectangle_1a3372549e4fe8efc584edd5d1f843ba69)`(float width,float height)`

Resize the rectangle.

#### Parameters

- `width` The new width of the rectangle

- `height` The new height of the rectangle

Inherited from the [Shape](#class_l_e_1_1_shapes_1_1_shape) class

# class `LE::Shapes::Shape`

The [Shape](#class_l_e_1_1_shapes_1_1_shape) class is an abstract base class for managing OpenGL shapes.

The [Shape](#class_l_e_1_1_shapes_1_1_shape) class provides an interface for managing OpenGL shapes, including drawing and moving shapes.

## Summary

| Members                                                                                                                                             | Descriptions                        |
| --------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| `public `[`Color`](#class_l_e_1_1_color)`*`[`_color`](#class_l_e_1_1_shapes_1_1_shape_1ac72cb84a528bfbd528b2d59f6ac9106f)                           |
| `public virtual  `[`~Shape`](#class_l_e_1_1_shapes_1_1_shape_1a14310a3f90e6bc5698c5c58beb4ffc8b)`() = default`                                      |
| `public void `[`draw`](#class_l_e_1_1_shapes_1_1_shape_1acfbc4bfc5f4891ca127b6c118d6c1b88)`()`                                                      | Draw the shape.                     |
| `public void `[`move`](#class_l_e_1_1_shapes_1_1_shape_1a2fad59036e504e7e6f9cd2ea3a46138f)`(`[`Vector3`](#class_l_e_1_1_vector3)`< float > offset)` | Move the shape by the given offset. |
| `public void `[`init`](#class_l_e_1_1_shapes_1_1_shape_1a58e9306085a7bd1af4cb7f89495a6ebd)`()`                                                      | Initialize the shape.               |
| `public void `[`resize`](#class_l_e_1_1_shapes_1_1_shape_1a3bd3673b0ab0e0e4c84e47f41db5fca9)`(float width,float height)`                            | Resize the shape.                   |

## Members

#### `public `[`Color`](#class_l_e_1_1_color)`*`[`_color`](#class_l_e_1_1_shapes_1_1_shape_1ac72cb84a528bfbd528b2d59f6ac9106f)

#### `public virtual  `[`~Shape`](#class_l_e_1_1_shapes_1_1_shape_1a14310a3f90e6bc5698c5c58beb4ffc8b)`() = default`

#### `public void `[`draw`](#class_l_e_1_1_shapes_1_1_shape_1acfbc4bfc5f4891ca127b6c118d6c1b88)`()`

Draw the shape.

#### `public void `[`move`](#class_l_e_1_1_shapes_1_1_shape_1a2fad59036e504e7e6f9cd2ea3a46138f)`(`[`Vector3`](#class_l_e_1_1_vector3)`< float > offset)`

Move the shape by the given offset.

#### Parameters

- `offset` The offset to move the shape by

#### `public void `[`init`](#class_l_e_1_1_shapes_1_1_shape_1a58e9306085a7bd1af4cb7f89495a6ebd)`()`

Initialize the shape.

#### `public void `[`resize`](#class_l_e_1_1_shapes_1_1_shape_1a3bd3673b0ab0e0e4c84e47f41db5fca9)`(float width,float height)`

Resize the shape.

#### Parameters

- `width` The new width of the shape

- `height` The new height of the shape

# class `LE::Shapes::Triangle`

```
class LE::Shapes::Triangle
  : public LE::Shapes::Shape
```

The [Triangle](#class_l_e_1_1_shapes_1_1_triangle) class is responsible for managing OpenGL triangles.

The [Triangle](#class_l_e_1_1_shapes_1_1_triangle) class provides functionalities for drawing and moving OpenGL triangles.

## Summary

| Members                                                                                                                                                                                                                                                                                          | Descriptions                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| `public  `[`Triangle`](#class_l_e_1_1_shapes_1_1_triangle_1afe9cd77a9a8c38ebd9f8b0b6147b92ee)`(`[`Vector3`](#class_l_e_1_1_vector3)`< float > p1,`[`Vector3`](#class_l_e_1_1_vector3)`< float > p2,`[`Vector3`](#class_l_e_1_1_vector3)`< float > p3,`[`Color`](#class_l_e_1_1_color)` * color)` | Construct a new [Triangle](#class_l_e_1_1_shapes_1_1_triangle) object. |
| `public  `[`~Triangle`](#class_l_e_1_1_shapes_1_1_triangle_1ad05512d2d59d3610e79d4400290c690f)`()`                                                                                                                                                                                               | Destroy the [Triangle](#class_l_e_1_1_shapes_1_1_triangle) object.     |
| `public virtual void `[`move`](#class_l_e_1_1_shapes_1_1_triangle_1a76b7864911dbad69baafc3de8b3eeba5)`(`[`Vector3`](#class_l_e_1_1_vector3)`< float > offset)`                                                                                                                                   | Move the triangle by the given offset.                                 |
| `public virtual void `[`draw`](#class_l_e_1_1_shapes_1_1_triangle_1ab9c730c1fec6066e93e414f2ef1e05d4)`()`                                                                                                                                                                                        | Draw the triangle.                                                     |
| `public virtual void `[`init`](#class_l_e_1_1_shapes_1_1_triangle_1acda11d7150fadabc352519c7b2090a26)`()`                                                                                                                                                                                        | Initialize the triangle.                                               |
| `public virtual void `[`resize`](#class_l_e_1_1_shapes_1_1_triangle_1a928022979d69ca425fd8f49d3d1f170c)`(float width,float height)`                                                                                                                                                              | Resize the triangle.                                                   |

## Members

#### `public  `[`Triangle`](#class_l_e_1_1_shapes_1_1_triangle_1afe9cd77a9a8c38ebd9f8b0b6147b92ee)`(`[`Vector3`](#class_l_e_1_1_vector3)`< float > p1,`[`Vector3`](#class_l_e_1_1_vector3)`< float > p2,`[`Vector3`](#class_l_e_1_1_vector3)`< float > p3,`[`Color`](#class_l_e_1_1_color)` * color)`

Construct a new [Triangle](#class_l_e_1_1_shapes_1_1_triangle) object.

#### Parameters

- `p1` The first point of the triangle

- `p2` The second point of the triangle

- `p3` The third point of the triangle

#### `public  `[`~Triangle`](#class_l_e_1_1_shapes_1_1_triangle_1ad05512d2d59d3610e79d4400290c690f)`()`

Destroy the [Triangle](#class_l_e_1_1_shapes_1_1_triangle) object.

#### `public virtual void `[`move`](#class_l_e_1_1_shapes_1_1_triangle_1a76b7864911dbad69baafc3de8b3eeba5)`(`[`Vector3`](#class_l_e_1_1_vector3)`< float > offset)`

Move the triangle by the given offset.

#### Parameters

- `offset` The offset to move the triangle by

#### `public virtual void `[`draw`](#class_l_e_1_1_shapes_1_1_triangle_1ab9c730c1fec6066e93e414f2ef1e05d4)`()`

Draw the triangle.

#### `public virtual void `[`init`](#class_l_e_1_1_shapes_1_1_triangle_1acda11d7150fadabc352519c7b2090a26)`()`

Initialize the triangle.

#### `public virtual void `[`resize`](#class_l_e_1_1_shapes_1_1_triangle_1a928022979d69ca425fd8f49d3d1f170c)`(float width,float height)`

Resize the triangle.

#### Parameters

- `width` The new width of the triangle

- `height` The new height of the triangle

Inherited from the [Shape](#class_l_e_1_1_shapes_1_1_shape) class

# class `AsioNetworkModule`

```
class AsioNetworkModule
  : public INetworkModule
```

A class that implements the [INetworkModule](#class_i_network_module) interface.

The module class provides functionality to run network operations using TCP and UDP connections.

## Summary

| Members                                                                                                                                                            | Descriptions                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------- |
| `public  `[`AsioNetworkModule`](#class_asio_network_module_1aa6f18252e87e16aae27d62bd453800fb)`()`                                                                 |
| `public  `[`~AsioNetworkModule`](#class_asio_network_module_1a3608bbab98051223222408b3125eb2be)`()`                                                                |
| `public virtual `[`IServer`](#class_i_server)`*`[`createServer`](#class_asio_network_module_1a7fbad4fcfd2f0676ddb07af446fbacda)`(int port)`                        | Runs a server [IServer](#class_i_server). |
| `public virtual `[`IClient`](#class_i_client)`*`[`createClient`](#class_asio_network_module_1a72846c7785ae6df840bb2a80d6c8a511)`(const std::string & ip,int port)` |

## Members

#### `public  `[`AsioNetworkModule`](#class_asio_network_module_1aa6f18252e87e16aae27d62bd453800fb)`()`

#### `public  `[`~AsioNetworkModule`](#class_asio_network_module_1a3608bbab98051223222408b3125eb2be)`()`

#### `public virtual `[`IServer`](#class_i_server)`*`[`createServer`](#class_asio_network_module_1a7fbad4fcfd2f0676ddb07af446fbacda)`(int port)`

Runs a server [IServer](#class_i_server).

This pure virtual function must be implemented by derived classes to run the server. It is used to start the server and begin listening for incoming connections.

#### `public virtual `[`IClient`](#class_i_client)`*`[`createClient`](#class_asio_network_module_1a72846c7785ae6df840bb2a80d6c8a511)`(const std::string & ip,int port)`

# class `Broker`

Manages topics and messages in a multi-threaded environment.

The [Broker](#class_broker) class is responsible for managing topics and messages. It provides methods to add, retrieve, and remove topics, as well as to add and retrieve messages. It ensures thread safety using mutex locks.

## Summary

| Members                                                                                                                                                                    | Descriptions                                       |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| `public  `[`Broker`](#class_broker_1ad53697e7a88ce846724ec0c75b2d72e7)`(void) = default`                                                                                   | constructor for the [Broker](#class_broker) class. |
| `public  `[`~Broker`](#class_broker_1a76e5f13b99d99c6acd145e51b8ebaf66)`(void) = default`                                                                                  | Destructor for the [Broker](#class_broker) class.  |
| `public inline int `[`getECSId`](#class_broker_1a134305d4a07353208c6d32c363865f17)`(void) const`                                                                           | Gets the ECS ID of the broker.                     |
| `public inline std::unique_ptr< `[`Topic`](#class_topic)`> &`[`getTopic`](#class_broker_1a0eebc1f2290bcbe3ec2da17303dd336e)`(std::uint32_t ecs_id,std::uint8_t id)`        | Retrieves a topic from the broker.                 |
| `public inline void `[`removeTopic`](#class_broker_1a306bf7b8864bdbdccdb5a5eaf8f1453f)`(std::uint32_t ecs_id,std::uint8_t id)`                                             | Removes a topic from the broker.                   |
| `public inline void `[`addMessage`](#class_broker_1a413904c3561ad24acf8579aae2920776)`(std::uint8_t ecs_id,std::uint8_t topic_id,`[`Message`](#class_message)` * message)` | Adds a message to a topic.                         |
| `public inline `[`Message`](#class_message)`*`[`getMessage`](#class_broker_1a52789b945668416dc4fbfedd58eb06d1)`(std::uint32_t ecs_id,std::uint8_t topic_id)`               | Retrieves a message from a topic.                  |
| `protected std::uint8_t `[`_ecs_id`](#class_broker_1a08dca0008faeadf6ad0ee31ba4a2d6e5)                                                                                     |
| `protected `[`INetworkModule`](#class_i_network_module)`*`[`_network_module`](#class_broker_1a47763ae7ad630f3c530b287b2d6c045e)                                            |
| `protected std::map< std::pair< std::uint32_t, std::uint8_t >, std::unique_ptr< `[`Topic`](#class_topic)`> >`[`_topics`](#class_broker_1aa96229cf64bd2c917276808987643415) |
| `protected std::thread `[`_thread`](#class_broker_1a4d880a071d1925f688e5784fc09f2d64)                                                                                      |
| `protected std::mutex `[`_mutex`](#class_broker_1a7af6aeeb7a69c6f62ad497ae01fc0bf7)                                                                                        |
| `protected bool `[`_is_running`](#class_broker_1a32048e06907ce1aded0aa826f129ce5f)                                                                                         |
| `protected std::queue< `[`Message`](#class_message)`* >`[`_outgoing_messages`](#class_broker_1a4a692e06340f2bab6d268f2d1892c483)                                           |
| `protected std::queue< `[`Message`](#class_message)`* >`[`_incomming_messages`](#class_broker_1a78a68723f886af5be86c7e446924f8a5)                                          |
| `protected std::function< void(`[`Message`](#class_message) \*)`> `[`_sendFunction`](#class_broker_1a2aae9f3af6e16d3bb23794d6fbce10a1)                                     |
| `protected inline void `[`_setNetworkModule`](#class_broker_1a38c7dfd1e912414e9559fc7b7bc62762)`(`[`INetworkModule`](#class_i_network_module)` * network_module)`          |
| `protected inline void `[`_setECSId`](#class_broker_1a1d8e56718893f6bb0408c0c74d885c95)`(int ecs_id)`                                                                      |
| `protected inline void `[`_setSendFunction`](#class_broker_1a872f471d1542f1844600eeb40f5320c5)`(std::function< void(`[`Message`](#class_message) \*)`> sendFunction)`      |
| `protected void `[`_networkRoutine`](#class_broker_1aee581cb8cf45e214ee5da37c7dc7c9a4)`(void)`                                                                             |
| `protected void `[`_logicalRoutine`](#class_broker_1aa65bf41542d11bb9754448f8dcb6ee2a)`(void)`                                                                             |
| `protected void `[`_routine`](#class_broker_1a2ecffdfb02c1b0870cfb7bf2b2a81b87)`(void)`                                                                                    |
| `protected void `[`_run`](#class_broker_1afe3d0028269df7f591d0a26e8e6e166e)`(void)`                                                                                        |
| `protected void `[`_stop`](#class_broker_1ac48fb4ae710d47a5450f374d259b23ed)`(void)`                                                                                       |
| `protected void `[`_sendMessage`](#class_broker_1a07ecf3534ba414a967f21239b986c683)`(`[`Message`](#class_message)` * message)`                                             |
| `protected void `[`_sendMessages`](#class_broker_1a299af8e30bc753fdb230b70125196c0c)`(void)`                                                                               |

## Members

#### `public  `[`Broker`](#class_broker_1ad53697e7a88ce846724ec0c75b2d72e7)`(void) = default`

constructor for the [Broker](#class_broker) class.

#### `public  `[`~Broker`](#class_broker_1a76e5f13b99d99c6acd145e51b8ebaf66)`(void) = default`

Destructor for the [Broker](#class_broker) class.

#### `public inline int `[`getECSId`](#class_broker_1a134305d4a07353208c6d32c363865f17)`(void) const`

Gets the ECS ID of the broker.

#### Returns

The ECS ID.

#### `public inline std::unique_ptr< `[`Topic`](#class_topic)`> &`[`getTopic`](#class_broker_1a0eebc1f2290bcbe3ec2da17303dd336e)`(std::uint32_t ecs_id,std::uint8_t id)`

Retrieves a topic from the broker.

#### Parameters

- `ecs_id` The ECS ID associated with the topic.

- `name` The name of the topic.

#### Returns

A unique pointer to the topic.

#### Exceptions

- `std::runtime_error` if the topic is not found.

#### `public inline void `[`removeTopic`](#class_broker_1a306bf7b8864bdbdccdb5a5eaf8f1453f)`(std::uint32_t ecs_id,std::uint8_t id)`

Removes a topic from the broker.

#### Parameters

- `ecs_id` The ECS ID associated with the topic.

- `name` The name of the topic.

#### `public inline void `[`addMessage`](#class_broker_1a413904c3561ad24acf8579aae2920776)`(std::uint8_t ecs_id,std::uint8_t topic_id,`[`Message`](#class_message)` * message)`

Adds a message to a topic.

#### Parameters

- `ecs_id` The ECS ID associated with the topic.

- `topic_name` The name of the topic.

- `message` A unique pointer to the message.

#### `public inline `[`Message`](#class_message)`*`[`getMessage`](#class_broker_1a52789b945668416dc4fbfedd58eb06d1)`(std::uint32_t ecs_id,std::uint8_t topic_id)`

Retrieves a message from a topic.

#### Parameters

- `ecs_id` The ECS ID associated with the topic.

- `topic_name` The name of the topic.

#### Returns

A unique pointer to the message.

#### `protected std::uint8_t `[`_ecs_id`](#class_broker_1a08dca0008faeadf6ad0ee31ba4a2d6e5)

#### `protected `[`INetworkModule`](#class_i_network_module)`*`[`_network_module`](#class_broker_1a47763ae7ad630f3c530b287b2d6c045e)

#### `protected std::map< std::pair< std::uint32_t, std::uint8_t >, std::unique_ptr< `[`Topic`](#class_topic)`> >`[`_topics`](#class_broker_1aa96229cf64bd2c917276808987643415)

#### `protected std::thread `[`_thread`](#class_broker_1a4d880a071d1925f688e5784fc09f2d64)

#### `protected std::mutex `[`_mutex`](#class_broker_1a7af6aeeb7a69c6f62ad497ae01fc0bf7)

#### `protected bool `[`_is_running`](#class_broker_1a32048e06907ce1aded0aa826f129ce5f)

#### `protected std::queue< `[`Message`](#class_message)`* >`[`_outgoing_messages`](#class_broker_1a4a692e06340f2bab6d268f2d1892c483)

#### `protected std::queue< `[`Message`](#class_message)`* >`[`_incomming_messages`](#class_broker_1a78a68723f886af5be86c7e446924f8a5)

#### `protected std::function< void(`[`Message`](#class_message) \*)`> `[`_sendFunction`](#class_broker_1a2aae9f3af6e16d3bb23794d6fbce10a1)

#### `protected inline void `[`_setNetworkModule`](#class_broker_1a38c7dfd1e912414e9559fc7b7bc62762)`(`[`INetworkModule`](#class_i_network_module)` * network_module)`

#### `protected inline void `[`_setECSId`](#class_broker_1a1d8e56718893f6bb0408c0c74d885c95)`(int ecs_id)`

#### `protected inline void `[`_setSendFunction`](#class_broker_1a872f471d1542f1844600eeb40f5320c5)`(std::function< void(`[`Message`](#class_message) \*)`> sendFunction)`

#### `protected void `[`_networkRoutine`](#class_broker_1aee581cb8cf45e214ee5da37c7dc7c9a4)`(void)`

#### `protected void `[`_logicalRoutine`](#class_broker_1aa65bf41542d11bb9754448f8dcb6ee2a)`(void)`

#### `protected void `[`_routine`](#class_broker_1a2ecffdfb02c1b0870cfb7bf2b2a81b87)`(void)`

#### `protected void `[`_run`](#class_broker_1afe3d0028269df7f591d0a26e8e6e166e)`(void)`

#### `protected void `[`_stop`](#class_broker_1ac48fb4ae710d47a5450f374d259b23ed)`(void)`

#### `protected void `[`_sendMessage`](#class_broker_1a07ecf3534ba414a967f21239b986c683)`(`[`Message`](#class_message)` * message)`

#### `protected void `[`_sendMessages`](#class_broker_1a299af8e30bc753fdb230b70125196c0c)`(void)`

# class `Client`

```
class Client
  : public IClient
```

## Summary

| Members                                                                                                             | Descriptions |
| ------------------------------------------------------------------------------------------------------------------- | ------------ |
| `public  `[`Client`](#class_client_1ae5fbc4717d6533317f536b0e1452a6c4)`(const std::string & ip,const int & port)`   |
| `public  `[`~Client`](#class_client_1a840e519ca781888cbd54181572ebe3a7)`()`                                         |
| `public virtual void `[`connectToServer`](#class_client_1a495a13a010ce2d52fb693641cb3fcc7c)`()`                     |
| `public virtual void `[`readTCP`](#class_client_1a54c98a7378a958e85fbe4a8d24ae2f4a)`()`                             |
| `public virtual void `[`readUDP`](#class_client_1a073a9d6d82f2f3b2f4c33bac95267842)`()`                             |
| `public virtual void `[`sendTCP`](#class_client_1a58d36a97e362cab66449edd3b72d5a3e)`(const std::string & request)`  |
| `public virtual void `[`sendUDP`](#class_client_1ab0f602cdd763dd686da9c41a4ec9ce3c)`(const std::string & request)`  |
| `protected boost::asio::io_context `[`_ioContext`](#class_client_1ab534171479a9cd9b6f0a25894b612f85)                |
| `protected boost::asio::ip::tcp::endpoint `[`_endpointTCPServer`](#class_client_1a238c888fde832e77106a2905b4ba7938) |
| `protected boost::asio::ip::udp::endpoint `[`_endpointUDPServer`](#class_client_1a5b87b9c5b4733dc9c84f3bd5a607cf91) |
| `protected boost::asio::ip::tcp::socket `[`_socketTCP`](#class_client_1a76c0471c30a5576c6783ba5c1ad3467a)           |
| `protected boost::asio::ip::udp::socket `[`_socketUDP`](#class_client_1aa678a63db2d6b2825946ad777b1b4595)           |
| `protected std::thread `[`_thread`](#class_client_1abf0ca86850f895a4a81db1d9ac4c6872)                               |

## Members

#### `public  `[`Client`](#class_client_1ae5fbc4717d6533317f536b0e1452a6c4)`(const std::string & ip,const int & port)`

#### `public  `[`~Client`](#class_client_1a840e519ca781888cbd54181572ebe3a7)`()`

#### `public virtual void `[`connectToServer`](#class_client_1a495a13a010ce2d52fb693641cb3fcc7c)`()`

#### `public virtual void `[`readTCP`](#class_client_1a54c98a7378a958e85fbe4a8d24ae2f4a)`()`

#### `public virtual void `[`readUDP`](#class_client_1a073a9d6d82f2f3b2f4c33bac95267842)`()`

#### `public virtual void `[`sendTCP`](#class_client_1a58d36a97e362cab66449edd3b72d5a3e)`(const std::string & request)`

#### `public virtual void `[`sendUDP`](#class_client_1ab0f602cdd763dd686da9c41a4ec9ce3c)`(const std::string & request)`

#### `protected boost::asio::io_context `[`_ioContext`](#class_client_1ab534171479a9cd9b6f0a25894b612f85)

#### `protected boost::asio::ip::tcp::endpoint `[`_endpointTCPServer`](#class_client_1a238c888fde832e77106a2905b4ba7938)

#### `protected boost::asio::ip::udp::endpoint `[`_endpointUDPServer`](#class_client_1a5b87b9c5b4733dc9c84f3bd5a607cf91)

#### `protected boost::asio::ip::tcp::socket `[`_socketTCP`](#class_client_1a76c0471c30a5576c6783ba5c1ad3467a)

#### `protected boost::asio::ip::udp::socket `[`_socketUDP`](#class_client_1aa678a63db2d6b2825946ad777b1b4595)

#### `protected std::thread `[`_thread`](#class_client_1abf0ca86850f895a4a81db1d9ac4c6872)

# class `ClientBroker`

```
class ClientBroker
  : public Broker
```

A class that handles client-side network communication.

[ClientBroker](#class_client_broker) is responsible for connecting to a server and managing the network routine for client-side operations. It inherits from the [Broker](#class_broker) class.

## Summary

| Members                                                                                                                                                                                                      | Descriptions                                                  |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------- |
| `public  `[`ClientBroker`](#class_client_broker_1a868edbb91c0c007eab23f4e281490e95)`(`[`INetworkModule`](#class_i_network_module)` * network_module,std::string connect_address,std::uint16_t connect_port)` | Constructs a new [ClientBroker](#class_client_broker) object. |
| `public  `[`~ClientBroker`](#class_client_broker_1a542de007a4041f8499ca4495c4670a3b)`(void)`                                                                                                                 | Destroys the [ClientBroker](#class_client_broker) object.     |

## Members

#### `public  `[`ClientBroker`](#class_client_broker_1a868edbb91c0c007eab23f4e281490e95)`(`[`INetworkModule`](#class_i_network_module)` * network_module,std::string connect_address,std::uint16_t connect_port)`

Constructs a new [ClientBroker](#class_client_broker) object.

#### Parameters

- `network_module` The network module to use for communication.

- `connect_address` The address to connect to.

- `connect_port` The port to connect to.

#### `public  `[`~ClientBroker`](#class_client_broker_1a542de007a4041f8499ca4495c4670a3b)`(void)`

Destroys the [ClientBroker](#class_client_broker) object.

# class `LE::Color::ColorError`

```
class LE::Color::ColorError
  : public LE::Error
```

Exception class for color-related errors.

This class is used to represent errors that occur within the [Color](#class_l_e_1_1_color) class.

## Summary

| Members                                                                                                                                 | Descriptions                                                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `public inline  `[`ColorError`](#class_l_e_1_1_color_1_1_color_error_1a029389bfe91384e21abdd6c9538809c1)`(const std::string & message)` | Constructs a [ColorError](#class_l_e_1_1_color_1_1_color_error) object with the specified error message. |

## Members

#### `public inline  `[`ColorError`](#class_l_e_1_1_color_1_1_color_error_1a029389bfe91384e21abdd6c9538809c1)`(const std::string & message)`

Constructs a [ColorError](#class_l_e_1_1_color_1_1_color_error) object with the specified error message.

#### Parameters

- `message` The error message.

# class `ComponentArray`

```
class ComponentArray
  : public IComponentArray
```

[ComponentArray](#class_component_array) class.

This class is used to store the components of an entity It is a template class that inherits from [IComponentArray](#class_i_component_array) It has a constructor, a destructor, and functions to insert, remove, and get data

#### Parameters

- `T` The type of the component

## Summary

| Members                                                                                                                      | Descriptions                                                     |
| ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `public inline  `[`ComponentArray`](#class_component_array_1a1fcf505e8d0dcfb24bb3645b1e335bf5)`()`                           | Construct a new [ComponentArray](#class_component_array) object. |
| `public  `[`~ComponentArray`](#class_component_array_1abdf168c28405b3b681174fdb4561bb20)`() = default`                       | Destroy the [ComponentArray](#class_component_array) object.     |
| `public inline void `[`insertData`](#class_component_array_1a71b14b81c059a1eaf98a756d0fb67e0c)`(Entity entity,T component)`  | insertData function                                              |
| `public inline void `[`removeData`](#class_component_array_1a91a0514e4f856c00a9c89365b557a60a)`(Entity entity)`              | removeData function                                              |
| `public inline T & `[`getData`](#class_component_array_1a72ff06ce58f03016f5c457f93a0db017)`(Entity entity)`                  | getData function                                                 |
| `public inline virtual void `[`entityDestroyed`](#class_component_array_1a05e5ebca49536797a5318f4268e40c0f)`(Entity entity)` | entityDestroyed function                                         |

## Members

#### `public inline  `[`ComponentArray`](#class_component_array_1a1fcf505e8d0dcfb24bb3645b1e335bf5)`()`

Construct a new [ComponentArray](#class_component_array) object.

This constructor initializes the size of the component array to 0 and fills the components array with nullptr

#### `public  `[`~ComponentArray`](#class_component_array_1abdf168c28405b3b681174fdb4561bb20)`() = default`

Destroy the [ComponentArray](#class_component_array) object.

#### `public inline void `[`insertData`](#class_component_array_1a71b14b81c059a1eaf98a756d0fb67e0c)`(Entity entity,T component)`

insertData function

This function is used to insert a component into the component array

#### Parameters

- `entity` The entity to insert the component into

- `component` The component to insert

#### `public inline void `[`removeData`](#class_component_array_1a91a0514e4f856c00a9c89365b557a60a)`(Entity entity)`

removeData function

This function is used to remove a component from the component array

#### Parameters

- `entity` The entity to remove the component from

#### `public inline T & `[`getData`](#class_component_array_1a72ff06ce58f03016f5c457f93a0db017)`(Entity entity)`

getData function

This function is used to get the component of an entity

#### Parameters

- `entity` The entity to get the component from

#### Returns

T& The component of the entity

#### `public inline virtual void `[`entityDestroyed`](#class_component_array_1a05e5ebca49536797a5318f4268e40c0f)`(Entity entity)`

entityDestroyed function

This function is used to remove the component of an entity

#### Parameters

- `entity` The entity to remove the component from

# class `ComponentManager`

[ComponentManager](#class_component_manager) class.

This class is used to manage the components of an entity It has a constructor, a destructor, and functions to register, add, remove, and get components

## Summary

| Members                                                                                                                                           | Descriptions                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `public inline  `[`ComponentManager`](#class_component_manager_1addccd94a0556362431571f1f749a1afe)`()`                                            | Construct a new [ComponentManager](#class_component_manager) object. |
| `public inline  `[`~ComponentManager`](#class_component_manager_1aa4269438ec6e184a60ea15423bb2fb6c)`()`                                           | Destroy the [ComponentManager](#class_component_manager) object.     |
| `public template<>` <br/>`inline bool `[`registerComponent`](#class_component_manager_1a715d30d16e24755833bfa5712d8d65ba)`()`                     | registerComponent function                                           |
| `public template<>` <br/>`inline void `[`addComponent`](#class_component_manager_1afde9df1aea1b03650c3b154e803be0f0)`(Entity entity,T component)` | addComponent function                                                |
| `public template<>` <br/>`inline void `[`removeComponent`](#class_component_manager_1a34bc2408c0ec2610e3368bff45d08228)`(Entity entity)`          | removeComponent function                                             |
| `public template<>` <br/>`inline T & `[`getComponent`](#class_component_manager_1af239b992598a18ce67a51355758da326)`(Entity entity)`              | getComponent function                                                |
| `public template<>` <br/>`inline ComponentType `[`getComponentType`](#class_component_manager_1a6f5c040f73e5007026ae99bc5f0ac589)`()`             | getComponentType function                                            |
| `public inline void `[`entityDestroyed`](#class_component_manager_1ac9b631d1e3d30866cfcc76cbe3a7ca24)`(Entity entity)`                            | entityDestroyed function                                             |

## Members

#### `public inline  `[`ComponentManager`](#class_component_manager_1addccd94a0556362431571f1f749a1afe)`()`

Construct a new [ComponentManager](#class_component_manager) object.

This constructor initializes the next component type to 0

#### `public inline  `[`~ComponentManager`](#class_component_manager_1aa4269438ec6e184a60ea15423bb2fb6c)`()`

Destroy the [ComponentManager](#class_component_manager) object.

#### `public template<>` <br/>`inline bool `[`registerComponent`](#class_component_manager_1a715d30d16e24755833bfa5712d8d65ba)`()`

registerComponent function

This function is used to register a component

#### Parameters

- `T` The type of the component

#### Returns

true If the component is registered successfully, false otherwise

#### `public template<>` <br/>`inline void `[`addComponent`](#class_component_manager_1afde9df1aea1b03650c3b154e803be0f0)`(Entity entity,T component)`

addComponent function

This function is used to add a component to an entity

#### Parameters

- `T` The type of the component

#### Parameters

- `entity` The entity to add the component to

- `component` The component to add

#### `public template<>` <br/>`inline void `[`removeComponent`](#class_component_manager_1a34bc2408c0ec2610e3368bff45d08228)`(Entity entity)`

removeComponent function

This function is used to remove a component from an entity

#### Parameters

- `T` The type of the component

#### Parameters

- `entity` The entity to remove the component from

#### `public template<>` <br/>`inline T & `[`getComponent`](#class_component_manager_1af239b992598a18ce67a51355758da326)`(Entity entity)`

getComponent function

This function is used to get the component of an entity

#### Parameters

- `T` The type of the component

#### Parameters

- `entity` The entity to get the component from

#### Returns

T& The component of the entity

#### `public template<>` <br/>`inline ComponentType `[`getComponentType`](#class_component_manager_1a6f5c040f73e5007026ae99bc5f0ac589)`()`

getComponentType function

This function is used to get the component type of a component

#### Parameters

- `T` The type of the component

#### Returns

ComponentType The component type of the component

#### `public inline void `[`entityDestroyed`](#class_component_manager_1ac9b631d1e3d30866cfcc76cbe3a7ca24)`(Entity entity)`

entityDestroyed function

This function is used to remove the components of an entity

#### Parameters

- `entity` The entity to remove the components from

# class `ComponentManagerError`

```
class ComponentManagerError
  : public LE::Error
```

[ComponentManagerError](#class_component_manager_error) class.

This class is used to throw errors related to the [ComponentManager](#class_component_manager) class

## Summary

| Members                                                                                                                                      | Descriptions                                                                    |
| -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `public inline  `[`ComponentManagerError`](#class_component_manager_error_1a78a6052783fd773bf95df2e0928648ce)`(const std::string & message)` | Construct a new [ComponentManagerError](#class_component_manager_error) object. |

## Members

#### `public inline  `[`ComponentManagerError`](#class_component_manager_error_1a78a6052783fd773bf95df2e0928648ce)`(const std::string & message)`

Construct a new [ComponentManagerError](#class_component_manager_error) object.

#### Parameters

- `message` The error message

# class `Ecs`

The [Ecs](#class_ecs) class is the main class of the ECS system. It is responsible for creating and destroying entities, and adding and removing components from entities.

## Summary

| Members                                                                                                                             | Descriptions                              |
| ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| `public  `[`Ecs`](#class_ecs_1a3147faa2836c2d7303648054df804b5e)`()`                                                                | Construct a new [Ecs](#class_ecs) object. |
| `public  `[`~Ecs`](#class_ecs_1ade244b0d71153520164eebe990d4c341)`()`                                                               | Destroy the [Ecs](#class_ecs) object.     |
| `public Entity `[`createEntity`](#class_ecs_1ab75a4dc61543523b5c324c25008666cf)`()`                                                 | Create a new entity.                      |
| `public Entity `[`createEntity`](#class_ecs_1afc93751bbe752e5e6e1b325760e90493)`(Entity entity)`                                    | Create a new entity.                      |
| `public void `[`destroyEntity`](#class_ecs_1a56ba6f97abeed71cf5940b926f62963c)`(Entity entity)`                                     | Destroy an entity.                        |
| `public template<>` <br/>`inline void `[`registerComponent`](#class_ecs_1a59438a2834dedee4ec951ad00d1563fa)`()`                     | Register a component.                     |
| `public template<>` <br/>`inline void `[`addComponent`](#class_ecs_1a22ed69ee3f2a8aa6748a66ba3e470775)`(Entity entity,T component)` | Add a component to an entity.             |
| `public template<>` <br/>`inline void `[`removeComponent`](#class_ecs_1a305fa9263bb69d5c8d20e28574a6ddf5)`(Entity entity)`          | Remove a component from an entity.        |
| `public template<>` <br/>`inline T & `[`getComponent`](#class_ecs_1a6ac088b22cae84c4ceba78496cf87e4c)`(Entity entity)`              | Get a component from an entity.           |
| `public template<>` <br/>`inline ComponentType `[`getComponentType`](#class_ecs_1a4facc01feed1fd634ae83a4c4394f70b)`()`             | Get a component type.                     |
| `public template<>` <br/>`inline std::shared_ptr< T > `[`registerSystem`](#class_ecs_1a5ba48f04571a846da1705c987a2efd19)`()`        | Registers a new system of type T.         |
| `public template<>` <br/>`inline void `[`setSignature`](#class_ecs_1ae087552b8938f3af57ac81a7f14870c4)`(Signature signature)`       | Set the signature of a system.            |
| `public void `[`update`](#class_ecs_1a9bf5c609932333a6ded63c73eba3bbd8)`(float dt)`                                                 | Update the ECS.                           |

## Members

#### `public  `[`Ecs`](#class_ecs_1a3147faa2836c2d7303648054df804b5e)`()`

Construct a new [Ecs](#class_ecs) object.

#### `public  `[`~Ecs`](#class_ecs_1ade244b0d71153520164eebe990d4c341)`()`

Destroy the [Ecs](#class_ecs) object.

#### `public Entity `[`createEntity`](#class_ecs_1ab75a4dc61543523b5c324c25008666cf)`()`

Create a new entity.

#### Returns

Entity The entity that was created

#### `public Entity `[`createEntity`](#class_ecs_1afc93751bbe752e5e6e1b325760e90493)`(Entity entity)`

Create a new entity.

#### Parameters

- `entity` The entity to create

#### Returns

Entity The entity that was created

#### `public void `[`destroyEntity`](#class_ecs_1a56ba6f97abeed71cf5940b926f62963c)`(Entity entity)`

Destroy an entity.

#### Parameters

- `entity` The entity to destroy

#### `public template<>` <br/>`inline void `[`registerComponent`](#class_ecs_1a59438a2834dedee4ec951ad00d1563fa)`()`

Register a component.

#### Parameters

- `T` The component to register

#### `public template<>` <br/>`inline void `[`addComponent`](#class_ecs_1a22ed69ee3f2a8aa6748a66ba3e470775)`(Entity entity,T component)`

Add a component to an entity.

#### Parameters

- `T` The component to add

#### Parameters

- `entity` The entity to add the component to

- `component` The component to add

#### `public template<>` <br/>`inline void `[`removeComponent`](#class_ecs_1a305fa9263bb69d5c8d20e28574a6ddf5)`(Entity entity)`

Remove a component from an entity.

#### Parameters

- `T` The component to remove

#### Parameters

- `entity` The entity to remove the component from

#### `public template<>` <br/>`inline T & `[`getComponent`](#class_ecs_1a6ac088b22cae84c4ceba78496cf87e4c)`(Entity entity)`

Get a component from an entity.

#### Parameters

- `T` The component to get

#### Parameters

- `entity` The entity to get the component from

#### Returns

T& The component

#### `public template<>` <br/>`inline ComponentType `[`getComponentType`](#class_ecs_1a4facc01feed1fd634ae83a4c4394f70b)`()`

Get a component type.

#### Parameters

- `T` The component to get the type of

#### Returns

ComponentType The component type

#### `public template<>` <br/>`inline std::shared_ptr< T > `[`registerSystem`](#class_ecs_1a5ba48f04571a846da1705c987a2efd19)`()`

Registers a new system of type T.

This function registers a new system with the system manager and returns a shared pointer to the newly registered system.

#### Parameters

- `T` The type of the system to be registered.

#### Returns

std::shared_ptr<T> A shared pointer to the newly registered system.

#### `public template<>` <br/>`inline void `[`setSignature`](#class_ecs_1ae087552b8938f3af57ac81a7f14870c4)`(Signature signature)`

Set the signature of a system.

#### Parameters

- `T` The system to set the signature of

#### Parameters

- `signature` The signature to set

#### `public void `[`update`](#class_ecs_1a9bf5c609932333a6ded63c73eba3bbd8)`(float dt)`

Update the ECS.

This function will be used to update the ECS by calling the update function of the system manager

#### Parameters

- `dt` The delta time

# class `LE::Engine::EngineError`

```
class LE::Engine::EngineError
  : public LE::Error
```

The [EngineError](#class_l_e_1_1_engine_1_1_engine_error) class represents an exception that can be thrown in the [Engine](#class_l_e_1_1_engine) class.

This class inherits from the base [Error](#class_l_e_1_1_error) class and is used to handle engine-specific errors.

## Summary

| Members                                                                                                                                    | Descriptions                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `public inline  `[`EngineError`](#class_l_e_1_1_engine_1_1_engine_error_1a121df004bfffc0b22957e4e4554ee226)`(const std::string & message)` | Constructs an [EngineError](#class_l_e_1_1_engine_1_1_engine_error) object with the specified error message. |

## Members

#### `public inline  `[`EngineError`](#class_l_e_1_1_engine_1_1_engine_error_1a121df004bfffc0b22957e4e4554ee226)`(const std::string & message)`

Constructs an [EngineError](#class_l_e_1_1_engine_1_1_engine_error) object with the specified error message.

#### Parameters

- `message` The error message.

# class `EntityManager`

The [EntityManager](#class_entity_manager) class is responsible for creating and destroying entities The [EntityManager](#class_entity_manager) class is responsible for creating and destroying entities.

## Summary

| Members                                                                                                                       | Descriptions                                                                                 |
| ----------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `public  `[`EntityManager`](#class_entity_manager_1a7555637657d090171be6ceee8451de0a)`()`                                     | Construct a new [EntityManager](#class_entity_manager) object.                               |
| `public  `[`~EntityManager`](#class_entity_manager_1a71a36c9fb8d579a1a1ec108e0fccf175)`()`                                    | Destroy the [EntityManager](#class_entity_manager) object.                                   |
| `public Entity `[`createEntity`](#class_entity_manager_1adb200f1c1441c5a937aa5ad24ead7fdb)`(void)`                            | Create a new entity.                                                                         |
| `public Entity `[`createEntity`](#class_entity_manager_1a2b398a11ea46d28f9687b2110cd10bba)`(Entity entity)`                   | Create a new entity This function will be used to create an entity a specific entity.        |
| `public void `[`destroyEntity`](#class_entity_manager_1aacc08e93994c20f37b1388ab81e62e19)`(Entity entity)`                    | Destroy an entity This function will be used to destroy an entity.                           |
| `public void `[`setSignature`](#class_entity_manager_1a2c6e0507876c18d2ee1ed03b65d60c78)`(Entity entity,Signature signature)` | Set the signature of an entity This function will be used to set the signature of an entity. |
| `public Signature `[`getSignature`](#class_entity_manager_1ad60fd822c39bbe8b0d0cc366a7de965d)`(Entity entity)`                | Get the signature of an entity This function will be used to get the signature of an entity. |

## Members

#### `public  `[`EntityManager`](#class_entity_manager_1a7555637657d090171be6ceee8451de0a)`()`

Construct a new [EntityManager](#class_entity_manager) object.

#### `public  `[`~EntityManager`](#class_entity_manager_1a71a36c9fb8d579a1a1ec108e0fccf175)`()`

Destroy the [EntityManager](#class_entity_manager) object.

#### `public Entity `[`createEntity`](#class_entity_manager_1adb200f1c1441c5a937aa5ad24ead7fdb)`(void)`

Create a new entity.

#### Returns

Entity The entity that was created

#### `public Entity `[`createEntity`](#class_entity_manager_1a2b398a11ea46d28f9687b2110cd10bba)`(Entity entity)`

Create a new entity This function will be used to create an entity a specific entity.

#### Parameters

- `entity` The entity to create

#### Returns

Entity The entity that was created

#### `public void `[`destroyEntity`](#class_entity_manager_1aacc08e93994c20f37b1388ab81e62e19)`(Entity entity)`

Destroy an entity This function will be used to destroy an entity.

#### Parameters

- `entity` The entity to destroy

#### `public void `[`setSignature`](#class_entity_manager_1a2c6e0507876c18d2ee1ed03b65d60c78)`(Entity entity,Signature signature)`

Set the signature of an entity This function will be used to set the signature of an entity.

#### Parameters

- `entity` The entity to set the signature of

- `signature` The signature to set

#### `public Signature `[`getSignature`](#class_entity_manager_1ad60fd822c39bbe8b0d0cc366a7de965d)`(Entity entity)`

Get the signature of an entity This function will be used to get the signature of an entity.

#### Parameters

- `entity` The entity to get the signature of

#### Returns

Signature The signature of the entity

# class `EntityManagerError`

```
class EntityManagerError
  : public LE::Error
```

[EntityManagerError](#class_entity_manager_error) class.

## Summary

| Members                                                                                                                                | Descriptions                                                              |
| -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `public inline  `[`EntityManagerError`](#class_entity_manager_error_1ab7b39f59d8e4761e73a1ab918971e936)`(const std::string & message)` | Construct a new [EntityManagerError](#class_entity_manager_error) object. |

## Members

#### `public inline  `[`EntityManagerError`](#class_entity_manager_error_1ab7b39f59d8e4761e73a1ab918971e936)`(const std::string & message)`

Construct a new [EntityManagerError](#class_entity_manager_error) object.

#### Parameters

- `message` The message to display

# class `LE::EventManager::EventManagerError`

```
class LE::EventManager::EventManagerError
  : public LE::Error
```

A custom exception class for handling errors specific to the [EventManager](#class_l_e_1_1_event_manager).

This class inherits from the base [Error](#class_l_e_1_1_error) class and is used to represent errors that occur within the [EventManager](#class_l_e_1_1_event_manager). It provides a constructor that accepts an error message.

**See also**: [Error](#class_l_e_1_1_error)

## Summary

| Members                                                                                                                                                        | Descriptions                                                                                       |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `public inline  `[`EventManagerError`](#class_l_e_1_1_event_manager_1_1_event_manager_error_1abe47022fdeab1cbc8559cd249c9794a1)`(const std::string & message)` | Constructs a new [EventManagerError](#class_l_e_1_1_event_manager_1_1_event_manager_error) object. |

## Members

#### `public inline  `[`EventManagerError`](#class_l_e_1_1_event_manager_1_1_event_manager_error_1abe47022fdeab1cbc8559cd249c9794a1)`(const std::string & message)`

Constructs a new [EventManagerError](#class_l_e_1_1_event_manager_1_1_event_manager_error) object.

#### Parameters

- `message` The error message to be associated with this exception.

# class `LE::GUI::Font::FontError`

```
class LE::GUI::Font::FontError
  : public LE::Error
```

Exception class for font-related errors.

This class is used to represent errors that occur within the [Font](#class_l_e_1_1_g_u_i_1_1_font) class.

## Summary

| Members                                                                                                                                        | Descriptions                                                               |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `public inline  `[`FontError`](#class_l_e_1_1_g_u_i_1_1_font_1_1_font_error_1acb57eb2210b54efcff2e4de97cc3a7dc)`(const std::string & message)` | Constructor for [FontError](#class_l_e_1_1_g_u_i_1_1_font_1_1_font_error). |

## Members

#### `public inline  `[`FontError`](#class_l_e_1_1_g_u_i_1_1_font_1_1_font_error_1acb57eb2210b54efcff2e4de97cc3a7dc)`(const std::string & message)`

Constructor for [FontError](#class_l_e_1_1_g_u_i_1_1_font_1_1_font_error).

#### Parameters

- `message` The error message.

# class `GameClock`

## Summary

| Members                                                                                                                  | Descriptions |
| ------------------------------------------------------------------------------------------------------------------------ | ------------ |
| `public inline  `[`GameClock`](#class_game_clock_1ae0327e4a501cc63879ef7fa1efa76535)`()`                                 |
| `public inline void `[`addCallback`](#class_game_clock_1a94317e19238378fac6049234d35258d1)`(Callback cb,int intervalMs)` |
| `public inline void `[`start`](#class_game_clock_1a94c3eeca57faa1826ca7eee92969a9c2)`(void)`                             |
| `public inline void `[`stop`](#class_game_clock_1a9fe1327c85032f2b5dd0719c1852663d)`(void)`                              |
| `public inline  `[`~GameClock`](#class_game_clock_1a8e2475d3480d1bb1fd69b50c592d3cfd)`()`                                |
| `typedef `[`Callback`](#class_game_clock_1a308546206dcc74cb863fdd4cf65e7132)                                             |

## Members

#### `public inline  `[`GameClock`](#class_game_clock_1ae0327e4a501cc63879ef7fa1efa76535)`()`

#### `public inline void `[`addCallback`](#class_game_clock_1a94317e19238378fac6049234d35258d1)`(Callback cb,int intervalMs)`

#### `public inline void `[`start`](#class_game_clock_1a94c3eeca57faa1826ca7eee92969a9c2)`(void)`

#### `public inline void `[`stop`](#class_game_clock_1a9fe1327c85032f2b5dd0719c1852663d)`(void)`

#### `public inline  `[`~GameClock`](#class_game_clock_1a8e2475d3480d1bb1fd69b50c592d3cfd)`()`

#### `typedef `[`Callback`](#class_game_clock_1a308546206dcc74cb863fdd4cf65e7132)

# class `GameScene`

```
class GameScene
  : public LE::Scene
```

## Summary

| Members                                                                                         | Descriptions                             |
| ----------------------------------------------------------------------------------------------- | ---------------------------------------- |
| `public inline  `[`GameScene`](#class_game_scene_1ac53cc300c8896048c0e21c67e49681b9)`()`        |
| `public inline virtual void `[`play`](#class_game_scene_1a77571bf2a4d37d15d04e887c4f978ef8)`()` | Pure virtual function to play the scene. |
| `public inline virtual void `[`stop`](#class_game_scene_1a430cdee724052d31089edc8e6b0a4bdc)`()` | Pure virtual function to stop the scene. |

## Members

#### `public inline  `[`GameScene`](#class_game_scene_1ac53cc300c8896048c0e21c67e49681b9)`()`

#### `public inline virtual void `[`play`](#class_game_scene_1a77571bf2a4d37d15d04e887c4f978ef8)`()`

Pure virtual function to play the scene.

This function must be implemented by derived classes to define the behavior when the scene is played.

#### `public inline virtual void `[`stop`](#class_game_scene_1a430cdee724052d31089edc8e6b0a4bdc)`()`

Pure virtual function to stop the scene.

This function must be implemented by derived classes to define the behavior when the scene is stopped.

# class `IClient`

## Summary

| Members                                                                                                                                                                     | Descriptions |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| `public virtual  `[`~IClient`](#class_i_client_1ae4ddb9ff8731dc47b7b2e63a97235b26)`() = default`                                                                            |
| `public void `[`connectToServer`](#class_i_client_1a06c8fec8a29784b36df054ea7b3b096f)`(void)`                                                                               |
| `public inline virtual void `[`setOnReceive`](#class_i_client_1a5327406c0fee2e588dac6159912b29a9)`(std::function< void(const `[`Request`](#struct_request) &)`> onReceive)` |
| `public void `[`readTCP`](#class_i_client_1a8671c952c70dab4f52772bbf3e34de37)`()`                                                                                           |
| `public void `[`readUDP`](#class_i_client_1a09f14ddf47817c632e289e210bdf3053)`()`                                                                                           |
| `public void `[`sendTCP`](#class_i_client_1a791a275ea2770be5796d47ce67fb938e)`(const std::string & request)`                                                                |
| `public void `[`sendUDP`](#class_i_client_1a22b25fbceded0e87611ab4e27065a2a1)`(const std::string & request)`                                                                |
| `public inline virtual int `[`getId`](#class_i_client_1aff88c98c2549e78859dbf1d7e2a06945)`() const`                                                                         |
| `public inline virtual void `[`setId`](#class_i_client_1a668693d252b77848e2a2892de25d776e)`(std::uint32_t id)`                                                              |
| `protected std::uint32_t `[`_id`](#class_i_client_1abde34ca4a939ce404bb5145343e0d688)                                                                                       |
| `protected std::function< void(const `[`Request`](#struct_request) &)`> `[`_onReceive`](#class_i_client_1a0abfb9d41669f2cdb7f8bde96286061f)                                 |
| `protected `[`Request`](#struct_request)` `[`_requestTCP`](#class_i_client_1a7db2bf280267a4f47a20400c14c78ae7)                                                              |
| `protected `[`Request`](#struct_request)` `[`_requestUDP`](#class_i_client_1a4aa9baaceecdea294268c1ebc51a76a9)                                                              |

## Members

#### `public virtual  `[`~IClient`](#class_i_client_1ae4ddb9ff8731dc47b7b2e63a97235b26)`() = default`

#### `public void `[`connectToServer`](#class_i_client_1a06c8fec8a29784b36df054ea7b3b096f)`(void)`

#### `public inline virtual void `[`setOnReceive`](#class_i_client_1a5327406c0fee2e588dac6159912b29a9)`(std::function< void(const `[`Request`](#struct_request) &)`> onReceive)`

#### `public void `[`readTCP`](#class_i_client_1a8671c952c70dab4f52772bbf3e34de37)`()`

#### `public void `[`readUDP`](#class_i_client_1a09f14ddf47817c632e289e210bdf3053)`()`

#### `public void `[`sendTCP`](#class_i_client_1a791a275ea2770be5796d47ce67fb938e)`(const std::string & request)`

#### `public void `[`sendUDP`](#class_i_client_1a22b25fbceded0e87611ab4e27065a2a1)`(const std::string & request)`

#### `public inline virtual int `[`getId`](#class_i_client_1aff88c98c2549e78859dbf1d7e2a06945)`() const`

#### `public inline virtual void `[`setId`](#class_i_client_1a668693d252b77848e2a2892de25d776e)`(std::uint32_t id)`

#### `protected std::uint32_t `[`_id`](#class_i_client_1abde34ca4a939ce404bb5145343e0d688)

#### `protected std::function< void(const `[`Request`](#struct_request) &)`> `[`_onReceive`](#class_i_client_1a0abfb9d41669f2cdb7f8bde96286061f)

#### `protected `[`Request`](#struct_request)` `[`_requestTCP`](#class_i_client_1a7db2bf280267a4f47a20400c14c78ae7)

#### `protected `[`Request`](#struct_request)` `[`_requestUDP`](#class_i_client_1a4aa9baaceecdea294268c1ebc51a76a9)

# class `IComponentArray`

[IComponentArray](#class_i_component_array) class.

This class is an interface for the [ComponentArray](#class_component_array) class It has a virtual destructor and a pure virtual function entityDestroyed This class is used to store the components of an entity

## Summary

| Members                                                                                                           | Descriptions                                                    |
| ----------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| `public virtual  `[`~IComponentArray`](#class_i_component_array_1a62d9c4e88931d5e885aaaf0e37a73600)`() = default` | Destroy the [IComponentArray](#class_i_component_array) object. |
| `public void `[`entityDestroyed`](#class_i_component_array_1a5d9ca95b925115c0602b3b3849bb6b8a)`(Entity entity)`   | entityDestroyed pure virtual function                           |

## Members

#### `public virtual  `[`~IComponentArray`](#class_i_component_array_1a62d9c4e88931d5e885aaaf0e37a73600)`() = default`

Destroy the [IComponentArray](#class_i_component_array) object.

This is a virtual destructor

#### `public void `[`entityDestroyed`](#class_i_component_array_1a5d9ca95b925115c0602b3b3849bb6b8a)`(Entity entity)`

entityDestroyed pure virtual function

This function is used to remove the component of an entity

#### Parameters

- `entity` The entity to remove the component from

# class `IListenerTCP`

## Summary

| Members                                                                                                                                                                                  | Descriptions |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| `public virtual  `[`~IListenerTCP`](#class_i_listener_t_c_p_1ad9012d3dfc158cf8fd4084bcec6c94e9)`() = default`                                                                            |
| `public void `[`WaitForConnection`](#class_i_listener_t_c_p_1ac967502cd45d96405b7269293703c04d)`()`                                                                                      |
| `public void `[`run`](#class_i_listener_t_c_p_1a6819be5b322623f45264b9c54eb76d11)`(std::shared_ptr< `[`SessionManager`](#class_session_manager)` > module)`                              |
| `public inline void `[`setOnClientConnected`](#class_i_listener_t_c_p_1a48f76fb9703b335766a11ca31626b8cf)`(std::function< void(`[`ISession`](#class_i_session) \*)`> onClientConnected)` |
| `protected std::function< void(`[`ISession`](#class_i_session) \*)`> `[`_onClientConnected`](#class_i_listener_t_c_p_1af66eaaf209dde58a340e0fb9d6459002)                                 |
| `protected std::shared_ptr< `[`SessionManager`](#class_session_manager)`>`[`_sessionManager`](#class_i_listener_t_c_p_1a410348b2b45ea46f792e8393c5382827)                                |

## Members

#### `public virtual  `[`~IListenerTCP`](#class_i_listener_t_c_p_1ad9012d3dfc158cf8fd4084bcec6c94e9)`() = default`

#### `public void `[`WaitForConnection`](#class_i_listener_t_c_p_1ac967502cd45d96405b7269293703c04d)`()`

#### `public void `[`run`](#class_i_listener_t_c_p_1a6819be5b322623f45264b9c54eb76d11)`(std::shared_ptr< `[`SessionManager`](#class_session_manager)` > module)`

#### `public inline void `[`setOnClientConnected`](#class_i_listener_t_c_p_1a48f76fb9703b335766a11ca31626b8cf)`(std::function< void(`[`ISession`](#class_i_session) \*)`> onClientConnected)`

#### `protected std::function< void(`[`ISession`](#class_i_session) \*)`> `[`_onClientConnected`](#class_i_listener_t_c_p_1af66eaaf209dde58a340e0fb9d6459002)

#### `protected std::shared_ptr< `[`SessionManager`](#class_session_manager)`>`[`_sessionManager`](#class_i_listener_t_c_p_1a410348b2b45ea46f792e8393c5382827)

# class `IListenerUDP`

## Summary

| Members                                                                                                                                                             | Descriptions |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| `public virtual  `[`~IListenerUDP`](#class_i_listener_u_d_p_1a252c42b1f360bf0ce07999f56ce6eb08)`() = default`                                                       |
| `public void `[`run`](#class_i_listener_u_d_p_1a2d8d6e239d8d6737ccb1377eea06d3b5)`(std::shared_ptr< `[`SessionManager`](#class_session_manager)` > sessionManager)` |
| `public void `[`startReceive`](#class_i_listener_u_d_p_1a485a3112410e94de15c00df4c74f7f31)`()`                                                                      |
| `protected int `[`_port`](#class_i_listener_u_d_p_1ad439bff53341687f509198045b061c4e)                                                                               |
| `protected std::shared_ptr< `[`SessionManager`](#class_session_manager)`>`[`_sessionManager`](#class_i_listener_u_d_p_1a0c6b6c5880945b8457e3079b7bb10613)           |

## Members

#### `public virtual  `[`~IListenerUDP`](#class_i_listener_u_d_p_1a252c42b1f360bf0ce07999f56ce6eb08)`() = default`

#### `public void `[`run`](#class_i_listener_u_d_p_1a2d8d6e239d8d6737ccb1377eea06d3b5)`(std::shared_ptr< `[`SessionManager`](#class_session_manager)` > sessionManager)`

#### `public void `[`startReceive`](#class_i_listener_u_d_p_1a485a3112410e94de15c00df4c74f7f31)`()`

#### `protected int `[`_port`](#class_i_listener_u_d_p_1ad439bff53341687f509198045b061c4e)

#### `protected std::shared_ptr< `[`SessionManager`](#class_session_manager)`>`[`_sessionManager`](#class_i_listener_u_d_p_1a0c6b6c5880945b8457e3079b7bb10613)

# class `INetworkModule`

Abstract base class for network modules.

This class defines the interface for network modules, providing a pure virtual function `run` that must be implemented by derived classes. It also includes a virtual destructor to ensure proper cleanup of derived classes.

## Summary

| Members                                                                                                                                                 | Descriptions                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| `public virtual  `[`~INetworkModule`](#class_i_network_module_1a4488dfa8f6a6841128ed9e270177f929)`() = default`                                         |
| `public `[`IServer`](#class_i_server)`*`[`createServer`](#class_i_network_module_1a27e4582ea86d5feb41ff3e9bef8c274e)`(int port)`                        | Runs a server [IServer](#class_i_server). |
| `public `[`IClient`](#class_i_client)`*`[`createClient`](#class_i_network_module_1a712a404c724e400bc8fd1e39fb98d339)`(const std::string & ip,int port)` |

## Members

#### `public virtual  `[`~INetworkModule`](#class_i_network_module_1a4488dfa8f6a6841128ed9e270177f929)`() = default`

#### `public `[`IServer`](#class_i_server)`*`[`createServer`](#class_i_network_module_1a27e4582ea86d5feb41ff3e9bef8c274e)`(int port)`

Runs a server [IServer](#class_i_server).

This pure virtual function must be implemented by derived classes to run the server. It is used to start the server and begin listening for incoming connections.

#### `public `[`IClient`](#class_i_client)`*`[`createClient`](#class_i_network_module_1a712a404c724e400bc8fd1e39fb98d339)`(const std::string & ip,int port)`

# class `IServer`

## Summary

| Members                                                                                                                                                                          | Descriptions |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| `public std::shared_ptr< `[`SessionManager`](#class_session_manager)`>`[`_sessionsManager`](#class_i_server_1a3854f302659b183093f2b1e53edff436)                                  |
| `public virtual  `[`~IServer`](#class_i_server_1a255cd05883cb2f4c64f0ae2a49c7f743)`() = default`                                                                                 |
| `public void `[`run`](#class_i_server_1ae5e333fb3552a20437fa5230b16b5617)`(void)`                                                                                                |
| `public inline void `[`setOnClientConnected`](#class_i_server_1abf5bfd2d8adb1daff663ec0b226703c7)`(std::function< void(`[`ISession`](#class_i_session) \*)`> onClientConnected)` |
| `protected std::shared_ptr< `[`IListenerTCP`](#class_i_listener_t_c_p)`>`[`_listenerTCP`](#class_i_server_1adec1ad96430d745e2a2831a8496efdca)                                    |
| `protected std::shared_ptr< `[`IListenerUDP`](#class_i_listener_u_d_p)`>`[`_listenerUDP`](#class_i_server_1aa68207143260d548062c6fd49213306d)                                    |

## Members

#### `public std::shared_ptr< `[`SessionManager`](#class_session_manager)`>`[`_sessionsManager`](#class_i_server_1a3854f302659b183093f2b1e53edff436)

#### `public virtual  `[`~IServer`](#class_i_server_1a255cd05883cb2f4c64f0ae2a49c7f743)`() = default`

#### `public void `[`run`](#class_i_server_1ae5e333fb3552a20437fa5230b16b5617)`(void)`

#### `public inline void `[`setOnClientConnected`](#class_i_server_1abf5bfd2d8adb1daff663ec0b226703c7)`(std::function< void(`[`ISession`](#class_i_session) \*)`> onClientConnected)`

#### `protected std::shared_ptr< `[`IListenerTCP`](#class_i_listener_t_c_p)`>`[`_listenerTCP`](#class_i_server_1adec1ad96430d745e2a2831a8496efdca)

#### `protected std::shared_ptr< `[`IListenerUDP`](#class_i_listener_u_d_p)`>`[`_listenerUDP`](#class_i_server_1aa68207143260d548062c6fd49213306d)

# class `ISession`

Interface for [Session](#class_session) communication.

This interface defines the basic operations for a [Session](#class_session), including reading data and sending messages over TCP and UDP protocols.

## Summary

| Members                                                                                                                                                                                                                               | Descriptions |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| `public virtual  `[`~ISession`](#class_i_session_1af0f1ff95a63dca900c436d15e4017afe)`() = default`                                                                                                                                    |
| `public void `[`read`](#class_i_session_1a2b273685a90874ec323296bc3c176d55)`(std::function< void(`[`ISession`](#class_i_session) \*)`> onDisconnected,std::function< void(const `[`Request`](#struct_request) &request)`> onReceive)` |
| `public void `[`sendTCP`](#class_i_session_1a1f041ebf1c2b4f3f504c8e4c22713dfe)`(const std::string & request)`                                                                                                                         |
| `public void `[`sendUDP`](#class_i_session_1a7bc6c9ebe63b904d798caaa7d4f2dafa)`(const std::string & request)`                                                                                                                         |
| `public inline int `[`getId`](#class_i_session_1a0a3e48090308f492d8d9017c48fd1f2a)`() const`                                                                                                                                          |
| `public inline void `[`setId`](#class_i_session_1a8b023b0715d2bf3c42b4b282b9f9c208)`(std::uint32_t id)`                                                                                                                               |
| `public inline bool `[`isConnected`](#class_i_session_1ab7fd8e9ec0558bee9711cc41525d316a)`() const`                                                                                                                                   |
| `public inline void `[`setConnected`](#class_i_session_1ad9aeb545ea3661e2b6d797f1b1990f93)`(bool connected)`                                                                                                                          |
| `protected std::uint32_t `[`_id`](#class_i_session_1aa9937ae8810afa0fc074baa554d739ef)                                                                                                                                                |
| `protected bool `[`_isConnected`](#class_i_session_1a6c985ddf9132044061542e06d4e31514)                                                                                                                                                |

## Members

#### `public virtual  `[`~ISession`](#class_i_session_1af0f1ff95a63dca900c436d15e4017afe)`() = default`

#### `public void `[`read`](#class_i_session_1a2b273685a90874ec323296bc3c176d55)`(std::function< void(`[`ISession`](#class_i_session) \*)`> onDisconnected,std::function< void(const `[`Request`](#struct_request) &request)`> onReceive)`

#### `public void `[`sendTCP`](#class_i_session_1a1f041ebf1c2b4f3f504c8e4c22713dfe)`(const std::string & request)`

#### `public void `[`sendUDP`](#class_i_session_1a7bc6c9ebe63b904d798caaa7d4f2dafa)`(const std::string & request)`

#### `public inline int `[`getId`](#class_i_session_1a0a3e48090308f492d8d9017c48fd1f2a)`() const`

#### `public inline void `[`setId`](#class_i_session_1a8b023b0715d2bf3c42b4b282b9f9c208)`(std::uint32_t id)`

#### `public inline bool `[`isConnected`](#class_i_session_1ab7fd8e9ec0558bee9711cc41525d316a)`() const`

#### `public inline void `[`setConnected`](#class_i_session_1ad9aeb545ea3661e2b6d797f1b1990f93)`(bool connected)`

#### `protected std::uint32_t `[`_id`](#class_i_session_1aa9937ae8810afa0fc074baa554d739ef)

#### `protected bool `[`_isConnected`](#class_i_session_1a6c985ddf9132044061542e06d4e31514)

# class `ListenerTCP`

```
class ListenerTCP
  : public IListenerTCP
```

Manages TCP Listeners for the server.

This class is responsible for handling TCP Listeners using Boost.Asio. It provides methods to wait for incoming Listeners and to run the Listener handling loop.

## Summary

| Members                                                                                                                                                                   | Descriptions                                                                       |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `public  `[`ListenerTCP`](#class_listener_t_c_p_1a525037a593c29d46494d4c945c03798c)`(int port)`                                                                           | Constructs a new [ListenerTCP](#class_listener_t_c_p) object.                      |
| `public  `[`~ListenerTCP`](#class_listener_t_c_p_1a6e650d8b3d036d84a01cb22b1301242a)`()`                                                                                  |
| `public virtual void `[`WaitForConnection`](#class_listener_t_c_p_1aafb64625421ce26fb8536fa48148f8db)`()`                                                                 | Asynchronously waits for incoming TCP Listeners.                                   |
| `public virtual void `[`run`](#class_listener_t_c_p_1af7cb23c7d6f213aeb80eceb7be4e12d1)`(std::shared_ptr< `[`SessionManager`](#class_session_manager)` > sessionManager)` | Runs the TCP Listener.                                                             |
| `protected boost::asio::io_context `[`_io_context`](#class_listener_t_c_p_1a0534255fc44e43caf060ff31652db494)                                                             | The io_context object provides core I/O functionality for asynchronous operations. |
| `protected boost::asio::ip::tcp::acceptor `[`_asioAcceptor`](#class_listener_t_c_p_1a148a2672438881ad9a8a4291316d5bcd)                                                    | An acceptor used to listen for and accept incoming TCP Listeners.                  |
| `protected boost::asio::ip::tcp::endpoint `[`_endpoint`](#class_listener_t_c_p_1a457cd16d8e84d70212bd2ef935b71b94)                                                        | Represents a TCP endpoint which includes an IP address and a port number.          |
| `protected std::thread `[`_threadContext`](#class_listener_t_c_p_1a9b6bf13fa492855cf9adc69f6e49c343)                                                                      | Thread object for managing the context of the Listener.                            |
| `protected int `[`_port`](#class_listener_t_c_p_1a8cd4614ff081e8ce70c173f7a7f985c1)                                                                                       | The port number used for the TCP Listener.                                         |

## Members

#### `public  `[`ListenerTCP`](#class_listener_t_c_p_1a525037a593c29d46494d4c945c03798c)`(int port)`

Constructs a new [ListenerTCP](#class_listener_t_c_p) object.

This constructor initializes the TCP Listener acceptor with the specified port. It sets up the ASIO acceptor to listen on the given port using the IPv4 protocol.

#### Parameters

- `port` The port number on which the TCP Listener will be accepted.

#### `public  `[`~ListenerTCP`](#class_listener_t_c_p_1a6e650d8b3d036d84a01cb22b1301242a)`()`

#### `public virtual void `[`WaitForConnection`](#class_listener_t_c_p_1aafb64625421ce26fb8536fa48148f8db)`()`

Asynchronously waits for incoming TCP Listeners.

This function initiates an asynchronous accept operation to wait for incoming TCP Listeners. When a Listener is established, it creates a new TCPSession, starts it, sends a welcome message, and stores the session. The function then recursively calls itself to continue waiting for new Listeners.

This function uses Boost.Asio for asynchronous operations.

#### `public virtual void `[`run`](#class_listener_t_c_p_1af7cb23c7d6f213aeb80eceb7be4e12d1)`(std::shared_ptr< `[`SessionManager`](#class_session_manager)` > sessionManager)`

Runs the TCP Listener.

This function starts the TCP Listener and runs the Listener handling loop. It sets up the Listener to wait for incoming Listeners and starts the ASIO context to handle the Listener operations.

#### `protected boost::asio::io_context `[`_io_context`](#class_listener_t_c_p_1a0534255fc44e43caf060ff31652db494)

The io_context object provides core I/O functionality for asynchronous operations.

This object is used to initiate and manage asynchronous operations. It is the main entry point for all I/O operations in the Boost.Asio library. The io_context object runs the event loop that processes asynchronous operations.

#### `protected boost::asio::ip::tcp::acceptor `[`_asioAcceptor`](#class_listener_t_c_p_1a148a2672438881ad9a8a4291316d5bcd)

An acceptor used to listen for and accept incoming TCP Listeners.

This member utilizes Boost.Asio's TCP acceptor to manage incoming Listener requests. It is responsible for accepting new Listeners on a specific endpoint.

#### `protected boost::asio::ip::tcp::endpoint `[`_endpoint`](#class_listener_t_c_p_1a457cd16d8e84d70212bd2ef935b71b94)

Represents a TCP endpoint which includes an IP address and a port number.

This member variable is used to specify the remote endpoint for a TCP Listener. It is part of the Boost.Asio library, which provides a consistent asynchronous model using a modern C++ approach.

#### `protected std::thread `[`_threadContext`](#class_listener_t_c_p_1a9b6bf13fa492855cf9adc69f6e49c343)

Thread object for managing the context of the Listener.

This thread is responsible for handling the operations and communication for the TCP Listener in a separate execution context to ensure non-blocking behavior and efficient handling of network tasks.

#### `protected int `[`_port`](#class_listener_t_c_p_1a8cd4614ff081e8ce70c173f7a7f985c1)

The port number used for the TCP Listener.

# class `ListenerUDP`

```
class ListenerUDP
  : public IListenerUDP
```

Manages a UDP Listener for network communication.

The [ListenerUDP](#class_listener_u_d_p) class encapsulates the functionality required to manage a UDP Listener, including sending and receiving messages. It utilizes Boost.Asio for asynchronous network operations.

This class is designed to be used in a server environment where multiple clients may connect and communicate via UDP.

The [ListenerUDP](#class_listener_u_d_p) class provides methods to start receiving messages, handle received messages, and send messages to a remote endpoint. It operates on a separate thread to ensure non-blocking network operations.

## Summary

| Members                                                                                                                                                                   | Descriptions                                                                       |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `public  `[`ListenerUDP`](#class_listener_u_d_p_1aec73f4d2ab25dc95db307cae33b6fef8)`(int port)`                                                                           | Constructs a new [ListenerUDP](#class_listener_u_d_p) object.                      |
| `public  `[`~ListenerUDP`](#class_listener_u_d_p_1a7ff670bb243ccbb10388be45c4e1a0a2)`()`                                                                                  |
| `public virtual void `[`run`](#class_listener_u_d_p_1ad95e62ccb817752d8214f0bdeaa976b9)`(std::shared_ptr< `[`SessionManager`](#class_session_manager)` > sessionManager)` | Starts the UDP Listener and runs the IO context in a separate thread.              |
| `public virtual void `[`startReceive`](#class_listener_u_d_p_1a8be26bdfafe517ad8a8ec5c4e24bbc35)`()`                                                                      | Initiates an asynchronous receive operation on the UDP socket.                     |
| `public void `[`handleReceive`](#class_listener_u_d_p_1aae050749dd3bcb418393dcca3b50f986)`(const boost::system::error_code & error,std::size_t bytes_transferred)`        | Handles the reception of data over UDP.                                            |
| `protected boost::asio::io_context `[`_io_context`](#class_listener_u_d_p_1a3635389915b113bab33ef0f7f7de730a)                                                             | The io_context object provides core I/O functionality for asynchronous operations. |
| `protected boost::asio::ip::udp::socket `[`_udpSocket`](#class_listener_u_d_p_1a82714ae775e6bcdb08c92bd0540d155a)                                                         |
| `protected boost::asio::ip::udp::endpoint `[`_remoteEndpoint`](#class_listener_u_d_p_1a8b12c7d334f7e7d4e6e195c02dedc52c)                                                  |
| `protected std::array< char, 1024 > `[`_recvBuffer`](#class_listener_u_d_p_1a399a5fb62edb5ca808b9dbfd6d6e3765)                                                            |
| `protected std::thread `[`_threadContext`](#class_listener_u_d_p_1a84d784bf7a44a2de6015c8be5e682694)                                                                      |

## Members

#### `public  `[`ListenerUDP`](#class_listener_u_d_p_1aec73f4d2ab25dc95db307cae33b6fef8)`(int port)`

Constructs a new [ListenerUDP](#class_listener_u_d_p) object.

This constructor initializes a UDP socket bound to the specified port.

#### Parameters

- `port` The port number to bind the UDP socket to.

#### `public  `[`~ListenerUDP`](#class_listener_u_d_p_1a7ff670bb243ccbb10388be45c4e1a0a2)`()`

#### `public virtual void `[`run`](#class_listener_u_d_p_1ad95e62ccb817752d8214f0bdeaa976b9)`(std::shared_ptr< `[`SessionManager`](#class_session_manager)` > sessionManager)`

Starts the UDP Listener and runs the IO context in a separate thread.

This function initiates the receiving process and then creates a new thread to run the IO context. The thread is joined to ensure that the function waits for the thread to complete before returning.

#### `public virtual void `[`startReceive`](#class_listener_u_d_p_1a8be26bdfafe517ad8a8ec5c4e24bbc35)`()`

Initiates an asynchronous receive operation on the UDP socket.

This function starts an asynchronous receive operation using Boost.Asio's async_receive_from method. When data is received, the provided lambda function is called, which in turn calls the handleReceive method with the error code and the number of bytes transferred.

#### `public void `[`handleReceive`](#class_listener_u_d_p_1aae050749dd3bcb418393dcca3b50f986)`(const boost::system::error_code & error,std::size_t bytes_transferred)`

Handles the reception of data over UDP.

This function is called when data is received on the UDP Listener. It processes the received data, sends a response back to the sender, and initiates the next receive operation.

#### Parameters

- `error` The error code indicating the result of the receive operation.

- `bytes_transferred` The number of bytes received.

#### `protected boost::asio::io_context `[`_io_context`](#class_listener_u_d_p_1a3635389915b113bab33ef0f7f7de730a)

The io_context object provides core I/O functionality for asynchronous operations.

This object is used to initiate and manage asynchronous operations. It is the main entry point for all I/O operations in the Boost.Asio library. The io_context object runs the event loop that processes asynchronous operations.

#### `protected boost::asio::ip::udp::socket `[`_udpSocket`](#class_listener_u_d_p_1a82714ae775e6bcdb08c92bd0540d155a)

#### `protected boost::asio::ip::udp::endpoint `[`_remoteEndpoint`](#class_listener_u_d_p_1a8b12c7d334f7e7d4e6e195c02dedc52c)

#### `protected std::array< char, 1024 > `[`_recvBuffer`](#class_listener_u_d_p_1a399a5fb62edb5ca808b9dbfd6d6e3765)

#### `protected std::thread `[`_threadContext`](#class_listener_u_d_p_1a84d784bf7a44a2de6015c8be5e682694)

# class `LoaderLib`

Responsible for dynamically loading network and core modules.

## Summary

| Members                                                                                                                                                       | Descriptions                                        |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| `public  `[`LoaderLib`](#class_loader_lib_1a5fe57eca180f419caf517a7e6d79a194)`(const std::string & NetworkModule,const std::string & CoreModule)`             | Constructs a [LoaderLib](#class_loader_lib) object. |
| `public  `[`~LoaderLib`](#class_loader_lib_1a2dc5f87ff973ea0b56081074c46c59c0)`()`                                                                            | Destructor cleans up loaded modules.                |
| `public void `[`LoadModule`](#class_loader_lib_1ab041da0382befc39a4c46eaf294240d6)`()`                                                                        | Loads both the network and core modules.            |
| `public `[`INetworkModule`](#class_i_network_module)`*`[`createNetworkModule`](#class_loader_lib_1ad3ac8e66a0d0512d9d35965f686a6d15)`()`                      | Creates a network module instance.                  |
| `protected std::string `[`_pathNetworkModule`](#class_loader_lib_1a35d6f22c7ae3cb659531c7dac09dbc3d)                                                          | Path to the network module.                         |
| `protected std::string `[`_pathCoreModule`](#class_loader_lib_1a632821f3a54132b1b73d67f5ebea68fd)                                                             | Path to the core module.                            |
| `protected std::function< `[`INetworkModule`](#class_i_network_module) \*()`> `[`_createNetworkModule`](#class_loader_lib_1a0216e1bb6c5073b0e3af79ed7da0dbf0) | Function to create a network module.                |
| `protected LIB_HANDLE `[`_handleNetworkModule`](#class_loader_lib_1a64bb8c47bcde0f96e05310f8000ed89e)                                                         | Handle to the network module.                       |
| `protected LIB_HANDLE `[`_handleCoreModule`](#class_loader_lib_1a1faa71911280b632dbce3358bbff7cf9)                                                            | Handle to the core module.                          |

## Members

#### `public  `[`LoaderLib`](#class_loader_lib_1a5fe57eca180f419caf517a7e6d79a194)`(const std::string & NetworkModule,const std::string & CoreModule)`

Constructs a [LoaderLib](#class_loader_lib) object.

#### Parameters

- `NetworkModule` Path to the network module.

- `CoreModule` Path to the core module.

#### `public  `[`~LoaderLib`](#class_loader_lib_1a2dc5f87ff973ea0b56081074c46c59c0)`()`

Destructor cleans up loaded modules.

#### `public void `[`LoadModule`](#class_loader_lib_1ab041da0382befc39a4c46eaf294240d6)`()`

Loads both the network and core modules.

#### Exceptions

- `[LoaderLibError](#class_loader_lib_error)` If either module fails to load.

#### `public `[`INetworkModule`](#class_i_network_module)`*`[`createNetworkModule`](#class_loader_lib_1ad3ac8e66a0d0512d9d35965f686a6d15)`()`

Creates a network module instance.

#### Returns

A pointer to the created network module instance.

#### `protected std::string `[`_pathNetworkModule`](#class_loader_lib_1a35d6f22c7ae3cb659531c7dac09dbc3d)

Path to the network module.

#### `protected std::string `[`_pathCoreModule`](#class_loader_lib_1a632821f3a54132b1b73d67f5ebea68fd)

Path to the core module.

#### `protected std::function< `[`INetworkModule`](#class_i_network_module) \*()`> `[`_createNetworkModule`](#class_loader_lib_1a0216e1bb6c5073b0e3af79ed7da0dbf0)

Function to create a network module.

#### `protected LIB_HANDLE `[`_handleNetworkModule`](#class_loader_lib_1a64bb8c47bcde0f96e05310f8000ed89e)

Handle to the network module.

#### `protected LIB_HANDLE `[`_handleCoreModule`](#class_loader_lib_1a1faa71911280b632dbce3358bbff7cf9)

Handle to the core module.

# class `LoaderLibError`

```
class LoaderLibError
  : public std::exception
```

Exception class for loader errors.

## Summary

| Members                                                                                                                                 | Descriptions |
| --------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| `public inline  explicit `[`LoaderLibError`](#class_loader_lib_error_1a4f1e46c1ae640f26fba6e6efb35740f7)`(const std::string & message)` |
| `public inline const char * `[`what`](#class_loader_lib_error_1ae61c00bbf6e43bb17fba5a82d557dc51)`() const`                             |

## Members

#### `public inline  explicit `[`LoaderLibError`](#class_loader_lib_error_1a4f1e46c1ae640f26fba6e6efb35740f7)`(const std::string & message)`

#### `public inline const char * `[`what`](#class_loader_lib_error_1ae61c00bbf6e43bb17fba5a82d557dc51)`() const`

# class `LE::Matrix::MatrixError`

```
class LE::Matrix::MatrixError
  : public LE::Error
```

Represents an error that can occur in the [Matrix](#class_l_e_1_1_matrix) class.

## Summary

| Members                                                                                                                                    | Descriptions                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| `public inline  `[`MatrixError`](#class_l_e_1_1_matrix_1_1_matrix_error_1abe2d4be6a7dd89c266c0b9f7681ca7e2)`(std::string const & message)` | Constructs a [MatrixError](#class_l_e_1_1_matrix_1_1_matrix_error) object with the specified error message. |

## Members

#### `public inline  `[`MatrixError`](#class_l_e_1_1_matrix_1_1_matrix_error_1abe2d4be6a7dd89c266c0b9f7681ca7e2)`(std::string const & message)`

Constructs a [MatrixError](#class_l_e_1_1_matrix_1_1_matrix_error) object with the specified error message.

#### Parameters

- `message` The error message.

# class `Message`

A class representing a message with an ECS ID and a topic name.

The [Message](#class_message) class provides methods to set and get the ECS ID and topic name. It is used to encapsulate message data within the system.

The destructor is defaulted.

## Summary

| Members                                                                                                               | Descriptions                                       |
| --------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| `public  `[`Message`](#class_message_1a2ccdab4b2313d398d49f638a53f30103)`(void)`                                      | Constructs a new [Message](#class_message) object. |
| `public  `[`~Message`](#class_message_1a2ce422093306470fa002324c252650a2)`(void) = default`                           | Destroys the [Message](#class_message) object.     |
| `public inline void `[`setMagicNumber`](#class_message_1a166ebf912a5d93b8dd444d63b196ef0d)`(uint8_t magicNumber)`     | Sets the MagicNumber ID for the message.           |
| `public inline uint8_t `[`getMagicNumber`](#class_message_1a3e5b6f70909f3a631935105d7f2952b6)`(void)`                 | Gets the MagicNumber ID of the message.            |
| `public inline void `[`setEmmiterID`](#class_message_1a47dff35f6cb3eaf577d8a3fbc6477a76)`(std::uint8_t emmiter_id)`   | Sets the ECS ID for the message.                   |
| `public inline std::uint8_t `[`getEmmiterID`](#class_message_1a3f0858ed81105410bdcb9e0e62ef1ec1)`(void) const`        | Gets the ECS ID of the message.                    |
| `public inline void `[`setReceiverID`](#class_message_1ae554e5832f0fef9b5048cb55ebd9eab1)`(std::uint8_t receiver_id)` | Sets the receiver ID for the message.              |
| `public inline std::uint8_t `[`getReceiverID`](#class_message_1a2e8727680656520bb5b9a8dd13b70b02)`(void) const`       | Gets the receiver ID of the message.               |
| `public inline void `[`setTopicID`](#class_message_1a66b8d4123ebb886963bcbea48c671972)`(std::uint8_t topic_id)`       | Sets the topic id for the message.                 |
| `public inline std::uint8_t `[`getTopicID`](#class_message_1ab2ebeefe4d30d3d11d77d0b3394166ef)`(void) const`          | Gets the topic id of the message.                  |
| `public inline void `[`setAction`](#class_message_1a8321b85f3fb889262abeca5baf591de5)`(std::uint8_t action)`          | Sets the action for the message.                   |
| `public inline std::uint8_t `[`getAction`](#class_message_1a47e34256eca0a267ca0c39a779e3fc93)`(void) const`           | Gets the action of the message.                    |
| `public inline void `[`setBody`](#class_message_1a029751d4c37fb13ebcaf00d41ce5087a)`(`[`Body`](#struct_body)` body)`  | Sets the body for the message.                     |
| `public inline `[`Body`](#struct_body)` `[`getBody`](#class_message_1a8b8d4e69b0719e4c0fe7f265a9749c2b)`(void) const` | Gets the body of the message.                      |
| `public std::string `[`serialize`](#class_message_1a2e746155f82ffbf2176d40e78edf28c3)`(void) const`                   | Serializes the message.                            |
| `public void `[`deserialize`](#class_message_1abec5fc98f8716a0f030861578c4caf73)`(std::string raw_request)`           | Deserializes the message.                          |

## Members

#### `public  `[`Message`](#class_message_1a2ccdab4b2313d398d49f638a53f30103)`(void)`

Constructs a new [Message](#class_message) object.

#### `public  `[`~Message`](#class_message_1a2ce422093306470fa002324c252650a2)`(void) = default`

Destroys the [Message](#class_message) object.

#### `public inline void `[`setMagicNumber`](#class_message_1a166ebf912a5d93b8dd444d63b196ef0d)`(uint8_t magicNumber)`

Sets the MagicNumber ID for the message.

#### Parameters

- `magicNumber` The MagicNumber ID to be set.

#### `public inline uint8_t `[`getMagicNumber`](#class_message_1a3e5b6f70909f3a631935105d7f2952b6)`(void)`

Gets the MagicNumber ID of the message.

#### Returns

The MagicNumber ID of the message.

#### `public inline void `[`setEmmiterID`](#class_message_1a47dff35f6cb3eaf577d8a3fbc6477a76)`(std::uint8_t emmiter_id)`

Sets the ECS ID for the message.

#### Parameters

- `ecs_id` The ECS ID to be set.

#### `public inline std::uint8_t `[`getEmmiterID`](#class_message_1a3f0858ed81105410bdcb9e0e62ef1ec1)`(void) const`

Gets the ECS ID of the message.

#### Returns

The ECS ID of the message.

#### `public inline void `[`setReceiverID`](#class_message_1ae554e5832f0fef9b5048cb55ebd9eab1)`(std::uint8_t receiver_id)`

Sets the receiver ID for the message.

#### Parameters

- `receiver_id` The receiver ID to be set.

#### `public inline std::uint8_t `[`getReceiverID`](#class_message_1a2e8727680656520bb5b9a8dd13b70b02)`(void) const`

Gets the receiver ID of the message.

#### Returns

The receiver ID of the message.

#### `public inline void `[`setTopicID`](#class_message_1a66b8d4123ebb886963bcbea48c671972)`(std::uint8_t topic_id)`

Sets the topic id for the message.

#### Parameters

- `topic_name` The topic id to be set.

#### `public inline std::uint8_t `[`getTopicID`](#class_message_1ab2ebeefe4d30d3d11d77d0b3394166ef)`(void) const`

Gets the topic id of the message.

#### Returns

The topic id of the message.

#### `public inline void `[`setAction`](#class_message_1a8321b85f3fb889262abeca5baf591de5)`(std::uint8_t action)`

Sets the action for the message.

#### Parameters

- `action` The action to be set.

#### `public inline std::uint8_t `[`getAction`](#class_message_1a47e34256eca0a267ca0c39a779e3fc93)`(void) const`

Gets the action of the message.

#### Returns

The action of the message.

#### `public inline void `[`setBody`](#class_message_1a029751d4c37fb13ebcaf00d41ce5087a)`(`[`Body`](#struct_body)` body)`

Sets the body for the message.

#### Parameters

- `body` The body to be set.

#### `public inline `[`Body`](#struct_body)` `[`getBody`](#class_message_1a8b8d4e69b0719e4c0fe7f265a9749c2b)`(void) const`

Gets the body of the message.

#### Returns

The body of the message.

#### `public std::string `[`serialize`](#class_message_1a2e746155f82ffbf2176d40e78edf28c3)`(void) const`

Serializes the message.

#### Returns

A unique pointer to the serialized request.

#### `public void `[`deserialize`](#class_message_1abec5fc98f8716a0f030861578c4caf73)`(std::string raw_request)`

Deserializes the message.

#### Parameters

- `request` A unique pointer to the request to be deserialized.

# class `MyContainer`

```
class MyContainer
  : public LE::GUI::Container
```

## Summary

| Members                                                                                                                 | Descriptions |
| ----------------------------------------------------------------------------------------------------------------------- | ------------ |
| `public inline  `[`MyContainer`](#class_my_container_1ad393151a2842651b62e091e37b5eb122)`(const std::string & content)` |
| `public inline  `[`~MyContainer`](#class_my_container_1ac127514c5a87cb86026557144ccb732d)`()`                           |

## Members

#### `public inline  `[`MyContainer`](#class_my_container_1ad393151a2842651b62e091e37b5eb122)`(const std::string & content)`

#### `public inline  `[`~MyContainer`](#class_my_container_1ac127514c5a87cb86026557144ccb732d)`()`

# class `MyParentContainer`

```
class MyParentContainer
  : public LE::GUI::Container
```

## Summary

| Members                                                                                                    | Descriptions |
| ---------------------------------------------------------------------------------------------------------- | ------------ |
| `public inline  `[`MyParentContainer`](#class_my_parent_container_1aa49d96e3459800840407a0e38085e51e)`()`  |
| `public inline  `[`~MyParentContainer`](#class_my_parent_container_1ad53b10d13aa4131ccc3af930751da4e3)`()` |

## Members

#### `public inline  `[`MyParentContainer`](#class_my_parent_container_1aa49d96e3459800840407a0e38085e51e)`()`

#### `public inline  `[`~MyParentContainer`](#class_my_parent_container_1ad53b10d13aa4131ccc3af930751da4e3)`()`

# class `MyScene`

```
class MyScene
  : public LE::Scene
```

## Summary

| Members                                                                                       | Descriptions                             |
| --------------------------------------------------------------------------------------------- | ---------------------------------------- |
| `public inline  `[`MyScene`](#class_my_scene_1a45f6565344205f29292108f1625ed6b9)`()`          |
| `public inline virtual void `[`play`](#class_my_scene_1a4b205fef1ca42d6685c5f61ad634fc86)`()` | Pure virtual function to play the scene. |
| `public inline virtual void `[`stop`](#class_my_scene_1a1dbbd797bbe65badbbbea2078cd3d8aa)`()` | Pure virtual function to stop the scene. |

## Members

#### `public inline  `[`MyScene`](#class_my_scene_1a45f6565344205f29292108f1625ed6b9)`()`

#### `public inline virtual void `[`play`](#class_my_scene_1a4b205fef1ca42d6685c5f61ad634fc86)`()`

Pure virtual function to play the scene.

This function must be implemented by derived classes to define the behavior when the scene is played.

#### `public inline virtual void `[`stop`](#class_my_scene_1a1dbbd797bbe65badbbbea2078cd3d8aa)`()`

Pure virtual function to stop the scene.

This function must be implemented by derived classes to define the behavior when the scene is stopped.

# class `PackUnpack`

## Summary

| Members                                                                                       | Descriptions |
| --------------------------------------------------------------------------------------------- | ------------ |
| `public  `[`PackUnpack`](#class_pack_unpack_1a3233028a74cec28111d50608066dea8c)`() = delete`  |
| `public  `[`~PackUnpack`](#class_pack_unpack_1a3eb5831fb5ebc3ba86fdd5c5ad31cae1)`() = delete` |

## Members

#### `public  `[`PackUnpack`](#class_pack_unpack_1a3233028a74cec28111d50608066dea8c)`() = delete`

#### `public  `[`~PackUnpack`](#class_pack_unpack_1a3eb5831fb5ebc3ba86fdd5c5ad31cae1)`() = delete`

# class `Render2DSystem`

```
class Render2DSystem
  : public System
```

A render 2D system.

This system is responsible for rendering 2D entities. It uses a shader to render the entities.

## Summary

| Members                                                                                                                                 | Descriptions                                              |
| --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| `public  `[`Render2DSystem`](#class_render2_d_system_1aa2c53fa2de35976e19cbc80a0056829e)`()`                                            | Construct a new Render 2D [System](#class_system) object. |
| `public  `[`~Render2DSystem`](#class_render2_d_system_1a1fb510c90238e3becf0623293e466ddb)`()`                                           | Destroy the Render 2D [System](#class_system) object.     |
| `public virtual void `[`update`](#class_render2_d_system_1a7806a1389bfb62f055c998896005abf2)`(`[`Ecs`](#class_ecs)` * ecs,float delta)` | Update the system.                                        |

## Members

#### `public  `[`Render2DSystem`](#class_render2_d_system_1aa2c53fa2de35976e19cbc80a0056829e)`()`

Construct a new Render 2D [System](#class_system) object.

#### `public  `[`~Render2DSystem`](#class_render2_d_system_1a1fb510c90238e3becf0623293e466ddb)`()`

Destroy the Render 2D [System](#class_system) object.

#### `public virtual void `[`update`](#class_render2_d_system_1a7806a1389bfb62f055c998896005abf2)`(`[`Ecs`](#class_ecs)` * ecs,float delta)`

Update the system.

This function will be used to update the system

#### Parameters

- `ecs` The ecs

- `delta` The delta time

# class `ResponsibilityChain`

## Summary

| Members                                                                                                                                                                 | Descriptions |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| `public inline void `[`setActionCallback`](#class_responsibility_chain_1aa92a13931ca94f8d6e358cfb537ce53f)`(char action,const std::vector< CallBackFunc > & callbacks)` |
| `public inline void `[`addActionCallback`](#class_responsibility_chain_1af0419ed49a4a44c88d47e481aac89e60)`(char action,const CallBackFunc & callback)`                 |
| `public inline std::vector< CallBackFunc > `[`getActionCallbacks`](#class_responsibility_chain_1ab2dfe8f1c41f3310b3f5871349113441)`(char action) const`                 |
| `public inline void `[`clearActionCallbacks`](#class_responsibility_chain_1a6f2088bf570e039d629052a4a04e838d)`(char action)`                                            |

## Members

#### `public inline void `[`setActionCallback`](#class_responsibility_chain_1aa92a13931ca94f8d6e358cfb537ce53f)`(char action,const std::vector< CallBackFunc > & callbacks)`

#### `public inline void `[`addActionCallback`](#class_responsibility_chain_1af0419ed49a4a44c88d47e481aac89e60)`(char action,const CallBackFunc & callback)`

#### `public inline std::vector< CallBackFunc > `[`getActionCallbacks`](#class_responsibility_chain_1ab2dfe8f1c41f3310b3f5871349113441)`(char action) const`

#### `public inline void `[`clearActionCallbacks`](#class_responsibility_chain_1a6f2088bf570e039d629052a4a04e838d)`(char action)`

# class `LE::Scene::SceneError`

```
class LE::Scene::SceneError
  : public LE::Error
```

Exception class for scene-related errors.

This class is used to represent errors that occur within the [Scene](#class_l_e_1_1_scene) class. It inherits from the base [Error](#class_l_e_1_1_error) class.

## Summary

| Members                                                                                                                                 | Descriptions                                                        |
| --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `public inline  `[`SceneError`](#class_l_e_1_1_scene_1_1_scene_error_1a1c9d8288cf6f33ac64344821b1a61f7e)`(const std::string & message)` | Constructor for [SceneError](#class_l_e_1_1_scene_1_1_scene_error). |

## Members

#### `public inline  `[`SceneError`](#class_l_e_1_1_scene_1_1_scene_error_1a1c9d8288cf6f33ac64344821b1a61f7e)`(const std::string & message)`

Constructor for [SceneError](#class_l_e_1_1_scene_1_1_scene_error).

#### Parameters

- `message` The error message.

# class `LE::SceneManager::SceneManagerError`

```
class LE::SceneManager::SceneManagerError
  : public LE::Error
```

A custom exception class for handling errors specific to the [SceneManager](#class_l_e_1_1_scene_manager).

This class inherits from the base [Error](#class_l_e_1_1_error) class and is used to represent errors that occur within the [SceneManager](#class_l_e_1_1_scene_manager). It provides a constructor that accepts an error message.

**See also**: [Error](#class_l_e_1_1_error)

## Summary

| Members                                                                                                                                                        | Descriptions                                                                                       |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `public inline  `[`SceneManagerError`](#class_l_e_1_1_scene_manager_1_1_scene_manager_error_1ade52e450d47e2b33189a7b102978ddf4)`(const std::string & message)` | Constructs a new [SceneManagerError](#class_l_e_1_1_scene_manager_1_1_scene_manager_error) object. |

## Members

#### `public inline  `[`SceneManagerError`](#class_l_e_1_1_scene_manager_1_1_scene_manager_error_1ade52e450d47e2b33189a7b102978ddf4)`(const std::string & message)`

Constructs a new [SceneManagerError](#class_l_e_1_1_scene_manager_1_1_scene_manager_error) object.

#### Parameters

- `message` The error message to be associated with this exception.

# class `Server`

```
class Server
  : public IServer
```

## Summary

| Members                                                                                 | Descriptions |
| --------------------------------------------------------------------------------------- | ------------ |
| `public  `[`Server`](#class_server_1a7d1fe6ba5f0fe9190a4f039662ea0e85)`(int port)`      |
| `public  `[`~Server`](#class_server_1a4b3aa2579cb1c8cd1d069582c14d0fa6)`()`             |
| `public virtual void `[`run`](#class_server_1a315fc385bb4e2fefedaca409edbe312c)`(void)` |

## Members

#### `public  `[`Server`](#class_server_1a7d1fe6ba5f0fe9190a4f039662ea0e85)`(int port)`

#### `public  `[`~Server`](#class_server_1a4b3aa2579cb1c8cd1d069582c14d0fa6)`()`

#### `public virtual void `[`run`](#class_server_1a315fc385bb4e2fefedaca409edbe312c)`(void)`

# class `ServerBroker`

```
class ServerBroker
  : public Broker
```

A class that extends [Broker](#class_broker) to manage server-side network communication.

The [ServerBroker](#class_server_broker) class is responsible for handling network operations on the server side. It listens on a specified port and manages network routines.

## Summary

| Members                                                                                                                                                                                              | Descriptions                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| `public  `[`ServerBroker`](#class_server_broker_1a6406a1d8a63955e1a5d7f1836438a51f)`(`[`INetworkModule`](#class_i_network_module)` * network_module,std::uint32_t ecs_id,std::uint16_t listen_port)` | Constructs a new [ServerBroker](#class_server_broker) object. |
| `public  `[`~ServerBroker`](#class_server_broker_1a1acdd5ecffd8164cff971683ad9ba00c)`(void)`                                                                                                         | Destroys the [ServerBroker](#class_server_broker) object.     |
| `public inline std::deque< std::shared_ptr< `[`ISession`](#class_i_session)`> >`[`getClientsSessions`](#class_server_broker_1af7d98b859a32e513f47d3e1ab9b18811)`(void) const`                        | Get all clients id connected to the server.                   |

## Members

#### `public  `[`ServerBroker`](#class_server_broker_1a6406a1d8a63955e1a5d7f1836438a51f)`(`[`INetworkModule`](#class_i_network_module)` * network_module,std::uint32_t ecs_id,std::uint16_t listen_port)`

Constructs a new [ServerBroker](#class_server_broker) object.

#### Parameters

- `network_module` The network module to use for communication.

- `ecs_id` The ID of the ECS (Entity Component [System](#class_system)).

- `listen_port` The port on which the server will listen for incoming connections.

#### `public  `[`~ServerBroker`](#class_server_broker_1a1acdd5ecffd8164cff971683ad9ba00c)`(void)`

Destroys the [ServerBroker](#class_server_broker) object.

#### `public inline std::deque< std::shared_ptr< `[`ISession`](#class_i_session)`> >`[`getClientsSessions`](#class_server_broker_1af7d98b859a32e513f47d3e1ab9b18811)`(void) const`

Get all clients id connected to the server.

#### Returns

The list of clients id.

# class `Session`

```
class Session
  : public ISession
```

Manages a session using Boost.Asio.

The [Session](#class_session) class handles the lifecycle of a session, including reading from and writing to the socket.

## Summary

| Members                                                                                                                                                                                                                                     | Descriptions                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| `public  `[`Session`](#class_session_1a88d71461f1203f0ae3d1eece46c9466c)`(boost::asio::ip::tcp::socket socket)`                                                                                                                             | Constructs a new [Session](#class_session) object.      |
| `public  `[`~Session`](#class_session_1a8753bb9dee966b7d39abc9b7237cd665)`()`                                                                                                                                                               |
| `public virtual void `[`read`](#class_session_1acf2ddc75112e46fffffce9c1e41375f4)`(std::function< void(`[`ISession`](#class_i_session) \*)`> onDisconnected,std::function< void(const `[`Request`](#struct_request) &request)`> onReceive)` | Initiates an asynchronous read operation on the socket. |
| `public virtual void `[`sendTCP`](#class_session_1a10f4500082d96b4eed7f4492cacf0c4c)`(const std::string & request)`                                                                                                                         |
| `public virtual void `[`sendUDP`](#class_session_1aeef8fc7ca51615d032d813136e00a295)`(const std::string & request)`                                                                                                                         |
| `public inline void `[`setUdpEndpoint`](#class_session_1a869697db5c17f31e2876fbdbc43ab536)`(boost::asio::ip::udp::endpoint udp_endpoint)`                                                                                                   |
| `protected boost::asio::io_service `[`_io_service`](#class_session_1a680b03ab87dd1279622e71d5e2142c63)                                                                                                                                      |
| `protected boost::asio::ip::tcp::endpoint `[`_endpoint`](#class_session_1a8044f926bfc8171088e19efc454bd8b5)                                                                                                                                 |
| `protected boost::asio::ip::tcp::socket `[`_socketTCP`](#class_session_1a819a099ba3d5c71a0ea37f9a789cf8a2)                                                                                                                                  |
| `protected boost::asio::ip::udp::socket `[`_socketUDP`](#class_session_1aae258a0bf4fe729211f6607972625cfd)                                                                                                                                  |
| `protected boost::asio::ip::udp::endpoint `[`_udp_endpoint`](#class_session_1a16d90caa22cad247a77942748454a31a)                                                                                                                             |
| `protected `[`Request`](#struct_request)` `[`_data`](#class_session_1acf3706b6f48e969f1a9fd19bca52dda9)                                                                                                                                     |

## Members

#### `public  `[`Session`](#class_session_1a88d71461f1203f0ae3d1eece46c9466c)`(boost::asio::ip::tcp::socket socket)`

Constructs a new [Session](#class_session) object.

This constructor initializes a [Session](#class_session) with a given socket.

#### Parameters

- `socket` The socket to be used for the session. The socket is moved into the [Session](#class_session) object.

#### `public  `[`~Session`](#class_session_1a8753bb9dee966b7d39abc9b7237cd665)`()`

#### `public virtual void `[`read`](#class_session_1acf2ddc75112e46fffffce9c1e41375f4)`(std::function< void(`[`ISession`](#class_i_session) \*)`> onDisconnected,std::function< void(const `[`Request`](#struct_request) &request)`> onReceive)`

Initiates an asynchronous read operation on the socket.

This function starts an asynchronous read operation using Boost.Asio's `async_read_some` method. It reads data into the `_data` buffer up to `_max_length` bytes. Upon completion of the read operation, the provided lambda function is called.

The lambda function checks for errors and, if none are found, prints the received data and its size to the standard output. It then clears the `_data` buffer and recursively calls `[read()](#class_session_1acf2ddc75112e46fffffce9c1e41375f4)` to continue reading data.

This function is designed to be called repeatedly to handle continuous data reception.

#### `public virtual void `[`sendTCP`](#class_session_1a10f4500082d96b4eed7f4492cacf0c4c)`(const std::string & request)`

#### `public virtual void `[`sendUDP`](#class_session_1aeef8fc7ca51615d032d813136e00a295)`(const std::string & request)`

#### `public inline void `[`setUdpEndpoint`](#class_session_1a869697db5c17f31e2876fbdbc43ab536)`(boost::asio::ip::udp::endpoint udp_endpoint)`

#### `protected boost::asio::io_service `[`_io_service`](#class_session_1a680b03ab87dd1279622e71d5e2142c63)

#### `protected boost::asio::ip::tcp::endpoint `[`_endpoint`](#class_session_1a8044f926bfc8171088e19efc454bd8b5)

#### `protected boost::asio::ip::tcp::socket `[`_socketTCP`](#class_session_1a819a099ba3d5c71a0ea37f9a789cf8a2)

#### `protected boost::asio::ip::udp::socket `[`_socketUDP`](#class_session_1aae258a0bf4fe729211f6607972625cfd)

#### `protected boost::asio::ip::udp::endpoint `[`_udp_endpoint`](#class_session_1a16d90caa22cad247a77942748454a31a)

#### `protected `[`Request`](#struct_request)` `[`_data`](#class_session_1acf3706b6f48e969f1a9fd19bca52dda9)

# class `SessionManager`

## Summary

| Members                                                                                                                                                                    | Descriptions |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| `public std::deque< std::shared_ptr< `[`ISession`](#class_i_session)`> >`[`_sessions`](#class_session_manager_1aeb61b388a730891d84b2e7ada928b1ed)                          |
| `public  `[`SessionManager`](#class_session_manager_1a7f51951c347b4d3f678397b2816a16fc)`() = default`                                                                      |
| `public virtual  `[`~SessionManager`](#class_session_manager_1a35aeb8a0581b4471cfc9e5e3feda335e)`() = default`                                                             |
| `public inline virtual void `[`addClient`](#class_session_manager_1ab0ac42f960795c376906156cc7db1c98)`(std::shared_ptr< `[`ISession`](#class_i_session)` > client)`        |
| `public inline virtual std::deque< std::shared_ptr< `[`ISession`](#class_i_session)`> > &`[`getClients`](#class_session_manager_1a11f2a6651fc937b3f0ce553151ac0568)`()`    |
| `public inline virtual std::shared_ptr< `[`ISession`](#class_i_session)`>`[`getClientById`](#class_session_manager_1a1869ed9efcf5b9000c388d20db9bde0f)`(std::uint32_t id)` |
| `public inline virtual void `[`removeClientById`](#class_session_manager_1ad90ffa9fc6d1006c42cfc600da178ae1)`(std::uint32_t id)`                                           |
| `public inline void `[`setOnReceive`](#class_session_manager_1ae11299f8c4cfdc040a7dcb94f327e265)`(std::function< void(const `[`Request`](#struct_request) &)`> onReceive)` |
| `public inline std::function< void(const `[`Request`](#struct_request) &)`> `[`getOnReceive`](#class_session_manager_1a37f616952a6518fe381f1f36eb500e66)`()`               |
| `protected std::function< void(const `[`Request`](#struct_request) &)`> `[`_onReceive`](#class_session_manager_1a860edac10aa1cfea4d76d0478895c0d2)                         |

## Members

#### `public std::deque< std::shared_ptr< `[`ISession`](#class_i_session)`> >`[`_sessions`](#class_session_manager_1aeb61b388a730891d84b2e7ada928b1ed)

#### `public  `[`SessionManager`](#class_session_manager_1a7f51951c347b4d3f678397b2816a16fc)`() = default`

#### `public virtual  `[`~SessionManager`](#class_session_manager_1a35aeb8a0581b4471cfc9e5e3feda335e)`() = default`

#### `public inline virtual void `[`addClient`](#class_session_manager_1ab0ac42f960795c376906156cc7db1c98)`(std::shared_ptr< `[`ISession`](#class_i_session)` > client)`

#### `public inline virtual std::deque< std::shared_ptr< `[`ISession`](#class_i_session)`> > &`[`getClients`](#class_session_manager_1a11f2a6651fc937b3f0ce553151ac0568)`()`

#### `public inline virtual std::shared_ptr< `[`ISession`](#class_i_session)`>`[`getClientById`](#class_session_manager_1a1869ed9efcf5b9000c388d20db9bde0f)`(std::uint32_t id)`

#### `public inline virtual void `[`removeClientById`](#class_session_manager_1ad90ffa9fc6d1006c42cfc600da178ae1)`(std::uint32_t id)`

#### `public inline void `[`setOnReceive`](#class_session_manager_1ae11299f8c4cfdc040a7dcb94f327e265)`(std::function< void(const `[`Request`](#struct_request) &)`> onReceive)`

#### `public inline std::function< void(const `[`Request`](#struct_request) &)`> `[`getOnReceive`](#class_session_manager_1a37f616952a6518fe381f1f36eb500e66)`()`

#### `protected std::function< void(const `[`Request`](#struct_request) &)`> `[`_onReceive`](#class_session_manager_1a860edac10aa1cfea4d76d0478895c0d2)

# class `LE::Shader::ShaderError`

```
class LE::Shader::ShaderError
  : public LE::Error
```

The [ShaderError](#class_l_e_1_1_shader_1_1_shader_error) class represents an error that can occur during shader compilation.

## Summary

| Members                                                                                                                                    | Descriptions                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| `public inline  `[`ShaderError`](#class_l_e_1_1_shader_1_1_shader_error_1a842d2c68ab82f0e6025a586b269cd5e6)`(const std::string & message)` | Constructs a [ShaderError](#class_l_e_1_1_shader_1_1_shader_error) object with the given error message. |

## Members

#### `public inline  `[`ShaderError`](#class_l_e_1_1_shader_1_1_shader_error_1a842d2c68ab82f0e6025a586b269cd5e6)`(const std::string & message)`

Constructs a [ShaderError](#class_l_e_1_1_shader_1_1_shader_error) object with the given error message.

#### Parameters

- `message` The error message.

# class `System`

The [System](#class_system) class is the base.

## Summary

| Members                                                                                                            | Descriptions                                                       |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `public std::set< Entity > `[`_entities`](#class_system_1a669e06d140158c7d75083d5d0b436845)                        | The entities that the system is responsible for.                   |
| `public void `[`update`](#class_system_1aac34badcf4f522c0517587c962cf1317)`(`[`Ecs`](#class_ecs)` * ecs,float dt)` | Update the system This function will be used to update the system. |

## Members

#### `public std::set< Entity > `[`_entities`](#class_system_1a669e06d140158c7d75083d5d0b436845)

The entities that the system is responsible for.

#### `public void `[`update`](#class_system_1aac34badcf4f522c0517587c962cf1317)`(`[`Ecs`](#class_ecs)` * ecs,float dt)`

Update the system This function will be used to update the system.

# class `SystemManager`

The [SystemManager](#class_system_manager) class is responsible for registering systems and entities The [SystemManager](#class_system_manager) class is responsible for registering systems and entities.

## Summary

| Members                                                                                                                                              | Descriptions                                                                               |
| ---------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `public template<>` <br/>`inline std::shared_ptr< T > `[`registerSystem`](#class_system_manager_1aec205edd181a6bf53f7ccbd4d588b703)`()`              | Register a system This function will be used to register a system.                         |
| `public template<>` <br/>`inline void `[`setSignature`](#class_system_manager_1a2064240b2e13242fc7dab16c19dffdae)`(Signature signature)`             | Set the signature of a system This function will be used to set the signature of a system. |
| `public inline void `[`entityDestroyed`](#class_system_manager_1a8e4d8dfca2326b23e9d0d2567e10d79f)`(Entity entity)`                                  | Entity destroyed This function will be used to destroy an entity.                          |
| `public inline void `[`entitySignatureChanged`](#class_system_manager_1af59a78e7d984c50994aab6447883da96)`(Entity entity,Signature entitySignature)` | Entity signature changed This function will be used to change the signature of an entity.  |
| `public template<>` <br/>`inline void `[`deleteSystem`](#class_system_manager_1a9d29bdde279bf2583fcb6e9f3ddfac87)`()`                                | Delete a system.                                                                           |
| `public inline void `[`update`](#class_system_manager_1a95dea3ef5b39735567125408f21840bd)`(`[`Ecs`](#class_ecs)` * ecs,float dt)`                    | Update the systems.                                                                        |

## Members

#### `public template<>` <br/>`inline std::shared_ptr< T > `[`registerSystem`](#class_system_manager_1aec205edd181a6bf53f7ccbd4d588b703)`()`

Register a system This function will be used to register a system.

#### Parameters

- `T` The system to register

#### Returns

std::shared_ptr<T> The system that was registered

#### `public template<>` <br/>`inline void `[`setSignature`](#class_system_manager_1a2064240b2e13242fc7dab16c19dffdae)`(Signature signature)`

Set the signature of a system This function will be used to set the signature of a system.

#### Parameters

- `T` The system to set the signature of

#### Parameters

- `signature` The signature to set

#### `public inline void `[`entityDestroyed`](#class_system_manager_1a8e4d8dfca2326b23e9d0d2567e10d79f)`(Entity entity)`

Entity destroyed This function will be used to destroy an entity.

#### Parameters

- `entity` The entity to destroy

#### `public inline void `[`entitySignatureChanged`](#class_system_manager_1af59a78e7d984c50994aab6447883da96)`(Entity entity,Signature entitySignature)`

Entity signature changed This function will be used to change the signature of an entity.

#### Parameters

- `entity` The entity to change the signature of

- `entitySignature` The signature to change to

#### `public template<>` <br/>`inline void `[`deleteSystem`](#class_system_manager_1a9d29bdde279bf2583fcb6e9f3ddfac87)`()`

Delete a system.

This function will be used to delete a system

#### `public inline void `[`update`](#class_system_manager_1a95dea3ef5b39735567125408f21840bd)`(`[`Ecs`](#class_ecs)` * ecs,float dt)`

Update the systems.

This function will be used to update the systems

# class `SystemManagerError`

```
class SystemManagerError
  : public LE::Error
```

[SystemManagerError](#class_system_manager_error) class This class is used to throw errors related to the [SystemManager](#class_system_manager).

## Summary

| Members                                                                                                                        | Descriptions                                                              |
| ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------- |
| `public inline  `[`SystemManagerError`](#class_system_manager_error_1a4d3567620c2002bed3dd93ae22fd64b6)`(std::string message)` | Construct a new [SystemManagerError](#class_system_manager_error) object. |

## Members

#### `public inline  `[`SystemManagerError`](#class_system_manager_error_1a4d3567620c2002bed3dd93ae22fd64b6)`(std::string message)`

Construct a new [SystemManagerError](#class_system_manager_error) object.

#### Parameters

- `message` The message to display

# class `Topic`

A class that represents a topic which holds a queue of messages.

The [Topic](#class_topic) class is responsible for managing a queue of messages. It allows adding messages to the queue and retrieving messages from the queue.

## Summary

| Members                                                                                                                         | Descriptions                                                   |
| ------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| `public  `[`Topic`](#class_topic_1a5fcd96bb59f4bf2c97c71923e52cf8a7)`(std::uint32_t ecs_id,std::uint8_t id)`                    | Constructs a new [Topic](#class_topic) object.                 |
| `public  `[`~Topic`](#class_topic_1a50a6d47c85650b983741d3a349c03506)`(void)`                                                   | Destroys the [Topic](#class_topic) object.                     |
| `public inline void `[`addMessage`](#class_topic_1a39296224e8e5aec368867c4458f71290)`(`[`Message`](#class_message)` * message)` | Adds a message to the topic's queue.                           |
| `public inline `[`Message`](#class_message)`*`[`getMessage`](#class_topic_1adf2cebb7633b0756ddc83ce1d37b1509)`(void)`           | Retrieves and removes the next message from the topic's queue. |

## Members

#### `public  `[`Topic`](#class_topic_1a5fcd96bb59f4bf2c97c71923e52cf8a7)`(std::uint32_t ecs_id,std::uint8_t id)`

Constructs a new [Topic](#class_topic) object.

#### Parameters

- `ecs_id` The ID associated with the topic.

- `id` The ID of the topic.

#### `public  `[`~Topic`](#class_topic_1a50a6d47c85650b983741d3a349c03506)`(void)`

Destroys the [Topic](#class_topic) object.

#### `public inline void `[`addMessage`](#class_topic_1a39296224e8e5aec368867c4458f71290)`(`[`Message`](#class_message)` * message)`

Adds a message to the topic's queue.

#### Parameters

- `message` A unique pointer to the message to be added.

#### `public inline `[`Message`](#class_message)`*`[`getMessage`](#class_topic_1adf2cebb7633b0756ddc83ce1d37b1509)`(void)`

Retrieves and removes the next message from the topic's queue.

#### Returns

A unique pointer to the next message, or nullptr if the queue is empty.

# class `LE::Vector2::Vector2Error`

```
class LE::Vector2::Vector2Error
  : public LE::Error
```

An exception class for [Vector2](#class_l_e_1_1_vector2) errors.

This class is used to throw exceptions when an error occurs in the [Vector2](#class_l_e_1_1_vector2) class. The error message is passed as a parameter to the constructor. The error message can be retrieved using the [what()](#class_l_e_1_1_error_1a703b8c91de5adb8ffc5bb13f0695bc10) method.

## Summary

| Members                                                                                                                                       | Descriptions                                                                                                   |
| --------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `public inline  `[`Vector2Error`](#class_l_e_1_1_vector2_1_1_vector2_error_1a9752ad653dcb73df631b4329ee40ab4e)`(const std::string & message)` | Constructs a [Vector2Error](#class_l_e_1_1_vector2_1_1_vector2_error) object with the specified error message. |

## Members

#### `public inline  `[`Vector2Error`](#class_l_e_1_1_vector2_1_1_vector2_error_1a9752ad653dcb73df631b4329ee40ab4e)`(const std::string & message)`

Constructs a [Vector2Error](#class_l_e_1_1_vector2_1_1_vector2_error) object with the specified error message.

#### Parameters

- `message` The error message.

# class `LE::Vector3::Vector3Error`

```
class LE::Vector3::Vector3Error
  : public LE::Error
```

## Summary

| Members                                                                                                                                       | Descriptions |
| --------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| `public inline  `[`Vector3Error`](#class_l_e_1_1_vector3_1_1_vector3_error_1a1efd7a38250152505e2368a11c98d6cc)`(const std::string & message)` |

## Members

#### `public inline  `[`Vector3Error`](#class_l_e_1_1_vector3_1_1_vector3_error_1a1efd7a38250152505e2368a11c98d6cc)`(const std::string & message)`

# class `LE::Vector4::Vector4Error`

```
class LE::Vector4::Vector4Error
  : public LE::Error
```

## Summary

| Members                                                                                                                                       | Descriptions |
| --------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| `public inline  `[`Vector4Error`](#class_l_e_1_1_vector4_1_1_vector4_error_1a20514490450fac1f5bc46e16035c6c1e)`(const std::string & message)` |

## Members

#### `public inline  `[`Vector4Error`](#class_l_e_1_1_vector4_1_1_vector4_error_1a20514490450fac1f5bc46e16035c6c1e)`(const std::string & message)`

# class `LE::Window::WindowError`

```
class LE::Window::WindowError
  : public LE::Error
```

Exception class for window-related errors.

This class is used to represent errors that occur within the [Window](#class_l_e_1_1_window) class.

## Summary

| Members                                                                                                                                    | Descriptions                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| `public inline  `[`WindowError`](#class_l_e_1_1_window_1_1_window_error_1a288acba3c41a1bfa4301232d8c83e8b0)`(const std::string & message)` | Constructs a [WindowError](#class_l_e_1_1_window_1_1_window_error) object with the specified error message. |

## Members

#### `public inline  `[`WindowError`](#class_l_e_1_1_window_1_1_window_error_1a288acba3c41a1bfa4301232d8c83e8b0)`(const std::string & message)`

Constructs a [WindowError](#class_l_e_1_1_window_1_1_window_error) object with the specified error message.

#### Parameters

- `message` The error message.

# struct `_Entity`

## Summary

| Members                                                                       | Descriptions |
| ----------------------------------------------------------------------------- | ------------ |
| `public char `[`type`](#struct___entity_1a3605d3e1bf3cf4f7056fefb602191b25)   |
| `public char `[`action`](#struct___entity_1adad0f75204c1b1290041501a99a6d78c) |
| `public int `[`life`](#struct___entity_1a9190edd8b4f8b8aa4c6a5e751fb53bf1)    |

## Members

#### `public char `[`type`](#struct___entity_1a3605d3e1bf3cf4f7056fefb602191b25)

#### `public char `[`action`](#struct___entity_1adad0f75204c1b1290041501a99a6d78c)

#### `public int `[`life`](#struct___entity_1a9190edd8b4f8b8aa4c6a5e751fb53bf1)

# struct `Body`

## Summary

| Members                                                                       | Descriptions |
| ----------------------------------------------------------------------------- | ------------ |
| `public uint8_t `[`_buffer`](#struct_body_1a68e55aedcd384764d1aeaf0cb5f34b89) |

## Members

#### `public uint8_t `[`_buffer`](#struct_body_1a68e55aedcd384764d1aeaf0cb5f34b89)

# struct `Box`

A box component.

This component represents a box with width, height, depth, layers and masks.

## Summary

| Members                                                                                      | Descriptions           |
| -------------------------------------------------------------------------------------------- | ---------------------- |
| `public int `[`width`](#struct_box_1a46c951fd4f07b46a726c8fc38013b0f0)                       | The width of the box.  |
| `public int `[`height`](#struct_box_1a6851eb8f64b4cbe58488f7dcfe04bdb8)                      | The height of the box. |
| `public int `[`depth`](#struct_box_1acea7bc9c51c365fb05d37e818f0df701)                       | The depth of the box.  |
| `public std::bitset< NB_LAYERS > `[`layers`](#struct_box_1a32483a28a8545192e5a80903180f7fc0) | The layers of the box. |
| `public std::bitset< NB_MASKS > `[`masks`](#struct_box_1ac7f49762645d9847472896e7bfe7cadd)   | The masks of the box.  |

## Members

#### `public int `[`width`](#struct_box_1a46c951fd4f07b46a726c8fc38013b0f0)

The width of the box.

#### `public int `[`height`](#struct_box_1a6851eb8f64b4cbe58488f7dcfe04bdb8)

The height of the box.

#### `public int `[`depth`](#struct_box_1acea7bc9c51c365fb05d37e818f0df701)

The depth of the box.

#### `public std::bitset< NB_LAYERS > `[`layers`](#struct_box_1a32483a28a8545192e5a80903180f7fc0)

The layers of the box.

#### `public std::bitset< NB_MASKS > `[`masks`](#struct_box_1ac7f49762645d9847472896e7bfe7cadd)

The masks of the box.

# struct `LE::GUI::Font::Character`

[Character](#struct_l_e_1_1_g_u_i_1_1_font_1_1_character) representation for the font.

This struct represents a character in the font, including the texture ID, size, bearing, and advance.

## Summary

| Members                                                                                                              | Descriptions |
| -------------------------------------------------------------------------------------------------------------------- | ------------ |
| `public unsigned int `[`TextureID`](#struct_l_e_1_1_g_u_i_1_1_font_1_1_character_1ae859510a2457232bfeadd1b0382470b6) |
| `public glm::ivec2 `[`Size`](#struct_l_e_1_1_g_u_i_1_1_font_1_1_character_1a6f4062703b3b5755a35a5f5dc0642c97)        |
| `public glm::ivec2 `[`Bearing`](#struct_l_e_1_1_g_u_i_1_1_font_1_1_character_1adf7c48dfa163001852031c0d0fde09c9)     |
| `public long int `[`Advance`](#struct_l_e_1_1_g_u_i_1_1_font_1_1_character_1ae93cacc5ec0131cfd7510a1f04128d56)       |

## Members

#### `public unsigned int `[`TextureID`](#struct_l_e_1_1_g_u_i_1_1_font_1_1_character_1ae859510a2457232bfeadd1b0382470b6)

#### `public glm::ivec2 `[`Size`](#struct_l_e_1_1_g_u_i_1_1_font_1_1_character_1a6f4062703b3b5755a35a5f5dc0642c97)

#### `public glm::ivec2 `[`Bearing`](#struct_l_e_1_1_g_u_i_1_1_font_1_1_character_1adf7c48dfa163001852031c0d0fde09c9)

#### `public long int `[`Advance`](#struct_l_e_1_1_g_u_i_1_1_font_1_1_character_1ae93cacc5ec0131cfd7510a1f04128d56)

# struct `Header`

## Summary

| Members                                                                               | Descriptions |
| ------------------------------------------------------------------------------------- | ------------ |
| `public uint8_t `[`MagicNumber`](#struct_header_1acd4e5c27d47ef4d0af6c9cb595b28353)   |
| `public uint8_t `[`EmmiterdEcsId`](#struct_header_1a30c092b5dbf3079a173be9c6908435dc) |
| `public uint8_t `[`ReceiverEcsId`](#struct_header_1ad3d0b33889af109a696873d16c9060a1) |
| `public uint8_t `[`TopicID`](#struct_header_1a1b10035b3d1b1baa3d0ed6d68ab51cea)       |
| `public uint8_t `[`Action`](#struct_header_1a7e34704372f5a7f65d187df58826e934)        |
| `public uint32_t `[`BodyLength`](#struct_header_1a832b11fa5e2ec3f1be10bedd81c4f893)   |

## Members

#### `public uint8_t `[`MagicNumber`](#struct_header_1acd4e5c27d47ef4d0af6c9cb595b28353)

#### `public uint8_t `[`EmmiterdEcsId`](#struct_header_1a30c092b5dbf3079a173be9c6908435dc)

#### `public uint8_t `[`ReceiverEcsId`](#struct_header_1ad3d0b33889af109a696873d16c9060a1)

#### `public uint8_t `[`TopicID`](#struct_header_1a1b10035b3d1b1baa3d0ed6d68ab51cea)

#### `public uint8_t `[`Action`](#struct_header_1a7e34704372f5a7f65d187df58826e934)

#### `public uint32_t `[`BodyLength`](#struct_header_1a832b11fa5e2ec3f1be10bedd81c4f893)

# struct `Health`

## Summary

| Members                                                                    | Descriptions |
| -------------------------------------------------------------------------- | ------------ |
| `public int `[`health`](#struct_health_1a24ea36e28b6def54066e6164f97544b6) |

## Members

#### `public int `[`health`](#struct_health_1a24ea36e28b6def54066e6164f97544b6)

# struct `HitBox`

```
struct HitBox
  : public Box
```

A hit box component.

This component represents a hit box.

## Summary

| Members | Descriptions |
| ------- | ------------ |

## Members

# struct `HurtBox`

```
struct HurtBox
  : public Box
```

A hurt box component.

This component represents a hurt box.

## Summary

| Members | Descriptions |
| ------- | ------------ |

## Members

# struct `Motion`

A motion component.

This component represents the motion of an entity with velocity, max velocity, acceleration and friction.

## Summary

| Members                                                                                                                         | Descriptions                        |
| ------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| `public `[`LE::Vector3`](#class_l_e_1_1_vector3)`< float > `[`velocity`](#struct_motion_1aec6192365a5c1e22b9fb64721e29480f)     | The velocity of the entity.         |
| `public `[`LE::Vector3`](#class_l_e_1_1_vector3)`< float > `[`maxVelocity`](#struct_motion_1ac96cde56a52188df6357a35d9aadc2cf)  | The maximum velocity of the entity. |
| `public `[`LE::Vector3`](#class_l_e_1_1_vector3)`< float > `[`acceleration`](#struct_motion_1a1721b09936ef248eca09fb58255be547) | The acceleration of the entity.     |
| `public `[`LE::Vector3`](#class_l_e_1_1_vector3)`< float > `[`friction`](#struct_motion_1a57b8e5dd7a9f6148b67e7e2864a3c3ef)     | The friction of the entity.         |

## Members

#### `public `[`LE::Vector3`](#class_l_e_1_1_vector3)`< float > `[`velocity`](#struct_motion_1aec6192365a5c1e22b9fb64721e29480f)

The velocity of the entity.

#### `public `[`LE::Vector3`](#class_l_e_1_1_vector3)`< float > `[`maxVelocity`](#struct_motion_1ac96cde56a52188df6357a35d9aadc2cf)

The maximum velocity of the entity.

#### `public `[`LE::Vector3`](#class_l_e_1_1_vector3)`< float > `[`acceleration`](#struct_motion_1a1721b09936ef248eca09fb58255be547)

The acceleration of the entity.

#### `public `[`LE::Vector3`](#class_l_e_1_1_vector3)`< float > `[`friction`](#struct_motion_1a57b8e5dd7a9f6148b67e7e2864a3c3ef)

The friction of the entity.

# struct `Position`

## Summary

| Members                                                                   | Descriptions |
| ------------------------------------------------------------------------- | ------------ |
| `public float `[`x`](#struct_position_1af684446cbf0f6d53386686283da6dcc6) |
| `public float `[`y`](#struct_position_1a54a6182b5f7539295b32255808897d3f) |

## Members

#### `public float `[`x`](#struct_position_1af684446cbf0f6d53386686283da6dcc6)

#### `public float `[`y`](#struct_position_1a54a6182b5f7539295b32255808897d3f)

# struct `Request`

## Summary

| Members                                                                                              | Descriptions |
| ---------------------------------------------------------------------------------------------------- | ------------ |
| `public `[`Header`](#struct_header)` `[`header`](#struct_request_1a409a6f84409953859ddfbe90efa9683f) |
| `public `[`Body`](#struct_body)` `[`body`](#struct_request_1a0ec01187b8ee213c6a5a38a426bc057f)       |

## Members

#### `public `[`Header`](#struct_header)` `[`header`](#struct_request_1a409a6f84409953859ddfbe90efa9683f)

#### `public `[`Body`](#struct_body)` `[`body`](#struct_request_1a0ec01187b8ee213c6a5a38a426bc057f)

# struct `SpriteComponent`

A sprite component.

This component represents a sprite with a path, width, height, channels, id, internal format, image format, wrap S, wrap T, filter min, filter max, quad VAO, quad VBO, data and rect.

## Summary

| Members                                                                                                                           | Descriptions                       |
| --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| `public std::string `[`path`](#struct_sprite_component_1a3c9b51c639bae669d8d8a9e0ab6c1463)                                        | The path of the sprite.            |
| `public int `[`width`](#struct_sprite_component_1adc5b11a14b6698556822757f6c4a5376)                                               | The width of the sprite.           |
| `public int `[`height`](#struct_sprite_component_1a62ae7c4b06bd296958b8311c48e93138)                                              | The height of the sprite.          |
| `public int `[`channels`](#struct_sprite_component_1a03fa164db4dbbea95d061cba3db561c3)                                            | The channels of the sprite.        |
| `public unsigned int `[`id`](#struct_sprite_component_1a5548efbfc18d504fc27fa25391d47ab3)                                         | The id of the sprite.              |
| `public unsigned int `[`internalFormat`](#struct_sprite_component_1aee80991a845692012dade52728c23e86)                             | The internal format of the sprite. |
| `public unsigned int `[`imageFormat`](#struct_sprite_component_1a2c20fda8ef2e379fde5f93ad7ec2ae3e)                                | The image format of the sprite.    |
| `public unsigned int `[`wrapS`](#struct_sprite_component_1a2836bf7711e86e6da53b373bbf63ed45)                                      | The wrap S of the sprite.          |
| `public unsigned int `[`wrapT`](#struct_sprite_component_1ad497d6a0b616d51e21393baeb23530a5)                                      | The wrap T of the sprite.          |
| `public unsigned int `[`filterMin`](#struct_sprite_component_1a931ce2de33819a15a053cc7ac0a02227)                                  | The filter min of the sprite.      |
| `public unsigned int `[`filterMax`](#struct_sprite_component_1a24985918156677b134f5d5fe6c0ccaab)                                  | The filter max of the sprite.      |
| `public unsigned int `[`quadVAO`](#struct_sprite_component_1a463d8e52e39ea35b1b9f4a0d2e07a241)                                    | The quad VAO of the sprite.        |
| `public unsigned int `[`quadVBO`](#struct_sprite_component_1a2daf2813a6fbfd7b4fd769e2643328c9)                                    | The quad VBO of the sprite.        |
| `public unsigned char * `[`data`](#struct_sprite_component_1a8828e8cf98ace73b68a8bf4cc36c242c)                                    | The data of the sprite.            |
| `public `[`LE::Vector4`](#class_l_e_1_1_vector4)`< float > `[`rect`](#struct_sprite_component_1adc670c71614a060dbf16f84022aa0b08) | The rect of the sprite.            |

## Members

#### `public std::string `[`path`](#struct_sprite_component_1a3c9b51c639bae669d8d8a9e0ab6c1463)

The path of the sprite.

#### `public int `[`width`](#struct_sprite_component_1adc5b11a14b6698556822757f6c4a5376)

The width of the sprite.

#### `public int `[`height`](#struct_sprite_component_1a62ae7c4b06bd296958b8311c48e93138)

The height of the sprite.

#### `public int `[`channels`](#struct_sprite_component_1a03fa164db4dbbea95d061cba3db561c3)

The channels of the sprite.

#### `public unsigned int `[`id`](#struct_sprite_component_1a5548efbfc18d504fc27fa25391d47ab3)

The id of the sprite.

#### `public unsigned int `[`internalFormat`](#struct_sprite_component_1aee80991a845692012dade52728c23e86)

The internal format of the sprite.

#### `public unsigned int `[`imageFormat`](#struct_sprite_component_1a2c20fda8ef2e379fde5f93ad7ec2ae3e)

The image format of the sprite.

#### `public unsigned int `[`wrapS`](#struct_sprite_component_1a2836bf7711e86e6da53b373bbf63ed45)

The wrap S of the sprite.

#### `public unsigned int `[`wrapT`](#struct_sprite_component_1ad497d6a0b616d51e21393baeb23530a5)

The wrap T of the sprite.

#### `public unsigned int `[`filterMin`](#struct_sprite_component_1a931ce2de33819a15a053cc7ac0a02227)

The filter min of the sprite.

#### `public unsigned int `[`filterMax`](#struct_sprite_component_1a24985918156677b134f5d5fe6c0ccaab)

The filter max of the sprite.

#### `public unsigned int `[`quadVAO`](#struct_sprite_component_1a463d8e52e39ea35b1b9f4a0d2e07a241)

The quad VAO of the sprite.

#### `public unsigned int `[`quadVBO`](#struct_sprite_component_1a2daf2813a6fbfd7b4fd769e2643328c9)

The quad VBO of the sprite.

#### `public unsigned char * `[`data`](#struct_sprite_component_1a8828e8cf98ace73b68a8bf4cc36c242c)

The data of the sprite.

#### `public `[`LE::Vector4`](#class_l_e_1_1_vector4)`< float > `[`rect`](#struct_sprite_component_1adc670c71614a060dbf16f84022aa0b08)

The rect of the sprite.

# struct `GameClock::TimedCallback`

## Summary

| Members                                                                                                                                                                                | Descriptions |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| `public Callback `[`cb`](#struct_game_clock_1_1_timed_callback_1a8415a64d2e74ada106ea95344e0e69ee)                                                                                     |
| `public int `[`intervalMs`](#struct_game_clock_1_1_timed_callback_1a72bb40277176ef4976c55f75061e5baf)                                                                                  |
| `public std::chrono::steady_clock::time_point `[`lastExecution`](#struct_game_clock_1_1_timed_callback_1a21c640e79590a37a5cd159b56fc76738)                                             |
| `public inline  `[`TimedCallback`](#struct_game_clock_1_1_timed_callback_1a3f1c699bbe672202fe6d4a7911a2a4f5)`(Callback c,int interval,std::chrono::steady_clock::time_point lastExec)` |

## Members

#### `public Callback `[`cb`](#struct_game_clock_1_1_timed_callback_1a8415a64d2e74ada106ea95344e0e69ee)

#### `public int `[`intervalMs`](#struct_game_clock_1_1_timed_callback_1a72bb40277176ef4976c55f75061e5baf)

#### `public std::chrono::steady_clock::time_point `[`lastExecution`](#struct_game_clock_1_1_timed_callback_1a21c640e79590a37a5cd159b56fc76738)

#### `public inline  `[`TimedCallback`](#struct_game_clock_1_1_timed_callback_1a3f1c699bbe672202fe6d4a7911a2a4f5)`(Callback c,int interval,std::chrono::steady_clock::time_point lastExec)`

# struct `TransformComponent`

## Summary

| Members                                                                                                                                  | Descriptions |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| `public `[`LE::Vector3`](#class_l_e_1_1_vector3)`< float > `[`position`](#struct_transform_component_1a91413e7344a89b00c0c19fa487b898c2) |
| `public `[`LE::Vector3`](#class_l_e_1_1_vector3)`< float > `[`rotation`](#struct_transform_component_1a24d4fcc3fbc6874d26d9ed9340c9d806) |
| `public `[`LE::Vector3`](#class_l_e_1_1_vector3)`< float > `[`scale`](#struct_transform_component_1a53b363b4076a105153d1d2d5bf68f407)    |

## Members

#### `public `[`LE::Vector3`](#class_l_e_1_1_vector3)`< float > `[`position`](#struct_transform_component_1a91413e7344a89b00c0c19fa487b898c2)

#### `public `[`LE::Vector3`](#class_l_e_1_1_vector3)`< float > `[`rotation`](#struct_transform_component_1a24d4fcc3fbc6874d26d9ed9340c9d806)

#### `public `[`LE::Vector3`](#class_l_e_1_1_vector3)`< float > `[`scale`](#struct_transform_component_1a53b363b4076a105153d1d2d5bf68f407)

# struct `UpdateEcs`

## Summary

| Members                                                                                      | Descriptions |
| -------------------------------------------------------------------------------------------- | ------------ |
| `public std::uint8_t `[`ecs_id`](#struct_update_ecs_1a533e09af7dd4204ffa8e9efc377a91a6)      |
| `public std::uint8_t `[`actionInput`](#struct_update_ecs_1a2efc23c5fe35471d9679096cc3a24323) |

## Members

#### `public std::uint8_t `[`ecs_id`](#struct_update_ecs_1a533e09af7dd4204ffa8e9efc377a91a6)

#### `public std::uint8_t `[`actionInput`](#struct_update_ecs_1a2efc23c5fe35471d9679096cc3a24323)

Generated by [Moxygen](https://sourcey.com/moxygen)
