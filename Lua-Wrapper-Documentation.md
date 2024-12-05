# Lua Wrapper Documentation

This page will contain information about the lua wrapper which is the primary scripting language for DSGE. This document contains all interfaces that you'll have access to when diving into the project. It is divided into sections.

## Core

### LWType

    enum LWType:
        LWT_INTEGER
        LWT_NUMBER
        LWT_BOOL

LWT_INTEGER ~ This specifies that the export will be an integer type (C++ int32_t)

LWT_NUMBER ~ This specifies that the export will be a number type (C++ float)

LWT_BOOL ~ This specifies that the export will be of bool type (C++ bool)

### state

state ~ This variable is LWState that is being used. The only function that interacts with
it currently is the "export" function.

### export

export(LWState* state, string name, integer type) -> void

The "export" function tells LWState* that a global variable will be exported back to the engine
so that the user (game developer) can interact with it in any of the editores that has access to
it. Here is an example of how the "export" function is used with in a lua script.

    export(state, "test_int", LWType.LWT_INTEGER)
    test_int = 1

    export(state, "test_num", LWType.LWT_NUMBER)
    test_num = 3.16

    export(state, "test_bool", LWType.LWT_BOOL)
    test_bool = true

    export(state, "test_int_2", LWType.LWT_INTEGER)
    test_int_2 = 100

These will allow you to have access from with in the editor which currently I haven't implemented any as of
yet but soon. I do how ever have a example of how they will be used with in the engine.

...Example image Here


## Application

    interface App
        getWidth() -> integer
        getHeight() -> integer
        getAspect() -> number
        exit() -> void
        getWindow() -> SDL_Window*
        getContext() -> SDL_GLContext

### App.getWidth()
This will return the windows width. Note: this won't return the renders width. See Render.getWidth().

### App.getHeight()
This will return the windows height. Note: this won't return the renders height. See Render.getHeight().

### App.getAspect()
This will return the window aspect ratio.

### App.exit()
This will allow the applicaton to exit from with in a script.

### App.getWindow()
This will return the SDL_Window* pointer. Note: This might get removed because I'm not planning to add in direct SDL2
access in lua because its too lowlevel.

### App.getContext()
This will return the SDL_GLContext pointer. Note: This might get removed because I'm not planning to add in direct SDL2
access in lua because its too lowlevel.

## Input

## Gamepad

## Render

TODO: Add render wrappers

## Physics

TODO: Add physics wrappers

## Sound

TODO: Add sound wrappers