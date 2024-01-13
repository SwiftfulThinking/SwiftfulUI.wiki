# LazyZStack (aka AnyRecursiveView)

Use LazyZStack to handle an array where you want to render only 1 item at a time. This is similar to adding all items into a ZStack and then adding logic to determine which item to render based on selection. However, this component also handles the view's rendering lifecycle / zindex patterns so that SwiftUI Transitions always work as expect.
 
Example with Bool selection.

```swift
AnyRecursiveView(selection: selectedIndex == 0) { value in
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
AnyRecursiveView(selection: selection, items: questions) { value in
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

TODO: SemiLazyZStack