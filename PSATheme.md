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

To change authorization screens style, you can set dictionary with next keys:

![](https://github.com/protectoriasdk/protectoria_sdk/blob/master/Screenshot%202019-01-09%20at%2012.45.14.png)


Next pictures will help you to understand which key you need

![](https://github.com/protectoriasdk/protectoria_sdk/blob/master/cd2b63ae-4024-406d-8ed8-1dc15a1aae62.png)
![](https://github.com/protectoriasdk/protectoria_sdk/blob/master/f0a5e25c-707e-4288-84f8-0b2ada4d0464.png)
![](https://github.com/protectoriasdk/protectoria_sdk/blob/master/f4e154d2-988b-4789-af9a-e78219ec52d2.png)