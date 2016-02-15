# egg82.base Package
This package contains classes that are meant to be extended for later use. They provide easy-to-use APIs (throwing observer events) to handle different basic functions for any game.

## BaseLoadingState
This is a basic file downloader and progress bar state. It takes an array of external files to download and shows a message to the user on its current progress. This is useful for downloading files for a specific state before that state is loaded - offering the user a choice as to how they download game assets by allowing for a more streamlined and specific asset loader.

Example Usage:

	package {
		import egg82.base.BaseLoadingState;
		
		/**
		 * ...
		 * @author Alex
		 */
		
		public class MyLoadingState extends BaseLoadingState {
			//vars
			
			//constructor
			public function MyLoadingState() {
				
			}
			
			//public
			override public function create(args:Array = null):void {
				_nextState = GameState;
				
				var fileArr:Array = [
					"http://download.thinkbroadband.com/5MB.zip",
					"http://download.thinkbroadband.com/10MB.zip",
					"http://download.thinkbroadband.com/20MB.zip",
					"http://download.thinkbroadband.com/50MB.zip"
				];
				
				args = addArg(args, {
					"fileArr": fileArr,
					"font": "note" //optional
				});
				super.create(args);
			}
			
			//private
			
		}
	}

## BasePreInitState
Extend this to create your pre-init state, which is loaded after the preloader finishes but before any internal initializations and options are set. You set and/or create any game options here. You can even swap out services at this point without any unwanted effects!

An example is provided on the [[main page|Home]].

## BasePreloader
This gives you the foundations for a preloader. It doesn't add any graphics, but it provides a friendly API for getting the percentage loaded and catching a "complete" event.

An example is provided on the [[main page|Home]].

## BaseSprite
Just what it says- This is a basic Sprite (like Flash's) - this contains all of the basic functions for putting graphics on the stage in this framework. You don't *have* to use this class, but it's highly recommended.

No example needed. Create a new class and extend this one. Voila!

## BaseState
This is a basic state for the main [[state engine|Package---egg82.engines]] - This container helps you hold everything you need for each screen/frame/state/whatever you want to call it.

No example needed. Create a new class and extend this one. Voila!