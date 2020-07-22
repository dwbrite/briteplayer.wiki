## Architecture

briteplayer uses a modified MVC model to control the application. 


### Models / Views
In this paradigm, models contain information necessary for the application; for example, a database of songs, the current state of playback, the active scene, or what-have-you. Simply raw data which may or may not have an associated interface. Each _composition_ implements a `View` interface with one function: `get_view(&self) -> T` (where T is an associated type).

The `nav` component shows a good implementation of this, where a `NavView` interface extends `View`, and a `GtkNavView` struct implements `NavView`, which defines the associated type as a gtk::ScrolledWindow. 

In the future, `nav` could be extended to implement a `CliNavView` interface.

-- 

It is important to note that for a successful composition to be made, the model _must_ represent the data in its simplest forms. One might think a music library could be organized into artists, albums, and songs, but this is a false start; rather, a music library is a mere list of songs with properties such as artists, albums, titles, etc. Organizing such data is the job of the view.

### Controllers

The Controller owns the Models, Views of a composition, and should be the only way to interact with and modify them.
When a View receives input, a click, naturally the next step is for that action to _cause_ something.

Say we want to modify `nav` composition when an element in the GtkNavView is clicked.

The naive next step would be to ask the parent controller to modify the model. But we run into a problem...
If a Model is the child of a Controller, then it has no way to reference the Controller. Such a relationship would be cyclical. Unsafe.

#### Breaking the Cycle

Instead of Views speaking to their Controllers directly, when the Controller creates the View, it hands it a Sender channel. The Controller will hold the Receiver and the View will pass pre-defined messages, either in the form of algebraic types or strings.

This also allows for communication from the View to compositions elsewhere in the Universe. Perhaps this will be useful for implementing a plugin system when the opportunity arises :wink: 

## The Universe

The Universe is the root composition of the application. 