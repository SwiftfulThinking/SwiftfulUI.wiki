# CustomToggle

Highly customizable Toggle.

```swift
@State private var isOn: Bool = false
var body: some View {
     CustomToggle(isOn: $isOn)
}
```

Customize with optional parameters.

```swift
CustomToggle(isOn: $isOn, width: 100, pinColor: .gray, backgroundColor: .black, haptic: .selection)
```

Easily animate colors.

```swift
CustomToggle(isOn: $isOn, pinColor: .white, backgroundColor: isOn ? .green : .gray.opacity(0.3))

CustomToggle(isOn: $isOn, pinColor: isOn ? .red : .white, backgroundColor: isOn ? .blue : .gray.opacity(0.3))
```