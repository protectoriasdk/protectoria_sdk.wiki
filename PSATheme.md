# PSATheme
PSATheme is a class that describes style of authorization screens.

```objective-c
@interface PSATheme : NSObject <NSCoding>

@property (strong, readonly, nullable) UIImage *logo;
@property (copy, readonly, nullable) NSString *title;

- (instancetype)initWithTitle:(nullable NSString *)title;

- (void)setResponseDictionary:(nullable NSDictionary<NSString *, id> *)responseDictionary;

- (UIColor *)getColorForKey:(nullable NSString *)key;

@end
```

You can set dictionary with next keys:

![](protectoria_sdk/Screenshot 2019-01-09 at 12.45.14.png)

