# microbit-oled12864

micro:bit V2 驱动 SSD1306 / SH1106 128×64 I2C OLED 显示屏。
纯 I2C 实现，不依赖其他扩展，刷新一屏只需 8 次 I2C 传输。

---

## 一、接线

| OLED 模块 | micro:bit V2 |
|-----------|--------------|
| GND       | GND          |
| VCC       | **3V**       |
| SCL       | **19**       |
| SDA       | **20**       |

板子底边一排孔，最右边两个是 `3V` 和 `GND`，往左依次是 `20`、`19`，孔下面印着小数字，照着对。
**不要插到 0 / 1 / 2 上**，那三个是模拟和触摸脚，插上去屏幕一定全黑。

---

## 二、安装

在 MakeCode 里点「**扩展**」，搜索框直接粘贴仓库地址：

```
https://github.com/qyr0721/microbit-oled12864
```

按回车，出现 `microbit-oled12864` 卡片，点它即可。装好后卡片上会显示 **Installed**，左侧积木区多出一个 **OLED** 分类。

![安装示意图](install.png)

> 也可以打开这个链接自动安装：
> `https://makecode.microbit.org/#extension:gh:qyr0721/microbit-oled12864`

---

## 三、积木用法

装好扩展后，左侧 **OLED** 分类里有这些积木：

| 积木 | 作用 |
|---|---|
| `初始化 OLED 地址 [60]` | 初始化，程序开头调一次 |
| `清屏` | 清空画面 |
| `刷新屏幕` | 把显存推到屏幕 |
| `在第 [0] 行显示 ["Hello"]` | 第 0~7 行，每行最多 21 个字符 |
| `在第 [2] 行显示数字 [123]` | 显示数字 |
| `写入文字 ["Hi"] 到第 [0] 行` | 只写显存，不刷新 |
| `点亮像素 x [10] y [10]` | 画一个点 |
| `熄灭像素 x [10] y [10]` | 擦一个点 |

**最小可用组合**：`初始化地址 60` → `第 0 行显示 "Hello"`。地址不亮就改成 `61`。

画图时先 `清屏`，再一串 `点亮像素`，最后 `刷新屏幕` 一次性推上去。

---

## 四、代码用法

### JavaScript

```ts
OLED.init(60)
OLED.clear()
OLED.showString("Hello micro:bit", 0)
OLED.showString("OLED 128x64 OK", 2)
OLED.showNumber(2026, 4)
OLED.plot(10, 60)
OLED.refresh()
```

### Python

```python
OLED.init(60)
OLED.clear()
OLED.show_string("Hello micro:bit", 0)
OLED.show_string("OLED OK", 2)
OLED.show_number(2026, 4)
```

### 示例：实时显示温度

```ts
OLED.init(60)
basic.forever(function () {
    OLED.clear()
    OLED.showString("Temperature:", 0)
    OLED.showNumber(input.temperature(), 2)
    OLED.showString("C", 4)
    basic.pause(1000)
})
```

### 示例：画一条移动的横线（动画）

```ts
OLED.init(60)
let x = 0
basic.forever(function () {
    OLED.clear()
    for (let i = 0; i < 12; i++) {
        OLED.plot(x + i, 32)
    }
    OLED.refresh()
    x = (x + 1) % 116
    basic.pause(80)
})
```

---

## 五、API

| 函数 | 说明 |
|---|---|
| `init(address)` | 初始化。`60` = 0x3C，`61` = 0x3D |
| `clear()` | 清屏并刷新 |
| `refresh()` | 把显存推送到屏幕 |
| `drawString(text, line)` | 写文字到显存，不刷新 |
| `showString(text, line)` | 写文字并立即刷新 |
| `showNumber(n, line)` | 显示数字并立即刷新 |
| `plot(x, y)` | 点亮像素（只写显存） |
| `unplot(x, y)` | 熄灭像素（只写显存） |

- `line` 取 `0~7`，屏幕按 8 行分页
- `x` 取 `0~127`，`y` 取 `0~63`
- 内置 5×8 ASCII 字库（32~126），大小写、数字、符号都能显示
- 不支持中文

---

## 六、常见问题

| 现象 | 原因与处理 |
|---|---|
| 屏幕纯黑，一点反应都没有 | SCL / SDA 插反，或 VCC 没接 3V |
| 亮着但没字 | I2C 地址不对，`60` 换成 `61` |
| 显示花屏、噪点、半边亮 | 接线接触不良，换杜邦线 |
| 模块背面印着 `AMS1117` 或 `662K` | 那是 5V 供电模块，3.3V 带不动，换模块或外接 5V（GND 必须共地） |
| 编译报 `Buffer is not assignable to number` | 旧版本驱动，升级到 1.0.3 以上 |
| 装扩展后项目编译失败 | 先移除该扩展，硬刷新页面（Ctrl+Shift+R），再重新添加 |

---

## License

MIT
