# 项目源码分析指南

> 本文档定义了从不同技术栈项目中提取课程论文所需信息的标准化流程和判定规则。

---

## 1. 技术栈识别矩阵

系统通过扫描项目根目录下的构建文件来识别技术栈，识别优先级按以下顺序排列。

### 1.1 Java/Maven 项目

**识别特征文件**：
- `pom.xml`（必须存在）

**构建命令**：
- `mvn compile`：编译项目
- `mvn test`：运行测试
- `mvn package`：打包

**关键依赖标签（在 `<dependencies>` 中检索）**：
| 依赖 `groupId:artifactId` | 推断信息 |
|---|---|
| `org.springframework.boot:spring-boot-starter-web` | Web 后端框架（Spring Boot） |
| `org.springframework.boot:spring-boot-starter-data-jpa` | ORM（JPA/Hibernate） |
| `org.mybatis.spring.boot:mybatis-spring-boot-starter` | ORM（MyBatis） |
| `com.baomidou:mybatis-plus-boot-starter` | ORM（MyBatis-Plus） |
| `mysql:mysql-connector-java` | 数据库（MySQL） |
| `org.postgresql:postgresql` | 数据库（PostgreSQL） |
| `com.oracle.database.jdbc:ojdbc8` | 数据库（Oracle） |
| `com.h2database:h2` | 数据库（H2，通常为开发/测试用） |
| `org.springframework.boot:spring-boot-starter-security` | 安全框架（Spring Security） |
| `org.springframework.boot:spring-boot-starter-thymeleaf` | 模板引擎（Thymeleaf，暗示全栈 Web） |

**实体类路径**（按优先级搜索）：
1. `src/main/java/**/entity/**/*.java`
2. `src/main/java/**/domain/**/*.java`
3. `src/main/java/**/model/**/*.java`
4. `src/main/java/**/pojo/**/*.java`

**Spring 入口层识别**：
- `@RestController` 注解 → REST API 控制器
- `@Controller` 注解 → MVC 控制器（可能返回视图）
- `@Service` 注解 → 业务逻辑层
- `@Repository` / `@Mapper` 注解 → 数据访问层

---

### 1.2 Java/Gradle 项目

**识别特征文件**：
- `build.gradle` 或 `build.gradle.kts`（必须存在）

**构建命令**：
- `gradle build`：构建项目
- `gradle test`：运行测试

**关键依赖标签**：
与 Maven 项目相同的依赖推断规则，但在 `dependencies { }` 块中以 `implementation 'groupId:artifactId:version'` 形式出现。

**实体类路径与入口层识别**：与 Maven 项目一致（见 1.1）。

---

### 1.3 Python 项目

**识别特征文件**（任一即可）：
- `requirements.txt`
- `setup.py`
- `setup.cfg`
- `pyproject.toml`

**构建命令**：
- `pip install -r requirements.txt`：安装依赖
- `python manage.py runserver`：Django 启动
- `flask run` / `uvicorn main:app`：Flask/FastAPI 启动

**关键依赖**：
| 依赖包名 | 推断信息 |
|---|---|
| `django` | Web 框架（Django） |
| `djangorestframework` | REST API 框架（DRF） |
| `flask` | Web 框架（Flask） |
| `fastapi` | Web 框架（FastAPI） |
| `sqlalchemy` | ORM |
| `django-orm` | ORM（Django 内置） |
| `pymongo` | 数据库（MongoDB） |
| `psycopg2` | 数据库（PostgreSQL，适配器） |
| `mysqlclient` / `pymysql` | 数据库（MySQL，适配器） |
| `redis` / `django-redis` | 缓存（Redis） |
| `celery` | 异步任务队列 |
| `jinja2` | 模板引擎（暗示全栈 Web） |

**实体类路径**：`**/models.py`

---

### 1.4 Node.js/TypeScript 项目

**识别特征文件**：
- `package.json`（必须存在）

**构建命令**：
- `npm install` / `yarn`：安装依赖
- `npm run build`：构建
- `npm test`：运行测试

**关键依赖（在 `dependencies` 中检索）**：
| 依赖包名 | 推断信息 |
|---|---|
| `express` | Web 框架（Express.js） |
| `@nestjs/core` | Web 框架（NestJS） |
| `next` | 全栈框架（Next.js） |
| `react` / `vue` / `angular` | 前端框架 |
| `prisma` / `@prisma/client` | ORM（Prisma） |
| `typeorm` | ORM（TypeORM） |
| `sequelize` | ORM（Sequelize） |
| `mongoose` | ODM（MongoDB） |
| `mysql2` / `pg` | 数据库驱动（MySQL / PostgreSQL） |
| `ejs` / `pug` / `handlebars` | 模板引擎（暗示全栈） |
| `passport` | 认证中间件 |
| `jsonwebtoken` | JWT 认证 |

**实体类路径**：
1. `prisma/schema.prisma`（Prisma ORM）
2. `src/**/models/**/*.{js,ts}`
3. `src/**/entities/**/*.{js,ts}`
4. `src/**/entity/**/*.{js,ts}`

**入口层识别**：
- Express：`app.get/post/put/delete(...)` 路由定义
- NestJS：`@Controller()` 装饰器 + `@Get/@Post` 方法装饰器
- Next.js：`pages/` 或 `app/` 目录下的页面文件

---

### 1.5 Go 项目

**识别特征文件**：
- `go.mod`（必须存在）

**构建命令**：
- `go build ./...`：构建
- `go test ./...`：运行测试

**关键依赖（在 `require` 块中检索）**：
| 模块路径 | 推断信息 |
|---|---|
| `github.com/gin-gonic/gin` | Web 框架（Gin） |
| `github.com/labstack/echo` | Web 框架（Echo） |
| `github.com/gorilla/mux` | 路由（Gorilla Mux） |
| `gorm.io/gorm` | ORM（GORM） |
| `github.com/go-sql-driver/mysql` | 数据库驱动（MySQL） |
| `github.com/lib/pq` | 数据库驱动（PostgreSQL） |
| `go.mongodb.org/mongo-driver` | 数据库驱动（MongoDB） |
| `github.com/golang-jwt/jwt` | JWT 认证 |
| `html/template` | 模板引擎（标准库，暗示全栈） |

**实体类路径**：`**/models/**/*.go` 或 `**/domain/**/*.go` 下的 `struct` 定义

**入口层识别**：
- `router.GET("/path", handler)` 等路由注册语句
- `gin.Default()` / `echo.New()` 等框架初始化

---

### 1.6 C#/.NET 项目

**识别特征文件**：
- `*.csproj`（项目文件，必须存在）
- `*.sln`（解决方案文件，可选）

**构建命令**：
- `dotnet build`：构建
- `dotnet test`：运行测试

**关键依赖（在 `<PackageReference>` 中检索）**：
| NuGet 包名 | 推断信息 |
|---|---|
| `Microsoft.AspNetCore.App` | Web 框架（ASP.NET Core） |
| `Microsoft.EntityFrameworkCore` | ORM（EF Core） |
| `Microsoft.EntityFrameworkCore.SqlServer` | 数据库（SQL Server） |
| `Npgsql.EntityFrameworkCore.PostgreSQL` | 数据库（PostgreSQL） |
| `Pomelo.EntityFrameworkCore.MySql` | 数据库（MySQL） |
| `Dapper` | 微型 ORM |
| `Microsoft.AspNetCore.Identity` | 认证 |
| `Microsoft.AspNetCore.Authentication.JwtBearer` | JWT 认证 |

**实体类路径**：
1. `**/Models/**/*.cs`
2. `**/Entities/**/*.cs`
3. `**/Domain/**/*.cs`

**入口层识别**：
- 类名以 `Controller` 结尾且继承 `ControllerBase` 或 `Controller`

---

### 1.7 Rust 项目

**识别特征文件**：
- `Cargo.toml`（必须存在）

**构建命令**：
- `cargo build`：构建
- `cargo test`：运行测试

**关键依赖（在 `[dependencies]` 中检索）**：
| Crate 名称 | 推断信息 |
|---|---|
| `actix-web` | Web 框架（Actix Web） |
| `rocket` | Web 框架（Rocket） |
| `axum` | Web 框架（Axum） |
| `diesel` | ORM（Diesel） |
| `sqlx` | 异步 SQL 工具包 |
| `serde` / `serde_json` | 序列化 |
| `tokio` | 异步运行时 |
| `tera` / `askama` | 模板引擎（暗示全栈） |

**实体类路径**：`src/**/models.rs` 或 `src/**/entities/**/*.rs`

---

### 1.8 不支持的技术栈降级策略

当无法识别任何已知构建文件时，执行以下降级流程：

1. **输出识别失败信息**：
   ```
   [技术栈识别失败] 未在项目根目录下找到以下任一构建文件：
   - pom.xml (Maven)
   - build.gradle / build.gradle.kts (Gradle)
   - requirements.txt / setup.py / pyproject.toml (Python)
   - package.json (Node.js)
   - go.mod (Go)
   - *.csproj (*.sln) (.NET)
   - Cargo.toml (Rust)
   ```

2. **提示用户手动指定**：
   - 编程语言（必填）
   - Web 框架（如已知，选填）
   - ORM 框架（如已知，选填）
   - 数据库类型（如已知，选填）

3. **设置手动模式标志**：`analysis_mode = "manual"`，后续分析步骤将跳过自动识别，依赖用户提供的信息。

---

## 2. 项目类型分类算法

### 2.1 判定规则

按以下优先级从上到下判定，命中即停止：

| 优先级 | 项目类型 | 判定条件 | 典型场景 |
|---|---|---|---|
| 1 | **Web 全栈** | 同时满足：①存在 Controller/Handler 入口 ②存在 HTML 模板文件（`.html` / `.ejs` / `.pug` / `.hbs` / `.jsp` / `.thymeleaf` 等） | Spring Boot + Thymeleaf、Express + EJS、Django + Templates |
| 2 | **Web 后端** | 存在 Controller/Handler 入口，但无 HTML 模板文件 | Spring Boot REST API、Express JSON API、FastAPI、Gin API |
| 3 | **纯前端** | 仅有 HTML/CSS/JS/TS 文件，无后端框架入口 | 纯 React/Vue/Angular 项目、静态网站 |
| 4 | **CLI 工具** | 存在 `main()` 入口，但无 HTTP 服务启动逻辑（`app.listen()` / `http.ListenAndServe()` 等） | 命令行工具、数据迁移脚本、批处理 |
| 5 | **数据分析** | 仅包含数据处理脚本或 Jupyter Notebook（`.ipynb`） | 数据处理、机器学习训练脚本、分析报告 |
| 6 | **移动端** | 存在 `AndroidManifest.xml`（Android）或 `Info.plist`（iOS） | Android/iOS App、React Native、Flutter |
| 7 | **未知** | 以上条件均不满足 | 降级至手动模式 |

### 2.2 补充说明

- **全栈判断的额外信号**：依赖中存在 `thymeleaf`、`ejs`、`pug`、`jinja2`、`tera` 等模板引擎，也是全栈 Web 的判定依据。
- **数据分析判断**：目录中存在 `.ipynb` 文件或大量数据处理脚本（文件名含 `etl`、`clean`、`process`、`train` 等关键词）。
- **CLI 与 Web 后端区分**：检查 `main()` 函数中是否调用了 `app.Run()` / `app.listen()` / `http.ListenAndServe()` 等方法，若没有则为 CLI。

---

## 3. 模块识别算法

模块识别是论文"系统功能结构"章节的核心数据来源。

### 3.1 从入口层提取业务模块

**Step 1：定位所有入口层类/文件**

根据框架类型，搜索入口层：

| 框架 | 入口层定位方式 |
|---|---|
| Spring Boot | 搜索 `@RestController` 和 `@Controller` 注解的 `.java` 文件 |
| Django | 遍历每个 app 目录下的 `views.py`（结合 `urls.py` 确认路由路径） |
| Flask | 搜索 `@app.route` 或 `@blueprint.route` 装饰的函数 |
| Express | 搜索 `app.get(`、`app.post(`、`app.put(`、`app.delete(` 路由定义行 |
| NestJS | 搜索 `@Controller(...)` 装饰的类 |
| Gin | 搜索 `router.GET(`、`router.POST(` 等路由注册行 |
| ASP.NET | 搜索类名以 `Controller` 结尾的 `.cs` 文件 |

**Step 2：提取模块名**

- 从入口类/文件的**路径**或**类名**中提取模块名
- 去掉常见后缀：`Controller`、`Handler`、`View`、`Views`、`Api`
- 示例：
  - `UserController.java` → 模块名：`用户管理 (User)`
  - `src/app/product/product.controller.ts` → 模块名：`产品管理 (Product)`
  - `views/order_views.py` → 模块名：`订单管理 (Order)`
  - `controllers/AdminDashboardController.cs` → 模块名：`管理后台 (Admin Dashboard)`

**Step 3：统计每个模块的入口数量**

- 同一模块下若有多个入口类（如 `UserController`、`UserProfileController`），合并为一个模块
- 记录每个模块包含的 API 路径数量（来自路由定义）

### 3.2 模块优先级排序规则

从用户/论文可读性角度，按以下优先级排序：

| 优先级 | 模块类别 | 判定关键词（类名/路径含） | 示例 |
|---|---|---|---|
| 1 | 用户/认证模块 | `auth`、`login`、`user`、`account`、`profile`、`register` | 登录注册、用户管理、权限管理 |
| 2 | 核心业务实体模块 | 根据项目具体业务领域的关键词判断，如 `product`、`order`、`article`、`course` 等 | 商品管理、订单管理、文章管理 |
| 3 | 交易/流程/工作流模块 | `order`、`payment`、`transaction`、`workflow`、`approval` | 下单流程、支付流程、审批流程 |
| 4 | 辅助/统计模块 | `admin`、`dashboard`、`report`、`statistics`、`log`、`system`、`config` | 管理后台、数据统计、系统配置 |

### 3.3 不同框架的入口层识别（详细示例）

#### Spring Boot

```java
// 识别 @RestController 或 @Controller 注解
@RestController
@RequestMapping("/api/users")    // ← 提取模块名："用户管理 (Users)"
public class UserController { ... }
```

#### Django

```python
# urls.py 中的路由配置
path('api/products/', views.ProductListView.as_view())  # ← 提取模块名："产品管理 (Products)"
```

#### Flask

```python
# 搜索 @app.route 或 @blueprint.route
@app.route('/api/orders', methods=['GET'])  # ← 提取模块名："订单管理 (Orders)"
def get_orders(): ...
```

#### Express.js

```javascript
// 搜索 app.get/post 等路由定义
app.get('/api/articles', articleController.list)  // ← 提取模块名："文章管理 (Articles)"
```

#### Gin (Go)

```go
// 搜索 router.GET/POST 等路由注册
router.GET("/api/courses", handler.ListCourses)  // ← 提取模块名："课程管理 (Courses)"
```

#### ASP.NET Core

```csharp
// 搜索 Controller 后缀的类
[Route("api/[controller]")]
public class StudentsController : ControllerBase  // ← 提取模块名："学生管理 (Students)"
{ ... }
```

---

## 4. 数据层分析步骤

数据层分析用于生成论文的"数据库设计"章节。

### 4.1 数据库类型识别

**搜索策略**（按优先级）：
1. 扫描配置文件中的数据库连接字符串：
   - `application.properties` / `application.yml`（Spring Boot）
   - `.env` / `.env.local` / `.env.production`（通用）
   - `settings.py`（Django）
   - `config.yml` / `config.json`（通用）
   - `appsettings.json` / `appsettings.Development.json`（.NET）

2. 解析连接字符串或配置键：
   - `jdbc:mysql://...` → MySQL
   - `jdbc:postgresql://...` → PostgreSQL
   - `mongodb://...` → MongoDB
   - `redis://...` → Redis
   - `DATABASE_URL=postgres://...` → PostgreSQL
   - `DB_CONNECTION=mysql` → MySQL（Laravel/PHP）
   - `"DefaultConnection": "Server=..."` → SQL Server（.NET）
   - `sqlite:///...` → SQLite

3. 若配置文件缺失，从 ORM 依赖反推数据库类型（见 4.2）。

4. 若以上均无法确定，标注 `[数据库类型未检测到，请手动补充]`。

### 4.2 ORM 框架识别

**搜索依赖文件中的 ORM 特征依赖**：

| ORM 框架 | 依赖特征 | 适用语言 |
|---|---|---|
| JPA / Hibernate | `spring-boot-starter-data-jpa` | Java |
| MyBatis | `mybatis-spring-boot-starter` | Java |
| MyBatis-Plus | `mybatis-plus-boot-starter` | Java |
| Django ORM | Django 项目自带（`django.db.models`） | Python |
| SQLAlchemy | `sqlalchemy` | Python |
| Prisma | `prisma` / `@prisma/client` | Node.js/TS |
| TypeORM | `typeorm` | Node.js/TS |
| Sequelize | `sequelize` | Node.js/TS |
| Mongoose | `mongoose` | Node.js/TS |
| GORM | `gorm.io/gorm` | Go |
| Entity Framework Core | `Microsoft.EntityFrameworkCore` | C# |
| Dapper | `Dapper` | C# |
| Diesel | `diesel` | Rust |
| SQLx | `sqlx` | Rust |

**ORM 未识别时**：
- 若项目直接使用 JDBC / `psycopg2` / `mysql2` 等底层驱动，则标注为"无 ORM，使用原生 SQL/Driver"
- 若完全无法识别，标注 `[ORM 框架未识别，请手动补充]`

### 4.3 实体类与数据库表的映射关系提取

**提取流程**：

1. **定位实体类文件**：根据 1.1~1.7 节中各技术栈的实体类路径规则，搜索所有实体类。

2. **解析字段信息**：
   - **Java (JPA)**：提取 `@Column`、`@Id`、`@GeneratedValue`、`@ManyToOne`、`@OneToMany` 注解
   - **Java (MyBatis)**：从 `resultMap` 或实体类的 getter/setter 推断
   - **Python (Django)**：解析 `models.CharField(...)`、`models.IntegerField(...)` 等字段定义
   - **Python (SQLAlchemy)**：解析 `Column(String(50))`、`Column(Integer)` 等
   - **Node.js (Prisma)**：解析 `schema.prisma` 中的 `model` 定义
   - **Node.js (TypeORM)**：解析 `@Entity()` 类中的 `@Column()` 装饰器
   - **Go (GORM)**：解析 `gorm:"column:xxx"` 标签
   - **C# (EF Core)**：解析实体类的 `[Column]` 特性

3. **输出格式示例**：

   ```
   实体类：User.java → 数据库表：t_user
   ├── id (Long, 主键, 自增)
   ├── username (String, 长度50, 非空, 唯一)
   ├── password (String, 长度255, 非空)
   ├── email (String, 长度100)
   ├── role (String, 长度20, 默认"USER")
   ├── created_at (LocalDateTime)
   └── updated_at (LocalDateTime)
   ```

4. **提取实体间关系**：
   - JPA 注解的关联映射（`@OneToMany`、`@ManyToOne`、`@ManyToMany`）
   - Prisma schema 中的 `@relation` 字段
   - Django ORM 中的 `ForeignKey`、`ManyToManyField`
   - 用于生成论文中的 ER 图描述

---

## 5. 外部集成识别

### 5.1 第三方 SDK 搜索策略

**搜索范围**：项目的依赖文件（`pom.xml` / `build.gradle` / `package.json` / `requirements.txt` / `go.mod` / `*.csproj` / `Cargo.toml`）

**排除标准**（以下类别不视为第三方 SDK）：
- 框架核心包（如 `spring-boot-starter-*`）
- ORM 驱动包（已在 4.2 中识别）
- 测试框架（`junit`、`pytest`、`jest`）
- 日志框架（`logback`、`log4j`、`winston`）
- 工具类库（`guava`、`commons-*`、`lodash`、`moment`）

**SDK 识别关键词**：
- 通信 SDK：`tencentcloud-sdk`、`aliyun-*`、`aws-sdk`、`azure-*`
- 支付 SDK：`alipay`、`wechatpay`、`wxpay`、`stripe`、`paypal`
- 短信/邮件 SDK：`aliyun-dysms`、`tencentcloud-sms`、`sendgrid`、`nodemailer`
- 地图 SDK：`amap`、`baidumap`、`google-maps`
- 存储 SDK：`aliyun-oss`、`qcloud-cos`、`aws-s3`、`minio`
- AI/ML SDK：`openai`、`langchain`、`tensorflow`
- 消息队列：`kafka`、`rabbitmq`、`rocketmq`、`pulsar`

### 5.2 支付/短信/云服务等模块识别

**全量搜索策略**：在项目全部源代码中按关键词搜索：

| 类别 | 搜索关键词 | 搜索模式 |
|---|---|---|
| 支付宝 | `AlipayClient`、`Alipay`、`alipay` | Java/其他 |
| 微信支付 | `WxPay`、`wechatpay`、`wxpay` | 通用 |
| 阿里云 | `com.aliyun`、`aliyun`、`Aliyun` | 通用 |
| 腾讯云 | `com.tencentcloudapi`、`tencentcloud` | 通用 |
| 华为云 | `com.huaweicloud`、`huaweicloud` | 通用 |
| 短信服务 | `sendSms`、`send_sms`、`SMS`、`sms` | 通用（函数名） |
| 邮件服务 | `sendMail`、`send_mail`、`JavaMailSender`、`nodemailer` | 通用（函数名+依赖） |
| OSS 存储 | `OSSClient`、`PutObject`、`oss.`、`cos.` | 通用 |
| 第三方登录 | `OAuth2`、`WeChatOAuth`、`wechat_login`、`github_login` | 通用 |

**输出格式**：
```
集成类型：支付
├── 支付宝支付（alipay-sdk-java v4.35.0）
└── 微信支付（wechatpay-java v0.2.12）

集成类型：云服务
├── 阿里云 OSS 对象存储（aliyun-sdk-oss v3.15.0）
└── 阿里云短信服务（aliyun-java-sdk-dysmsapi v2.0.0）
```

---

## 6. 测试代码检测

### 6.1 测试目录/文件识别

按以下目录顺序搜索：

1. `src/test/`（Java/Maven、Gradle 标准测试目录）
2. `tests/`（Python、Rust、部分 Node.js 项目）
3. `__tests__/`（Jest、部分 Node.js 项目）
4. `spec/`（Ruby、部分 Node.js 项目）
5. `test/`（Go、部分通用项目）

若上述目录均不存在，搜索文件名模式：
- `*Test*.java`、`*Tests*.java`
- `test_*.py`
- `*.test.js`、`*.test.ts`、`*.spec.js`、`*.spec.ts`
- `*_test.go`
- `*Test*.cs`
- `*_test.rs`

### 6.2 测试框架识别

| 测试框架 | 识别特征 | 语言 |
|---|---|---|
| JUnit 4 | `@Test` 注解 + `import org.junit.Test` | Java |
| JUnit 5 | `@Test` 注解 + `import org.junit.jupiter.api.Test` | Java |
| TestNG | `@Test` 注解 + `import org.testng.annotations.Test` | Java |
| pytest | 文件名 `test_*.py` + 函数名 `test_*` + `assert` 语句 | Python |
| unittest | `import unittest` + `class XxxTest(unittest.TestCase)` | Python |
| Jest | 文件名 `*.test.{js,ts}` 或 `*.spec.{js,ts}` + `describe`/`it` 块 | JavaScript/TypeScript |
| Mocha | `describe`/`it` 块 + `require('mocha')` | JavaScript/TypeScript |
| Go testing | 文件名 `*_test.go` + `import "testing"` + `func TestXxx(t *testing.T)` | Go |
| xUnit | `[Fact]` 或 `[Theory]` 特性 + `using Xunit` | C# |
| NUnit | `[Test]` 特性 + `using NUnit.Framework` | C# |
| MSTest | `[TestMethod]` 特性 + `using Microsoft.VisualStudio.TestTools.UnitTesting` | C# |
| Rust tests | `#[cfg(test)]` + `#[test]` 属性 | Rust |

**测试覆盖率统计**（可选）：
- 统计测试文件数与源文件数的比例
- 若无法确认测试存在，标注 `[未检测到测试代码]`

---

## 7. 异常情况降级策略

### 7.1 无构建文件的处理

**场景**：项目根目录下未找到任何已识别的构建文件。

**处理流程**：
1. 列出已扫描但未找到的文件清单
2. 输出提示信息：`[技术栈识别失败] 无法自动识别项目技术栈，请手动指定以下信息：`
3. 要求用户提供：①编程语言 ②Web 框架 ③ORM ④数据库类型
4. 设置 `analysis_mode = "manual"`，跳过后续自动识别步骤，直接在用户指定范围内分析

### 7.2 多模块/Monorepo 结构处理

**场景**：项目根目录下存在多个子模块（如 Maven 多模块、Gradle 多项目、npm workspace、Rust workspace）。

**处理策略**：

1. **识别主模块**：选择包含 `main()` 入口函数或 `Application.java` / `app.js` / `main.go` 的模块作为主模块

2. **模块分类**：
   - `{module-name}-api` / `{module-name}-web` / `{module-name}-server` → Web 层
   - `{module-name}-service` / `{module-name}-core` / `{module-name}-biz` → 业务逻辑层
   - `{module-name}-dao` / `{module-name}-repository` / `{module-name}-mapper` → 数据访问层
   - `{module-name}-common` / `{module-name}-util` → 公共工具层
   - `{module-name}-model` / `{module-name}-domain` / `{module-name}-entity` → 实体模型层

3. **论文输出策略**：
   - 优先分析 Web 层模块（含 Controller）
   - 次优先分析 Service 层模块
   - 从 Model 层模块提取实体类
   - 在多模块章节中说明架构分层

4. **若无法确定主模块**：列出所有模块并提示用户选择：
   ```
   [多模块项目检测] 检测到多个子模块，请选择要分析的主模块：
   1. module-api（包含 Controller）
   2. module-admin（包含后台管理 Controller）
   3. module-service（仅业务逻辑，无 Controller）
   ```

### 7.3 配置文件缺失的处理

**场景一：数据库配置缺失**

- 从 ORM 依赖反推数据库类型（如检测到 `mysql-connector-java` 则推断为 MySQL）
- 若 ORM 也无法确定，标注：`[数据库配置信息缺失，请人工补充]`

**场景二：启动端口配置缺失**

- 默认值推断（Spring Boot `8080`、Django `8000`、Express `3000`、Gin `8080`）
- 标注：`[端口配置信息缺失，已使用默认值推断]`

**场景三：应用名称/版本缺失**

- 从 `pom.xml` 的 `<artifactId>` + `<version>` 提取
- 从 `package.json` 的 `"name"` + `"version"` 提取
- 若所有来源都缺失，标注：`[应用名称未配置，请人工补充]`

### 7.4 通用标注格式

所有降级和缺失信息使用统一格式：

```
[类别] 具体缺失内容，请人工补充
```

| 标注类别 | 格式示例 |
|---|---|
| 配置信息缺失 | `[配置信息缺失] 数据库连接 URL 未在配置文件中找到，请人工补充` |
| 信息未检测到 | `[未检测到] 项目未包含测试代码` |
| 默认值推断 | `[默认推断] 端口配置缺失，默认使用 8080` |
| 手动指定 | `[手动指定] 技术栈无法自动识别，由用户指定为 Spring Boot + MySQL` |
