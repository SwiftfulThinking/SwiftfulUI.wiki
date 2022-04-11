# .withDragGesture

Add a DragGesture to a View.

```swift
RoundedRectangle(cornerRadius: 10)
     .frame(width: 300, height: 200)
     .withDragGesture()
```

### Customize the gesture with optional parameters.

```swift
RoundedRectangle(cornerRadius: 10)
     .frame(width: 300, height: 200)
     .withDragGesture(axes: .horizontal, resets: true)
```

Customize drag animation, add rotation multiplier (horizontal movement only), or a scale multiplier. 

```swift
RoundedRectangle(cornerRadius: 10)
     .frame(width: 300, height: 200)
     .withDragGesture(animation: .spring(), rotationMultiplier: 1.1, scaleMultiplier: 1.1) { dragOffset in
          let offsetY = dragOffset.height
          let offsetX = dragOffset.width
     }
```

The modifier will manage the View's offset onEnded. The onEnded escaping closure is for convenience.

```swift
RoundedRectangle(cornerRadius: 10)
     .frame(width: 300, height: 200)
     .withDragGesture { dragOffset in
          let offsetY = dragOffset.height
          let offsetX = dragOffset.width
     }
```

```swift
RoundedRectangle(cornerRadius: 10)
     .frame(width: 300, height: 200)
     .withDragGesture(.horizontal, resets: true, animation: .spring(), rotationMultiplier: 1.1, scaleMultiplier: 1.1, onEnded: nil)
```

# .withRotationGesture

Add a RotationGesture to a View.

```swift
RoundedRectangle(cornerRadius: 10)
     .frame(width: 300, height: 200)
     .withRotationGesture()
```

Determine if the View should reset at the end of the gesture.

```swift
RoundedRectangle(cornerRadius: 10)
     .frame(width: 300, height: 200)
     .withDragGesture(axes: .horizontal, resets: true)
```

Customize drag animation, add rotation multiplier (horizontal movement only), or a scale multiplier. 

```swift
RoundedRectangle(cornerRadius: 10)
     .frame(width: 300, height: 200)
     .withDragGesture(animation: .spring(), rotationMultiplier: 1.1, scaleMultiplier: 1.1) { dragOffset in
          let offsetY = dragOffset.height
          let offsetX = dragOffset.width
     }
```

The modifier will manage the View's offset onEnded. The onEnded escaping closure is for convenience.

```swift
RoundedRectangle(cornerRadius: 10)
     .frame(width: 300, height: 200)
     .withDragGesture { dragOffset in
          let offsetY = dragOffset.height
          let offsetX = dragOffset.width
     }
```

```swift
RoundedRectangle(cornerRadius: 10)
     .frame(width: 300, height: 200)
     .withDragGesture(.horizontal, resets: true, animation: .spring(), rotationMultiplier: 1.1, scaleMultiplier: 1.1, onEnded: nil)
```