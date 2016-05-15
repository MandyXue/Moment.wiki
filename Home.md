# Moment

## 数据库设计

### 用户表：_User
|数据库字段|描述|类型|是否为必填项|
|---|---|---|---|
|objectId|表id|string|yes|
|password|密码|string|yes|
|username|用户名|string|yes|
|email|用户邮箱|string|yes|
|emailVerified|邮箱是否认证|boolean|yes|
|mobilePhoneNumber|手机号|string|no|
|mobilePhoneVerified|手机是否认证|boolean|no|
|userType|用户类型（导师/学生/投资人）|string|yes|
|createdAt|创建时间|date|yes|
|realName|真实姓名|string|no|
|IDNumber|身份证号|string|no|
|tags|用户标签|array|no|
|description|自我介绍|string|no|

### 项目表：Project
|数据库字段|描述|类型|是否为必填项|
|---|---|---|---|
|objectId|表id|string|yes|
|name|项目名称|string|yes|
|description|项目简介|string|yes|
|domain|项目领域|string|yes|
|stage|项目阶段|string|yes|
|district|地区|string|no|
|type|发起类型|string|yes|
|tags|标签|array|no|
|startTime|开始时间|date|yes|
|endTime|结束时间|date|yes|
|cooperationIntention|合作意向|array|no|
|userId|发起人id|string|yes|
|participants|参与者|array|no|
|followers|关注者|array|no|
|sponsors|投资人|array|no|

### 合作意向：CooperationIntention
|数据库字段|描述|类型|是否为必填项|
|---|---|---|---|
|objectId|表id|string|yes|
|name|合作意向的名称|string|yes|
|description|具体要求|string|yes|