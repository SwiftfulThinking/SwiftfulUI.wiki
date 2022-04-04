# .withFont

Use .withFont to easily add font-related modifiers to any View.

```swift
Text("Hello, world.")
     .withFont(font: .headline, color: .red, lineLimit: 1, minimumScaleFactor: 1)
```

Optionally customize the lineLimit and minimumScaleFactor.

```swift
Text("Hello, world.")
     .withFont(font: .headline, color: .red, lineLimit: 3, minimumScaleFactor: 0.7)
```

# .withFontAnimatable

Use the animatable method if the font color should animate. The color will animate using colorMultiply, since foregroundColor is not animatable by default.

```swift
Text("Hello, world.")
     .withFontAnimateable(font: .headline, color: isActive ? Color.red : .blue)
```