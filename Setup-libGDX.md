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

**1.2 Set Maven**
* D:/02.WorkEnv/0.Common/Maven/conf/settings.xml
  ```XML
  <settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
    <localRepository>D:/02.WorkEnv/0.Common/Maven/repository</localRepository>	
  </settings>
  ```

* Set Intellij IDEA
  ```
  [Configure] - [Settings] - [Build, Executio, Deployment] - [Build Tools] - [Maven]
  - User settings file:	D:\02.WorkEnv\0.Common\Maven\conf/settings.xml
  - Loacl repository  :	D:\02.WorkEnv\0.Common\Maven\repository
  ```
  ```
  [Configure] - [Settings] - [Build, Executio, Deployment] - [Path Variables]
  - MAVEN_REPOSITORY : D:\02.WorkEnv\0.Common\Maven\repository
  ```
  ```
  [Configure] - [Settings] - [Build, Executio, Deployment] - [Gradle]
  - Service directory path : D:\02.WorkEnv\0.Common\Gradle
  ```


III. Create libGDX
	
1. [RUN] gdx-setup.jar

	Name		: YOUR GAME TITLE
	Package		: JAVA PACAKGE NAME
	Game Class	: CORE MAIN CLASS NAME
	Destination	: PRJECT TARGET PATH
	Android SDK	: ANDORID SDK PATH

	Sub Project
		@Desktop | @Android | @iOS | @Html

	Extensions
		Bullet | FreeType | @Tools | Contollers | @Box2d | Box2dlights | Ashley | Ai

	Show Third Party Extentions
		...

	Advanced
		@IDEA | Eclpse | Offline Mode

	[Generate]


2. Copy Libraries
	
	[CREATE]PROJECT_HOME/libs
	
	[COPY]	tween-engine-api.jar, tween-engine-api-sources.jar to PROJECT_HOME/core/libs


3. Set libGDX Project

	3.1 Open libGDX Project
		[Open an existing Android Studio Project]
		- Select : PRJECT TARGET PATH/build.gradle


	3.2 Set Maven
		
		[Configure] - [Settings] - [Build, Executio, Deployment] - [Path Variables]
		- MAVEN_REPOSITORY : D:\02.WorkEnv\0.Common\Maven\repository


	3.3 Config tween-engine
	
		ref> https://github.com/libgdx/libgdx/wiki/Universal-Tween-Engine#using-your-local-maven-repository
	
		[EDIT] build.gradle (Project: YOUR GAME TITLE)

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

		[Build] -[Clean Project]



Code Style

https://raw.githubusercontent.com/davidhyk/as-googlestyle/master/googlestyle.jar

[File] - [Import Settings..]