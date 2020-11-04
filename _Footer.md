
## DeepWall 2.0 Migration Guide

- Removed `DeepWallNotifierHub`
- Added new event handling method for easier usage

#### Event Handling

```diff
Old Method:
- DeepWallNotifierHub.observe(.landingPurchasingProduct) { model in 
- }
```

```diff
New Method:
+ DeepWall.shared.observeEvents(for: self)
```

First implement  `DeepWallNotifierDelegate`  protocol to your class. Then you could use  `observeEvents`  method for observing events.

```swift
DeepWall.shared.observeEvents(for: self)
```

For removing observer, you could use  `removeObserver`  method.

```swift
DeepWall.shared.removeObserver(for: self)
```

For all event details, you could inspect `DeepWallNotifierDelegate` protocol or DeepWall documentation.

####  Requesting Paywall
```diff
Old Method:
- DeepWall.shared.requestLanding(action: "{ACTION_KEY}", in: self)
```
```diff
New Method:
+ DeepWall.shared.requestPaywall(action: "{ACTION_KEY}", in: self)
```

####  Closing Paywall
```diff
Old Method:
- DeepWall.shared.closeLanding()
```
```diff
New Method:
+ DeepWall.shared.closePaywall()
```