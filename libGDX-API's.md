## com.badlogic.gdx
#### [Application](https://libgdx.badlogicgames.com/nightlies/docs/api/index.html?com/badlogic/gdx/Application.html)
*  com.badlogic.gdx.**Application**
  * public _interface_ Application

An Application is the main entry point of your project.

---
#### [ApplicationListener](https://libgdx.badlogicgames.com/nightlies/docs/api/index.html?com/badlogic/gdx/ApplicationListener.html)
*  com.badlogic.gdx.**ApplicationListener**
  * public _interface_ ApplicationListener

An ApplicationListener is called when the [Application](#application) is created, resumed, rendering, paused or destroyed.
    
---
#### [Game](https://libgdx.badlogicgames.com/nightlies/docs/api/index.html?com/badlogic/gdx/Game.html) 
*  com.badlogic.gdx.**Game**
  * public _abstract_ class Game
  * extends java.lang.Object
  * implements ApplicationListener

[ApplicationListener](#applicationlistener) 구현 메서드의 동작을 [Screen](#screen)에 위임한다.

---
#### [Screen](https://libgdx.badlogicgames.com/nightlies/docs/api/index.html?com/badlogic/gdx/Screen.html)
*  com.badlogic.gdx.**Screen**
  * public _interface_ Screen

메인 메뉴, 설정 메뉴 및 게임 화면 등을 표현(represent) 하기 위한 인터페이스. [Game](#game) Class로 부터 동작을 위임 받는다.

---
## com.badlogic.gdx.scenes.scene2d
#### [InputEvent](https://libgdx.badlogicgames.com/nightlies/docs/api/index.html?com/badlogic/gdx/scenes/scene2d/InputEvent.html)
*  com.badlogic.gdx.scenes.scene2d.**InputEvent**
  * public class InputEvent
  * extends Event

Event for actor input: touch, mouse, keyboard, and scroll.

---
#### [InputListener](https://libgdx.badlogicgames.com/nightlies/docs/api/index.html?com/badlogic/gdx/scenes/scene2d/InputListener.html)
*  com.badlogic.gdx.scenes.scene2d.**InputListener**
  * public class InputListener
  * extends java.lang.Object
  * implements EventListener

[InputEvent](#inputevent)를 받아 적절한 Method 를 호출 한다.

기본적으로 호출 되는(InputListener에 정의된) Method 는 빈 Method 이며, 구현 시 다음 예제와 같이 적절히 Override 한다.

  ```java
  actor.addListener(new InputListener() {
        public boolean touchDown (InputEvent event, float x, float y, int pointer, int button) {
                Gdx.app.log("Example", "touch started at (" + x + ", " + y + ")");
                return false;
        }
 
        public void touchUp (InputEvent event, float x, float y, int pointer, int button) {
                Gdx.app.log("Example", "touch done at (" + x + ", " + y + ")");
        }
  });
  ```

---
#### [Stage](https://libgdx.badlogicgames.com/nightlies/docs/api/index.html?com/badlogic/gdx/scenes/scene2d/Stage.html)
*  com.badlogic.gdx.scenes.scene2d.**Stage**
  * public class Stage
  * extends InputAdapter
  * implements Disposable

[Actor](#actor) 및 [Group](#group) 을 포함하는 2D 그래픽 요소(container).
* [Stage](#stage)는 [Viewport](#vewport)를 처리하고
* 입력 이벤트를 하위 요소([Actors](#actor))에 전달.

setViewport(Viewport) controls the coordinates used within the stage and sets up the camera used to convert between stage coordinates and screen coordinates.

---
#### [Actor](https://libgdx.badlogicgames.com/nightlies/docs/api/index.html?com/badlogic/gdx/scenes/scene2d/Actor.html)
*  com.badlogic.gdx.scenes.scene2d.**Actor**
  * public class Actor
  * extends java.lang.Object

2D scene graph node. An actor has a position, rectangular size, origin, scale, rotation, Z index, and color. The position corresponds to the unrotated, unscaled bottom left corner of the actor. The position is relative to the actor's parent. The origin is relative to the position and is used for scale and rotation.
An actor has a list of in progress actions that are applied to the actor (often over time). These are generally used to change the presentation of the actor (moving it, resizing it, etc). See act(float), Action and its many subclasses.

An actor has two kinds of listeners associated with it: "capture" and regular. The listeners are notified of events the actor or its children receive. The regular listeners are designed to allow an actor to respond to events that have been delivered. The capture listeners are designed to allow a parent or container actor to handle events before child actors. See fire(com.badlogic.gdx.scenes.scene2d.Event) for more details.

An InputListener can receive all the basic input events. More complex listeners (like ClickListener and ActorGestureListener) can listen for and combine primitive events and recognize complex interactions like multi-touch or pinch.

---
#### [Group](https://libgdx.badlogicgames.com/nightlies/docs/api/index.html?com/badlogic/gdx/scenes/scene2d/Group.html)
*  com.badlogic.gdx.scenes.scene2d.**Group**
  * public class Group
  * extends [Actor](#actor)
  * implements Cullable

2D scene graph node that may contain other [actors](#actor).
[Actors](#actor) have a z-order equal to the order they were inserted into the group. [Actors](#actor) inserted later will be drawn on top of actors added earlier. Touch events that hit more than one [actor](#actor) are distributed to topmost [actors](#actor) first.

---
## com.badlogic.gdx.utils.viewport
#### [Viewport](https://libgdx.badlogicgames.com/nightlies/docs/api/index.html?com/badlogic/gdx/utils/viewport/Viewport.html)
*  com.badlogic.gdx.utils.viewport.**Viewport**
  * public abstract class Viewport
  * extends java.lang.Object

Manages a Camera and determines how world coordinates are mapped to and from the screen.