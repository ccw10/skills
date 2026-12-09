---
name: add-logs
version: 1.0.0
description: "为指定需求的相关代码或指定函数添加日志。日志格式统一为【文件名】[方法名]{msg:消息}{param:参数1=值1|参数2=值2}{result:参数1=返回值1|参数2=返回值2}{error:错误信息}。添加点包括：error处、方法开始、方法结束处、调用其他方法前、调用其他方法后。当用户需要为代码添加日志、追踪方法调用、调试代码时使用。"
---

# 添加日志 (add-logs)

为代码添加结构化日志。先检测项目现有的日志框架和调用方式，再按统一格式生成日志代码。

## 一. 检测项目环境

添加日志前，必须先识别项目环境：

### 1. 检测日志框架

扫描项目中的 import/require 语句和现有日志调用：

- 查找已有的 `log.info`、`logger.debug`、`logging.info` 等调用
- 确定日志变量名（如 `log`、`logger`、`LOG`）
- 确定日志方法（如 `info`、`debug`、`error`）

### 2. 确定调用方式

根据现有代码的调用风格选择合适的方式：

- 如果项目用 `log.info("message")`，直接使用
- 如果项目用 `log.info("message {}", arg)`，使用 `{}` 占位符
- 如果项目用 `log.info("message " + arg)`，使用字符串拼接

## 二. 统一日志格式

### 1. 基本格式
```
【文件名】[方法名]{msg:消息内容}{param:参数1=值1|参数2=值2|...}{result:参数1=返回值1|参数2=返回值2|...}{error:错误信息}
```
```
文件名不含文件后缀，如 `UserService.java` 写作 `UserService`。
```
### 2. 字段说明

| 字段 | 说明 | 示例 |
|------|------|------|
| `msg` | 简短消息 | `{msg:进入方法}` |
| `param` | 参数值，用 `\|` 分隔多个键值对 | `{param:id=123\|name=xxx}` |
| `result` | 返回值，格式为 `字段名=值` | `{result:success=true\|count=5}` |
| `error` | 错误信息 | `{error:NullPointerException}` |

### 3. msg 字段常用消息

| 场景 | msg 值 |
|------|--------|
| 方法开始 | `进入方法` |
| 方法结束（正常） | `方法结束` |
| 方法结束（异常） | `方法异常结束` |
| 调用其他方法前 | `调用XXX前` |
| 调用其他方法后 | `XXX调用完成` |
| error 处 | `发生异常` |
| 业务关键节点 | `开始处理XXX` / `XXX处理完成` |

### 4. 日志级别

| 添加点 | 日志级别 |
|--------|----------|
| error 处 | ERROR |
| 其他添加点 | INFO |

## 三. 添加点清单

| 添加点 | 说明 |
|--------|------|
| error 处 | 捕获并记录异常，包含错误信息 |
| 方法开始 | 记录入参 |
| 方法结束 | 记录返回值或执行结果 |
| 调用其他方法前 | 记录即将调用的方法和参数 |
| 调用其他方法后 | 记录调用结果 |

> 调用其他方法前后并非都要加日志：仅当被调用的方法属于核心处理逻辑、或是排查问题时需要关注的关键点，才在其前后添加日志。

## 四. 日志示例

### 1. 方法开始

```
【UserService】[getUserById]{msg:进入方法}{param:id=123}
```

### 2. 方法结束

```
【UserService】[getUserById]{msg:方法结束}{result:user=User(id=123,name=张三)}
```

### 3. 调用其他方法前

```
【OrderService】[createOrder]{msg:调用UserRepository.save前}{param:userId=456}
```

### 4. 调用其他方法后

```
【OrderService】[createOrder]{msg:UserRepository.save调用完成}{result:saveSuccess=true|orderId=999}
```

### 5. error 处

```
【UserService】[getUserById]{msg:发生异常}{param:id=123}{error:NullPointerException:对象为空}
```

### 6. 完整日志链示例

```
【UserService】[getUserById]{msg:进入方法}{param:id=123}
【UserService】[getUserById]{msg:调用UserRepository.findById前}{param:id=123}
【UserService】[getUserById]{msg:UserRepository.findById调用完成}{result:found=true}
【UserService】[getUserById]{msg:方法结束}{result:user=User(id=123,name=张三)}
```

### 7. 复杂参数示例

```
【OrderService】[createOrder]{msg:进入方法}{param:userId=456|productId=789|quantity=2}
【Calculator】[calculate]{msg:方法结束}{result:sum=100|avg=25|max=50}
【Validator】[validate]{msg:方法结束}{result:success=true|errors=0}
【UserService】[getUserById]{msg:方法结束}{result:user=null}
```

### 8. 不同类型异常示例

```
【PaymentService】[processPayment]{msg:发生异常}{param:orderId=789|amount=100}{error:余额不足:当前余额0,需要100}
【FileService】[readFile]{msg:发生异常}{param:path=/data/config.json}{error:FileNotFoundException:文件不存在}
```

## 五. 操作步骤

### 1. 检测现有日志框架

扫描项目中已有的日志调用代码，确定日志变量名和调用方式，记录日志方法的参数格式（占位符 `{}` 还是字符串拼接）。

### 2. 按统一格式生成日志代码

使用项目现有的日志方法，保持与现有代码风格一致，根据添加点选择合适的日志级别。

### 3. 验证

确保日志格式一致、文件名和方法名准确、敏感信息不被记录。

## 六. 约束

> 以下约束必须严格遵守，违反任何一条都不可执行。

### 1. 仅添加一行

每个添加点最多只添加一行日志语句，不允许多行。如果一行无法满足，宁可放弃该添加点。

### 2. 不改业务逻辑

日志代码必须插入到现有代码的空隙中，不能修改任何业务逻辑。

### 3. 不新增变量

不能为了日志新增任何变量、字段或返回值（包括日志专用的局部变量）。

### 4. 不动现有代码

不能修改、删除或重排现有代码，只能在空隙处插入一行日志。

### 5. 敏感信息

不要在日志中记录密码、密钥、Token 等敏感信息。

### 6. 性能影响

高频调用方法避免记录过多日志。

### 7. 命名规范

方法名根据语言习惯转换（Java: camelCase, Python: snake_case, Go: PascalCase）。

### 8. result 格式

`result` 字段使用 `字段名=值` 格式，便于日志解析和检索。

### 9. 风格一致

生成的日志代码必须与项目现有代码风格保持一致。

### 10. 代码约束

#### ① 循环方法

在循环内调用方法时，仅在循环入口处记录一次，避免日志过多：

```
【BatchService】[processItems]{msg:进入方法}{param:itemCount=100}
for (Item item : items) {
    // 循环内不记录日志，或仅记录关键节点
}
【BatchService】[processItems]{msg:方法结束}{param:successCount=100|failedCount=0}
```

#### ② 递归方法

递归调用仅在入口处记录，递归内部不记录：

```
【TreeService】[traverse]{msg:进入方法}{param:nodeId=1|depth=0}
private void traverse(Node node, int depth) {
    // 递归内部不记录日志
    for (Node child : node.getChildren()) {
        traverse(child, depth + 1);
    }
}
【TreeService】[traverse]{msg:方法结束}{param:visitedCount=50}
```

#### ③ 连续调用同一方法

连续调用同一方法时，可在最后一次调用后统一记录结果：

```
// 批量操作前的日志
【UserService】[batchUpdate]{msg:进入方法}{param:ids=[1,2,3]|count=3}
// 批量操作后的日志
【UserService】[batchUpdate]{msg:方法结束}{param:successCount=3|failedCount=0}
```
