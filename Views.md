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

# CountdownViewBuilder

A ViewBuilder that provides a String value representing the amount of time left until and end Date.

- Use .timeAs_00_00_00 to display time as "08:59:06"
- Use .timeAs_h_m_s to display time as "8h 59m 6s"

```swift
CountdownViewBuilder(
     endTime: endTime,
     displayOption: .timeAs_00_00_00,
     content: { string in
          Text(string)
     },
     onTimerEnded: {
     
     }
)
```