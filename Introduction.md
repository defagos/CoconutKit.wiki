# What is CoconutKit?

CoconutKit is a library of rock-solid components with clean, simple and well-documented interfaces. These components are meant to make you more productive by eliminating most of the boilerplate code you need to write every day as an iOS developer, filling many gaps left open by iOS system frameworks.

Most notably, CoconutKit components will help you with:

* View controller management and containment
* Core Data management
* Animations
* Localization

CoconutKit is a library, not a framework: You are free to use whichever components you need, and to ignore those which are of no help. You do not need to conform to complicated abstract protocols, or to write your code according to specific and rigid conventions. You do not need to learn any new fancy syntax, or complicated obscure macros which are a nightmare to debug. Code using CoconutKit just looks like the Objective-C that you and fellow developers so much love.


# Components

The following briefly describes which kind of components you will find in CoconutKit, and why you should consider using them. For more information and examples of use, refer to the dedicated wiki topics.

### View controller management and containment

UIKit provides you with a limited number of ways with which you can manage your view controller hierarchy, most notably:

* `UITabBarController`
* `UINavigationController`
* `UISplitViewController`
* Modal view controllers

If you want to do something fancier, even simple things like presenting a modal view controller on the iPhone while still seeing the view controller underneath, or using non-standard animations, you are on your own. Usually, this means you will need to manage your view controller hierarchy yourself. Trust me, if you are doing it already, even using the iOS 5 containment API, you are probably doing it wrong: Managing a view controller hierarchy correctly is very difficult to get right.

This is why CoconutKit provides you with robust view controller containers, with which you will be able to create and manage view controller hierarchies like never before:

* `HLSPlaceholderViewController`, which lets you embed an arbitrary number of child view controllers into a view controller
* `HLSStackController`, which lets you manage a stack of view controllers

Both containers support nesting, storyboards, and are fully compatible with UIKit standard containers. You can display child view controllers using a rich set of built-in animations, and even provide your own transition animations if none of the built-in ones suit your needs. These containers have in fact far more capabilities than UIKit built-in containers, and will help you write better applications. Ultimately, you will namely be able to split up your applications into separate view controllers, each with clearly defined responsibilities. This provides you with the ability to reorder your view controller hierarchy very easily, something you cannot achieve if you are managing your view controllers manually, even with the iOS 5 containment API.

All CoconutKit containers are implemented using an underlying view controller stack management class, `HLSContainerStack`, which is public as well. This class provides a complete API with which you will be able to implement any kind of view controller container easily, without ever having to worry about the many issues related to view controller containment.

CoconutKit containers are the result of two years of hard work, and deal with all intricacies of view controller containment. Believe me, if you think you have written a correct view controller containers in a few days or weeks, you are probably wrong. There are so many corner cases you must deal with, like rotation, view resizing, root and modal view controllers, view controller pre-loading, proper resource management, differences between iOS versions, and much much more. This is definitely a complexity you do not want to care about.

For more information about view controller containment, refer to the [dedicated topic](Containers.md).

### Core Data management




