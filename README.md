# Auto-FlowLab-Polit 流程实验室管理系统

> 基于 SpringBoot 3.0 + Vue 3.0 前后端分离架构的企业级流程管理系统

## 📋 项目简介

Auto-FlowLab-Polit 是一个现代化的流程设计与管理系统，采用前后端分离架构，支持可视化流程设计、表单配置、流程执行和监控等功能。项目严格遵循 5A6S 开发规范，确保代码质量和可维护性。

### 🎯 核心特性

- **可视化流程设计**：基于 LogicFlow 的可视化流程设计器
- **动态表单生成**：支持动态表单配置和渲染
- **权限管理**：基于 RBAC 的细粒度权限控制
- **多租户支持**：支持多租户数据隔离
- **实时监控**：流程执行状态实时监控
- **移动端适配**：响应式设计，支持移动端访问

## 🏗️ 技术架构

### 后端技术栈
- **框架**：Spring Boot 3.0 + Java 17
- **数据库**：MySQL 8.0
- **缓存**：Redis 7.0
- **文档**：Knife4j (Swagger UI)
- **构建工具**：Maven 3.8+
- **日志**：TLog 分布式日志追踪

### 前端技术栈
- **框架**：Vue 3.0 + TypeScript
- **UI组件**：Element Plus 2.4
- **构建工具**：Vite 4.3
- **状态管理**：Pinia
- **路由**：Vue Router 4
- **流程设计器**：LogicFlow
- **代码规范**：ESLint + Prettier + Stylelint

## 📁 项目结构

```
auto-flowlab-polit/
├── auto-flowlab-polit-backend/     # 后端项目
│   ├── core-app/                   # 核心应用模块
│   ├── biz-app/                    # 业务应用模块
│   ├── web/                        # Web模块
│   ├── common/                     # 公共模块
│   └── sql/                        # 数据库脚本
└── auto-flowlab-polit-frontend/    # 前端项目
    ├── src/
    │   ├── api/                    # API接口
    │   ├── assets/                 # 静态资源
    │   ├── components/             # 公共组件
    │   ├── layouts/                # 布局组件
    │   ├── router/                 # 路由配置
    │   ├── store/                  # 状态管理
    │   ├── utils/                  # 工具函数
    │   ├── views/                  # 页面视图
    │   └── types/                  # TypeScript类型定义
```

## 🚀 快速开始

### 环境要求

- **Java**: 17+
- **Node.js**: 16+
- **MySQL**: 8.0+
- **Redis**: 7.0+
- **Maven**: 3.8+

### 后端启动

1. **数据库初始化**
   ```bash
   # 创建数据库
   mysql -u root -p
   CREATE DATABASE flowlab_polit CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   
   # 执行初始化脚本
   mysql -u root -p flowlab_polit < auto-flowlab-polit-backend/sql/init.sql
   ```

2. **配置修改**
   ```bash
   cd auto-flowlab-polit-backend
   # 修改 application.yml 中的数据库和Redis配置
   ```

3. **启动服务**
   ```bash
   # 构建项目
   mvn clean install
   
   # 启动核心应用
   cd core-app
   mvn spring-boot:run
   
   # 启动业务应用
   cd ../biz-app
   mvn spring-boot:run
   ```

### 前端启动

1. **安装依赖**
   ```bash
   cd auto-flowlab-polit-frontend
   npm install
   ```

2. **配置环境变量**
   ```bash
   # 修改 .env.development 文件
   VITE_APP_API_BASE_URL=http://localhost:8080
   ```

3. **启动开发服务器**
   ```bash
   npm run dev
   ```

4. **访问应用**
   ```
   前端地址: http://localhost:3000
   接口文档: http://localhost:8080/doc.html
   ```

## 📊 功能模块

### 🔧 流程设计
- 可视化流程设计器
- 节点类型自定义
- 流程版本管理
- 流程导入导出

### 📝 表单管理
- 动态表单设计
- 表单字段配置
- 表单验证规则
- 表单模板管理

### 👥 权限管理
- 用户管理
- 角色管理
- 菜单权限
- 数据权限

### 📈 流程监控
- 流程实例监控
- 任务执行跟踪
- 性能统计分析
- 异常处理机制

## 🔧 开发规范

### 5A 核心原则

1. **A1 - Architecture（清晰架构）**
   - 前后端完全分离
   - 单一职责原则
   - 依赖倒置原则

2. **A2 - API（统一接口规范）**
   - RESTful API设计
   - 统一响应格式
   - 标准化错误码

3. **A3 - Automation（自动化工程）**
   - CI/CD流水线
   - 自动化测试
   - 自动化部署

4. **A4 - Assurance（质量保障）**
   - 代码质量门禁
   - 测试覆盖率要求
   - 性能监控标准

5. **A5 - Agility（敏捷协作）**
   - 需求流转机制
   - 代码审查流程
   - 知识沉淀体系

### 6S 执行标准

1. **S1 - Structure（目录结构标准）**
2. **S2 - Standards（编码标准）**
3. **S3 - Security（安全标准）**
4. **S4 - Stability（稳定性标准）**
5. **S5 - Scalability（可扩展标准）**
6. **S6 - Sustainability（可持续维护）**

## 📝 开发指南

### 后端开发

1. **代码生成**
   ```bash
   # 使用代码生成器生成基础代码
   mvn archetype:generate
   ```

2. **API文档**
   - 使用 `@Api` 注解标注控制器
   - 使用 `@ApiOperation` 标注接口方法
   - 访问 `http://localhost:8080/doc.html` 查看文档

3. **数据库操作**
   ```java
   // 使用MyBatis Plus进行数据库操作
   @Service
   public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements UserService {
       // 业务逻辑实现
   }
   ```

### 前端开发

1. **组件开发规范**
   ```vue
   <script setup lang="ts">
   // 类型定义
   interface Props {
     modelValue: string
     label?: string
   }
   
   // Props定义
   const props = withDefaults(defineProps<Props>(), {
     label: ''
   })
   
   // 事件定义
   const emit = defineEmits<{
     (e: 'update:modelValue', value: string): void
   }>()
   </script>
   ```

2. **API调用规范**
   ```typescript
   // 在 api/modules 目录下定义接口
   export const getUserList = (params: UserQueryParams) => {
     return request.get<UserListResponse>('/api/v1/users', { params })
   }
   ```

## 🧪 测试

### 后端测试
```bash
# 运行单元测试
mvn test

# 运行集成测试
mvn verify
```

### 前端测试
```bash
# 运行单元测试
npm run test:unit

# 运行E2E测试
npm run test:e2e
```

## 📦 部署

### Docker部署

1. **构建镜像**
   ```bash
   # 后端镜像
   docker build -t flowlab-polit-backend:latest ./auto-flowlab-polit-backend
   
   # 前端镜像
   docker build -t flowlab-polit-frontend:latest ./auto-flowlab-polit-frontend
   ```

2. **使用Docker Compose**
   ```bash
   docker-compose up -d
   ```

### 传统部署

1. **后端部署**
   ```bash
   # 打包
   mvn clean package -DskipTests
   
   # 部署到服务器
   java -jar target/simple-flow.jar
   ```

2. **前端部署**
   ```bash
   # 构建生产版本
   npm run build:prod
   
   # 部署到Nginx
   cp dist/* /usr/share/nginx/html/
   ```

## 🔍 监控与日志

- **应用监控**：Spring Boot Actuator
- **日志追踪**：TLog 分布式日志
- **性能监控**：Prometheus + Grafana
- **错误监控**：Sentry

## 🤝 贡献指南

1. Fork 本项目
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## 📞 联系方式

- **项目主页**: [GitHub Repository](https://github.com/your-repo)
- **问题反馈**: [Issues](https://github.com/your-repo/issues)
- **邮箱**: your-email@example.com

## 🙏 致谢

感谢以下开源项目的支持：
- [Spring Boot](https://spring.io/projects/spring-boot)
- [Vue.js](https://vuejs.org/)
- [Element Plus](https://element-plus.org/)
- [LogicFlow](https://github.com/didi/LogicFlow)
- [有来开源组织](https://gitee.com/youlaiorg)

---

**⭐ 如果这个项目对你有帮助，请给个Star支持一下！**
