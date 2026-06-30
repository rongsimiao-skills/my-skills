# 测试用例示例

## 示例：Flask 路由测试

### 测试用例表格

| 模块 | 子模块 | 用例名称 | 前置条件 | 测试步骤 | 预期结果 | 测试结果 | 备注 |
|------|--------|----------|----------|----------|----------|----------|------|
| 首页 | 路由 | HOME_正常访问 | 服务已启动 | 1. 访问根路径 / | 1. 返回状态码200 | pass | |
| 首页 | 路由 | HOME_方法错误 | 服务已启动 | 1. 使用 POST 请求 / | 1. 返回 405 | pass | |
| 首页 | 路由 | HOME_路由不存在 | 服务已启动 | 1. 访问 /nonexistent | 1. 返回 404 | pass | |

### 自动化测试代码

```python
import unittest
from app import app

class AppTestCase(unittest.TestCase):
    def setUp(self):
        self.app = app.test_client()
        self.app.testing = True

    def test_home_status_code(self):
        response = self.app.get('/')
        self.assertEqual(response.status_code, 200)

    def test_home_response_body(self):
        response = self.app.get('/')
        self.assertEqual(response.data.decode('utf-8'), 'Hello, Flask!')

    def test_home_method_not_allowed(self):
        response = self.app.post('/')
        self.assertEqual(response.status_code, 405)
```