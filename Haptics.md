# .withHaptic

Add Haptic support to a View.

```swift
Text("HELLO WORLD")
     .withHaptic(onChangeOf: Equatable)
```

Specify the vibration type if needed. 

```swift
Text("HELLO WORLD")
     .withHaptic(option: .heavy, onChangeOf: Equatable)
```

```swift
public enum HapticOption: String, CaseIterable {
    case light
    case medium
    case heavy
    case success
    case error
    case warning
    case none
    case selection
}
```