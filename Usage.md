This page will describe how to use RMActionController in your project.

## Basic

RMActionController does not come with any content view (the one in the middle between all those buttons) for presentation. This means presenting an RMActionController only presents a set of buttons. For this task UIAlertController might be a better option.

The strength of RMActionController is that it can present any UIView as content view in an UIActionSheet/UIAlertController like fashion. To add a content view to RMActionController it is usually subclassed. This project contains two subclasses ([RMCustomViewActionController](https://github.com/CooperRS/RMActionController/blob/master/RMActionController-Demo/RMCustomViewActionController.m) and [RMMapActionController](https://github.com/CooperRS/RMActionController/blob/master/RMActionController-Demo/RMMapActionController.m)) which give two examples for a subclass of RMActionController. In addition, you might want to take a look at the following projects for more examples on how to use RMActionController:

* [RMDateSelectionViewController](https://github.com/CooperRS/RMDateSelectionViewController): Presents a UIDatePicker in an UIActionSheet/UIAlertController like manner.
* [RMPickerViewController](https://github.com/CooperRS/RMPickerViewController): Presents a UIPickerView in an UIActionSheet/UIAlertController like manner.

## Subclassing

The remainder of this wiki page will explain how to create a subclass of RMActionController.

### Creating your subclass

First create your own subclass of RMActionController. I assume you know how to do that. When creating your subclass you can specify a generic type. This type should be set to the class of the content view you are about to show. For example, if you are planning to present an MKMapView, the generic should be set to MKMapView.

#### Objective-C
```objc
@interface RMMapActionController : RMActionController<MKMapView *>
@end
```

#### Swift
```swift
class MapActionController: RMActionController<MKMapView> {
}
```

### Implementing your subclass

When subclassing RMActionController you only have to overwrite one method. This method is called `actionControllerWithStyle:title:message:selectAction:andCancelAction:`. For example, if you want to present an MKMapView your implementation may look like follows:

```objc
- (instancetype)initWithStyle:(RMActionControllerStyle)aStyle title:(NSString *)aTitle message:(NSString *)aMessage selectAction:(RMAction *)selectAction andCancelAction:(RMAction *)cancelAction {
    self = [super initWithStyle:aStyle title:aTitle message:aMessage selectAction:selectAction andCancelAction:cancelAction];
    if(self) {
        self.contentView = [[MKMapView alloc] initWithFrame:CGRectZero];
        self.contentView.translatesAutoresizingMaskIntoConstraints = NO;
        
        NSDictionary *bindings = @{@"mapView": self.contentView};
        [self.contentView addConstraints:[NSLayoutConstraint constraintsWithVisualFormat:@"[mapView(>=300)]" options:0 metrics:nil views:bindings]];
        [self.contentView addConstraints:[NSLayoutConstraint constraintsWithVisualFormat:@"V:[mapView(200)]" options:0 metrics:nil views:bindings]];
    }
    return self;
}
```

```swift
required override init?(style aStyle: RMActionControllerStyle, title aTitle: String?, message aMessage: String?, select selectAction: RMAction<MKMapView>?, andCancel cancelAction: RMAction<MKMapView>?) {
        super.init(style: aStyle, title: aTitle, message: aMessage, select: selectAction, andCancel: cancelAction);
        
        self.contentView = MKMapView(frame: .zero)
        self.contentView.translatesAutoresizingMaskIntoConstraints = false
        
        let bindings = ["contentView": self.contentView];
        self.contentView.addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "[contentView(>=300)]", options: NSLayoutFormatOptions(rawValue: 0), metrics: nil, views: bindings))
        self.contentView.addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "V:[contentView(200)]", options: NSLayoutFormatOptions(rawValue: 0), metrics: nil, views: bindings))
    }
```