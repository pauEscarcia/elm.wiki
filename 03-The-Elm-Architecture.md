The Elm Architecture is a simple pattern for architecting webapps. It is great for modularity, code reuse, and testing. Ultimately, it makes it easy to create complex web apps that stay healthy as you refactor and add features.

The Elm Architecture is easy in Elm, but it is useful in any front-end project. In fact, projects like Redux have been inspired by The Elm Architecture, so you may have already seen derivatives of this pattern. Point is, even if you ultimately cannot use Elm at work yet, you will get a lot out of using Elm and internalizing this pattern.

## The Basic Pattern

The logic of every Elm program will break up into three cleanly separated parts:

* **Model ** — the state of your application
* **Update** — a way to update your state
* **View** — a way to view your state as HTML.

This pattern is so reliable that I always start with the following skeleton and fill in details for my particular case.

```
import Html exposing (..)


-- MODEL

type alias Model = { ... }


-- UPDATE

type Msg = Reset | ...

update : Msg -> Model -> Model
update msg model =
  case msg of
    Reset -> ...
    ...


-- VIEW

view : Model -> Html Msg
view model =
  ...
```
That is really the essence of The Elm Architecture! We will proceed by filling in this skeleton with increasingly interesting logic.

#The Elm Architecture + Effects

The last section showed how to handle all sorts of user input, but what can we do with it?

This section builds on the basic pattern we have seen so far, giving you the ability to make HTTP requests or subscribe to messages from web sockets. All of these effects are built on two important concepts:

* **Commands** — A command is a way of demanding some effect. Maybe this is asking for a random number or making an HTTP request. Anything where you are asking for some value and the answer may be different depending on what is going on in the world.

* **Subscriptions** — A subscription lets you register that you are interested in something. Maybe you want to hear about geolocation changes? Maybe you want to hear all the messages coming in on a web socket? Subscriptions let you sit passively and only get updates when they exist.

Together, commands and subscriptions make it possible for your Elm components to talk to the outside world. But how do these new concepts fit into what we already know?

##Extending the Architecture Skeleton
So far our architecture skeleton has focused on creating Model types and update and view functions. To handle commands and subscriptions, we need to extend the basic architecture skeleton a little bit:
```
-- MODEL

type alias Model =
  { ...
  }


-- UPDATE

type Msg = Submit | ...

update : Msg -> Model -> (Model, Cmd Msg)
update msg model =
  ...


-- VIEW

view : Model -> Html Msg
view model =
  ...


-- SUBSCRIPTIONS

subscriptions : Model -> Sub Msg
subscriptions model =
  ...


-- INIT

init : (Model, Cmd Msg)
init =
  ...
```
