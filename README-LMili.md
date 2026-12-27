# AuraSkills — LMili 适配版

- 原仓：https://github.com/Archy-X/AuraSkills （克隆时 HEAD `b509512`，2026-12-19，版本 2.4.2）
- 协议：GPL-3.0，保留原仓 `LICENSE.md` 与署名
- 上游已有 Folia 支持：全部调度收敛到 `BukkitScheduler`
  （common 的 `Scheduler` 抽象），内部用 FoliaLib 按
  entity/location/global/async 分发，Folia 检测走 FoliaLib。
  技能/属性/mana 等周期任务都经此路径，无直调
  `Bukkit.getScheduler()`/`BukkitRunnable` 的主代码。
  LMili 基于 Folia，FoliaLib 检测在 LMili 上应命中 Folia 路径；
  本适配保留 Folia 路径，未引入 LMili 统一调度适配层。

## 改动清单

- 新增 `bukkit/src/main/resources/lmili.json`：id `lmili.auraskills`，
  通用插件声明 `"mainClass":"dev.aurelium.auraskills.bukkit.AuraSkills"`，
  trust `LOCAL`，dependencies `[]`，version `2.4.2`。随 bukkit 模块
  资源进 shadow jar 根目录。
- `bukkit/src/main/resources/plugin.yml`：已有 `folia-supported: true`，
  新增 `mili-supported: true`。
- `bukkit/build.gradle.kts`：新增
  `compileOnly("io.github.xucy10:lmili-api:26.2-R0.3")`
  （与已有 spigot-api compileOnly 双依赖，运行时由服务端提供）。
  注意上游 bukkit 模块 toolchain 为 JDK 21，lmili-api 为 JDK 25
  字节码且未被代码引用，CI 若因此报错需去掉该依赖。

## 已知限制（未改，如实记录）

- 自建线程池保留：common `Scheduler` 的 async cached 线程池与
  scheduled 线程池（executeAsync/scheduleAsync 走这里，不走
  Folia/LMili async scheduler）、`BackupProvider` 的虚拟线程
  executor、内嵌 bStats 线程。均未改走 LMili 统一调度。
- FoliaLib 随 jar shade 并 relocate，版本为上游的 0.5.1。

## 验证结果

- 仅静态核查：lmili.json 为合法 JSON 且 mainClass 类文件存在；
  plugin.yml 含 folia/mili-supported；workflow YAML 合法；
  主代码无直调 Bukkit scheduler。
- 按用户指令未做本地构建，构建与 jar 内含 lmili.json 由 CI
  （JDK 25，`bash gradlew :bukkit:shadowJar`，toolchain 21 由
  foojay-resolver 自动 provision）验证。
- 未做 LMili 实机运行验证，FoliaLib 检测在 LMili 上是否命中待实机确认。
