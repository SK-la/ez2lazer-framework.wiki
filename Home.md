Welcome to the osu-framework wiki!
这个库做了什么？
- 解除帧数限制到8000hz
- 增加ASIO和独占wasapi支持
- windows下使用NAudio库代替Bass库，更原生的wasapi，可能更好的延迟
- 延迟追踪API，记录多时钟的原始数据
- 限定为使用LAlt+Enter快捷键，解决mania 10k+玩家无法正常使用RAlt的问题
- 增加穿透虚化容器
- 增加斜轨shader
- SampleStore增加LRU，减轻缓存堆积
- 可能会解决一些官方尚未解决，但在ez2lazer中复现的bug