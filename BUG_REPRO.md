# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

一个合法 JSONL 文件的最后一条记录没有换行时，ReadJSONL 可以正常读取，但 AppendJSONL 追加成功后两条 JSON 会粘在同一行，文件随即无法读取。请修复追加边界并正确计入文件大小限制，保持原子锁、权限和 fsync 行为不变，保证全量测试通过。

## 含 Bug 版本

- 仓库：zhanglei10281852-gif/gogo-38
- 仓库地址：https://github.com/zhanglei10281852-gif/gogo-38.git
- parent SHA：9b30cc70f0fb4f313e036e1942631fc68e6c42ec

## 复现步骤

```bash
git clone -- https://github.com/zhanglei10281852-gif/gogo-38.git bug-repro
cd bug-repro
git checkout --detach 9b30cc70f0fb4f313e036e1942631fc68e6c42ec
go test ./filestore -run "^TestAppendJSONLPreservesUnterminatedFinalLine$" -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./filestore -run "^TestAppendJSONLPreservesUnterminatedFinalLine$" -count=1 -v
=== RUN   TestAppendJSONLPreservesUnterminatedFinalLine
    store_test.go:218: ReadJSONL after append: JSONL line 1: decode JSON: trailing JSON value
--- FAIL: TestAppendJSONLPreservesUnterminatedFinalLine (0.01s)
FAIL
FAIL	agentguard/filestore	0.017s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./filestore -run "^TestAppendJSONLPreservesUnterminatedFinalLine$" -count=1 -v
=== RUN   TestAppendJSONLPreservesUnterminatedFinalLine
    store_test.go:218: ReadJSONL after append: JSONL line 1: decode JSON: trailing JSON value
--- FAIL: TestAppendJSONLPreservesUnterminatedFinalLine (0.06s)
FAIL
FAIL	agentguard/filestore	0.195s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

无末尾换行的合法记录追加后形成两条可读记录；分隔换行计入总大小上限；现有安全与并发行为不回归；双架构全绿。
