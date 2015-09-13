## cocos2d-x incompatible modifications
### cocos2d::Node
Added new event handlers for
* updated ContentSize (onContentSizeDirty)
* updated AnchorPoint/Position (onTransformDirty)
* children array modifications (onReorderChildDirty)

You can override this functions or assign callbacks

### cocos2d::Component
Added more functional component system, incompatible with the old one

* Components are nameless, you should track them other way
* Reorganized component events, now you can use all of Node's events (onEnter, onExit or some new like onContentSizeDirty), and onVisit
* you should use onAdded/onRemoved instead of old onEnter/onExit

### cocos2d::Director Euclidean projection
Euclidean projection is 3d perspective projection based on Euclidean algorithm for greatest common divisor, applied to viewport's width and height.
The goal is to remove stripped lines and other artifacts, that produced, when application coordinates is translated to GL viewport coordinates (with projection matrix).

### No deprecations
All deprecated classes and features was removed

### No labels
Label subsystem was complitely rewritten

## Key features
### Semi-auto batching
Similar nodes on different subtries can be drawed in batch. It's very useful with scrollable lists or other GUI objects.

System uses z-path concept to detect similar objects. Z-path is array of cascade zIndexes from root node to drawed node. Zeroes at the end of z-path are stripped, so (0-1-2) and (0-1-2-0-0) are the same z-path.
If z-path and node drawing material are same - this nodes will be drawn in batch.

### Labels
Typografy subsystem allow to draw pixel-perfect labels. Labels drawed directly after freetype's hinting, without antialiasing, with no blur or stripped lines effect.
Pixel-perfection can be achieved only with Euclidian projection.

WARN: you can not scale this labels at this moment, but it will be fixed in next versions. The solution is to use dynamic stappler::Font for label, that should be scaled, and reload this font, when font size should be changed. It's expensive, but less expensive then any other method.

### Vector path drawing and SVG
stappler utilizes skia to draw vector objects (with stappler::draw::PathNode). There is a simple svg-path-string parser (will be extended to full static svg reader)

Some useful vector objects (rounded corners, shadows, overscroll effect) drawed with pure software rendering to enhance performance. You can override stappler::CustomCornerSprite to create another similar effects.

TODO: use Pixelbuffers for skia-based nodes;

### Embedded micro-browser
You can load simple html pages with stappler::rich_text::View (or superclasses). It's fast and consumes small amount of memory. HTML support backed by skia and embedded typography subsystem.

There is no DOM manipulations or scripting, this subsystem created only to display static HTML pages.

### Material design features
stappler::material is simplified GUI library, that can be used to create material-like design.

It includes colors, fonts, icons, button effects, resize action, menus, sidebars, toolbars and scene template.

### Many other features
* Events (much more complete, pretty and extensible then cocos2d::EventCustom)
* Threading with thread pools and task pools, based on producer-consumer pattern, named threads, thread-locals, very simple and powerful interface 
* Data bindings, storage (sqlite-powered, threaded). You can use multiple storage files, every Handle with it's own thread.
* String manipulation library. Unicode transformations, hashing, base64, etc.
* Filesystem library
* Networking (powered by curl), assets, network sprites, auto-cleanup for cache files, autocheck for updates.
* StoreKit for Apple AppStore and Google Play
* Advanced gesture handling
* Better device/screen handling, like status bar, clipboard, device uuid and push-notification token, power-saving, autorotation, etc.
* Real-physics movement actions
* All of this for iOS, Android and Linux (or you can add any other platform support, platform features is well organised and simple to implement)
* Minified as possible (less then 4Mb per application)

## In development

* Stappler: Input manager engine (there is an old one, but it's kind of buggy)
* Stappler: Selection for labels and browser
* Material: Text fields
* Material: Animations
* Material: Embedded icons
* Common: command-line tool for compilation, app bundle building, certificates, provisioning and project templating
* Demo: News application
