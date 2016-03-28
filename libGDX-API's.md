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
## com.badlogic.gdx.scenes.scene2d
#### Stage
*  com.badlogic.gdx.scenes.scene2d.Stage
  * public class Stage
  * extends InputAdapter
  * implements Disposable

[Actor](#actor) 및 [Group](#group) 을 포함하는 2D 그래픽 요소.
[Stage](#stage)는 [Viewport](#vewport)를 처리하고, 입력 이벤트를 하위 요소에 전달.