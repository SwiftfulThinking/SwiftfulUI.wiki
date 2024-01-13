# RootView

Wrap you SwiftUI application in a RootView to gain access to AppDelegate methods within a SwiftUI context.

Note: There is no didFinishLaunchingWithOptions because that method is triggered before SwiftUI renders. Instead, onApplicationDidAppear will trigger when the SwiftUI View first appears.

```swift
RootView(
     delegate: delegate,
     content: {
          Text("Home")
     }
)
```

```swift
RootView(
     delegate: RootDelegate(
          onApplicationDidAppear: {
                    
          },
          onApplicationWillEnterForeground: { notification in
                    
          },
          onApplicationDidBecomeActive: { notification in
                    
          },
          onApplicationWillResignActive: { notification in
                    
          },
          onApplicationDidEnterBackground: { notification in
                    
          },
          onApplicationWillTerminate: { notification in
                    
          }
     ),
     content: {
          Text("Home")
     }
)
```