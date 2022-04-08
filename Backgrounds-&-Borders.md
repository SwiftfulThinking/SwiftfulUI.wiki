# .withBackground

Add a color background to a View

```swift
Text("Hello, world!")
     .withBackground(color: isActive ? .red : .blue, cornerRadius: 10)
```

# .withBorder 

Add a color border to a View

```swift
Text("Hello, world!")
     .withBorder(color: .red, width: 2, cornerRadius: 10)
```

# .withBackgroundAndBorder 

Add a color background and border to a View

```swift
Text("Hello, world!")
     .withBackgroundAndBorder(backgroundColor: .red, borderColor: .blue, borderWidth: 2, cornerRadius: 10)
```

# .withGradientBackground

Add a linear gradient background to a View

```swift
Text("Hello, world!")
     . withGradientBackground(gradient: LinearGradient)
```

# .withGradientBackgroundAnimatable 

Add a between linear gradient backgrounds on a View

```swift
Text("Hello, world!")
     . withGradientBackgroundAnimatable(isActive: Bool, activeGradient: LinearGradient, defaultGradient: LinearGradient)
```

# .withGradientBorder

Add a linear gradient border to a View

```swift
Text("Hello, world!")
     . withGradientBorder(borderGradient: LinearGradient, borderWidth: 10, backgroundColor: .white, cornerRadius: 10)
```