# pxt-oled (micro:bit)

SSD1306 / SH1106 128x64 I2C OLED 驱动，纯 I2C 实现，不依赖其他扩展。

## 接线

| OLED | micro:bit V2 |
|------|--------------|
| VCC  | 3V           |
| GND  | GND          |
| SCL  | 19           |
| SDA  | 20           |

## 用法

```blocks
OLED.init(60)
OLED.showString("Hello", 0)
OLED.showNumber(123, 2)
OLED.plot(10, 10)
OLED.refresh()
```

地址参数 60 即 0x3C，61 即 0x3D。屏幕没反应时换成 61 再试。

## API

- `init(address)` 初始化
- `clear()` 清屏
- `drawString(text, line)` 写文字到显存，不刷新
- `showString(text, line)` 写文字并刷新
- `showNumber(n, line)` 显示数字并刷新
- `refresh()` 把显存推到屏幕
- `plot(x, y)` / `unplot(x, y)` 点像素

屏幕按 8 行分页，`line` 取 0~7，每行最多 21 个字符。

## License

MIT
