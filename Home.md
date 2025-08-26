## 需求分析
核心目标：
- 用户可以注册、登录账户；
- 用户可发布包含文字和图片的笔记；
- 用户可浏览笔记列表；
- 登录用户可查看笔记详情和发表评论。

---

## 1. 核心用户
- **内容创建者**：登录后，可以发布自己的图文笔记。  
- **内容消费者**：可以匿名或登录后浏览笔记列表、查看笔记详情、阅读评论。  

---

## 2. 功能需求

### 2.1 用户模块
- **注册**：通过用户名+密码注册，用户名唯一，密码长度 6–16 字符；（用户名已存在注册失败提示）  
- **登录**：通过用户名+密码登录，返回带时效性的 token 以维持会话。  

### 2.2 笔记模块
- **发布笔记**：登录用户可发布标题（≤40 字）、正文（≤1000 字）、最多 9 张图片（保存图片 URL）；（笔记状态）  
- **浏览笔记列表**：匿名或登录用户均可访问；按时间倒序排列，分页，每页默认 20 条；列表展示封面图（首图）、标题、作者、正文摘要（前 50 字）；  
- **查看笔记详情**：展示完整笔记（标题、正文、所有图片、作者、发布时间），并加载评论列表。  

### 2.3 评论模块
- **发表评论**：登录用户可对笔记发表评论，内容 ≤200 字；  
- **查看评论列表**：匿名或登录用户可查看，评论按时间正序排列，展示评论者、内容、时间。  

---

## 3. 非功能需求
- **性能**：API 平均响应时间 <200ms；笔记列表 TP99 <500ms；（即 99% 的请求响应时间都在 500ms 以内）  
- **安全**：密码加密存储；除注册、登录外，所有需要身份的操作（发布笔记，评论）均需 token 验证。  

---
## ER图设计
<img width="827" height="536" alt="def844fbdb55b031925bf863c6c9d9ae" src="https://github.com/user-attachments/assets/0dcc508e-1ce1-42c7-8676-241abb3a3ea9" />
---

# 4. API 设计 (RESTful)

## 4.1 用户模块

### 4.1.1 用户注册

| 项目 | 描述 |
| --- | --- |
| URL | `/api/v1/users/register` |
| Method | `POST` |
| Request Body | `{"username": "alice", "password": "mypassword123"}` |
| Response | `{"user_id":1001,"username":"alice","created_at":"2025-08-26T12:00:00Z"}` |

### 4.1.2 用户登录

| 项目 | 描述 |
| --- | --- |
| URL | `/api/v1/users/login` |
| Method | `POST` |
| Request Body | `{"username": "alice","password": "mypassword123"}` |
| Response | `{"token":"eyJhbGciOiJIUzI1...","expires_in":7200}` |

---

## 4.2 笔记模块

### 4.2.1 发布笔记

| 项目 | 描述 |
| --- | --- |
| URL | `/api/v1/notes` |
| Method | `POST` |
| Auth | `Bearer <token>` |
| Request Body | `{"title":"我的第一篇笔记","content":"今天去了公园","images":["https://.../1.jpg"],"status":"reviewing"}` |
| Response | `{"note_id":2001,"title":"我的第一篇笔记","status":"reviewing","created_at":"2025-08-26T12:10:00Z"}` |

### 4.2.2 获取笔记列表

| 项目 | 描述 |
| --- | --- |
| URL | `/api/v1/notes` |
| Method | `GET` |
| Query Params | `page=1&page_size=20` |

Response:
```json
{
  "total": 105,
  "page": 1,
  "page_size": 20,
  "notes": [
    {
      "note_id": 2001,
      "title": "我的第一篇笔记",
      "author": "alice",
      "author_id": 1001,
      "cover_image": "https://.../1.jpg",
      "summary": "今天去了公园，天气很好。阳光明媚，心情舒畅...",
      "like_count": 25,
      "comment_count": 8,
      "created_at": "2025-08-26T12:10:00Z"
    },
    {
      "note_id": 2002,
      "title": "美食分享：家常菜制作",
      "author": "bob",
      "author_id": 1002,
      "cover_image": "https://.../2.jpg",
      "summary": "今天学会了做红烧肉，分享一下制作过程和心得体会...",
      "like_count": 42,
      "comment_count": 15,
      "created_at": "2025-08-25T18:30:00Z"
    },
    {
      "note_id": 2003,
      "title": "旅行记录：西湖一日游",
      "author": "charlie",
      "author_id": 1003,
      "cover_image": "https://.../3.jpg",
      "summary": "断桥残雪，雷峰塔下，西湖的美景让人流连忘返...",
      "like_count": 67,
      "comment_count": 23,
      "created_at": "2025-08-24T14:20:00Z"
    }
  ]
}
```

### 4.2.3 获取笔记详情

| 项目 | 描述 |
| --- | --- |
| URL | `/api/v1/notes/{note_id}` |
| Method | `GET` |

Response:
```json
{
  "note_id": 2001,
  "title": "我的第一篇笔记",
  "content": "今天去了公园",
  "images": ["https://.../1.jpg"],
  "author": "alice",
  "status": "published",
  "created_at": "2025-08-26T12:10:00Z",
  "comments": [
    {
      "comment_id": 3001,
      "user": "bob",
      "content": "写得真好！",
      "created_at": "2025-08-26T12:20:00Z"
    }
  ]
}
```

### 4.2.4 编辑笔记

| 项目 | 描述 |
| --- | --- |
| URL | `/api/v1/notes/{note_id}` |
| Method | `PUT` |
| Auth | `Bearer <token>` |
| 权限说明 | 仅笔记作者可以编辑自己的笔记 |
| Request Body | `{"title":"修改后的笔记标题","content":"更新后的内容","images":["https://.../2.jpg"]}` |
| Response | `{"note_id":2001,"title":"修改后的笔记标题","status":"reviewing","updated_at":"2025-08-26T13:00:00Z"}` |

### 4.2.5 删除笔记

| 项目 | 描述 |
| --- | --- |
| URL | `/api/v1/notes/{note_id}` |
| Method | `DELETE` |
| Auth | `Bearer <token>` |
| 权限说明 | 仅笔记作者可以删除自己的笔记 |
| Response | `{"note_id":2001,"status":"removed","deleted_at":"2025-08-26T13:10:00Z"}` |

---

## 4.3 评论模块

### 4.3.1 发表评论

| 项目 | 描述 |
| --- | --- |
| URL | `/api/v1/notes/{note_id}/comments` |
| Method | `POST` |
| Auth | `Bearer <token>` |
| 功能说明 | 支持发表评论和回复评论（通过parent_comment_id参数） |
| Request Body | `{"content":"很喜欢你的笔记！","parent_comment_id":null}` |
| 回复评论示例 | `{"content":"我也觉得很棒！","parent_comment_id":3001}` |
| Response | `{"comment_id":3002,"content":"很喜欢你的笔记！","user":"bob","created_at":"2025-08-26T12:30:00Z"}` |

### 4.3.2 获取评论列表

| 项目 | 描述 |
| --- | --- |
| URL | `/api/v1/notes/{note_id}/comments` |
| Method | `GET` |

Response:
```json
[
  {
    "comment_id": 3001,
    "user": "bob",
    "content": "写得真好！",
    "created_at": "2025-08-26T12:20:00Z",
    "replies": [
      {
        "comment_id": 3003,
        "user": "alice",
        "content": "谢谢！",
        "created_at": "2025-08-26T12:35:00Z"
      }
    ]
  }
]
```

### 4.3.3 删除评论

| 项目 | 描述 |
| --- | --- |
| URL | `/api/v1/comments/{comment_id}` |
| Method | `DELETE` |
| Auth | `Bearer <token>` |
| 权限说明 | 评论作者可以删除自己的评论；笔记作者可以删除自己笔记下的所有评论 |
| Response | `{"comment_id":3001,"is_deleted":true,"deleted_at":"2025-08-26T12:45:00Z"}` |


