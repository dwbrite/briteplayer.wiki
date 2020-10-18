## Architecture

briteplayer uses a modified MVC model to control the application. 


### Models / Views
In this paradigm, models contain information necessary for the application; for example, a database of songs, the current state of playback, the active scene, or what-have-you. Simply raw data which may or may not have an associated interface. The view is simply where UI elements are stored.

The `nav` component shows a good implementation of this, where a `NavView` contains the `gtk::ScrolledWindow` and `gtk::ListBox`.

-- 

It is important to note that for a successful composition to be made, the model _must_ represent the data in its simplest forms. One might think a music library could be organized into artists, albums, and songs, but this is a false start; rather, a music library is a mere list of songs with properties such as artists, albums, titles, etc.

### Controllers

The Controller owns the Models, Views of a composition, and should be the only way to interact with and modify them.
When a View receives input, a click, naturally the next step is for that action to _cause_ something.

Say we want to modify `nav` composition when an element in the `NavView` is clicked.

The naive next step would be to ask the parent controller to modify the model. But we run into a problem...
If a Model is the child of a Controller, then it has no way to reference the Controller. Such a relationship would be cyclical. Unsafe.

#### Breaking the Cycle

Instead of Views speaking to their Controllers directly, when the Controller creates the View, it hands it a Sender channel. The Controller will hold the Receiver and the View will pass pre-defined messages, either in the form of algebraic types or strings.

This also allows for communication from the View to compositions elsewhere in the Universe. Perhaps this will be useful for implementing a plugin system when the opportunity arises :wink: 

## Main and the Universe

The Universe is the root composition of the application. It contains the navbar, scene(s), and other static UI elements. Just as well, the universe controls application and playback state*. For example if the user presses the pause button, that component will send a message to the Universe to pause audio playback, which will then communicate across thread bounds to the gstreamer.

As of now there are no concrete plans for a "permissions" model defining which components can send which types of messages, but it is under consideration.

In typical fashion, `main()` is the kick-starter of briteplayer. Here, the universe and its children are built and threads are created to perform background tasks and playback.

## Playback

Audio playback is handled via GStreamer on its own thread. This thread simply listens to the universe. Maybe one day the universe will listen to how playback is doing :cry:

## Plans:

### Atheneum? Alexandria? Librarian?

If the universe is in charge of UI and playback, who's in charge of music indexing and cataloging information about your library? I guess the librarian is, eh? The librarian comes in three parts. 

1. It recursively indexes the requested locations and adds them to the database,
2. it optionally downloads information about your library from an online database (metadata, lyrics, etc),
3. it allows you to query information, obviously

additionally...
1. error checking of your library
2. maaaaaybe it will download +/ save external sources like podcasts or youtube
3. super-duper-extra-maybe-plus it could normalize your music collection.