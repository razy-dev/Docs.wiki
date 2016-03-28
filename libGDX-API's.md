## com.badlogic.gdx
#### Application
*  com.badlogic.gdx.**Application**
  * public _interface_ Application

An Application is the main entry point of your project.

---
#### ApplicationListener
*  com.badlogic.gdx.**ApplicationListener**
  * public _interface_ ApplicationListener

An ApplicationListener is called when the [Application](#application) is created, resumed, rendering, paused or destroyed.
    
---
#### Game 
*  com.badlogic.gdx.**Game**
  * public _abstract_ class Game
  * extends java.lang.Object
  * implements ApplicationListener

[ApplicationListener](#applicationlistener) 구현 메서드의 동작을 [Screen](#screen)에 위임한다.

---
#### Screen
*  com.badlogic.gdx.**Screen**
  * public _interface_ Screen

메인 메뉴, 설정 메뉴 및 게임 화면 등을 표현(represent) 하기 위한 인터페이스. [Game](#game) Class로 부터 동작을 위임 받는다.

---
## com.badlogic.gdx.scenes.scene2d
#### InputEvent
*  com.badlogic.gdx.scenes.scene2d.**InputEvent**
  * public class InputEvent
  * extends Event

Event for actor input: touch, mouse, keyboard, and scroll.

---
#### InputListener
*  com.badlogic.gdx.scenes.scene2d.**InputListener**
  * public class InputListener
  * extends java.lang.Object
  * implements EventListener

[InputEvent](#inputevent)를 받아 적절한 Method 를 호출 한다.

기본적으로 호출 되는(InputListener에 정의된) Method 는 빈 Method 이며, 구현 시 다음 예제와 같이 적절히 Override 된다.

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
#### Stage
*  com.badlogic.gdx.scenes.scene2d.Stage
  * public class Stage
  * extends InputAdapter
  * implements Disposable

[Actor](#actor) 및 [Group](#group) 을 포함하는 2D 그래픽 요소.
[Stage](#stage)는 [Viewport](#vewport)를 처리하고, 입력 이벤트를 하위 요소에 전달.