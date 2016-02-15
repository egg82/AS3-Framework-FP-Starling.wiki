## Why use this framework?
It will help you to understand [patterns](http://gameprogrammingpatterns.com/contents.html) and will force you to utilize them in your code, making for an overall-better game.  
If your already understand patterns, it contains useful utilities for general game design and a bunch of pre-built basic patterns.  
The code is also fairly efficient, even utilizing a few lesser-known techniques for performance optimization.

## Warning
This framework contains a CPU and Memory handicap - when you build your game in debug mode it will actively consume a fair portion of your CPU and memory. This is by design, though it will **not** happen when built in release mode.  
To turn this off, insert the following into your [pre-init state](#pre-init-state).

	INIT_REGISTRY.setRegister("debug", false);
	INIT_REGISTRY.setRegister("memoryHandicap", null);
	(INIT_REGISTRY.getRegister("cpuHandicap") as Timer).stop();

## Instructions on Use
1. Create a new project in your favorite editor.
2. Download the prerequisites listed [here](https://github.com/egg82/AS3-Framework-FP-Starling/blob/master/README.md) and add them somewhere your project can find them. This is usually the /src directory (in the case of [FlashDevelop](http://flashdevelop.org/)) - I like to make a new /lib folder for pre-compiled binaries.
3. Download the code in whatever way you wish, then add the egg82 folder to your project. Again, this is usually the /src directory when using FlashDevelop.

## Pre-Init State<a name="pre-init-state"></a>
This class extends egg82.base.BasePreInitState and runs just after the preloader finishes, before any content is loaded internally. This is where you will set all of your game settings and initialize everything.  
Just make sure to call the pre-built nextState() function when everything's done.

Example-  
states.inits.PreInitState:

	package states.inits {
		import egg82.base.BasePreInitState;
		
		/**
		 * ...
		 * @author Alex
		 */
		
		public class PreInitState extends BasePreInitState {
			//vars
			
			//constructor
			public function PreInitState() {
				
			}
			
			//public
			override public function create(args:Array = null):void {
				super.create(args);
				
				INIT_REGISTRY.setRegister("version", "0.1a");
				/*INIT_REGISTRY.setRegister("debug", false);
				INIT_REGISTRY.setRegister("memoryHandicap", null);
				(INIT_REGISTRY.getRegister("cpuHandicap") as Timer).stop();*/
				//ServiceLocator.provideService(ServiceType.AUDIO_ENGINE, NullAudioEngine);
				
				nextState();
			}
			
			//private
			
		}
	}

## Post-Init State
This extends egg82.base.BaseState and is run after everything's been internally initialized and accounted for. This is your actual starting point.

Example-  
states.inits.PostInitState:

	package states.inits {
		import egg82.base.BaseState;
		import enums.GameType;
		import states.loading.GameLoadingState;
		
		/**
		 * ...
		 * @author Alex
		 */
		
		public class PostInitState extends BaseState {
			//vars
			private var gameType:String = GameType.MASK;
			
			//constructor
			public function PostInitState() {
				
			}
			
			//public
			override public function create(args:Array = null):void {
				super.create(args);
				
				//_nextState = AdState;
				_nextState = GameLoadingState;
				_nextStateParams = [{
					"gameType": gameType
				}];
				//_nextState = MenuLoadingState;
				//_nextState = LogoLoadingState;
				
				nextState();
			}
			
			//private
			
		}
	}

### With Preloader
This is the preferred method. It automatically detects and fetches the current url (or path) of its execution, then stores it in the pre-init state create() argument array.

1. Create a new class that extends egg82.base.BasePreloader
2. super() your preloader class to reference your pre-init state and post-init state classes, respectively.
3. Add an observer to detect events.
4. Create an onComplete listener function that calls the pre-built start() function.
5. Add a FactoryClass to the main class pointing to your new preloader class.

Example-  
Preloader.as:

	package {
		import egg82.base.BasePreloader;
		import egg82.events.base.BasePreloaderEvent;
		import egg82.patterns.Observer;
		import states.inits.PostInitState;
		import states.inits.PreInitState;
		
		/**
		 * ...
		 * @author Alex
		 */
		
		public class Preloader extends BasePreloader {
			//vars
			private var preloaderObserver:Observer = new Observer();
			
			//constructor
			public function Preloader() {
				preloaderObserver.add(onPreloaderObserverNotify);
				Observer.add(BasePreloader.OBSERVERS, preloaderObserver);
				
				super(PreInitState, PostInitState);
			}
			
			//public
			
			//private
			private function onPreloaderObserverNotify(sender:Object, event:String, data:Object):void {
				if (event == BasePreloaderEvent.PROGRESS) {
					onProgress(data.loaded as Number, data.total as Number);
				} else if (event == BasePreloaderEvent.COMPLETE) {
					onComplete();
				}
			}
			
			private function onProgress(loaded:Number, total:Number):void {
				
			}
			private function onComplete():void {
				Observer.remove(BasePreloader.OBSERVERS, preloaderObserver);
				start();
			}
		}
	}

Main.as:

	package {
		import flash.display.Sprite;
		
		/**
		 * ...
		 * @author Alex
		 */
		
		[Frame(factoryClass = 'Preloader')]
		
		public class Main extends Sprite {
			//vars
			
			//constructor
			public function Main() {
				
			}
			
			//public
			
			//private
			
		}
	}

## Without Preloader
Simply addChild the egg82.startup.Start class to the stage, making sure to reference your pre-init state and post-init state respectively.

Example-  
Main.as:

	package {
		import flash.display.Sprite;
		import egg82.startup.Start;
		import states.inits.PostInitState;
		import states.inits.PreInitState;
		
		/**
		 * ...
		 * @author Alex
		 */
		
		[Frame(factoryClass = 'Preloader')]
		
		public class Main extends Sprite {
			//vars
			
			//constructor
			public function Main() {
				addChild(new Start(PreInitState, null, PostInitState, null));
			}
			
			//public
			
			//private
			
		}
	}

## Need More?
Pages for specific examples, engines, and patterns are below.

Tutorial:

1. Basic state (frame-lite)
2. Basic sprite
3. Service (static class done right)
4. Observer (event-lite)
5. Keyboard/Mouse/Controller input
6. Audio output
7. Registries

Engines:

1. Audio Engine
2. Input Engine
3. Module/Modification Engine
3. Physics Engine
4. State Engine

Patterns:

1. Command
2. Finite State Machine
3. Object Pool
4. Prototype
5. Observer
6. Service Locator

Advanced (Specific Packages):

* egg82.custom
* egg82.engines
* egg82.enums
* egg82.events
* egg82.log
* egg82.math
* egg82.mod
* egg82.net
* egg82.patterns
* egg82.registry
* egg82.sql
* egg82.startup
* egg82.utils