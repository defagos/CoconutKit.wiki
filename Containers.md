# View controller containers

On iOS, the view controller is an essential concept to help you cleanly separate your code into units with well-defined boundaries and responsibilities. When adding a screen to an application, you namely start by creating a view controller and install it somewhere within the view controller hierarchy. Managing the view controller hierarchy is (and should be) achieved using containers, which guarantee that the view controllers they present can reliably know when they are appear, disappear or rotate.

UIKit sadly only offers a limited number of containers. When you want to display a view controller in a way that is not implemented by any of the UIKit containers, you are on your own. This is why iOS 5 introduced a containment API whose purpose is to help you write containers easily. This API is very limited, though, mostly because it addresses very few problems related to view controller contaiment.

To relieve you from the intricacies of view controller containment, CoconutKit therefore introduces a set of container view controllers which have been carefully implemented, and with which you will be able to manage your view controller hierarchy like never before. If this does not suffice, CoconutKit also offers a rich containment API with which you will be able to easily implement your own containers.

# CoconutKit containers

If you think for a while, you soon realise that the simplest forms of view controller containment are:

* Composition: One or several view controllers are embedded within a container view controller, which displays them simultaneously. An example is `UISplitViewController`
* Stacking: A stack of view controllers is managed by a container view controller. View controllers are added or removed from the stack, and interaction is restricted to the topmost view controller. An example is `UINavigationController`

CoconutKit introduces two generic containers, one for composition, the other one for stacking. Those can be easily combined, even with UIKit containers, letting you create complex view controller hierarchies.

### View controller composition: HLSPlaceholderViewController

Basically, `UITabBarController` is a container made of:

* A large view where a single view controller is displayed
* A tab bar which toggles between the view controllers managed by the tab bar controller

A `UITabBarController` is therefore a container embedding one child view controller (even if an array of view controllers is provided, in practice only one view controller is part of the view hierarchy at any time). Similarly, `UISplitViewController` is a container displaying two view controllers simultaneously, side by side.

Both containers are concrete examples of view controller composition. They suffer from several limitations, though, most notably the fact you cannot display more than two view controllers simultaneously, and that you cannot really customise how view controllers are presented.

CoconutKit `HLSPlaceholderViewController` is a generic container class for view controller composition. It can display an arbitrary number of view controllers simultaneously, while letting you customise the container view as you want. `HLSPlaceholderViewController` is not mean to be instantiated directly. As for `UIViewController`, you must subclass it to create its view layout, either using a `xib` file, or programmatically by implementing the `-loadView` method.

#### Example 1: A UITabBarController-like container (example using ARC)

In this first example, we show how `HLSPlaceholderViewController` can be used to implement a `UITabBarController`-like container. The final result will look as follows:

![Final result](images/final-result-placeholder-example1.png)
The transition between pages is achieved using one of the built-in CoconutKit 3D-flip transitions:

![Final result](images/transition-animation-placeholder-example1.png)

1. Create a new Xcode project with ARC enabled, and add CoconutKit to it, as described in the [Getting started](Getting-started) guide
2. Create an `HLSPlaceholderViewController` subclass called `MyTabBarController`. We will manage the view layout using Interface Builder, you should therefore add a `xib` file bearing the class name at the same time (simply check the *With XIB for user interface* checkbox when creating the class files)  
![Create MyTabBarController](images/add-mytabbarcontroller-placeholder-example1.png)
3. Similarly, create two view controller classes called `FirstViewController` and `SecondViewController`, which will be the two view controllers our custom tab bar controller will display. I recommend subclassing `HLSViewController` (refer to the [View controllers](View-controllers) wiki page for more information), though this is by no means required.
4. We must set where the container will draw its child view controllers. We also need a way to change the view controller which is displayed. Open the `xib` file and add two subviews to `MyTabBarController`'s view:
![Bind placeholder view](images/bind-placeholder-view-placeholder-example1.png)
    * a simple `UIView`, filling most of the view controller's view, and which you must bind to the view controller's `placeholderViews` outlet collection. Views in `placeholderViews` are where child view controller's views will be displayed. In this example, we only need one placeholder view since we want to display one child view controller at a time. I here set the background color of the view to blue so that it can be seen in Interface Builder, but you should set it to a more appropriate color in `-[MyTabBarController viewDidLoad]` (otherwise, this is the background color which will be seen during transition animations):
    
    
        ```objective-c
        - (void)viewDidLoad
        {
            [super viewDidLoad];
            
            UIView *placeholderView = [self placeholderViewAtIndex:0];
            placeholderView.backgroundColor = self.view.backgroundColor;
        }
        ```
        
        Note that the `super` implementation has been called first. This is required for all view lifecycle and rotation methods when subclassing `HLSPlaceholderViewController` and results in undefined behaviour if not done properly. Refer to the `HLSPlaceholderViewController` header documentation for more information.
    * A segmented control to change which view controller is displayed by the container
    
5. We need to implement a method which will be responsible of setting the view controller to be displayed in the placeholder view. This is achieved by calling one of the `HLSPlaceholderViewController` `-setInsetViewController` methods, using a flip transition animation class:

    ```objective-c
    - (void)displayPage:(NSInteger)page animated:(BOOL)animated
    {
        Class transitionClass = animated ? [HLSTransitionFlipHorizontally class] : [HLSTransitionNone class];
        
        UIViewController *viewController = nil;
        if (page == 0) {
            viewController = [[FirstViewController alloc] init];
        }
        else if (page == 1) {
            viewController = [[SecondViewController alloc] init];
        }
        else {
            HLSLoggerError(@"Unknown page");
            return;
        }
        
        [self setInsetViewController:viewController
                             atIndex:0
                 withTransitionClass:transitionClass];
    }
    ```
    
    We call this method in the `-viewDidLoad` method to initially install the first view controller (without animation), as well as in a `-changePage:` action method we bind to the segmented control:

    ```objective-c
    - (void)viewDidLoad
    {
        [super viewDidLoad];
            
        UIView *placeholderView = [self placeholderViewAtIndex:0];
        placeholderView.backgroundColor = self.view.backgroundColor;
        
        [self displayPage:0 animated:NO];
    }
    
    - (IBAction)changePage:(id)sender
    {
        UISegmentedControl *segmentedControl = sender;
        [self displayPage:segmentedControl.selectedSegmentIndex animated:YES];
    }
    ```

6. Edit both `FirstViewController` and `SecondViewController` `xib` files so that their view sizes match the one of `MyTabBarController` placeholder view. Even if `HLSPlaceholderViewController` resizes the frame of its child view controllers to match the placeholder view bounds, it is better to design at the proper scale. Also add two different labels `1` and `2` in the middle of those views, with proper autoresizing mask (flexible height and width)
![Design children](images/design-child-view-controllers-placeholder-example1.png)
7. Finally, display a `MyTabBarController` instance as root view controller of your application:

    ```objective-c
    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
    {
        self.window = [[UIWindow alloc] initWithFrame:[[UIScreen mainScreen] bounds]];
        self.window.backgroundColor = [UIColor whiteColor];
        [self.window makeKeyAndVisible];
        
        self.window.rootViewController = [[MyTabBarController alloc] init];
        
        return YES;
    }
    ```
    
8. Build and run the application. Try to rotate the view and to switch between pages. If your autoresizing masks were set up properly, the labels should behave properly when rotating. Congratulations! You have implemented your own `UITabBarController`-like container!

#### Example 2: A UISplitViewController-like container (example using ARC)

In this second example, we show how `HLSPlaceholderViewController` can be used to implement a `UISplitViewController`-like container. The final result will look as follows:

![Final result](images/final-result-placeholder-example2.png)

1. Create a new Xcode project with ARC enabled, and add CoconutKit to it, as described in the [Getting started](Getting-started) guide
2. Create an `HLSPlaceholderViewController` subclass called `MySplitViewController`. We will manage the view layout using Interface Builder, you should therefore add a `xib` file bearing the class name at the same time (simply check the *With XIB for user interface* checkbox when creating the class files)  
![Create MySplitViewController](images/add-mysplitviewcontroller-placeholder-example2.png)
3. Similarly, create two view controller classes called `LeftViewController` and `RightViewController`, which will be the two view controllers our custom split view controller will display. I recommend subclassing `HLSViewController` (refer to the [View controllers](View-controllers) wiki page for more information), though this is by no means required.
4. We must set where the container will draw its child view controllers. Open the `xib` file and add two subviews to `MySplitViewController`'s view, one filling most of the view controller's view on the left, the other one on the right.  
![Bind placeholder view](images/bind-placeholder-views-placeholder-example2.png)  
Bind the two views to the `placeholderViews` outlet collection. Views in `placeholderViews` are where child view controller's views will be displayed. The order of the placeholder views in the outlet collection is not the one in which they are bound (this issue seems to affect only storyboards). `HLSPlaceholderViewController` expects you to manually tag the views in increasing order (the lowest index will be the first placeholder view). I here also set the background color of the views to blue and red so that they can be seen in Interface Builder, but you should set more appropriate colors in `-[MySplitViewController viewDidLoad]` (otherwise, these are the background colors which will be seen during transition animations):
    
    
    ```objective-c
    - (void)viewDidLoad
    {
        [super viewDidLoad];
        
        for (UIView *placeholderView in self.placeholderViews) {
            placeholderView.backgroundColor = self.view.backgroundColor;
        }
    }
    ```
    
    Note that the `super` implementation has been called first. This is required for all view lifecycle and rotation methods when subclassing `HLSPlaceholderViewController` and results in undefined behaviour if not done properly. Refer to the `HLSPlaceholderViewController` header documentation for more information.
5. Set the view controllers to be displayed. This can be made at any time before the container is actually displayed. A good choice is `-[MySplitViewController init]`:

    ```objective-c
    - (id)init
    {
        if ((self = [super init])) {
            LeftViewController *leftViewController = [[LeftViewController alloc] init];
            [self setInsetViewController:leftViewController atIndex:0];
            
            RightViewController *rightViewController = [[RightViewController alloc] init];
            [self setInsetViewController:rightViewController atIndex:1];
        }
        return self;
    }
    ```
6. Edit both `LeftViewController` and `RightViewController` `xib` files so that their view sizes match the ones of `MySplitViewController` placeholder views. Even if `HLSPlaceholderViewController` resizes the frame of its child view controllers to match the placeholder view bounds, it is better to design at the proper scale. Also add two different labels `L` and `R` in the middle of those views, with proper autoresizing mask (flexible height and width)
![Design children](images/design-child-view-controllers-placeholder-example2.png)
7. Finally, display a `MySplitViewController` instance as root view controller of your application:

    ```objective-c
    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
    {
        self.window = [[UIWindow alloc] initWithFrame:[[UIScreen mainScreen] bounds]];
        self.window.backgroundColor = [UIColor whiteColor];
        [self.window makeKeyAndVisible];
        
        self.window.rootViewController = [[MySplitViewController alloc] init];
        
        return YES;
    }
    ```
    
8. Build and run the application, and also try to rotate the view. If your autoresizing masks were set up properly, the labels should behave properly when rotating. Congratulations! You have implemented your own `UISplitViewController`-like container!

### View controller stacking: HLSStackController

When you want to navigate between screens of content, you usually use a `UINavigationController` container. `HLSStackController` can be seen as a generic navigation controller, which allows you to push and pop view controllers with any kind of transition animation. CoconutKit stack container provides advanced view hierarchy management: You can namely insert or remove a view controller anywhere in the stack, and instantly pop to a specific view controller. As for `UINavigationController`, `HLSStackController` is not meant to be subclassed, but rather instantiated as is.

#### Example: Presenting a view controller like a modal (example using ARC)

In this example, we use a stack controller to display a view controller like a modal. UIKit modal presentation namely suffers from several limitations, most notably:

* On iPhone, you cannot see the view controller behind a modal through transparency since its view gets removed
* On iPad, you cannot freely choose the size of a modal view
* The set of transition animations is very limited, and some animations are not always available (e.g. you cannot use flip animations for modal presentation in a `UIPopoverController`)

Instead, we can use `HLSStackController` as a convenient way to display a view controller on top of another one. The final result we want to obtain in this example looks as follows:

![Design children](images/final-result-stack-example1.png)

1. Create a new Xcode project with ARC enabled, and add CoconutKit to it, as described in the [Getting started](Getting-started) guide
2. Create two view controllers, one called `MainViewController`, the other one called `ModalViewController`. I recommend subclassing `HLSViewController` (refer to the [View controllers](View-controllers) wiki page for more information), though this is by no means required. We will manage the view layouts using Interface Builder, you should therefore add `xib` files for each class at the same time (simply check the *With XIB for user interface* checkbox when creating the class files)
![Design children](images/add-viewcontrollers-stack-example1.png)
3. Edit your application delegate code so that the root view controller of your application is a stack controller. The stack root view controller will be an instance of our `MainViewController` class:

    ```objective-c
    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
    {
        self.window = [[UIWindow alloc] initWithFrame:[[UIScreen mainScreen] bounds]];
        self.window.backgroundColor = [UIColor blackColor];
        [self.window makeKeyAndVisible];
        
        MainViewController *mainViewController = [[MainViewController alloc] init];
        HLSStackController *stackController = [[HLSStackController alloc] initWithRootViewController:mainViewController];
        self.window.rootViewController = stackController;
        
        return YES;
    }
    ```
    
    Note that I have set the window background to black. The transition animation namely lets us see the window, and in general I prefer it black in such cases.

4. Add a button to the `MainViewController` view to display the modal, with flexible height and width:
![Design children](images/design-mainviewcontroller-stack-example1.png)  
Bind the button to the following action implemented in `MainViewController.m`:

    ```objective-c
    - (IBAction)showModal:(id)sender
    {
        ModalViewController *modalViewController = [[ModalViewController alloc] init];
        [self.stackController pushViewController:modalViewController
                             withTransitionClass:[HLSTransitionFadeInPushToBack class]
                                        animated:YES];
    }
    ```
    
    Note that the container view controller is easily accessed by using the `stackController` property. The modal view controller is displayed with one of the built-in CoconutKit transitions.
    
5. Edit `ModalViewController` view, setting its background color to 70% black (this way we will be able to see the covered view controller's view underneath). Put a small white view in the middle, with flexible width and height, and add a close button on it:
![Design children](images/design-modalviewcontroller-stack-example1.png)  
Bind the close button to the following action implemented in `ModalViewController.m`:

    ```objective-c
    - (IBAction)close:(id)sender
    {
        [self.stackController popViewControllerAnimated:YES];
    }
    ```
    
6. Build and run the application. Try to display and hide the modal and to rotate the device. If your autoresizing masks were set up properly, the views should behave properly when rotating. Congratulations! You have successfully used `HLSStackController`!

### Custom transition animations

CoconutKit implements a set of transition animation classes (see `HLSTransition.h`), which you can use when adding a view controller to a CoconutKit container. All transitions are subclasses of `HLSTransition`. If none of them suits your needs, you can subclass `HLSTransition` yourself and implement the animation you exactly want.

Subclasses must implement the following mandatory method:

```objective-c
+ (NSArray *)layerAnimationStepsWithAppearingView:(UIView *)appearingView
                                 disappearingView:(UIView *)disappearingView
                                           inView:(UIView *)view
                                       withBounds:(CGRect)bounds
```

This method must return an array of `HLSAnimationStep` objects describing the animation to be used when adding a view controller to a container. They can optionally implement a method to explicitly set the reverse animation to be played when removing a view controller from the container (if this method is not implemented, the insertion animation is simply played backwards):

```objective-c
+ (NSArray *)reverseLayerAnimationStepsWithAppearingView:(UIView *)appearingView
                                        disappearingView:(UIView *)disappearingView
                                                  inView:(UIView *)view
                                              withBounds:(CGRect)bounds
```

For more information about animations, refer to the dedicated [wiki page](Animations). Also read the `HLSTransition` header documentation to learn how container transitions must be implemented.

# Autorotation

Autorotation behaviour has changed with iOS 6. Prior to iOS 6, UIKit containers checked their visible child view controller to know whether rotation could occur or not. This is not the case anymore on iOS 6, and containers are now free to rotate without asking their child view controllers.

When compiling an application written for iOS 5 with the iOS 6 SDK, and when run on iOS 6, some issues need to be fixed so that autorotation does not happen in a different way that when the application was run on prior iOS versions. Usually, this means subclassing UIKit containers so that they check their visible view controllers, as before. To solve such issues once for all, CoconutKit introduces on all UIKit and CoconutKit containers an `autorotationMode` property, with which you can set the behaviour you want:

* `HLSAutorotationModeContainer`: The default UIKit behaviour is used (as said before, this differs between iOS versions). This is the default value
* `HLSAutorotationModeContainerAndNoChildren`: The container only decides
* `HLSAutorotationModeContainerAndTopChildren`: The container and its top children decide
* `HLSAutorotationModeContainerAndAllChildren`: The container and all its children decide

When children are involved, all must support the new orientation so that autorotation can occur. If children are not involved, the container will decide alone. When a CoconutKit container rotates, all child view controllers which do not match the new orientation keep an orientation they support. In the example below (taken from the CoconutKit demo project), a view controller supporting only the portrait orientation is pushed into a stack container in portrait orientation, but which can freely rotate. When the stack container is rotated into landscape orientation, the child view controller remains in portrait orientation:

![Design children](images/container-children-autorotation.png)

# Storyboards

CoconutKit containers can be used with storyboards, a feature available since iOS 5. Storyboards are a way to design your interface entirely using Interface Builder, even transitions between view controllers. They can be used to quickly create part of the view controller hierarchy, or even its entirety.

Each CoconutKit container has an associated set of segue classes:

* `HLSPlaceholderViewController` provides `HLSPlaceholderInsetSegue` to set the view controller to be displayed at some index. The source view controller of an `HLSPlaceholderInsetSegue` can either be a child view controller, or the container itself
* `HLSStackController` provides `HLSStackPushSegue` to push a view controller. There is currently no `HLSStackPopSegue`, though one should be implemented soon thanks to the new segue methods available since iOS 6. Popping view controllers must therefore currently be performed programmatically.

As usual, segue customisation is achieved by having the source view controller implement the `-prepareForSegue:sender:` method. This is how you set the transition animations and durations for CoconutKit container segues.

CoconutKit containers sadly cannot benefit from the same tight integration with Interface Builder as built-in UIKit containers. For example, when you drop a `UINavigationController` onto a storyboard, there is automatically an associated root view controller. For custom containers, we only can drop standard view controllers and bind them using segues, no such mechanism is therefore available. Instead, CoconutKit containers introduce a set of reserved segue identifiers:

* `HLSPlaceholderInsetSegue`: To preload a view controller at some index `N`, bind the placeholder view controller with it using a segue bearing the reserved identifier `hls_preload_at_index_N`. Due to implementation constraints, `N` must be an index between 0 and 19, which should be sufficient in practice
* `HLSStackPushSegue`: To set the root view controller of a stack controller, bind it with a segue bearing the reserved identifier `hls_root`

By combining placeholder view controllers as well as stack controllers (and also UIKit containers if you want), you can build your view controller hierarchy entirely using storyboards. For example, the CoconutKit demo contains an example where a placeholder view controller is displayed within a stack controller:

![CoconutKit demo storyboard design](images/design-storyboard-intro.png)

When run, the stack controller displays a placeholder view controller, whose left child is already loaded:

![CoconutKit demo storyboard design](images/final-result-storyboard-intro.png)

By clicking on the `1` and `2` buttons on the left, other view controllers can be displayed on the right. Two buttons at the bottom can be used to push another view controller on top of the placeholder view controller, either using a push animation or a cover animation.

### Remarks

* Storyboards let you add a special kind of view called *Container View*, which directly embeds a view controller:
![CoconutKit demo storyboard design](images/storyboard-built-in-containerview.png)  
This is similar to what `HLSPlaceholderViewController` does, but you still have to manage the parent - child view controller relationship yourself, and there is no way to replace the currently displayed view controller.

* Since Xcode 4.5, custom segues also appear in Interface Builder:
![CoconutKit demo storyboard design](images/storyboard-custom-segues.png)

### Examples:

In the following, we implement the `UITabBarController`-like and the modal examples above, this time using storyboards.

#### Example 1: A UITabBarController-like container (example using ARC)

1. Create a new Xcode project with ARC and storyboards (use the *Single View Application* template), and add CoconutKit to it, as described in the [Getting started](Getting-started) guide
2. Remove the `ViewController` class automatically added by the template, as well as the associated object in the storyboard
3. Create an `HLSPlaceholderViewController` subclass called `MyTabBarController`. Drop an associated view controller onto the storyboard (this defines an initial view controller for the storyboard), and set its class to `MyTabBarController`  
![Design children](images/add-mytabbarcontroller-storyboards-example1.png)
4. We must set where the container will draw its child view controllers. We also need a way to change the view controller which is displayed. Double-click on the `MyTabBarController` instance you dropped onto the storyboard to edit it, and add the following views:
![Bind placeholder view](images/bind-placeholder-view-storyboards-example1.png)
    * a simple `UIView`, filling most of the view controller's view, and which you must bind to the view controller's `placeholderViews` outlet collection. Views in `placeholderViews` are where child view controller's views will be displayed. In this example, we only need one placeholder view since we want to display one child view controller at a time. I here set the background color of the view to blue so that it can be seen in Interface Builder, but you should set it to a more appropriate color in `-[MyTabBarController viewDidLoad]` (otherwise, this is the background color which will be seen during transition animations):
    
        ```objective-c
        - (void)viewDidLoad
        {
            [super viewDidLoad];
            
            UIView *placeholderView = [self placeholderViewAtIndex:0];
            placeholderView.backgroundColor = self.view.backgroundColor;
        }
        ```
        
        Note that the `super` implementation has been called first. This is required for all view lifecycle and rotation methods when subclassing `HLSPlaceholderViewController` and results in undefined behaviour if not done properly. Refer to the `HLSPlaceholderViewController` header documentation for more information.
    * Two buttons `First` and `Second` to change which view controller is displayed by the container. Unlike the corresponding example which does not use storyboards, we need separate buttons since segues can only be bound to at most one control
5. Drop two additional view controllers onto the storyboard, set their size to the placeholder view size (you need to set the view controller's view size to *Freeform* first) and put two labels `1` and `2` in their view center. 
![Bind segues](images/design-child-view-controllers-storyboards-example1.png)  
Bind each of the buttons with one view controller, and set their class to `HLSPlaceholderInsetSegue` (if you are using Xcode 4.5 and above, you can choose this class when drawing the segue)
![Bind segues](images/bind-segues-storyboards-example1.png)
6. Now build and run the application. You can click on the two buttons to display the first and second view controllers, but there is no view controller loaded initially, and no transition animation. To set the transition animation, set the two segue identifiers to `first` and `second`. Then implement the `-prepareForSegue:sender:` method in the `MyTabBarController` segue source view controller so that the transition class is a horizontal flip for both, as follows:

    ```objective-c
    - (void)prepareForSegue:(UIStoryboardSegue *)segue sender:(id)sender
    {
        if ([segue.identifier isEqualToString:@"first"] || [segue.identifier isEqualToString:@"second"]) {
            HLSPlaceholderInsetSegue *placeholderInsetSegue = (HLSPlaceholderInsetSegue *)segue;
            placeholderInsetSegue.transitionClass = [HLSTransitionFlipHorizontally class];
        }
    }
    ```
    
    To load the first view controller initially, drag an `HLSPlaceholderInsetSegue` from `MyTabBarController` to the first view controller, and set its identifier to the reserved identifier `hls_preload_at_index_0`
![Bind segues](images/preload-at-index-storyboards-example1.png)
7. Build and run the application. Try to rotate the view and to switch between pages. If your autoresizing masks were set up properly, the labels should behave properly when rotating. Congratulations! You have implemented your own `UITabBarController`-like container using storyboards! Compared with the example which does not use storyboards, you woud need to write some more code so that you cannot click on a button when the corresponding view controller is displayed. Try to fix this yourself!

#### Example 2: Presenting a view controller like a modal (example using ARC)

1. Create a new Xcode project with ARC and storyboards (use the *Single View Application* template), and add CoconutKit to it, as described in the [Getting started](Getting-started) guide
2. Remove the `ViewController` class automatically added by the template, as well as the associated object in the storyboard
3. Drop a view controller onto the storyboard (this defines an initial view controller for the storyboard) and set its class to `HLSStackController`. To set the stack root view controller, drop another view controller onto the storyboard, and draw a segue from the stack controller to the second view controller, setting the segue class to `HLSStackPushSegue` (if you are using Xcode 4.5 and above, you can choose this class when drawing the segue) and its identifier to `hls_root`:
![Design children](images/add-stackcontroller-storyboards-example2.png)
4. Add a button at the bottom of the second view controller, from which the modal view controller will be displayed, and set its autoresizing mask to flexible width and height (so that it behaves correctly under rotation):
![Add button](images/design-mainviewcontroller-storyboards-example2.png)
5. Drop a third view controller onto the storyboard, and draw a segue from the button to the third view controller. Edit the third view controller view, setting its background color to 70% black (this way we will be able to see the covered view controller's view underneath). Put a small white view in the middle, with flexible width and height, and add a close button on it: 
![Design modal view controller](images/design-modalviewcontroller-storyboards-example2.png)
6. Now build and run the application. Click on the button at the bottom of the root view controller. The modal view controller is displayed, but there is no transition. To fix this, assign the segue attached to the button the identifier `push_modal`, add a `MainViewController` class to your project. I recommend subclassing `HLSViewController`, though this is not required (refer to the [View controllers](View-controllers) wiki page for more information). Use this class as class property of the second view controller you dropped onto the storyboard:
![Design modal view controller](images/add-transition-storyboards-example2.png)  
Also add the following to its implementation file:

    ```objective-c
    - (void)prepareForSegue:(UIStoryboardSegue *)segue sender:(id)sender
    {
        if ([segue.identifier isEqualToString:@"push_modal"]) {
            HLSStackPushSegue *stackPushSegue = (HLSStackPushSegue *)segue;
            stackPushSegue.transitionClass = [HLSTransitionFadeIn class];
        }
    }
    ```
    
7. Since there is currently no segue pop support in CoconutKit (this should be fixed in a near future), we need to implement the close button in code. Add a `ModalViewController` class to your project (you should subclass `HLSViewController`, as said previously), and use it as class property of the third view controller your dropped onto the storyboard. Bind the close button to the following action: 

    ```objective-c
    - (IBAction)close:(id)sender
    {
        [self.stackController popViewControllerAnimated:YES];
    }
    ```

8. Build and run the application. Try to display and hide the modal and to rotate the device. If your autoresizing masks were set up properly, the views should behave properly when rotating. Congratulations! You have successfully used `HLSStackController` in a storyboard!

# View controller hierarchy design

# The CoconutKit containment API