# `wave-under` 方法 <Badge type="warning" text="0.4.0" />

该方法可为文本添加波浪号

#### 示例

```typst
#wave-under[波浪线波浪线]
```

### 参数

#### `color`

`类型: color`

`默认值: black`

> 该参数设置波浪线的颜色

#### `thickness`

`类型: length`

`默认值: .05em`

> 该参数设置波浪线的粗细

#### `amplitude`

`类型: length`

`默认值: .3em`

> 该参数设置波浪线的振幅

#### `wave-width`

`类型: length`

`默认值: .4em`

> 该参数设置波浪线的弯曲程度

#### `offset`

`类型: length`

`默认值: .2em`

> 该参数设置波浪线距离文本的距离

#### `body`

`类型: str | content`

`默认值: 无`

> 该参数为位置参数，要添加波浪号的文本
