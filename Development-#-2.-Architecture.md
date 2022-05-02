本文简单介绍 ArknightsAutoHelper 的架构。

## 入口点
ArknightsAutoHelper 当前有 CLI、老 GUI 后端、新 GUI 后端（开发中）三个入口点，分别在以下文件中定义：

* CLI: `automator/launcher.py`
* 老 GUI: `webgui2/worker.py`
* 新 GUI: `[newgui] rpc/server.py`

其中，CLI 及新 GUI 入口点会自动查找所有 addon 中定义的入口点，大部分情况下都不需要修改。~~什么？你问老 GUI？都在写新 GUI 了就别再改了~~

## Addon 机制

几乎所有与游戏机制有关的逻辑都存放在各种 addon 内，并由一个 BaseAutomator 实例管理。当定义新的类继承 `AddonBase` 后，`AddonBase` 的 `__init_subclass__` hook 将会全局注册这个类。

ArknightsHelper 类是 BaseAutomator 的派生类，添加了分辨率检查。

AddonBase 类中 Mix-in 了各种常用的方法，请参考下一节常用 API。

在 addon 中使用 @cli_command('command_name') 注册一个 CLI 子命令。

```python
class CombatAddon(AddonBase):
    def on_attach(self):
        """addon 初始化的 callback，整个 BaseAutomator 实例的生命周期中只运行一次"""
    @cli_command('quick')
    def cli_quick(self, argv: list[str]):
        """
        quick [+-rR[N]] [n]
        重复挑战当前画面关卡特定次数或直到理智不足
        +r/-r 是否自动回复理智，最多回复 N 次
        +R/-R 是否使用源石回复理智（需要同时开启 +r）
        """
        # argv = ['quick', ...]
        ops = _parse_opt(argv)
        if len(argv) == 2:
            count = int(argv[1])
        else:
            count = 114514
        for op in ops:
            op(self)
        with self.helper.frontend.context:
            self.combat_on_current_stage(count)
        return 0
```

### GUI 支持

老 GUI worker 直接调用 addon 中的方法。

新 GUI（开发中）采用了可队列的任务机制，addon 需要定义一个任务才会出现在 GUI 中：
```python
class StageNavigator(AddonBase):
    ...
    @task_sched.task(category='代理指挥作战', title='指定关卡')
    class CombatTask(task_sched.Schema, RefillConfigurationMixin):
        stage = Field(str, '1-7', '关卡', '特殊值：\n留空：当前画面的关卡\nlast：终端内显示的上一次关卡')
        count = IntField(9999, '次数', '特殊值：\n留空：无限次\n0：不作战', min=0)

    @CombatTask.validate
    def validate_task(self, task: CombatTask):
        return self.is_stage_supported(task.stage)
    
    @CombatTask.handler
    def handle_task(self, task: CombatTask):
        self.addon(CombatAddon).configure_refill(task)
        self.navigate_and_combat(task.stage, task.count)
```

*TODO*

### 调试 Addon

如果需要使用调试器调试 addon，则需要先创建一个 ArknightsHelper 实例：

```python
class MyFaultyAddon(AddonBase):
    def shit(self):
        ...

helper = ArknightsHelper()  # 使用空前端，自动连接唯一设备，否则抛出异常
helper.addon(MyFaultyAddon).shit()
```

## 设备连接

设备连接使用自行实现的 ADB client，用于回避 Windows 上频繁创建 adb.exe 进程的开销。

### 截图

当前截图有三种编码方式和两种传输方式
* 编码方式：原始像素数据、gzip 的原始像素数据、PNG
* 传输方式：ADB、NAT 宿主机回环

在基于 VirtualBox 的模拟器上，NAT 宿主机回环速度明显快于 ADB。由于传输无法绕过 TCP 拥塞控制，需要在编码时间及传输大小间进行平衡。首次连接设备时，将进行测试，并以设备的 Android ID 保存最快的方式组合。

### 控制
当前有两种控制方式：
* input 命令
* scrcpy （Android 5+）

在 Android 12 以前，input 命令需要启动新的 Java 虚拟机，因此有 100~200 ms 的延迟，并且不支持单独控制触摸点的移动/释放，无法控制惯性滚动。

设备连接与其他逻辑完全解耦，如需连接其他类型设备，可直接实现相同 API 替换。