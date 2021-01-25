## 介绍

ebit 是基于 bit 官方定制开发的分支，完全兼容 bit 官方功能。

定制版内，我们主要解决了以下 bug 及新增了 feat：

+ [在 index.ts 链接文件内添加 export default（bit 官方生成的 index.ts 里不会 export default 会导致 default 丢失）](https://github.com/teambit/bit/issues/3071), [commit](https://github.com/gogoyqj/ebit/commit/9dc42b5670abb94c863504c73918d2eff78b12bc)
+ [可配置是否将消费组件写到 dependencies 依赖（写入依赖，执行 npm i 时会安装通过 bit 引入的组件，可能因为找不到 @bit/* 报错、安装失败）](https://github.com/teambit/bit/issues/3126), [commit](https://github.com/gogoyqj/ebit/commit/af48a5317a6224e6c22e03b6bec27c148d7bca94)
+ 为 link less 组件添加 package.json（将 less 包装成 npm）， [commit](https://github.com/gogoyqj/ebit/commit/0ec129553c00aa03db532066c87ec50092a761ac)
+ 增加私有化部署版本权限控制（通过管理系统，控制组件的写权限），[commit](https://github.com/gogoyqj/ebit/commit/7f3e9144c90eaf5eb8eb4511eb9160402b014acc)

达成 [ebit 工作流](https://mp.weixin.qq.com/s?__biz=MzI3NDk1MzE4NA==&mid=2247483795&idx=1&sn=cb8d3d9cbe237c15169dc7459801726c&chksm=eb0d671cdc7aee0a61d19a1dffb48b64a494a7a7660cada246a5fede5bf1a8af41b1bf508538&scene=178&cur_album_id=1449544241453318144#rd)

## 安装

```
npm i -g ebit-bin
```

## 使用

### 消费组件

#### 引入特定版本

```
eb import --skip-npm-install --override --skip-save-dependencies my-test/namespace/id@[version]
```

简写为：
```
ebi my-test/namespace/id@[version]
```

#### 引入最新版本

```
eb import --skip-npm-install --override --skip-save-dependencies my-test/namespace/id
```

简写为：
```
ebi my-test/namespace/id
```

#### 切换到特定版本

```
eb checkout --skip-npm-install --skip-save-dependencies (version) my-test/namespace/id
```

简写为：
```
ebc (version) my-test/namespace/id
```

#### 合并

```
eb merge (version) my-test/namespace/id
```

### 安装.bitmap 内所有被消费的组件

```
ebi
```

注意：试用 `ebi` 安装组件时，如果组件不是安装在 bitConfig 指定的 `componentsDefaultDirectory` 目录内，`ebi` 则会判定该组件是定制性组件，会使用 '--merge ours' 合并代码；否则则会使用 `--override` 拉取远端最新代码

### 其他命令

同[bit 官方](https://docs.bit.dev/docs/add-and-isolate-components)，只是把 `bit` 替换成 `eb`