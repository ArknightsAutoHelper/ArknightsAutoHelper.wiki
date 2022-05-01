这里是 ArknightsAutoHelper 的开发文档，会讲述 ArknightsAutoHelper 的框架和设计模式，介绍常用组件，带初来乍到的开发者熟悉项目。但是这里不会把每一个函数的功能都复读一遍，如果你希望了解具体某个函数是如何使用的，最好去翻阅源码。

## 基本运作模式

在最初迭代的脚本中，往往充斥着这样的代码：

```python
click(XXXX)
sleep(2)
click(YYYY)
sleep(3)
```

这样的代码稳定性很差，如果游戏卡顿，或者脚本需要对低配设备优化，就得延长等待的间隔，最后等待变得越来越长。很多时候，脚本慢，并不是因为截图慢，语言运行慢，而是因为开发者写了大量的固定时长的等待。

针对快慢设备的兼容问题，ArknightsAutoHelper 使用了基于场景匹配转移状态的模式，也希望开发者使用它，以减少对盲目等待的依赖。这种模式在高配电脑上可以运行得很快，在低配电脑上也有很好的兼容性。

但是对于明日方舟内极其拖沓的 UI 动画，我们认为短时间的等待是可以接受的（以不产生卡顿时的动画时间为限），但仍需要检查是否已进入下一个状态。我们认为，代理指挥作战是唯一一个适合使用长时间等待的场景。

例：

```python
if match := self.wait_for_roi('button1'):
    self.tap_rect(match.bbox, post_delay=2)
if match := self.wait_for_any_roi(['button2', 'button3']):
    if match.roi_name == 'button2':
        ...
    if match.roi_name == 'button3':
        ...
if self.wait_for_roi('button_3'):
    self.tap_rect(match.bbox)
```

这个例子使用了控制流来进行状态转移控制，如果需要更为复杂的状态转移，也可以自行编写状态机。

## 处理死循环

在上面示例代码中，如果 `wait_for_roi` 在超时时间内无法匹配到目标则会抛出异常。

## 性能优化

与一般认知不同，开发者在编写 ArknightsAutoHelper 时，不需要特别注意性能优化。因为在 ArknightsAutoHelper 运行时，超过 99% 的时间是在等待系统调用返回（即 IO-bound）。

在中等配置（Intel Coffeelake）的电脑上，1920x1080 大小的截图耗时约 280 ms，1280x720 大小的截图耗时约 110 ms，而单个 ROI 匹配只花费约 15 ms，ArknightsAutoHelper 当前计算量最大的识别（基建布局）耗时也只需 370 ms。

而在当前的 MSDT（AMD Zen3）电脑上，1920x1080 大小的截图耗时约 200ms，1280x720 大小的截图耗时约 75 ms，而基建布局识别只需 180 ms。

## 坐标系

ArknightsAutoHelper 中广泛使用了 CSS 中的 vw/vh 概念定义屏幕坐标。基于明日方舟在 16:9 以上宽高比下的 UI 布局特性，主要使用了以下三类对齐方式：

* 返回按钮（左对齐）：`(3.194*vh, 2.222*vh, 20.972*vh, 7.917*vh)`
* 体力数值（右对齐）：`(100*vw - 22.917*vh, 2.917*vh, 100*vw, 8.194*vh)`
* 领取任务按钮（居中）：`(50*vw+49.630*vh, 16.019*vh, 50*vw+83.704*vh, 23.565*vh)`


## 基于图片的 assets 管理

手动写坐标会给后期维护带来麻烦，因为没人知道这个坐标是在哪里。它也会大量占据开发者的时间，以至于脚本的规模受限。

```python
button = (3.194*vh, 2.222*vh, 20.972*vh, 7.917*vh)
```

ArknightsAutoHelper 编写了一个 simple naive 的抠图及坐标转换工具（automator/dev_tools/cropper.html），来生成 ROI assets ，它优势在：

- 模板图片与定位信息存放在同一目录下，可方便地（咕咕咕）查看这个区域在哪里，以及这个区域所包含的内容，方便后期维护。
- 可以使用项目提供的各种 ROI 匹配 API。
  - 模板图片中的 alpha 通道将作为 mask 使用，透明的像素不会参与匹配。
    - 将图片中文字删除后，可进行多服务器适配。

ROI assets 保存在 resources/imgreco 内，建议使用目录作为命名空间。
## OCR

ArknightsAutoHelper 使用了 Tesseract 及使用游戏内字体训练的模型作为通用文本 OCR，同时针对字母和数字训练了专用 OCR。在 ArknightsAutoHelper 里，你可以大量地调用 OCR。

例（API 可能会变更）：

```python
screenshot = self.device.screenshot()
ap_img = screenshot.subview(self.load_roi('ap_text'))
ap_ocr = imgreco.ocr.acquire_enging_global_cached('zh-cn').recognize(ap_img, tessedit_pageseg_mode='13', tessedit_char_whitelist='0123456789/')
print(ap_ocr.text)  #=> '120/135'
```

但是，我们不建议对固定的 UI 文本使用 OCR，这会带来多服务器适配问题。我们建议只对固定 UI 元素上的可变文本使用 OCR。

## 注释、Type Hint 及命名规范

讽刺的是，Python 虽然标榜“一件事情只有一种方法”，却没有一个类似 Java 或者 C# 的统一的文档注释规范。

如果您添加了一个工具类函数，请为它添加 type hint。如果函数签名依然不能帮助别人理解函数的行为，可编写单行注释；如果要对参数进行注释，请考虑编写 Sphinx、Epydoc 或者 NumPy 格式的注释。

在代码及注释中，应当避免使用汉语拼音或者拼音缩写。
