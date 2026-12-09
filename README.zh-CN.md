<h1 align="center">AI Infra 的十万个为什么</h1>

<p align="center">用面试式短问答理解 AI 基础设施，重点拆解大模型推理。</p>

<p align="center"><a href="README.md">English</a> · <strong>简体中文</strong></p>

## 从一个问题开始

> **第一个输出 token 是在哪一步产生的？**
> 对常规自回归语言模型，prefill 得到提示词末位置的 logits，采样器据此选出第一个输出 token。

每道题用一句话回答。想跟踪一条请求，可以从第 07 章开始，沿着 KV 缓存、批处理和跨卡执行读到线上延迟诊断。

## 基础设施与训练

- [01 · 计算硬件与互连](01-hardware-and-interconnects.md)
- [02 · 算子与编译器](02-operators-and-compilers.md)
- [03 · 分布式计算与通信](03-distributed-computing.md)
- [04 · 集群与资源调度](04-clusters-and-scheduling.md)
- [05 · 数据与存储](05-data-and-storage.md)
- [06 · 训练系统](06-training-systems.md)

## 大模型推理

- [07 · 推理执行基础](07-inference-execution.md)
- [08 · Attention 与 KV Cache](08-attention-and-kv-cache.md)
- [09 · 量化与推理加速](09-quantization-and-inference-acceleration.md)
- [10 · 请求调度与批处理](10-request-scheduling-and-batching.md)
- [11 · 分布式推理](11-distributed-inference.md)
- [12 · 推理框架实现](12-inference-frameworks.md)
- [13 · 推理性能评测与诊断](13-inference-benchmarking-and-profiling.md)

## 模型发布与运维

- [14 · 模型平台与运维](14-ml-platforms-and-operations.md)

## 贡献问答

欢迎在 Issue 里提出面试或工程实践中遇到的问题，也可以在对应章节提交 PR。每道题聚焦一个机制，答案用一句话说明原因；涉及框架实现时，请附上对应版本的源码链接。

[Apache 2.0 许可证](LICENSE)
