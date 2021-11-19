OKhttp 本身支持 WebSocket，因此`okhttp-extension`对 WebSocket 做了一些增强。

## Reconnect
在实际的应用场景中，WebSocket 的断线是经常发生的。例如：网络发生切换、服务器负载过高无法响应等都可能是 WebSocket 的断线的原因。

客户端一旦感知到长连接不可用，就应该发起重连。