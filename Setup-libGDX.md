## Download
#### 1. libGDX
* https://libgdx.badlogicgames.com/download.html
  * gdx-setup.jar

#### 2. TweenEngine
* https://code.google.com/archive/p/java-universal-tween-engine/downloads
  * tween-engine-api.jar
  * tween-engine-api-sources.jar

#### 3. gdx-texturepacker gui
* https://code.google.com/archive/p/libgdx-texturepacker-gui/
  * gdx-texturepacker.jar

## Set Android Studio (Intellij IDEA)
#### 1. Config Anroid Studio
**1.1 Close All Project**

**1.2 Set Gradle**
* [Configure] - [Settings] - [Build, Executio, Deployment] - [Gradle]
  
  ```
  - Service directory path : D:\02.WorkEnv\0.Common\Gradle
  ```

**1.3 Set Maven**
* [EDIT] D:/02.WorkEnv/0.Common/Maven/conf/settings.xml
  ```XML
  <settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 
            http://maven.apache.org/xsd/settings-1.0.0.xsd">
    <localRepository>D:/02.WorkEnv/0.Common/Maven/repository</localRepository>	
  </settings>
  ```

* [Configure] - [Settings] - [Build, Executio, Deployment] - [Build Tools] - [Maven]

  ```
  - User settings file:	D:\02.WorkEnv\0.Common\Maven\conf/settings.xml
  - Loacl repository  :	D:\02.WorkEnv\0.Common\Maven\repository
  ```

* [Configure] - [Settings] - [Build, Executio, Deployment] - [Path Variables]

  ```
  - MAVEN_REPOSITORY : D:\02.WorkEnv\0.Common\Maven\repository
  ```
 
##Create libGDX
####1. Create libGdx Project
**1. [RUN] gdx-setup.jar**
  ```
  Name        : YOUR GAME TITLE       eg> My First Game
  Package     : JAVA PACAKGE NAME     eg> com.first.game
  Game Class  : CORE MAIN CLASS NAME  eg> MyFirstGame
  Destination : PRJECT TARGET PATH    eg> C:/Andorid/App/MyFirstGame
  Android SDK : ANDORID SDK PATH      eg> C:/Andorid/sdk

  Sub Project
    [x]Desktop      [x]Android      [x]Ios        [ ]Html

  Extensions
    [ ]Bullet       [ ]FreeType     [ ]Tools      [ ]Contollers   [X]Box2d
    [ ]Box2dlights  [ ]Ashley       [ ]Ai

  Show Third Party Extentions
  ...

  Advanced
    IDEA            [X]
    Eclpse          [ ]
    Offline Mode    [ ]
  ```

####3. Set libGDX Project
**3.1 Open libGDX Project**
* [Open an existing Android Studio Project]

  `- Select : PROJECT_HOME/build.gradle`

**3.2 Config tween-engine**

ref> [Universal-Tween-Engine#using-your-local-maven-repository](Universal-Tween-Engine#using-your-local-maven-repository)

* Make 'libs' directory**
  * PROJECT_HOME/libs

*  Copy library files to libs**
  * PROJECT_HOME/libs/**tween-engine-api.jar**
  * PROJECT_HOME/libs/**tween-engine-api-sources.jar**
* [EDIT] build.gradle (Project: YOUR GAME TITLE)
  ```
  ...
  project(":android") {
    ...
    dependencies {
    ...
      compile fileTree(dir: './libs', include: '*.jar')
    }
  }
  ...

  ...
  project(":core") {
    apply plugin: "java"
    dependencies {
      compile "com.badlogicgames.gdx:gdx:$gdxVersion"
      compile "com.badlogicgames.gdx:gdx-box2d:$gdxVersion"
      compile fileTree(dir: './libs', include: '*.jar')
    }
  }
  ...
  ```
* [Build] -[Clean Project]