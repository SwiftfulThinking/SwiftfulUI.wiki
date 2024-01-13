# LazyZStack (aka AnyRecursiveView)

Use LazyZStack to handle an set of Views where you want to render only one View at a time. This is similar to adding all items into a ZStack and then adding logic to determine which item to render based on selection. However, this component also handles the View's rendering lifecycle and ZIndex patterns so that SwiftUI Transitions always work as expected. LazyZStack supports Bool, Int, or Identifiable selection.

Example with Bool selection.

```swift
LazyZStack(selection: showSecondView) { value in
     if value {
          Rectangle()
               .fill(Color.red)
               .transition(AnyTransition.slide)
     } else {
          Rectangle()
               .fill(Color.green)
               .transition(AnyTransition.slide)
     }
}
```

Example with Identifiable selection.

```swift
LazyZStack(selection: selection, items: questions) { value in
     Rectangle()
          .fill(
               value.text == "one" ? Color.red :
               value.text == "two" ? Color.blue :
               value.text == "three" ? Color.orange :
               value.text == "four" ? Color.green :
               Color.yellow
          )
          .transition(AnyTransition.scale)
}
```

## TODO:
- SemiLazyZStack