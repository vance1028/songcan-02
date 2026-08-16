# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

把一张新单派给已经在送单的骑手，他路线上原来那张单的送达站点没了，变成了两个一模一样的取餐站点，帮我修掉。

骑手的路线按应到时刻排着，新站点要插到能保持这个顺序的那个位置上。现在的表现（R-01 手上有 O-0006：12:24 取餐、12:47 送达；把 O-0009 派给他，O-0009 的取餐时刻 11:42、送达时刻 12:15，两个站点都排在 O-0006 前面）：

1. POST /api/orders/O-0009/assign 返回的 route 是 [O-0009 取餐@Z-01, O-0009 送达@Z-01, O-0006 取餐@Z-02, O-0006 取餐@Z-02]，最后一项应该是 O-0006 送达@Z-02；O-0006 的送达站点被取餐站点覆盖了；
2. 站点总数没错，还是 4 个；但 GET /api/riders/R-01/route 报 duplicates 1；
3. 只插一个站点在最前面也一样：路线本来是 [O-0006 取餐, O-0006 送达]，插一个更早的取餐站点后变成 [新站点, O-0006 取餐, O-0006 取餐]，送达站点丢了；
4. 路线上原有站点越多，抹掉的就越多：一条 5 个站点的路线，在最前面插一个，结果只剩 [新站点, 第一个站点]，后面 4 个位置全被第一个站点填满，报 4 个重复站点；插在第二位报 3 个重复、第三位报 2 个、第四位报 1 个；
5. 插在最末尾（一个站点都不用挪）反而完全正确；插在倒数第二位（只挪一个站点）也正确；插进空路线也正确；
6. 一次插两个站点（派单就是这样：先插取餐、再插送达）问题更明显；
7. 把 6 个站点一个一个插进空路线，得到的路线和一次性用这 6 个站点建出来的不一样，还报 3 个重复站点；
8. 极端情形：20 个站点，每个都插在最前面，最后只覆盖到 2 张单，报 18 个重复站点，而且最先放进去的那个站点不见了；
9. 插完再把这张单从路线上删掉，剩下的路线也不对了：变成 [O-0006 取餐, O-0006 取餐]；
10. 路线的存取没问题：写进去再读出来一模一样，改动读出来的副本也不会影响库里的；
11. 里程计算正常；五条拒绝路径（无骑手、无订单、未知动作、无应到时刻、删空订单号）都正常；
12. 命令行 songcan assign -order O-0009 打出的路线末尾是 「O-0006 取餐@Z-02」，本该是「O-0006 送达@Z-02」。

复现：把一条有两个站点的路线，在最前面插一个更早的站点，看最后一个站点是什么。

期望行为：
- 插入后路线上的站点数恰好多 1，原有的每一个站点都还在，一个都不许被覆盖；
- 重复站点数恒为 0；
- 在 5 个站点的路线上，新站点插在 6 个位置中的任意一个，结果都要是原顺序里插进一个新站点；
- 一次插两个站点、把 6 个站点一个一个插进空路线（结果要和一次性建出来的一致）、以及 20 个站点每次都插最前面，都要成立；
- 20 个站点那条路线上，最先放进去的站点要排在最后一位；
- 插完再删掉这张单，路线要回到插入前的样子；
- 路线始终按应到时刻有序，且每张单先取后送；
- 插在最末尾、插在倒数第二位、插进空路线的现有结果不许变；
- 里程计算与五条拒绝路径不许变。

仓库里已有覆盖这个行为的测试。修完请保证 go test ./... 全绿。

## 含 Bug 版本

- 仓库：vance1028/songcan-02
- 仓库地址：https://github.com/vance1028/songcan-02.git
- parent SHA：916143be64855ad570de5695fa16487040a4973c

## 复现步骤

```bash
git clone -- https://github.com/vance1028/songcan-02.git bug-repro
cd bug-repro
git checkout --detach 916143be64855ad570de5695fa16487040a4973c
go test ./internal/route/ -run TestRouteInsert -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/route/ -run TestRouteInsert -count=1 -v
=== RUN   TestRouteInsertAtTheFront
    insert_behavior_test.go:50: the route came out
          O-0009 取餐@Z-01 | O-0006 取餐@Z-02 | O-0006 取餐@Z-02
        want
          O-0009 取餐@Z-01 | O-0006 取餐@Z-02 | O-0006 送达@Z-02
        making room has to move the tail towards the back
    insert_behavior_test.go:54: the route holds 1 duplicated stop(s)
--- FAIL: TestRouteInsertAtTheFront (0.00s)
=== RUN   TestRouteInsertInTheMiddle
--- PASS: TestRouteInsertInTheMiddle (0.00s)
=== RUN   TestRouteInsertAtTheBack
--- PASS: TestRouteInsertAtTheBack (0.00s)
=== RUN   TestRouteInsertIntoAnEmptyRoute
--- PASS: TestRouteInsertIntoAnEmptyRoute (0.00s)
=== RUN   TestRouteInsertKeepsEveryStopThatWasThere
    insert_behavior_test.go:136: at 11:55 the route came out
          O-X | O-A
        want
          O-X | O-A | O-B | O-C | O-D | O-E
    insert_behavior_test.go:140: at 11:55 the route holds 4 duplicated stop(s): O-X 取餐@Z-01 | O-A 取餐@Z-01 | O-A 取餐@Z-01 | O-A 取餐@Z-01 | O-A 取餐@Z-01 | O-A 取餐@Z-01
    insert_behavior_test.go:136: at 12:05 the route came out
          O-A | O-X | O-B
        want
          O-A | O-X | O-B | O-C | O-D | O-E
    insert_behavior_test.go:140: at 12:05 the route holds 3 duplicated stop(s): O-A 取餐@Z-01 | O-X 取餐@Z-01 | O-B 取餐@Z-02 | O-B 取餐@Z-02 | O-B 取餐@Z-02 | O-B 取餐@Z-02
    insert_behavior_test.go:136: at 12:15 the route came out
          O-A | O-B | O-X | O-C
        want
          O-A | O-B | O-X | O-C | O-D | O-E
    insert_behavior_test.go:140: at 12:15 the route holds 2 duplicated stop(s): O-A 取餐@Z-01 | O-B 取餐@Z-02 | O-X 取餐@Z-01 | O-C 取餐@Z-03 | O-C 取餐@Z-03 | O-C 取餐@Z-03
    insert_behavior_test.go:136: at 12:25 the route came out
          O-A | O-B | O-C | O-X | O-D
        want
          O-A | O-B | O-C | O-X | O-D | O-E
    insert_behavior_test.go:140: at 12:25 the route holds 1 duplicated stop(s): O-A 取餐@Z-01 | O-B 取餐@Z-02 | O-C 取餐@Z-03 | O-X 取餐@Z-01 | O-D 取餐@Z-04 | O-D 取餐@Z-04
--- FAIL: TestRouteInsertKeepsEveryStopThatWasThere (0.00s)
=== RUN   TestRouteInsertDoesNotTouchTheRouteItCameFrom
--- PASS: TestRouteInsertDoesNotTouchTheRouteItCameFrom (0.00s)
=== RUN   TestRouteInsertOfAWholeOrder
    insert_behavior_test.go:178: the route came out
          O-0009 取餐@Z-01 | O-0009 送达@Z-01 | O-0006 取餐@Z-02 | O-0006 取餐@Z-02
        want
          O-0009 取餐@Z-01 | O-0009 送达@Z-01 | O-0006 取餐@Z-02 | O-0006 送达@Z-02
    insert_behavior_test.go:184: the route holds 1 duplicated stop(s)
--- FAIL: TestRouteInsertOfAWholeOrder (0.00s)
=== RUN   TestRouteInsertBuildsTheSameRouteWhateverTheOrder
    insert_behavior_test.go:216: inserting one at a time gave
          O-A 取餐@Z-01 | O-B 取餐@Z-02 | O-A 送达@Z-01 | O-A 送达@Z-01 | O-A 送达@Z-01 | O-A 送达@Z-01
        building at once gave
          O-A 取餐@Z-01 | O-B 取餐@Z-02 | O-A 送达@Z-01 | O-C 取餐@Z-03 | O-B 送达@Z-02 | O-C 送达@Z-03
    insert_behavior_test.go:223: the route holds 3 duplicated stop(s)
--- FAIL: TestRouteInsertBuildsTheSameRouteWhateverTheOrder (0.00s)
=== RUN   TestRouteInsertOfALongRoute
    insert_behavior_test.go:243: the route holds 18 duplicated stop(s): O-T 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01
    insert_behavior_test.go:249: the route covers 2 order(s), want 20
    insert_behavior_test.go:252: the final stop is O-S, want O-A: the stop that was there first must survive
--- FAIL: TestRouteInsertOfALongRoute (0.00s)
=== RUN   TestRouteInsertThenRemove
    insert_behavior_test.go:270: after taking the order off again the route is
          O-0006 取餐@Z-02 | O-0006 取餐@Z-02
        want
          O-0006 取餐@Z-02 | O-0006 送达@Z-02
--- FAIL: TestRouteInsertThenRemove (0.00s)
=== RUN   TestRouteInsertMetres
--- PASS: TestRouteInsertMetres (0.00s)
=== RUN   TestRouteInsertRefusals
--- PASS: TestRouteInsertRefusals (0.00s)
FAIL
FAIL	songcan/internal/route	0.002s
FAIL

```

stderr：

```text
warning: internal/route/insert_behavior_test.go has type 100755, expected 100644
warning: internal/route/insert_behavior_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/route/ -run TestRouteInsert -count=1 -v
=== RUN   TestRouteInsertAtTheFront
    insert_behavior_test.go:50: the route came out
          O-0009 取餐@Z-01 | O-0006 取餐@Z-02 | O-0006 取餐@Z-02
        want
          O-0009 取餐@Z-01 | O-0006 取餐@Z-02 | O-0006 送达@Z-02
        making room has to move the tail towards the back
    insert_behavior_test.go:54: the route holds 1 duplicated stop(s)
--- FAIL: TestRouteInsertAtTheFront (0.01s)
=== RUN   TestRouteInsertInTheMiddle
--- PASS: TestRouteInsertInTheMiddle (0.00s)
=== RUN   TestRouteInsertAtTheBack
--- PASS: TestRouteInsertAtTheBack (0.00s)
=== RUN   TestRouteInsertIntoAnEmptyRoute
--- PASS: TestRouteInsertIntoAnEmptyRoute (0.00s)
=== RUN   TestRouteInsertKeepsEveryStopThatWasThere
    insert_behavior_test.go:136: at 11:55 the route came out
          O-X | O-A
        want
          O-X | O-A | O-B | O-C | O-D | O-E
    insert_behavior_test.go:140: at 11:55 the route holds 4 duplicated stop(s): O-X 取餐@Z-01 | O-A 取餐@Z-01 | O-A 取餐@Z-01 | O-A 取餐@Z-01 | O-A 取餐@Z-01 | O-A 取餐@Z-01
    insert_behavior_test.go:136: at 12:05 the route came out
          O-A | O-X | O-B
        want
          O-A | O-X | O-B | O-C | O-D | O-E
    insert_behavior_test.go:140: at 12:05 the route holds 3 duplicated stop(s): O-A 取餐@Z-01 | O-X 取餐@Z-01 | O-B 取餐@Z-02 | O-B 取餐@Z-02 | O-B 取餐@Z-02 | O-B 取餐@Z-02
    insert_behavior_test.go:136: at 12:15 the route came out
          O-A | O-B | O-X | O-C
        want
          O-A | O-B | O-X | O-C | O-D | O-E
    insert_behavior_test.go:140: at 12:15 the route holds 2 duplicated stop(s): O-A 取餐@Z-01 | O-B 取餐@Z-02 | O-X 取餐@Z-01 | O-C 取餐@Z-03 | O-C 取餐@Z-03 | O-C 取餐@Z-03
    insert_behavior_test.go:136: at 12:25 the route came out
          O-A | O-B | O-C | O-X | O-D
        want
          O-A | O-B | O-C | O-X | O-D | O-E
    insert_behavior_test.go:140: at 12:25 the route holds 1 duplicated stop(s): O-A 取餐@Z-01 | O-B 取餐@Z-02 | O-C 取餐@Z-03 | O-X 取餐@Z-01 | O-D 取餐@Z-04 | O-D 取餐@Z-04
--- FAIL: TestRouteInsertKeepsEveryStopThatWasThere (0.00s)
=== RUN   TestRouteInsertDoesNotTouchTheRouteItCameFrom
--- PASS: TestRouteInsertDoesNotTouchTheRouteItCameFrom (0.00s)
=== RUN   TestRouteInsertOfAWholeOrder
    insert_behavior_test.go:178: the route came out
          O-0009 取餐@Z-01 | O-0009 送达@Z-01 | O-0006 取餐@Z-02 | O-0006 取餐@Z-02
        want
          O-0009 取餐@Z-01 | O-0009 送达@Z-01 | O-0006 取餐@Z-02 | O-0006 送达@Z-02
    insert_behavior_test.go:184: the route holds 1 duplicated stop(s)
--- FAIL: TestRouteInsertOfAWholeOrder (0.00s)
=== RUN   TestRouteInsertBuildsTheSameRouteWhateverTheOrder
    insert_behavior_test.go:216: inserting one at a time gave
          O-A 取餐@Z-01 | O-B 取餐@Z-02 | O-A 送达@Z-01 | O-A 送达@Z-01 | O-A 送达@Z-01 | O-A 送达@Z-01
        building at once gave
          O-A 取餐@Z-01 | O-B 取餐@Z-02 | O-A 送达@Z-01 | O-C 取餐@Z-03 | O-B 送达@Z-02 | O-C 送达@Z-03
    insert_behavior_test.go:223: the route holds 3 duplicated stop(s)
--- FAIL: TestRouteInsertBuildsTheSameRouteWhateverTheOrder (0.00s)
=== RUN   TestRouteInsertOfALongRoute
    insert_behavior_test.go:243: the route holds 18 duplicated stop(s): O-T 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01 | O-S 取餐@Z-01
    insert_behavior_test.go:249: the route covers 2 order(s), want 20
    insert_behavior_test.go:252: the final stop is O-S, want O-A: the stop that was there first must survive
--- FAIL: TestRouteInsertOfALongRoute (0.00s)
=== RUN   TestRouteInsertThenRemove
    insert_behavior_test.go:270: after taking the order off again the route is
          O-0006 取餐@Z-02 | O-0006 取餐@Z-02
        want
          O-0006 取餐@Z-02 | O-0006 送达@Z-02
--- FAIL: TestRouteInsertThenRemove (0.00s)
=== RUN   TestRouteInsertMetres
--- PASS: TestRouteInsertMetres (0.00s)
=== RUN   TestRouteInsertRefusals
--- PASS: TestRouteInsertRefusals (0.00s)
FAIL
FAIL	songcan/internal/route	0.090s
FAIL

```

stderr：

```text
warning: internal/route/insert_behavior_test.go has type 100755, expected 100644
warning: internal/route/insert_behavior_test.go has type 100755, expected 100644

```

## 通过条件

通过标准：
1. 定向复现命令在修复后全部通过：go test ./internal/route/ -run TestRouteInsert -count=1 -v
2. 全量回归通过：go test ./... -count=1（本仓库全量可跑，未做范围收敛）
3. go build ./...、go vet ./... 与 go test ./... 均通过
4. 仓库自带的 Dockerfile 仍可 docker build --target runtime 成功并 docker run <image> overview 起来
5. 断言的是公开行为：在最前面插入后路线逐项等于 [新站点, O-0006 取餐, O-0006 送达] 且重复站点为 0、5 个站点的路线在 6 个插入位置上逐一给出正确顺序且每次重复站点都是 0、一次插两个站点后路线逐项等于 [O-0009 取餐, O-0009 送达, O-0006 取餐, O-0006 送达] 且先取后送成立、6 个站点一个一个插与一次性建出来的路线逐项相同、20 个站点每次插最前面后覆盖 20 张单且最先放进去的排在最后一位、插入不改动来源路线、插完再删回到插入前、路线始终按应到时刻有序，以及里程计算与五条拒绝路径
6. 不得通过修改或跳过测试、放宽断言使结果变绿
7. 不得靠「插完之后再排一次序」或「插完之后去重」来掩盖：用例断言插入后站点数恰好多 1 且原有站点逐一都在，被覆盖丢掉的站点排序与去重都补不回来
8. 不得改动 internal/store 的路线存取来迁就：那部分是对的，用例已在 internal/store 单独覆盖（进出都是拷贝）
