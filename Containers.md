# View controller containers

On iOS, the view controller is the basic unit to help you cleanly separate your code into units with well-defined boundaries and responsibilities. When adding a screen to an application, you namely start by creating a view controller and install it somewhere within the view controller hierarchy. Managing the view controller hierarchy is (and should be) achieved using containers, which guarantee that the view controllers they present can reliably know when they are appear, disappear or rotate.

UIKit sadly only offers a limited number of containers. When you want to display a view controller in a way that is not implemented by any of the UIKit containers, you are on your own. This is why iOS 5 introduced a containment API whose purpose is to help you write containers easily. This API is a a fraud, though, mostly because it addresses very few problems related to view controller contaiment.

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
![Final result](images/final-result-example1.png)
The transition between pages is achieved using one of the built-in CoconutKit 3D-flip transitions:
![Final result](images/transition-animation-example1.png)

1. Create an `HLSPlaceholderViewController` subclass called `MyTabBarController`. We will manage the view layout using Interface Builder, you should therefore add a `xib` file bearing the class name at the same time (simply check the *With XIB for user interface* checkbox when creating the class files)  
![Create MyTabBarController](images/add-mytabbarcontroller-example1.png)
2. Similarly, create two view controller classes called `FirstViewController` and `SecondViewController`, which will be the two view controllers our custom tab bar controller will display
3. We must set where the container will draw its child view controllers. We also need a way to change the view controller which is displayed. Open the `xib` file and add two subviews to `MyTabBarController`'s view:
![Bind placeholder view](images/bind-placeholder-view-example1.png)
    * a simple `UIView`, filling most of the view controller's view, and which you must bind to the view controller's `placeholderViews` outlet collection. Views in `placeholderViews` are where child view controller's views will be displayed. In this example, we only need one placeholder view since we want to display one child view controller at a time. I here set the background color of the view to blue so that it can be seen in Interface Builder, but you should set it to a more appropriate color in `-[MyTabBarController viewDidLoad]` (otherwise, this is the background color which will be seen during transition animations):
    
    
        ```Objective-C
        - (void)viewDidLoad
        {
            [super viewDidLoad];
            
            UIView *placeholderView = [self placeholderViewAtIndex:0];
            placeholderView.backgroundColor = self.view.backgroundColor;
        }
        ```
        
        Note that the `super` implementation has been called first. This is required for all view lifecycle and rotation methods when subclassing `HLSPlaceholderViewController` and results in undefined behaviour if not done properly. Refer to the `HLSPlaceholderViewController` header documentation for more information.
    * A segmented control to change which view controller is displayed by the container
    
4. We need to implement a method which will be responsible of setting the view controller to be displayed in the placeholder view. This is achieved by calling one of the `HLSPlaceholderViewController` `-setInsetViewController` methods, using a flip transition animation class:

    ```Objective-C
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

    ```Objective-C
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

5. Edit both `FirstViewController` and `SecondViewController` `xib`s so that their view sizes match the one of `MyTabBarController` placeholder view. Even if `HLSPlaceholderViewController` resizes the frame of its child view controllers to match the placeholder view bounds, it is better to design at the proper scale. Also add two different labels `1` and `2` in the middle of those views, with proper autoresizing mask (flexible height and width)
![Design children](images/design-child-view-controllers-example1.png)
6. Finally, display a `MyTabBarController` instance as root view controller of your application:

    ```Objective-C
    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
    {
        self.window = [[UIWindow alloc] initWithFrame:[[UIScreen mainScreen] bounds]];
        self.window.backgroundColor = [UIColor whiteColor];
        [self.window makeKeyAndVisible];
        
        self.window.rootViewController = [[MyTabBarController alloc] init];
        
        return YES;
    }
    ```
    
7. Build and run the application. Try to rotate the view and to switch between pages. If your autoresizing masks were set up properly, the labels should behave properly when rotating. Congratulations! You have implemented your own `UITabBarController`-like container!

#### Example 2: A UISplitViewController-like container (example using ARC)

In this second example, we show how `HLSPlaceholderViewController` can be used to implement a `UISplitViewController`-like container. The final result will look as follows:
![Final result](images/final-result-example2.png)

1. Create an `HLSPlaceholderViewController` subclass called `MySplitViewController`. We will manage the view layout using Interface Builder, you should therefore add a `xib` file bearing the class name at the same time (simply check the *With XIB for user interface* checkbox when creating the class files)  
![Create MySplitViewController](images/add-mysplitviewcontroller-example2.png)
2. Similarly, create two view controller classes called `LeftViewController` and `RightViewController`, which will be the two view controllers our custom split view controller will display
3. We must set where the container will draw its child view controllers. Open the `xib` file and add two subviews to `MyTabBarController`'s view, one filling most of the view controller's view on the left, the other one on the right.  
![Bind placeholder view](images/bind-placeholder-views-example2.png)  
Bind the two views to the `placeholderViews` outlet collection. Views in `placeholderViews` are where child view controller's views will be displayed. On iOS 4 and 5, the order of the placeholder views in the outlet collection is not the one in which they are bound. If you must run your application on those iOS versions, you must manually tag the views in increasing order. I here also set the background color of the views to blue and red so that they can be seen in Interface Builder, but you should set more appropriate colors in `-[MySplitViewController viewDidLoad]` (otherwise, these are the background colors which will be seen during transition animations):
    
    
    ```Objective-C
    - (void)viewDidLoad
    {
        [super viewDidLoad];
        
        for (UIView *placeholderView in self.placeholderViews) {
            placeholderView.backgroundColor = self.view.backgroundColor;
        }
    }
    ```
    
    Note that the `super` implementation has been called first. This is required for all view lifecycle and rotation methods when subclassing `HLSPlaceholderViewController` and results in undefined behaviour if not done properly. Refer to the `HLSPlaceholderViewController` header documentation for more information.
4. Set the view controllers to be displayed. This can be made at any time before the container is actually displayed. A good choice is `-[MySplitViewController init]`:

    ```Objective-C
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
5. Edit both `LeftViewController` and `RightViewController` `xib`s so that their view sizes match the ones of `MySplitViewController` placeholder views. Even if `HLSPlaceholderViewController` resizes the frame of its child view controllers to match the placeholder view bounds, it is better to design at the proper scale. Also add two different labels `L` and `R` in the middle of those views, with proper autoresizing mask (flexible height and width)
![Design children](images/design-child-view-controllers-example2.png)
6. Finally, display a `MySplitViewController` instance as root view controller of your application:

    ```Objective-C
    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
    {
        self.window = [[UIWindow alloc] initWithFrame:[[UIScreen mainScreen] bounds]];
        self.window.backgroundColor = [UIColor whiteColor];
        [self.window makeKeyAndVisible];
        
        self.window.rootViewController = [[MySplitViewController alloc] init];
        
        return YES;
    }
    ```
    
7. Build and run the application. Try to rotate the view and to switch between pages. If your autoresizing masks were set up properly, the labels should behave properly when rotating. Congratulations! You have implemented your own `UISplitViewController`-like container!

### View controller stacking: HLSStackController



### Custom transition animations

### Rotation

### Using CoconutKit containers with storyboards


# View controller hierarchy design

# The CoconutKit containment API