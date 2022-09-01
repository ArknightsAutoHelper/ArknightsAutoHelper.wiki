框架提供的常用 API。这里不会写出所有的函数/方法，缺失的部分需要自行阅读代码或在 IDE 智能提示中参悟。

## `util.cvimage`：包装的图像对象

由于大部分图像操作依赖 OpenCV，而直接使用 numpy ndarray 表示图像并不直观，且 Pillow 当前不能在 O(1) 时间复杂度下映射到 NumPy（[Pillow#1112](https://github.com/python-pillow/Pillow/issues/1112)、[Pillow#2973](https://github.com/python-pillow/Pillow/issues/2973)、[Pillow#2980](https://github.com/python-pillow/Pillow/pull/2980)），我们使用 NumPy 和 OpenCV 实现了部分 PIL/Pillow API：

* `open`
* `fromarray`
* `Image#mode`
* `Image#width`
* `Image#height`
* `Image#size`
* `Image#crop`
* `Image#save`
* `Image#convert`
* `Image#resize`
* `Image#getbbox`
* `Image#copy`
* `Image#show`
* `Image#tobytes`

同时增加了以下 API 来使用更底层的 OpenCV/NumPy 功能：

* `imread`
* `Image#imencode`
* `Image#subview` 返回原图像的子区域视图
* `Image#to_pil` 返回真正的 `PIL.Image.Image`，尽可能共享同一块内存

在大部分情况下，可以使用 `from util import cvimage as Image` 替换 `from PIL import Image`。

### `util.cvimage.Rect`：矩形类

为 `(left, top, right, bottom)` 与 `(x, y, width, height)` 两种定义方式提供统一的接口。

例：
```python
Rect.from_ltrb(114, 514, 1919, 810).xywh  #=> (114, 514, 1805, 296)
Rect.from_xywh(114, 514, 1919, 810).ltrb  #=> (114, 514, 2033, 1324)
```

`Image#crop` 和 `Image#subview` 接受 `(left, top, right, bottom)` 元组或 `Rect` 对象。

额外 API：

* `Rect#round()`: `Rect` 可以接受任何数值对象，此方法通过 `int(round(x))` 返回一个四边都是 `int` 的 `Rect`
* `Rect#scale(x)`: 用于自适应分辨率适配，将四边乘上指定的系数并返回新的 `Rect`
* `Rect#iscale(x)`: 用于自适应分辨率适配，等于 `Rect.scale(x).round()`


## Addon API

AddonBase 类提供的 API 可以通过 addon 的 `self` 访问。

属性：
* `self.control` 当前连接的控制器（设备）
* `self.helper` 当前实例所属的 BaseAutomator 对象
* `self.viewport` 如 `(1920, 1080)`
* `self.vw`, `self.vh`
* `self.logger` 当前实例的 `logging.Logger` 对象
* `self.richlogger` 当前实例的 `RichLogger` 对象，可以保存图像

方法：
* `self.addon(name_or_class)` 通过类实例或类名访问另一个 addon，通过类实例访问时可在 VSCode/PyCharm 中获得自动补全
* `self.sync_richlog()` 在 `on_attach` 中调用，调用后 `self.logger` 将同步输出到 `self.richlogger`

回调：
* `self.on_attach()` addon 初始化时调用

## Addon Mix-in

AddonBase 和 BaseAutomator 中的 mix-in API，可以通过 `self` 访问。

```python
self.delay(t, randomize, allow_skip)
```
等待 API，`randomize` 为真时将添加随机偏移，`allow_skip` 为真时可通过 CLI 或 GUI 跳过
***
```python
self.tap_point(x, y, post_delay=0.5, randomness=(5, 5))
```
点击特定坐标
  * `randomness` 指定 x 轴及 y 轴上的最大允许偏移量（绝对值）
  * `post_delay` 点击后的等待时间
***
```python
self.tap_rect(rc: Union[TupleRect, Rect], post_delay=1)
```
点击矩形内一点，使用随机正态分布
  * `rc` 接受 `Rect` 或 `(left, top, right, bottom)` 元组输入
***
```python
self.tap_quadrilateral(pts, post_delay=1)
```
点击**凸四边形**内一点，使用随机正态分布
  * `pts` 顺时针顺序的四个点坐标
***
```python
self.wait_for_still_image(threshold=16, crop=None, timeout=60, raise_for_timeout=True, check_delay=1, iteration=1)
```
等待画面静止，返回最后一张截图
  * `threshold` 判断静止的均方差（mean squared error, MSE）阈值，连续两张截图之间的 MSE 小于此阈值则认为静止
  * `crop` 通过 `Rect` 或 `(left, top, right, bottom)` 元组指定子区域，None 则为全屏比较
  * `timeout` 超时秒数
  * `raise_for_timeout` 超时处理，为真则抛出异常，为假则返回 None
  * `check_delay` 截图之间的等待时间
  * `iteration` 连续 n 次判断静止后再返回
***
```python
self.load_roi(name: str, mode: str = 'RGB') -> RegionOfInterest
```
载入 ROI（Region of Interest）。
* `name` ROI 名称，指定 `'foo/bar'` 将载入 `resources/imgreco/foo/bar.png` 及 `resources/imgreco/foo/bar.roi.json`
* `mode` 图像模式，`RGB` 或 `L`
***
```python
self.match_roi(roi: Union[str, RegionOfInterest], fixed_position: Optional[bool] = None, method: Literal["ccoeff", "mse", "sift", None] = None, threshold=None, mode='RGB', screenshot: Image = None, matching_mask: ndarray = None) -> RoiMatchingResult
self.wait_for_roi(roi: Union[str, RegionOfInterest], timeout: Real = 10, **roi_matching_args: RoiMatchingArgs) -> RoiMatchingResult
self.wait_and_tap_roi(roi: Union[str, RegionOfInterest], timeout: Real = 10, **roi_matching_args: RoiMatchingArgs) -> RoiMatchingResult
self.wait_for_any_roi(rois: Sequence[Union[str, RegionOfInterest]], timeout: Real = 10, **roi_matching_args: RoiMatchingArgs) -> tuple[bool, dict[str, RoiMatchingResult]]
self.wait_for_all_roi(rois: Sequence[Union[str, RegionOfInterest]], timeout: Real = 10, **roi_matching_args: RoiMatchingArgs) -> tuple[bool, dict[str, RoiMatchingResult]]
```
ROI 匹配 API。
* `roi` ROI 名称或 RegionOfInterest 实例，如果指定名称将通过 `load_roi` 加载
* `mode` 匹配模式，`RGB` 或 `L`
* `screenshot` 用于匹配的图像（截图）
* `matching_mask` 用于 SIFT 匹配，指定需要取特征点的区域

以下参数为匹配方式（`roi_matching_args`），为 None 时使用 metadata 中指定的偏好或默认设置：
* `fixed_position` 是否仅在 metadata 中指定的固定位置匹配
* `method` 匹配方法
  * `mse` 均方差或 `TM_SQDIFF_NORMED`，计算量最小，对模糊不敏感
  * `ccoeff` 即 `cv2.matchTemplate(TM_CCOEFF_NORMED)`，对图案敏感，对整体亮度变化不敏感，对纯色不敏感
  * `sift` 计算量最大，对图案敏感，对旋转、缩放不敏感，输出值为匹配点数/模板点数
* `threshold` 匹配阈值，不同方法的输出值定义不同
***
## `imgreco.imgops` 通用图像处理函数

大部分函数比较简短，请自行阅读代码理解。

## `BaseAutomator#control`

设备控制 API：

* `control.screenshot(cached=True)` 截图，`cached=False` 时强制更新截图
* `control.input` 输入控制
  * `control.input.touch_tap(x, y, hold_time=0)` 点击特定坐标，没有随机偏移
    * `hold_time` 按下到松开的时长
  * `control.input.touch_swipe(x0, y0, x1, y1, move_duraion=1, hold_before_release=0, interpolation='linear')` 滑动
    * `x0`、`y0` 滑动起始坐标
    * `x1`、`y1` 滑动结束坐标
    * `move_duraion` 移动时长
    * `hold_before_release` 移动到结束坐标后保持按下的时长（消除惯性滚动）
    * `interpolation` 滑动动画插值，`linear` 或 `spline`
  * `control.input.touch_event(self, action: EventAction, x: int, y: int, pointer_id = 0)` 多点触摸事件（按下、移动、松开）
  * `control.input.text(text)` 输入文本