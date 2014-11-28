# Containers - UITabBarController-like container example (storyboards)

In this example, we implement the same UITabBarController-like container as in [another example](Containers-UITabBarController-example), this time using storyboards.

1. Create a new Xcode project with storyboards (use the *Single View Application* template) and add CoconutKit to it
2. Remove the `ViewController` class automatically added by the template, as well as the associated object in the storyboard
3. Create an `HLSPlaceholderViewController` subclass called `MyTabBarController`. Drop an associated view controller onto the storyboard (this defines an initial view controller for the storyboard), and set its class to `MyTabBarController`  
<p align="center"><img src="images/add-mytabbarcontroller-storyboards-example1.png"/></p>
4. We must set where the container will draw its child view controllers. We also need a way to change the view controller which is displayed. Double-click on the `MyTabBarController` instance you dropped onto the storyboard to edit it, and add the following views:
<p align="center"><img src="images/bind-placeholder-view-storyboards-example1.png"/></p>
    * A simple `UIView`, filling most of the view controller's view, and which you must bind to the view controller's `placeholderViews` outlet collection. Views in `placeholderViews` are where child view controller's views will be displayed. In this example, we only need one placeholder view since we want to display one child view controller at a time. I here set the background color of the view to blue so that it can be seen in Interface Builder, but you should set it to a more appropriate color in `-[MyTabBarController viewDidLoad]` (otherwise, this is the background color which will be seen during transition animations):
    
        ```objective-c
        - (void)viewDidLoad
        {
            [super viewDidLoad];
            
            UIView *placeholderView = [self placeholderViewAtIndex:0];
            placeholderView.backgroundColor = self.view.backgroundColor;
        }
        ```        
    * Two buttons `First` and `Second` to change which view controller is displayed by the container. Unlike the corresponding example which does not use storyboards, we need separate buttons since segues can only be bound to at most one control
5. Drop two additional view controllers onto the storyboard, set their size to the placeholder view size (you need to set the view controller's view size to *Freeform* first) and put two labels `1` and `2` in their view center. 
<p align="center"><img src="images/design-child-view-controllers-storyboards-example1.png"/></p> 
Bind each of the buttons with one view controller, and set their class to `HLSPlaceholderInsetSegue`. You can also select this class directly in Interface Builder
<p align="center"><img src="images/bind-segues-storyboards-example1.png"/></p>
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
<p align="center"><img src="images/preload-at-index-storyboards-example1.png"/></p>
7. Build and run the application. Try to rotate the view and to switch between pages. If your autoresizing masks were set up properly, the labels should behave properly when rotating. Congratulations! You have implemented your own `UITabBarController`-like container using storyboards! Compared with the example which does not use storyboards, you woud need to write some more code so that you cannot click on a button when the corresponding view controller is displayed. Try to fix this yourself!
