# .redacted(if:)

Redact any View based on a Boolean

`````swift
Text(text)
     .redacted(if: text.isEmpty, style: .placeholder)
`````

* Use `.placeholder` for Apple's default redacted state
* Use `.appear` to hide the view while redacted
* Use `.opacity` to animate the view's opacity from 0 to 1 when changing Boolean's value

`````swift
public enum RedactedStyle {
    case placeholder
    case opacity
    case appear
    case none
}
`````