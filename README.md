# TITA SAC-R algorithm source

TITA 轮足机器人项目中 SAC-R 算法核心的独立源码快照，不是完整训练工程。

- `networks_learning/`：Actor、双 Critic、温度调节、目标网络更新、历史特征编码和辅助学习。
- `experience_returns/`：经验回放、N 步回报、观测归一化和数据结构。
- `environment_control/`：算法所依赖的动作约束和接口定义，不含机器人资产。

算法参考 [leggedrobotics/rsl_rl_sac](https://github.com/leggedrobotics/rsl_rl_sac/tree/e0d243aa6d3f8a7231783b7f3cefeaec1b4a5521)。参考项目许可见 [third_party/rsl_rl_sac-LICENSE.txt](third_party/rsl_rl_sac-LICENSE.txt)，不为本仓库新增许可。

不包含原始数据、训练权重、日志、仿真资产、私有提交历史或训练入口。CPU 单元测试仅验证算法模块，不能替代 Isaac Sim 评测，也不证明真机可部署。

## Run the included unit tests

需要 Python 3.11+ 与 PyTorch。安装 PyTorch 后，在仓库根目录运行：

```bash
set -e
for test_file in $(find networks_learning experience_returns -name 'test_*.py' | sort); do
  python3 -B "$test_file"
done
```

该快照在 Python 3.11、PyTorch 2.16 的 CPU 环境通过了所附的 88 项单元测试。
