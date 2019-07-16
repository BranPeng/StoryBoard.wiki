
Xcode6之后苹果就一直极力倡导使用`storyboard`，特别随着Xcode6 的`Size Class`和`IBDesignable`、`IBInspectable`；Xcode7 的`Storyboard Reference`推出之后，越来越多的开发者开始使用`Storyboard`。作为一个`Storyboard`的重度使用者，在这里对使用`Storyboard`的一些特性和技巧做一些整理。


## Storyboard Reference

作为`xib`和`storyboard`的重度使用者（特别是Xcode6以后），以前`storyboard`一直被大家吐槽，特别是多人开发`Merge`的时候，一大堆`warning`、`error`扑面而来，弄得头都大。而Xcode7之后出现的`Storyboard Reference`，让我为之一喜。

**Storyboard Reference**的目的是把一个个模块分离，既避免了`Main.storyboard`的庞大不可把控，又模块化UI让分工变得简单，而且可以快速准确地找到分工的各部分。

使用`Storyboard Reference`,最后你看到你的storyboard应该是这样的：

![](https://github.com/BranPeng/StoryBoard/blob/master/images/reference.png)

这样是不是简洁明了，可控性好很多，不用再为多人开发整合而烦恼了~ ~

### 操作：

只需在`Main.storyboard`中选中要分离的`UIViewController`，然后点击菜单：**Editor->Refactor to Storyboard** 创建一个新的分离出来的`storyboard`就好了。

## Size Class

Xcode6之后出现的`Size Class`,下面显示了iOS设备及其对应的Size Class:

![](https://github.com/BranPeng/StoryBoard/blob/master/images/reference1.png)

更直观的iOS设备对应的Size Class：

![](https://github.com/BranPeng/StoryBoard/blob/master/images/reference2.jpeg)

至于size class在各设备上的相对应的使用就不赘述了，接下来介绍`size class`在`Attributes Inspector`上的使用：

`Attributes Inspector`中左边带`+`的都可以使用`size class`.

### IBDesignable&IBInspectable

`IBDesignable`&`IBInspectable`的介绍在[nshipster](https://nshipster.cn/ibinspectable-ibdesignable/)中.

**IBInspectable**

`IBInspectable` 属性提供了访问旧功能的新方式：用户自定义的运行时属性。从目前的身份检查器（identity inspector）中访问，这些属性在 Interface Builder 被整合到 Xcode 之前就可用了。他们提供了一个强有力的机制来配置一个 NIB，XIB，或者 storyboard 实例中的任何键值编码（key-value coded）属性：

![](https://github.com/BranPeng/StoryBoard/blob/master/images/reference8.png)

虽然功能强大，运行时属性可能会使工作很繁琐。一个属性的关键字路径，类型和属性值需要在每个实例设置，没有任何自动完成或输入提示，这就需要前往文档或自定义子类的源代码仔细检查设置。 `IBInspectable` 属性彻底的解决了这个问题：在 Xcode 6，你现在可以指定任何属性作为可检查项并为你的自定义类建立了一个用户界面。

例如，在一个 `UIView` 子类里，这些属性用它们的值来更新背景层：
```
@IBInspectable var cornerRadius: CGFloat = 0 {
   didSet {
       layer.cornerRadius = cornerRadius
       layer.masksToBounds = cornerRadius > 0
   }
}
@IBInspectable var borderWidth: CGFloat = 0 {
   didSet {
       layer.borderWidth = borderWidth
   }
}
@IBInspectable var borderColor: UIColor? {
   didSet {
       layer.borderColor = borderColor?.CGColor
   }
}
```

标有 `@IBInspectable`（或是 Objective-C 中的 `IBInspectable`），他们就可以很容易在 Interface Builder 的观察面板（inspector panel）里编辑。需要注意的是 Xcode 在这里做了更多的事，属性名称是从 camel- 转换为 title- 模式 并且相关的名称组合在一起：

比如，在Storyboard中给按钮加圆角、边框什么的，User Defined Runtime Attributes可能是这个样子的：

![](https://github.com/BranPeng/StoryBoard/blob/master/images/reference9.png)

因为可检查属性仅仅是用户定义的运行时属性顶部的接口，所以支持相同的类型列表：布尔，字符串和数字（即，`NSNumber` 或任何数值类型），以及 `CGPoint`、`CGSize`、`CGRect`、`UIColor` 和 `NSRange`，额外增加了 `UIImage`。

  那些已经熟悉运行时属性的人将注意到在上面的例子中有一些问题。`UIColor` 是里面唯一支持色彩的类型，而不是原生支持视图 `CALayer` 的 `CGColor`。`borderColor` 会计算 `UIColor` 属性（通过运行时属性设置）并映射到该层需要的 `CGColor`。

**让现有的类型可观察**

内置的 Cocoa 类型如果在 Interface Builder 中的属性检查器中没有列出也可以通过扩展来使属性可视。如果你喜欢圆角，你一定会喜欢这个 `UIView` 扩展：
```
extension UIView {
    @IBInspectable var cornerRadius: CGFloat {
        get {
            return layer.cornerRadius
        }
        set {
            layer.cornerRadius = newValue
            layer.masksToBounds = newValue > 0
        }
    }
}
```

变！你创建的任何 `UIView` 都将有一个可配置的边界半径。

**IBDesignable**

如果这还不够，`IBDesignable` 自定义视图也在 Xcode 6 中亮相了。当应用到 `UIView` 或 `NSView` 子类中的时候，`@ IBDesignable` 让 Interface Builder 知道它应该在画布上直接渲染视图。你会看到你的自定义视图在每次更改后不必编译并运行你的应用程序就会显示。

标记一个自定义视图为 `IBDesignable`，只需在类名前加上 `@IBDesignable` 的前缀（或是 Objective-C 里的 `IB_DESIGNABLE` 宏）。你的初始化、布置和绘制方法将被用来在画布上渲染你的自定义视图：
```
@IBDesignable
class MyCustomView: UIView {
    ...
}
```

![](https://github.com/BranPeng/StoryBoard/blob/master/images/reference10.png)

从这个功能上节约的时间是不能被低估的。加上 `IBInspectable` 属性，一个设计师或开发人员可以轻松地调整自定义控件的呈现，以得到她想要的确切的结果。任何改变，无论是从代码或属性检查器中，都将立即呈现在画布上。

此外，任何问题都是可避开编译和运行整个程序来调试的。调试的方法很简单，只需在你的代码中设置一个断点，在 Interface Builder 中选择视图，并选择 **Editor ➔ Debug Selected Views**。

由于在 Interface Builder 中呈现自定义视图不会有应用程序的完整上下文，你可能需要生成模拟数据以便显示，例如一个默认用户头像图片或仿制的天气数据。有两种方法可以为这个特殊的上下文添加代码：

  * `prepareForInterfaceBuilder()`：此方法与你代码的其余部分一起编译，但只有当视图正在准备在 Interface Builder 显示时执行。
  * `TARGET_INTERFACE_BUILDER`：`#if TARGET_INTERFACE_BUILDER` 预处理宏在 Objective-C 或 Swift 下都是工作的，它会视情况 
  编译正确代码：
  ```
    #if !TARGET_INTERFACE_BUILDER
  ```

```
// this code will run in the app itself
#else // this code will execute only in IB #endif
```


## IBCalculatorConstructorSet

把自定义 `IBDesignable` 视图和视图里的 `IBInspectable` 属性结合在一起，你能干点啥？作为一个例子，让我们更新老式经典 [Apple folklore](http://www.folklore.org/StoryView.py?story=Calculator_Construction_Set.txt)：在“Steve Jobs Roll Your Own Calculator Construction Set”，Xcode 6 的风格：

现在你差不多已经眼见为实了，那让我们来看看更多的图片吧。*你*用这些强大的新工具创造了什么？把你的 `IBInspectable` 或 `IBDesignable` 创作加上话题 `＃IBInspectable` [po 成一张图片](https://twitter.com/share?hashtags=IBInspectable)，我们都可以看看还可以学到些什么。

比如，在Storyboard中给按钮加圆角、边框什么的，`User Defined Runtime Attributes`可能是这个样子的：

![](https://github.com/BranPeng/StoryBoard/blob/master/images/reference3.png)

上图是用户自定义的运行时属性的使用，而`IBInspectable`属性提供了一种新的方式。

创建一个自定义的`UIButton`:

**.h文件**

```
#import <UIKit/UIKit.h>

IB_DESIGNABLE
@interface MyDrawButton : UIButton

@property (nonatomic) IBInspectable UIColor *fillColor;           //填充颜色
@property (nonatomic) IBInspectable NSInteger lineWidth;          //线的宽度
@property (nonatomic) IBInspectable NSInteger cornerRadius;       //圆角弧度
@property (nonatomic) IBInspectable NSInteger borderWidth;        //边框宽度

@end
```

**.m文件**

```
#import "MyDrawButton.h"
#import <pop/POP.h>

@implementation MyDrawButton

- (void)drawRect:(CGRect)rect {
    CGContextRef context=UIGraphicsGetCurrentContext();
    CGRect myFrame=self.bounds;
    CGContextSetLineWidth(context, _lineWidth);
    CGRectInset(myFrame, 5, 5);
    [_fillColor set];
    UIRectFrame(myFrame);
    
    self.layer.cornerRadius=_cornerRadius;
    self.layer.borderWidth=_borderWidth;
    self.layer.borderColor=_fillColor.CGColor;
    
    [self addTarget:self action:@selector(scaleToSmall)
   forControlEvents:UIControlEventTouchDown | UIControlEventTouchDragEnter];
    [self addTarget:self action:@selector(scaleAnimation)
   forControlEvents:UIControlEventTouchUpInside];
    [self addTarget:self action:@selector(scaleToDefault)
   forControlEvents:UIControlEventTouchDragExit];
    
}
- (void)scaleToSmall
{
    POPBasicAnimation *scaleAnimation = [POPBasicAnimation animationWithPropertyNamed:kPOPLayerScaleXY];
    scaleAnimation.toValue = [NSValue valueWithCGSize:CGSizeMake(0.95f, 0.95f)];
    [self.layer pop_addAnimation:scaleAnimation forKey:@"layerScaleSmallAnimation"];
}
- (void)scaleAnimation
{
    POPSpringAnimation *scaleAnimation = [POPSpringAnimation animationWithPropertyNamed:kPOPLayerScaleXY];
    scaleAnimation.velocity = [NSValue valueWithCGSize:CGSizeMake(2.f, 2.f)];
    scaleAnimation.toValue = [NSValue valueWithCGSize:CGSizeMake(1.f, 1.f)];
    scaleAnimation.springBounciness = 25.0f;
    [self.layer pop_addAnimation:scaleAnimation forKey:@"layerScaleSpringAnimation"];
    
}
- (void)scaleToDefault
{
    POPBasicAnimation *scaleAnimation = [POPBasicAnimation animationWithPropertyNamed:kPOPLayerScaleXY];
    scaleAnimation.toValue = [NSValue valueWithCGSize:CGSizeMake(1.f, 1.f)];
    [self.layer pop_addAnimation:scaleAnimation forKey:@"layerScaleDefaultAnimation"];
}
@end
```

storyboard中的`UIButton`只需继承自它，然后就可以在`Attributes Inspector`中看到这些属性：

![](https://github.com/BranPeng/StoryBoard/blob/master/images/reference4.png)

给相应的属性设值就有效果了。而上面给自定义按钮添加了点击动画，只要继承自这个自定义按钮都会有`点击动画`，其效果是这样的：

![](https://github.com/BranPeng/StoryBoard/blob/master/images/reference5.gif)

### User Defined Runtime Attributes

上面图中最后两个是自定义关联的运行时属性，

比如`layer.colorFromUIColor`,只需新建一个`CALayer`的`Category`：

**.h文件**

```
@interface CALayer (Addition)

@property(nonatomic,strong) UIColor *colorFromUIColor;

-(void)setColorFromUIColor:(UIColor *)color;

@end
```

**.m文件**

```
#import "CALayer+Addition.h"
#import <objc/runtime.h>

@implementation CALayer (Addition)
@dynamic colorFromUIColor;

-(UIColor *)colorFromUIColor
{
    return objc_getAssociatedObject(self, @selector(colorFromUIColor));
}
-(void)setColorFromUIColor:(UIColor *)color
{
    objc_setAssociatedObject(self, @selector(colorFromUIColor), color, OBJC_ASSOCIATION_RETAIN_NONATOMIC);
    [self setColorFromUI:self.colorFromUIColor];
}
-(void)setColorFromUI:(UIColor *)color
{
    self.borderColor=color.CGColor;
}
@end
```

这样设置就ok了，然后在`User Defined Runtime Attributes`中就可以设置`colorFromUIColor`这个属性了。

而自定义runtime属性`bindingAnimationType`来自[FastAnimationWithPOP](https://github.com/WilliamZang/FastAnimationWithPOP),配置相关属性运行可以直接得到如下效果：

![](https://github.com/BranPeng/StoryBoard/blob/master/images/reference6.gif)

**配置：**

导入pop、FastAnimationWithPOP:

```
pod 'pop', '~> 1.0.9'
pod 'FastAnimationWithPOP', '~> 0.0.2'
```

然后在`Identity Inspector`中配置控件的`用户自定义运行时属性`：

![](https://github.com/BranPeng/StoryBoard/blob/master/images/reference7.jpeg)

控制好`animationType`和`delay`就得到了上面的效果，自己不需要写一句代码！有没有很nice! 反正我最开始用的时候兴奋极了 ~ ~

### UIStackView

iOS9之后出来的`UIStackView`比较特别，对于自动布局这块非常方便，它可以快速地在垂直或水平排布多个subview，最有用的就是它会自动为每个subview创建和添加Auto Layout constraints。当然你可以控制subview的大小和位置。可以通过选项配置subview的大小、排布以及彼此间的间距。具体细节见[iOS 9: UIStackView入门](http://www.cocoachina.com/articles/12233)

至于兼容iOS9之前版本，推荐使用[FDStackView](https://github.com/forkingdog/FDStackView)，兼容UIStackView iOS9之前版本，同样的，也可以使用`storyboard`，非常好！
[FDStackView Part1](http://blog.wtlucky.com/blog/2015/10/09/fdstackview-downward-compatible-uistackview-part-1/)、[FDStackView Part2](http://blog.wtlucky.com/blog/2016/01/19/fdstackview-downward-compatible-uistackview-part-2/)、[FDStackView Part3](http://blog.wtlucky.com/blog/2016/02/04/fdstackview-downward-compatible-uistackview-part-3/)这三篇文章是作者分析`FDStackView`的设计实现过程，有兴趣可以看一下。

