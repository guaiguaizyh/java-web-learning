# 基于Java的医生推荐系统

## 项目简介

这是一个基于Spring Boot开发的智能医生推荐系统，集成了混合推荐算法和AI智能客服功能。系统通过症状描述智能匹配推荐合适的科室和医生，为用户提供便捷的医疗咨询体验。

## 技术栈

### 后端技术
- **Java 17** - 核心开发语言
- **Spring Boot 3.2.3** - 应用框架
- **Spring Security** - 安全认证（JWT）
- **MyBatis-Plus 3.5.5** - 持久层框架
- **MySQL 8.0** - 数据库
- **Druid 1.2.19** - 数据库连接池
- **Lombok 1.18.26** - 代码简化
- **Swagger 2.9.2** - API文档
- **阿里云OSS** - 文件存储
- **Apache HttpClient** - HTTP客户端
- **Jackson** - JSON处理

### 核心功能

1. **智能医生推荐系统**
   - 混合推荐算法（协同过滤 + 基于内容）
   - 症状-科室智能匹配
   - 基于用户评价的评分排序

2. **AI智能客服**
   - 集成智谱清言GLM-4大模型
   - 自然语言处理
   - 症状描述理解和医生推荐

3. **用户管理**
   - 用户注册/登录
   - 个人资料管理
   - 角色权限管理（用户/管理员）

4. **医生信息管理**
   - 医生档案（姓名、职称、科室、医院等）
   - 专家领域管理
   - 职位分类
   - 医生评价系统

5. **科室管理**
   - 科室分类
   - 科室介绍

6. **统计分析**
   - 用户满意度分析
   - 推荐效果统计

## 数据库设计

### 核心数据表

| 表名 | 说明 |
|------|------|
| `t_user` | 用户表 |
| `t_admin` | 管理员表 |
| `doctor` | 医生信息表 |
| `department` | 科室表 |
| `positions` | 职位表 |
| `symptom` | 症状表 |
| `expertise` | 专家领域表 |
| `doctor_expertise` | 医生-专家领域关联表 |
| `symptom_expertise` | 症状-专家领域关联表 |
| `doctor_review` | 医生评价表 |
| `satisfaction_analysis` | 满意度分析表 |
| `doctor_recommend` | 推荐记录表 |

### 核心实体类

- **Doctor** - 医生实体
- **User** - 用户实体
- **Department** - 科室实体
- **Positions** - 职位实体
- **Symptom** - 症状实体
- **Expertise** - 专家领域实体
- **DoctorReview** - 医生评价实体

## 核心功能模块

### 控制器层

| 控制器 | 功能描述 |
|--------|----------|
| `LoginController` | 用户登录认证 |
| `UserController` | 用户管理接口 |
| `DoctorController` | 医生信息管理 |
| `DepartmentController` | 科室管理接口 |
| `PositionsController` | 职位管理接口 |
| `SymptomController` | 症状管理接口 |
| `ExpertiseController` | 专家领域管理接口 |
| `DoctorReviewController` | 医生评价管理 |
| `DoctorRecommendController` | 医生推荐接口 |
| `SatisfactionAnalysisController` | 满意度分析接口 |
| `ZhipuAiController` | AI智能客服接口 |
| `ProfileController` | 用户资料管理 |

### 服务层

| 服务类 | 功能描述 |
|--------|----------|
| `CollaborativeFilteringService` | 协同过滤推荐算法 |
| `DoctorRecommendService` | 医生推荐核心服务 |
| `DoctorService` | 医生信息业务逻辑 |
| `DoctorReviewService` | 医生评价业务逻辑 |
| `ZhipuAiService` | 智谱AI集成服务 |
| `UserService` | 用户管理业务逻辑 |

### 配置类

| 配置类 | 功能 |
|--------|------|
| `SecurityConfig` | Spring Security安全配置 |
| `MybatisPlusConfig` | MyBatis-Plus配置 |
| `MyMetaObjectHandler` | MyBatis自动填充处理器 |
| `ZhipuAiConfig` | 智谱AI API配置 |

## 快速开始

### 环境要求

- JDK 17+
- Maven 3.6+
- MySQL 8.0+
- Node.js 16+（前端可选）

### 数据库初始化

1. 导入SQL脚本
```bash
mysql -u root -p < doctor/departments.sql
mysql -u root -p < doctor/doctors.sql
mysql -u root -p < doctor/doctor_expertises.sql
mysql -u root -p < doctor/expertises.sql
mysql -u root -p < doctor/positions.sql
mysql -u root -p < doctor/reviews.sql
mysql -u root -p < doctor/symptoms.sql
mysql -u root -p < doctor/symptom_expertises.sql
mysql -u root -p < doctor/t_admin.sql
mysql -u root -p < doctor/t_user.sql
```

### 配置文件

修改 `doctor_recommend/src/main/resources/application.yml` 配置数据库连接和智谱AI API密钥：

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/your_database?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai
    username: root
    password: your_password

zhipu:
  api-key: your_zhipu_api_key
  api-url: https://open.bigmodel.cn/api/paas/v4/chat/completions
```

### 后端启动

```bash
cd doctor_recommend
mvn clean install
mvn spring-boot:run
```

后端服务将运行在 `http://localhost:8080`

### 前端启动（如需）

```bash
npm install
npm run dev
```

前端将运行在 `http://localhost:5173`

## API文档

启动后端服务后，访问 Swagger UI 查看完整API文档：

```
http://localhost:8080/swagger-ui/index.html
```

### 主要接口

#### 医生推荐

- **POST** `/api/recommend/doctors` - 根据症状推荐医生
- **GET** `/api/recommend/hybrid` - 混合推荐算法推荐

#### 用户管理

- **POST** `/api/user/login` - 用户登录
- **GET** `/api/user/profile` - 获取用户信息
- **PUT** `/api/user/profile` - 更新用户信息

#### 医生信息

- **GET** `/api/doctor/list` - 获取医生列表
- **GET** `/api/doctor/{id}` - 获取医生详情
- **GET** `/api/doctor/by-department/{department}` - 按科室获取医生
- **GET** `/api/doctor/by-title/{title}` - 按职称获取医生

#### AI客服

- **POST** `/api/ai/chat` - AI对话接口
- **POST** `/api/ai/recommend-doctors` - AI推荐医生

详细的API文档请参考 `doctor_recommend/docs/api/` 目录下的文档。

## 推荐算法

### 混合推荐算法

系统采用混合推荐策略，结合了两种推荐方法：

1. **协同过滤算法**
   - 基于用户的协同过滤
   - 基于物品的协同过滤
   - 利用用户评价数据计算相似度

2. **基于内容的推荐**
   - 基于医生的特征（科室、职称、专家领域等）
   - 基于症状与专家领域的匹配

推荐流程：
1. 用户输入症状描述
2. 系统分析症状，匹配相关科室
3. 根据科室查询医生
4. 结合协同过滤算法计算推荐分数
5. 按评分排序返回推荐结果

### 智谱AI集成

系统集成了智谱清言GLM-4大模型，用于：
- 症状描述的自然语言理解
- 医生推荐的智能推理
- 用户咨询的智能回复

## 项目特点

1. **智能化推荐**：结合AI和算法双重推荐，提高推荐准确度
2. **混合算法**：融合协同过滤和基于内容的推荐，优势互补
3. **用户友好**：简洁的API设计，友好的前端界面
4. **完整认证**：JWT + Spring Security的完整认证体系
5. **代码规范**：使用Lombok简化代码，Swagger生成文档
6. **扩展性强**：模块化设计，便于功能扩展

## 项目结构

```
├── doctor/
│   ├── departments.sql           # 科室数据
│   ├── doctors.sql               # 医生数据
│   ├── doctor_expertises.sql     # 医生-专家领域关联
│   ├── expertises.sql            # 专家领域数据
│   ├── positions.sql             # 职位数据
│   ├── reviews.sql               # 评价数据
│   ├── symptoms.sql              # 症状数据
│   ├── symptom_expertises.sql    # 症状-专家领域关联
│   ├── t_admin.sql               # 管理员数据
│   └── t_user.sql                # 用户数据
├── doctor_recommend/
│   ├── src/main/java/com/sxt/
│   │   ├── config/              # 配置类
│   │   ├── controller/          # 控制器层
│   │   ├── service/             # 服务层
│   │   ├── service/impl/        # 服务实现
│   │   ├── mapper/              # MyBatis映射器
│   │   ├── pojo/                # 实体类
│   │   ├── filter/              # 过滤器
│   │   └── DoctorRecommendApplication.java
│   ├── src/main/resources/      # 资源文件
│   ├── docs/api/                # API文档
│   └── pom.xml
├── package.json                 # 前端依赖
└── README.md                    # 项目说明
```

## 开发说明

### 代码风格

- 使用Lombok减少样板代码
- 遵循Java命名规范
- 使用Swagger注解编写API文档
- Service层采用接口+实现分离

### 依赖说明

主要依赖：
- **Spring Boot Starter Web** - Web应用开发
- **Spring Boot Starter Security** - 安全框架
- **MyBatis Plus** - 便捷的MyBatis增强工具
- **JWT** - Token认证
- **Swagger** - API文档
- **阿里云OSS** - 文件上传

## 注意事项

1. 数据为虚拟生成的，仅供演示使用
2. 职称根据年龄生成，实际应用中需要完善
3. 上传头像功能暂未实现
4. 需要配置智谱AI API密钥才能使用AI客服功能
5. 生产环境需要配置HTTPS和更完善的安全措施

## 贡献指南

欢迎提交Issue和Pull Request！

## 许可证

MIT License

## 联系方式

如有问题或建议，请提交Issue。
