## 一、Storyboard 自定义转场动画

```
在storyboard中，segue有几种不同的类型，在iphone和ipad的开发中，segue的类型是不同的。
在iphone中，segue有：push，modal，和custom三种不同的类型，这些类型的区别在与新页面出现的方式。
而在ipad中，有push，modal，popover，replace和custom五种不同的类型。
```



### Storyboard 自定义转场动画(Objective-c)




#### 1 自定义DetailStoryboardSegue类继承于UIStoryboardSegue

```
// 这个类用于处理跳转动画

- (instancetype)initWithIdentifier:(NSString *)identifier source:(UIViewController *)source destination:(UIViewController *)destination
{
    self = [super initWithIdentifier:identifier source:source destination:destination];
    if (self)
    {
        
    }
    return self;
}

- (void)perform
{
// 如果使用系统的转场动画则不注释，如果使用自定义转场动画则重写该放法。
//    [super perform];
    
    // 自定义转成动画代码部分
    UIViewController *source = self.sourceViewController;
    UIViewController *destination = self.destinationViewController;
    
    // Create a UIImage with the contents of the destination
    UIGraphicsBeginImageContext(destination.view.bounds.size);
    [destination.view.layer renderInContext:UIGraphicsGetCurrentContext()];
    UIImage *destinationImage = UIGraphicsGetImageFromCurrentImageContext();
    UIGraphicsEndImageContext();
    
    // Add this image as a subview to the tab bar controller
    UIImageView *destinationImageView = [[UIImageView alloc] initWithImage:destinationImage];
    [source.parentViewController.view addSubview:destinationImageView];
    
    // Scale the image down and rotate it 180 degrees (upside down)
    CGAffineTransform scaleTransform = CGAffineTransformMakeScale(0.1, 0.1);
    CGAffineTransform rotateTransform = CGAffineTransformMakeRotation(M_PI);
    destinationImageView.transform = CGAffineTransformConcat(scaleTransform, rotateTransform);
    
    // Move the image outside the visible area
    CGPoint oldCenter = destinationImageView.center;
    CGPoint newCenter = CGPointMake(oldCenter.x - destinationImageView.bounds.size.width, oldCenter.y);
    destinationImageView.center = newCenter;
    
    // Start the animation
    [UIView animateWithDuration:0.5f
                          delay:0
                        options:UIViewAnimationOptionCurveEaseOut
                     animations:^(void) {
                         destinationImageView.transform = CGAffineTransformIdentity;
                         destinationImageView.center = oldCenter;
                     }
                     completion: ^(BOOL done) {
                         // Remove the image as we no longer need it
                         [destinationImageView removeFromSuperview];
                         
                         // Properly present the new screen
                         [source.navigationController pushViewController:destination animated:nil];
                     }];
}
```

#### 2 在Storyboard中设置

![](https://github.com/BranPeng/StoryBoard/blob/master/customTranform.png)

#### 3 代码

[demo](https://github.com/BranPeng/StoryBoard/tree/master/StoryboardCustomTransformAnimation)





### Storyboard 自定义转场动画(Swift)





![](https://github.com/BranPeng/StoryBoard/blob/master/images/transform.png)

**转场选择Custom 创建转场类继承 UIStoryboardSegue**

![](https://github.com/BranPeng/StoryBoard/blob/master/images/transform1.png)

![](https://github.com/BranPeng/StoryBoard/blob/master/images/transform2.jpeg)




## 二、Storyboard Constraint（约束） 动画




### 约束动画(OC)




#### Sense：
以前写iOS的view动画，都在代码上直接实现，如放大缩小、转移、旋转等等。现在使用了`Storyboard`布局后，多是对`IUView`进行`AutoLayout`的约束，然而再在代码中对`UIView`的frame进行改修实现动画显得累赘还可能因为约束被破坏引发不可预知的布局错乱。

那么，我们可以利用AutoLayout的约束对UIView做相应的动画处理，可以满足我下我们app的简单需求。

**1.先看一下需求图**  
 ![](https://github.com/BranPeng/StoryBoard/blob/master/picture/picture1.png?raw=true)  
**2.图上的需求点如下**  
  + 用户头像的颜色条从头像边缘延伸.  
  + 用户的昵称在颜色调延伸之后渐变出现。  

#### Think:
这里特别提一下，Android开发当中有一种相对布局平移动画，如果是相对父控件X或Y轴的负数开始平移到正数，这个移动的View是从父控件的边沿滑出，也就是说负数部分是一直隐藏的，无论这个负数有多小。而iOS的AutoLayout的相对约束尽管为负数，只要是在相对控件图层的排列上方都是不被隐藏的，就算是在相对控件图层的下方也只能被相对控件遮挡一部分大小。

因此，约束动画显得更加必要了。

1. 设置颜色条距离右边的底色背景view的约束。
2. 在`viewDidLoad`方法后执行约束变更。
3. 约束动画完成后再回调的block中实现昵称渐变显示。  

#### Step Process：  

1. 布局页面在Xcode中拉上外边距约束。  
![](https://github.com/BranPeng/StoryBoard/blob/master/picture/picture2.png?raw=true)   
2. 代码中初始化3条颜色条的位置关系。
	
    	-(void)initUI{
 
			self.view.backgroundColor = [[UIColor lightGrayColor] colorWithAlphaComponent:0.8];
    
    		self.prograss1MarginRight.constant = self.prograss1Iv.frame.size.width*2-10;
    		self.prograss2MarginRight.constant = self.prograss2Iv.frame.size.width*2-10;
    		self.prograss3MarginRight.constant = self.prograss3Iv.frame.size.width*2-10;
    
    		self.userName1Lb.alpha = 0;
    		self.userName2Lb.alpha = 0;
    		self.userName3Lb.alpha = 0;
    		self.dayTextLb.layer.cornerRadius = 7;
    		self.dayTextLb.layer.masksToBounds = YES;
    		self.wordTextLb.layer.cornerRadius = 7;
    		self.wordTextLb.layer.masksToBounds = YES;
    	}  
3. 在`viewDidAppear`调用动画，注意要在viewDidLoad之后调用。    

![](https://github.com/BranPeng/StoryBoard/blob/master/picture/picture3.png?raw=true)    

4. 最终实现的效果图如下：  
![](https://github.com/BranPeng/StoryBoard/blob/master/picture/constraintAnimation.gif?raw=true) 

#### [Demo代码地址](https://github.com/BranPeng/StoryBoard/tree/master/ConstraintAnimation) 



### 约束动画(Swift)

首先展示下动画效果

![](https://github.com/BranPeng/StoryBoard/blob/master/images/constraint.gif)

好了，我们开始一步步实现这个动画

首先拖动2个View到ViewController上，设置各自的约束，然后拖一个UISwitch放在界面下方，方便控制动画

红色View的约束如下

![](https://github.com/BranPeng/StoryBoard/blob/master/images/constraint1.png)

蓝色View的约束如下：

![](https://github.com/BranPeng/StoryBoard/blob/master/images/constraint2.png)

现在我们需要红色的View可以扩充到全屏，那么接下来我们需要添加一个约束，就是红色View到父View的右侧约束

![](https://github.com/BranPeng/StoryBoard/blob/master/images/constraint3.png)

再设置下约束的优先级为High

![](https://github.com/BranPeng/StoryBoard/blob/master/images/constraint4.png)

接下来我们需要降低蓝色View的右侧约束的优先级，这样才可以让红色View可以扩充到父View

![](https://github.com/BranPeng/StoryBoard/blob/master/images/constraint5.png)

同样设置优先级成High

![](https://github.com/BranPeng/StoryBoard/blob/master/images/constraint6.png)

然后把这个2个约束都拖到代码里面

```
@IBOutlet weak var redViewToViewConstraint: NSLayoutConstraint!
@IBOutlet weak var blueViewTrailingConstraint: NSLayoutConstraint!
```

接下来设置动画，我们需要将红色View右侧约束变成0，同时需要降低蓝色View右侧约束的优先级

这里有个示意图，大致画了一下，大家随便看看下吧

![](https://github.com/BranPeng/StoryBoard/blob/master/images/constraint7.png)

```
func updateConstraintsForMode(isOn : Bool)
 {
    if (isOn) {
      self.redViewToViewConstraint.constant = 0
      self.blueViewTrailingConstraint.priority = UILayoutPriorityDefaultHigh - 1
    } else {
      self.blueViewTrailingConstraint.priority = UILayoutPriorityDefaultHigh + 1
    }
 }
```

最后将UISwitch的Action拖进代码，加上启用动画代码，就完成啦

```
@IBAction func switchAction(sender: UISwitch) {
    updateConstraintsForMode(sender.on)
    UIView.animateWithDuration(1.0) { () -> Void in
      self.view.layoutIfNeeded()
    }
 }
```