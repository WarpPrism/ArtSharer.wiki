# ArtSharer数据模型和后端API

###表 User

|表项|字段|数据类型|
|:---:|:---:|:---:|
|用户名|username|String|
|密码|password|String|
|简介|descript|String|
|作品|artworks|Array(String)|
|粉丝|followers|Array(String)|
|关注的人|starArtists|Array(String)|
|关注的作品|starWorks|Array(String)|
|最近一次活跃时间|lastActiveTime|Date|

###表 Artwork

|表项|字段|数据类型|
|:---:|:---:|:---:|
|作品名|workTitle|String|
|作者|author|String|
|简介|descript|String|
|是否Fork|isFork|Boolean|
|从谁那里Fork过来|forkFrom|String|
|作品位置|url|String|
|创建时间|createTime|Date|
|最后一次修改时间|lastModified|Date|
|标签|tags|Array(String)|

###渲染页面

|url (以localhost:3000为根目录)|请求方法|函数|描述|
|:---:|:---:|:---:|:---:|
|/login|get|showSignIn|登陆界面|
|/signup|get|showSignup|注册界面|
|/logout|get|handleLogout|注销登陆并返回登录页面|
|/worklist|get|showWorkListPage|渲染作品列表页，返回作品数`count`|
|/user/:username|get|showUserPage|渲染个人页面，返回用户信息(json)|
|/user/:username/artwork_create|get|showWorkPage|渲染作品创建页，模板可用变量为当前用户名`username`|
|/user/:username/:worktitle|get|showWorkPage|渲染作品详情页，模板可用变量有当前用户名`username`，作品名`workTitle`和作者名`author`|

###User表操作

|url (以localhost:3000为根目录)|请求方法|函数|描述|
|:---:|:---:|:---:|:---:|
|/handle_login|post|handleSignIn|提交`username`和`password`两个参数进行登陆|
|/handle_sign_up|post|handleSignUp|提交`username`和`password`两个参数进行注册|
|/handle_user_query|post|handleQuery|提交`username`参数，以json格式返回用户信息(key与User表字段相同)|
|/handle_user_update|post|handleUpdate|提交`email`、`password`、`username`、`descript`参数，更新用户信息|
|/handle_user_delete|post|handleDelete|提交`username`参数，删除该用户|
|/handle_active_users_query|get|handleActiceUsersQuery|返回一周内有创建或者更新过作品的用户，以数组形式按照时间从近到远返回十个用户|

###ArtWork表操作

|url (以localhost:3000为根目录)|请求方法|函数|描述|
|:---:|:---:|:---:|:---:|
|/:username/handle_artwork_create|post|handleCreate|发送图片`img`和作品名字`workTitle`以及可选字段`tags`(多个标签逗号隔开)，创建新作品|
|/:username/handle_artwork_update|post|handleUpdate|发送图片`img`和`workTitle`、`tags`(多个标签逗号隔开)参数，更新作品信息，然后返回更新后作品的url|
|/:username/handle_artwork_delete|post|handleDelete|发送`workTitle`参数，删除作品|
|/handle_artwork_query|post|handleQuery|发送`author`和`workTitle`参数，返回作品信息(json)|
|/handle_artwork_query_with_username|post|handleQueryByAuthor|发送`author`、`startFrom`和`endAt`参数，按照时间由近到远返回作品查询结果(json)|
|/handle_artwork_query_with_interval|post|handleQueryByInterval|发送`startFrom`和`endAt`参数，按照时间由近到远返回所有人作品查询结果(json)|