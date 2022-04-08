# .asPressableButton

Wrap a View in a Button and add a custom ButtonStyle.

```swift
Text("Hello, world!")
     .asPressableButton {
          // action
     }
```

Optionally customize the ButtonStyle... 

```swift
Text("Hello, world!")
     .asPressableButton(scale: 0.95, opacity: 0.8, brightness: 0.1, action: {
          // action
     })
```

# .asWebLink

Wrap a View in a Link and add a custom ButtonStyle. The link will open in Safari if the URL is valid.

```swift
Text("Hello, world!")
     .asWebLink {
          URL(string: "https://www.google.com")
     }
```