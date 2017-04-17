Requirements
iOS 8.0+ / Mac OS X 10.11+ / tvOS 9.0+
Xcode 8.0+
Swift 3.0+


## 使用
SnapKit is designed to be extremely easy to use. Let's say we want to layout a box that is constrained to it's superview's edges with 20pts of padding.
SnapKit非常易用。例如：布局一个box，与父试图内边距为20pts空间。
```swift
let box = UIView()
superview.addSubview(box)

box.snp.makeConstraints { (make) -> Void in
    make.top.equalTo(superview).offset(20)
    make.left.equalTo(superview).offset(20)
    make.bottom.equalTo(superview).offset(-20)
    make.right.equalTo(superview).offset(-20)
}
```
可以用更简约的方式:
```shell
let box = UIView()
superview.addSubview(box)

box.snp.makeConstraints { (make) -> Void in
    make.edges.equalTo(superview).inset(UIEdgeInsetsMake(20, 20, 20, 20))
}
```
简化代码增加约束的可读性，也完成了几个关键步骤：
* 确定最佳的普通视图安装限制。
* 持有已安装的约束栈，这样在后续中就可以轻易的移除这些约束。
* 保证了在相应的视图操作中自定调用：`setTranslatesAutoresizingMaskIntoConstraints(false)`

## equal几种类型
* `.equalTo` 等价于 `NSLayoutRelation.Equal`

* `.lessThanOrEqualTo` 等价于 `NSLayoutRelation.LessThanOrEqual`

* `.greaterThanOrEqualTo` 等价于 `NSLayoutRelation.GreaterThanOrEqual`

### 等式约束参数
这三个等式约束接受一个,以下任何一个参数:
### 视图属性
```swift
make.centerX.lessThanOrEqualTo(view2.snp.left)
```
与原属性的对应关系
|ViewAttribute|NSLayoutAttribute|
|:-------|:-------|
|view.snp.left	|NSLayoutAttribute.left|
|view.snp.right	|NSLayoutAttribute.right|
|view.snp.top	|NSLayoutAttribute.top|
|view.snp.bottom	|NSLayoutAttribute.bottom|
|view.snp.leading	|NSLayoutAttribute.leading|
|view.snp.trailing	|NSLayoutAttribute.trailing|
|view.snp.width	|NSLayoutAttribute.width|
|view.snp.height	|NSLayoutAttribute.height|
|view.snp.centerX	|NSLayoutAttribute.centerX|
|view.snp.centerY	|NSLayoutAttribute.centerY|
|view.snp.lastBaseline	|NSLayoutAttribute.lastBaseline|
###  UIView/NSView
`view.left`是大于或等于`label.left`:
```swift
// these two constraints are exactly the same
make.left.greaterThanOrEqualTo(label)
make.left.greaterThanOrEqualTo(label.snp.left)
```
### Strict Checks
Auto Layout允许将宽度和高度设置为常量值。如果要将视图设置为最小和最大宽度，等价于如下方式：
```swift
// width >= 200 && width <= 400
make.width.greaterThanOrEqualTo(200)
make.width.lessThanOrEqualTo(400)
```
然而Auto Layout不允许把如left、right、centerY等属性，设置为常量。则，SnapKit可以通过设置相对于父试图的约束来实现，即：
```swift
// creates view.left <= view.superview.left + 10
make.left.lessThanOrEqualTo(10)
```
也可以用其他的元素和结构来建立你的约束，像这样：
```swift
make.top.equalTo(42)
make.height.equalTo(20)
make.size.equalTo(CGSize(width: 50, height: 100))
make.edges.equalTo(UIEdgeInsets(top: 10, left: 0, bottom: 10, right: 0))
make.left.equalTo(view).offset(UIEdgeInsets(top: 10, left: 0, bottom: 10, right: 0))
```
## 优先级
`.priority`属性允许指定一个确切的优先级。  
优先级是可以在约束链的结尾处被添加：
```swift
make.top.equalTo(label.snp.top).priority(600)
```
## 组合
SnapKit提供了一次同时创建多个约束的便利方法：

### edges
```swift
// make top, left, bottom, right equal view2
make.edges.equalTo(view2);

// make top = superview.top + 5, left = superview.left + 10,
//      bottom = superview.bottom - 15, right = superview.right - 20
make.edges.equalTo(superview).inset(UIEdgeInsets(top: 5, left: 10, bottom: 15, right: 20))
```
### size
```swift
// make width and height greater than or equal to titleLabel
make.size.greaterThanOrEqualTo(titleLabel)

// make width = superview.width + 100, height = superview.height + 100
make.size.equalTo(superview).offset(100)
```
### center
```swift
// make centerX and centerY = button1
make.center.equalTo(button1)

// make centerX = superview.centerX + 5, centerY = superview.centerY + 5
make.center.equalTo(superview).offset(5)
```
You can chain view attributes for increased readability:

// All edges but the top should equal those of the superview
make.left.right.bottom.equalTo(superview)
make.top.equalTo(otherView)
Hold on for dear life
Sometimes you need modify existing constraints in order to animate or remove/replace constraints. In SnapKit there are a few different approaches to updating constraints.

1. References

You can hold on to a reference of a particular constraint by assigning the result of a constraint make expression to a local variable or a class property. You could also reference multiple constraints by storing them away in an array.

var topConstraint: Constraint? = nil

...

// when making constraints
view1.snp.makeConstraints { (make) -> Void in
  self.topConstraint = make.top.equalTo(superview).offset(padding.top).constraint
  make.left.equalTo(superview).offset(padding.left)
}

...
// then later you can call
self.topConstraint.uninstall()

// or if you want to update the constraint
self.topConstraint.updateOffset(5)
2. snp.updateConstraints
Alternative if you are only updating the constant value of the constraint you can use the method snp.updateConstraints instead of snp.makeConstraints

// this is Apple's recommended place for adding/updating constraints
// this method can get called multiple times in response to setNeedsUpdateConstraints
// which can be called by UIKit internally or in your code if you need to trigger an update to your constraints
override func updateConstraints() {
    self.growingButton.snp.updateConstraints { (make) -> Void in
        make.center.equalTo(self);
        make.width.equalTo(self.buttonSize.width).priority(250)
        make.height.equalTo(self.buttonSize.height).priority(250)
        make.width.lessThanOrEqualTo(self)
        make.height.lessThanOrEqualTo(self)
    }

   // according to Apple super should be called at end of method
     super.updateConstraints()
}
3. snp.remakeConstraints
snp.remakeConstraints is similar to snp.makeConstraints, but will first remove all existing constraints installed by SnapKit.

func changeButtonPosition() {
  self.button.snp.remakeConstraints { (make) -> Void in 
    make.size.equalTo(self.buttonSize)

    if topLeft {
      make.top.left.equalTo(10)
    } else {
      make.bottom.equalTo(self.view).offset(-10)
      make.right.equalTo(self.view).offset(-10)
    }
  }
}