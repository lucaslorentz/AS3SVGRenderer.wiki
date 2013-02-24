	package  {
		import flash.display.MovieClip;
		import com.lorentz.SVG.display.SVGDocument;
		import flash.net.URLLoader;
		import flash.net.URLRequest;
		import flash.events.Event;
		import flash.net.URLLoaderDataFormat;
		import com.lorentz.processing.ProcessExecutor;
	
		[SWF(width="800", height="600")]
		public class FlashExample extends MovieClip {
			public function FlashExample() {
				ProcessExecutor.instance.initialize(stage);
				ProcessExecutor.instance.percentFrameProcessingTime = 0.9;
			
				var svgDocument:SVGDocument = new SVGDocument();
				svgDocument.load("tiger.svg");
			
				addChild(svgDocument);
			}
		}
	}