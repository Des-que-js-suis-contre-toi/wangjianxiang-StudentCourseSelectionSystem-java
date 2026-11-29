# 学生选课系统（最终考核项目）

> 对应招新标准 6.2 节「项目二：学生选课系统」。JDK 21，纯控制台，无第三方依赖。

## 一、运行

```
.\run.ps1     # PowerShell
.\run.bat     # cmd / 双击；run.ps1 被执行策略拦住时用这个
```

脚本编译 `src` 到 `out`，并以项目根目录为工作目录启动 `course.Main`。
数据文件 `courses.txt`、`students.txt` 生成在**当前工作目录**，所以请始终在 `FinalProject/` 下运行。

- 首次启动：没有数据文件时使用预置的 20 门课程 + 50 名学生（学号 2024001—2024050），无选课记录。
- 正常退出（菜单选 `0` 或输入流结束）：把最新课程人数和学生选课列表写回两个文件（tips：中途直接关掉窗口会把进程杀掉，导致选的课没有保存）。
- 中文显示：JDK 18+ 会跟随控制台代码页；万一乱码先 `chcp 65001`，或改用
  `java -Dstdout.encoding=UTF-8 -cp out course.Main`。

## 二、目录与职责

```text
FinalProject/
├── run.ps1 / run.bat                # 编译 + 运行
├── README.md                        # 本文件（提交材料的一部分）
├── courses.txt / students.txt       # 首次运行后生成的数据文件（本地数据，不提交）
└── src/course/
    ├── Main.java                    # 入口：加载 → 重建人数 → 菜单 → 正常退出保存
    ├── model/
    │   ├── Course.java              # 课程实体：学分/容量校验，人数只能由 enrollOne/dropOne 修改
    │   ├── Student.java             # 学生实体：学号 + 已选课程（LinkedHashSet，去重 + O(1) 判重）
    │   └── TimeSlot.java            # 值对象：「周一第3-4节」解析 + 冲突判断
    ├── store/
    │   ├── CourseCatalog.java       # 20 门预置课程
    │   └── DataStore.java           # 两个文本文件的读写、坏行容错、BOM 清理
    ├── service/
    │   ├── CourseService.java       # 浏览排序、选课、退课、课表、启动重算人数
    │   └── EnrollmentException.java # 选课/退课的可预期失败（受检异常）
    └── ui/
        └── ConsoleApp.java          # 登录 + 菜单 + 输入容错（EOF 安全退出）
```



## 三、数据文件格式

```text
courses.txt    编号,名称,学分,时间,容量,已选人数        每行一门课程，`#` 开头为注释
students.txt   学号,课程编号1,课程编号2...              每行一名学生，没选课就只写学号
```

- 编码 UTF-8；读取时容忍 `,` `，` `、` 三种分隔符、容忍 BOM、坏行跳过并提示；
- 写入时固定用半角逗号；
- **人数是派生数据**：`students.txt` 是唯一真相，启动时按学生记录重算。

## 四、设计说明

- 分层：UI 只做输入输出，业务规则在 CourseService，实体自己保证人数不为负、不超容量。
- 人数以 students.txt 为准：启动时清零后按学生记录重算，所以手改 courses.txt 的人数没有意义。
- 用户能预期的失败（课不存在、满员、重复、冲突）用受检异常 EnrollmentException，UI 只打印提示。
- 课程编号统一 trim + 转大写，输入 cs202 能命中 CS202。
- 浏览按「学分降序、同分按编号升序」；课表按「星期、开始节次」升序。

## 五、自测结果

| 场景 | 结果 |
| --- | --- |
| 学号 2024 / abc / 2024051 | 提示后重试，不崩 |
| 菜单输入 9 / 空行 | 无效选项 |
| cs202 前后空格 + 小写 | 命中 CS202 |
| 重复选同一门 | 已选过 |
| EN101 与 CS202（同为周三1-2节） | 冲突提示 |
| CS304 满员后选 | 课程已满 |
| 退未选 / 退不存在 | 两种提示 |
| 空课表 | 本学期你还没有选课 |
| students.txt 加一行 `,` | 跳过并提示，不崩 |
| 重启 | 人数与课表一致，无警告 |