# suit-kit-golang

[![Build](https://github.com/meshware/suit-kit-golang/actions/workflows/build.yml/badge.svg)](https://github.com/meshware/suit-kit-golang/actions/workflows/build.yml)
![License](https://img.shields.io/github/license/meshware/suit-kit-golang.svg)
[![Go Version](https://img.shields.io/github/go-mod/go-version/meshware/suit-kit-golang)](https://go.dev/)

[English](./README.md) | [中文说明](./README_CN.md)

## 概述

suit-kit-golang 是一个 Go 语言工具库，提供通用的基础设施组件，帮助开发者快速构建高质量的应用程序。

### 核心特性

- **事件总线** - 基于泛型的本地发布-订阅事件系统，支持条件过滤
- **时间轮调度器** - 高性能定时任务调度，支持延迟任务和绝对时间任务
- **结构化日志** - 基于 zap 的日志框架，支持按时间和按大小轮转
- **生命周期管理** - 统一的组件 Init/Start/Stop 接口
- **信号处理** - 优雅的 OS 信号处理，支持 context 取消
- **网络工具** - IP 地址获取、模式匹配、随机端口监听
- **集合数据结构** - 线程安全的泛型 HashSet
- **编码辅助** - YAML 配置文件加载和解析

### 环境要求

- Go 1.18+（需要泛型支持）

## 安装

```bash
go get github.com/meshware/suit-kit-golang
```

## 快速开始

### 事件总线

```go
package main

import (
    "context"
    "fmt"
    "time"

    "github.com/meshware/suit-kit-golang/pkg/event"
)

// 定义事件
type MyEvent struct {
    event.AbstractEvent
    Data string
}

// 定义事件处理器
type MyHandler struct{}

func (h *MyHandler) Handler(event MyEvent) {
    fmt.Printf("收到事件: %s\n", event.Data)
}

func main() {
    // 创建事件总线
    bus := event.NewGoEventBus[MyEvent]()
    
    // 获取发布器
    publisher := bus.GetPublisher("app.events", "default")
    publisher.Start(context.Background())
    defer publisher.Stop(context.Background())
    
    // 添加处理器
    publisher.AddHandler(&MyHandler{})
    
    // 发布事件
    publisher.Offer(MyEvent{
        AbstractEvent: event.AbstractEvent{Source: "main"},
        Data: "你好，事件总线！",
    })
    
    time.Sleep(time.Second)
}
```

### 时间轮调度器

```go
package main

import (
    "fmt"
    "time"

    "github.com/meshware/suit-kit-golang/pkg/task"
)

func main() {
    // 创建调度器: 前缀, tick毫秒, 槽数, worker数
    scheduler := task.NewTimeScheduler("my-timer", 100, 60, 2)
    scheduler.Start()
    defer scheduler.Close()
    
    // 延迟任务（相对时间）
    scheduler.Delay("task1", 500, func() {
        fmt.Println("任务1 执行于", time.Now())
    })
    
    // 绝对时间任务
    absTime := time.Now().UnixMilli() + 2000
    scheduler.Add("task2", absTime, func() {
        fmt.Println("任务2 执行于", time.Now())
    })
    
    // 可取消的任务
    timeout := scheduler.Delay("task3", 5000, func() {
        fmt.Println("这不会执行")
    })
    timeout.Cancel() // 取消任务
    
    time.Sleep(3 * time.Second)
}
```

### 结构化日志

```go
package main

import (
    "github.com/meshware/suit-kit-golang/pkg/log"
    "go.uber.org/zap"
)

func main() {
    // 方式1: 从 viper 配置初始化
    log.InitLog()
    
    // 方式2: 手动创建
    logger := log.New(nil, log.InfoLevel)
    log.ReplaceDefault(logger)
    
    // 使用日志
    log.Info("应用程序启动")
    log.Infof("服务器监听端口 %d", 8080)
    log.With(zap.String("key", "value")).Info("带字段的日志")
    
    // 动态调整日志级别
    log.SetLevel(log.DebugLevel)
    
    // 使用文件轮转日志
    writer := log.NewProductionRotateBySize("app.log")
    fileLogger := log.New(writer, log.InfoLevel)
    log.ReplaceDefault(fileLogger)
}
```

### 线程安全集合

```go
package main

import (
    "fmt"
    "github.com/meshware/suit-kit-golang/pkg/collection"
)

func main() {
    // 创建泛型集合
    set := collection.NewSet[string]()
    
    // 线程安全操作
    set.Add("apple", "banana", "cherry")
    set.Add("apple") // 重复添加无效
    
    fmt.Println("大小:", set.Size())           // 3
    fmt.Println("包含:", set.Contains("banana")) // true
    
    // 遍历所有元素
    for _, v := range set.Values() {
        fmt.Println(v)
    }
    
    // 清空集合
    set.Clear()
    fmt.Println("清空后大小:", set.Size()) // 0
}
```

### 信号处理

```go
package main

import (
    "fmt"

    "github.com/meshware/suit-kit-golang/pkg/signals"
)

func main() {
    // 创建带信号处理的 context（收到 SIGTERM/SIGINT 时取消）
    ctx := signals.NewContext()
    
    fmt.Println("按 Ctrl+C 退出...")
    
    <-ctx.Done()
    fmt.Println("收到关闭信号，正在优雅退出...")
}
```

### 网络工具

```go
package main

import (
    "fmt"
    "github.com/meshware/suit-kit-golang/pkg/network"
)

func main() {
    // 获取本地 IP（优先返回私有地址）
    ip, err := network.GetLocalIP()
    if err == nil {
        fmt.Println("本地 IP:", ip)
    }
    
    // IP 模式匹配
    fmt.Println(network.MatchIP("192.168.1.*", "192.168.1.100", "8080")) // true
    fmt.Println(network.MatchIP("10.0.0.0/8", "10.1.2.3", ""))          // true
    fmt.Println(network.MatchIP("192.168.1.1-100", "192.168.1.50", ""))  // true
    
    // 监听随机端口
    listener, _ := network.ListenOnTCPRandomPort("127.0.0.1")
    if listener != nil {
        fmt.Println("监听地址:", listener.Addr())
        listener.Close()
    }
}
```

### YAML 配置加载

```go
package main

import (
    "fmt"
    "github.com/meshware/suit-kit-golang/pkg/encoding/yaml"
)

type Config struct {
    Server struct {
        Port int    `yaml:"port"`
        Host string `yaml:"host"`
    } `yaml:"server"`
}

func main() {
    // 从文件加载并解析
    var config Config
    _, err := yaml.UnmarshalYMLConfig("config.yml", &config)
    if err != nil {
        fmt.Println("加载配置失败:", err)
        return
    }
    fmt.Printf("服务器: %s:%d\n", config.Server.Host, config.Server.Port)
}
```

## 包结构

```
pkg/
├── collection/   # 集合数据结构
│   └── hashset.go      # 线程安全的泛型 HashSet
├── encoding/     # 编码辅助
│   ├── json/     # JSON 工具（待实现）
│   └── yaml/     # YAML 配置加载
├── event/        # 事件总线系统
│   ├── event.go          # Event 接口定义
│   ├── event_bus.go      # EventBus 工厂
│   ├── publisher.go      # Publisher 实现
│   ├── dispatcher.go     # 消息队列调度
│   ├── event_handler.go  # 处理器接口
│   └── message.go        # 消息封装
├── lifecycle/    # 生命周期接口
│   ├── init.go   # Init 接口
│   ├── start.go  # Start 接口
│   ├── stop.go   # Stop 接口
│   └── full.go   # Full 组合接口
├── log/          # 结构化日志
│   ├── log.go    # Logger 实现
│   ├── rotate.go # 文件轮转配置
│   ├── tee.go    # 多输出日志
│   └── option.go # 日志选项
├── network/      # 网络工具
│   └── net.go    # IP 处理和匹配
├── signals/      # OS 信号处理
│   ├── signal.go         # 信号处理核心
│   ├── signal_posix.go   # POSIX 信号
│   └── signal_windows.go # Windows 信号
├── task/         # 时间轮调度器
│   └── time_task.go      # TimeScheduler 实现
└── utils/        # 工具函数
    └── string.go         # 字符串工具
```

## 主要依赖

| 依赖 | 版本 | 用途 |
|------|------|------|
| `go.uber.org/zap` | v1.27.0 | 高性能结构化日志 |
| `github.com/spf13/viper` | v1.19.0 | 配置管理 |
| `gopkg.in/natefinsh/lumberjack.v2` | v2.2.1 | 按大小日志轮转 |
| `github.com/lestrrat-go/file-rotatelogs` | v2.4.0 | 按时间日志轮转 |
| `github.com/pkg/errors` | v0.9.1 | 错误包装 |

## 开发指南

### 构建

```bash
go build ./...
```

### 测试

```bash
# 运行所有测试
go test ./...

# 运行特定包测试
go test ./pkg/event/...

# 运行单个测试
go test -run TestPublisher ./pkg/event/

# 带竞态检测测试
go test -race ./...

# 详细输出
go test -v ./...

# 测试覆盖率
go test -cover ./...
```

### 代码检查

```bash
go vet ./...
```

## 许可证

suit-kit-golang 基于 [Apache License 2.0](./LICENSE) 许可。

## 贡献

欢迎提交 Issue 和 Pull Request！
