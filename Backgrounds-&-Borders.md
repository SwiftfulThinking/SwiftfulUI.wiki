# .withBackground

Add a color background to a view

```swift
Text("Hello, world!")
     .withBackground(color: .red, cornerRadius: 10)
```

Colors support animation by default

```swift
Text("Hello, world!")
     .withBackground(color: isActive ? .red : .blue, cornerRadius: 10)
```

# .withBackground_LinearGradient 

Add a linear gradient to the background

```swift
Text("Hello, world!")
     .withBackground_LinearGradient(gradient: LinearGradient)
```

# .withBackground_LinearGradientAnimatable 

Use animatable alternative to animate between LinearGradients

```swift
Text("Hello, world!")
     .withBackground_LinearGradientAnimatable(isActive: Bool, activeGradient: LinearGradient, defaultGradient: LinearGradient)
```

# .withBackground_RadialGradient 

Add a radial gradient to the background

```swift
Text("Hello, world!")
     .withBackground_RadialGradient(gradient: RadialGradient)
```

# .withBackground_RadialGradientAnimatable 

Use animatable alternative to animate between RadialGradients

```swift
Text("Hello, world!")
     .withBackground_RadialGradientAnimatable(isActive: Bool, activeGradient: RadialGradient, defaultGradient: RadialGradient)
```

# .withBorder 

Add a colored border to the View

```swift
Text("Hello, world!")
     .withBorder(color: .red, width: 2, cornerRadius: 10)
```

# .withBackgroundAndBorder 

Add a colored background and border to the View

```swift
Text("Hello, world!")
     .withBackgroundAndBorder(backgroundColor: .red, borderColor: .blue, borderWidth: 2, cornerRadius: 10)
```

# .withBackgroundAndBorder_LinearGradient

Add a linear gradient border to the View

```swift
Text("Hello, world!")
     .withBackgroundAndBorder_LinearGradient(borderGradient: LinearGradient, borderWidth: 10, backgroundColor: .white, cornerRadius: 10)
```

Use isActive to animate linear gradient between the border and background

```swift
Text("Hello, world!")
     .withBackgroundAndBorder_LinearGradient(isActive: isActive, borderGradient: LinearGradient)
```

# withBackgroundAndBorder_RadialGradient

Add a radial gradient border to the View

```swift
Text("Hello, world!")
     .withBackgroundAndBorder_RadialGradient(borderGradient: RadialGradient, borderWidth: 10, backgroundColor: .white, cornerRadius: 10)
```

Use isActive to animate radial gradient between the border and background

```swift
Text("Hello, world!")
     .withBackgroundAndBorder_RadialGradient(isActive: isActive, borderGradient: RadialGradient)
```

