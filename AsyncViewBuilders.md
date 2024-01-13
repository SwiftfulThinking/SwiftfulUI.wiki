# AsyncViewBuilder

Load any View from an asynchronous method and easily manage loading states.

```swift
AsyncViewBuilder {
     try await fetchImage()
} content: { phase in
     switch phase {
     case .loading:
          ProgressView()
     case .success(let image):
          Image(uiImage: image)
     case .failure:
          Text("Error")
     }
}
```

Optionally specify the Task's priority and redacted style. Only the loading phase will be redacted.

```swift
AsyncViewBuilder(priority: .medium, redactedStyle: .placeholder) {
     try await fetchImage()
} content: { phase in
     switch phase {
     case .loading:
          Image(uiImage: UIImage(systemName: "heart.fill")!)
               .resizable()
               .scaledToFit()
               .frame(width: 200, height: 200)
     case .success(let image):
           Image(uiImage: image)
               .resizable()
               .scaledToFit()
               .frame(width: 200, height: 200)
     case .failure(let error):
            Text(error.localizedDescription)
     }
}
```

Set redactedOnFailure to true to keep the View redacted on .failure.

```swift
AsyncViewBuilder(redactedStyle: .placeholder, redactedOnFailure: true) {
     try await fetchImage()
} content: { phase in
     switch phase {
     case .loading, .failure:
          Image(uiImage: UIImage(systemName: "heart.fill")!)
               .resizable()
               .scaledToFit()
               .frame(width: 200, height: 200)
     case .success(let image):
           Image(uiImage: image)
               .resizable()
               .scaledToFit()
               .frame(width: 200, height: 200)
     }
}
```

# AsyncLetViewBuilder

Use the async let version when loading from two asynchronous methods concurrently.

```swift
AsyncLetViewBuilder(redactedStyle: .opacity) {
     try await fetchImage()
} fetchB: {
     try await fetchText()
} content: { phase in
     switch phase {
     case .loading:
          ProgressView()
     case .success(valueA: let image, valueB: let text):
          HStack {
               Image(uiImage: image)
               Text(text)
          }
     case .failure:
          Text("Error")
     }
}
```

# AsyncButton

SwiftUI Button with async closure to handle isPerformingAction state.

```swift
AsyncButton {
     try? await Task.sleep(nanoseconds: 2_000_000_000)
} label: { isPerformingAction in
     ZStack {
          if isPerformingAction {
                ProgressView()
          }
            
          Text("Hello, world!")
               .opacity(isLoading ? 0 : 1)
     }
}
```