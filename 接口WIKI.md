## 全局公共参数
#### 全局Header参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### 全局Query参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### 全局Body参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### 全局认证方式
```text
noauth
```
#### 全局预执行脚本
```javascript
暂无预执行脚本
```
#### 全局后执行脚本
```javascript
暂无后执行脚本
```
## /moextflow
```text
MoextFlow工作流
```
#### Header参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### Query参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### Body参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
## /moextflow/ops
```text
流程干预模块
```
#### Header参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### Query参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### Body参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
## /moextflow/ops/listOpsFlowPage
```text
流程干预列表分页查询
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/ops/listOpsFlowPage

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Body参数
```javascript
{
	"flowNo": "peng",
	"pageNum": 1,
	"pageSize": 10,
  "taskId": "8eebe8ca-c4a0-11ed-bde0-387a0ee276e2",
  "procInsId": "8ee7076a-c4a0-11ed-bde0-387a0ee276e2",
  "currentTaskUser":"peng1",
  "applyUserId":"pengpeng",
  "processTitle":"试流程",
  "procDefKey":"testP",
  "beginDate":1679042937999,
  "endDate":1679042939999
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | peng | String | 是 | 流水号
pageNum | 1 | Integer | 是 | 页码
pageSize | 10 | Integer | 是 | 每页大小
taskId | 8eebe8ca-c4a0-11ed-bde0-387a0ee276e2 | String | 是 | -
procInsId | 8ee7076a-c4a0-11ed-bde0-387a0ee276e2 | String | 是 | -
currentTaskUser | peng1 | String | 是 | -
applyUserId | pengpeng | String | 是 | -
processTitle | 试流程 | String | 是 | -
procDefKey | testP | String | 是 | -
beginDate | 1679042937999 | Integer | 是 | -
endDate | 1679042939999 | Integer | 是 | -
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": {
		"size": 10,
		"numberOfElements": 10,
		"number": 1,
		"totalPages": 53,
		"totalElements": 528,
		"content": [
			{
				"taskId": "98ce8c03-c7be-11ed-9970-387a0ee276e2",
				"taskDefKey": "usertask222",
				"taskDefName": "User Task222",
				"processInstanceId": "8ee7076a-c4a0-11ed-bde0-387a0ee276e2",
				"approveId": null,
				"taskCreateTime": 1679385693974,
				"currentTask": null,
				"currentOperator": "peng1",
				"status": null,
				"owner": null,
				"taskName": "User Task222",
				"priority": 50,
				"dueDate": null,
				"currentOperatorName": null,
				"processDefinitionName": "测试流程标题",
				"processDefinitionId": "testProcess:5:a4cbc91e-bbfa-11ed-b3c7-387a0ee276e2",
				"initiator": "pengpeng",
				"procDefKey": "testProcess"
			},
			{
				"taskId": "8eebe8c9-c4a0-11ed-bde0-387a0ee276e2",
				"taskDefKey": "usertask222",
				"taskDefName": "User Task222",
				"processInstanceId": "8ee6e04a-c4a0-11ed-bde0-387a0ee276e2",
				"approveId": null,
				"taskCreateTime": 1679042938999,
				"currentTask": null,
				"currentOperator": "peng1",
				"status": null,
				"owner": null,
				"taskName": "User Task222",
				"priority": 50,
				"dueDate": null,
				"currentOperatorName": null,
				"processDefinitionName": "测试流程标题",
				"processDefinitionId": "testProcess:5:a4cbc91e-bbfa-11ed-b3c7-387a0ee276e2",
				"initiator": "pengpeng",
				"procDefKey": "testProcess"
			},
			{
				"taskId": "8eebe8c8-c4a0-11ed-bde0-387a0ee276e2",
				"taskDefKey": "usertask222",
				"taskDefName": "User Task222",
				"processInstanceId": "8ee7076b-c4a0-11ed-bde0-387a0ee276e2",
				"approveId": null,
				"taskCreateTime": 1679042938999,
				"currentTask": null,
				"currentOperator": "peng1",
				"status": null,
				"owner": null,
				"taskName": "User Task222",
				"priority": 50,
				"dueDate": null,
				"currentOperatorName": null,
				"processDefinitionName": "测试流程标题",
				"processDefinitionId": "testProcess:5:a4cbc91e-bbfa-11ed-b3c7-387a0ee276e2",
				"initiator": "pengpeng",
				"procDefKey": "testProcess"
			},
			{
				"taskId": "8eebe8c7-c4a0-11ed-bde0-387a0ee276e2",
				"taskDefKey": "usertask222",
				"taskDefName": "User Task222",
				"processInstanceId": "8ee70768-c4a0-11ed-bde0-387a0ee276e2",
				"approveId": null,
				"taskCreateTime": 1679042938999,
				"currentTask": null,
				"currentOperator": "peng1",
				"status": null,
				"owner": null,
				"taskName": "User Task222",
				"priority": 50,
				"dueDate": null,
				"currentOperatorName": null,
				"processDefinitionName": "测试流程标题",
				"processDefinitionId": "testProcess:5:a4cbc91e-bbfa-11ed-b3c7-387a0ee276e2",
				"initiator": "pengpeng",
				"procDefKey": "testProcess"
			},
			{
				"taskId": "8ee9027e-c4a0-11ed-bde0-387a0ee276e2",
				"taskDefKey": "usertask222",
				"taskDefName": "User Task222",
				"processInstanceId": "8ee49625-c4a0-11ed-bde0-387a0ee276e2",
				"approveId": null,
				"taskCreateTime": 1679042938980,
				"currentTask": null,
				"currentOperator": "peng1",
				"status": null,
				"owner": null,
				"taskName": "User Task222",
				"priority": 50,
				"dueDate": null,
				"currentOperatorName": null,
				"processDefinitionName": "测试流程标题",
				"processDefinitionId": "testProcess:5:a4cbc91e-bbfa-11ed-b3c7-387a0ee276e2",
				"initiator": "pengpeng",
				"procDefKey": "testProcess"
			},
			{
				"taskId": "8ee9027a-c4a0-11ed-bde0-387a0ee276e2",
				"taskDefKey": "usertask222",
				"taskDefName": "User Task222",
				"processInstanceId": "8ee4bd43-c4a0-11ed-bde0-387a0ee276e2",
				"approveId": null,
				"taskCreateTime": 1679042938980,
				"currentTask": null,
				"currentOperator": "peng1",
				"status": null,
				"owner": null,
				"taskName": "User Task222",
				"priority": 50,
				"dueDate": null,
				"currentOperatorName": null,
				"processDefinitionName": "测试流程标题",
				"processDefinitionId": "testProcess:5:a4cbc91e-bbfa-11ed-b3c7-387a0ee276e2",
				"initiator": "pengpeng",
				"procDefKey": "testProcess"
			},
			{
				"taskId": "8ee90279-c4a0-11ed-bde0-387a0ee276e2",
				"taskDefKey": "usertask222",
				"taskDefName": "User Task222",
				"processInstanceId": "8ee4bd44-c4a0-11ed-bde0-387a0ee276e2",
				"approveId": null,
				"taskCreateTime": 1679042938980,
				"currentTask": null,
				"currentOperator": "peng1",
				"status": null,
				"owner": null,
				"taskName": "User Task222",
				"priority": 50,
				"dueDate": null,
				"currentOperatorName": null,
				"processDefinitionName": "测试流程标题",
				"processDefinitionId": "testProcess:5:a4cbc91e-bbfa-11ed-b3c7-387a0ee276e2",
				"initiator": "pengpeng",
				"procDefKey": "testProcess"
			},
			{
				"taskId": "8ee77bc4-c4a0-11ed-bde0-387a0ee276e2",
				"taskDefKey": "usertask222",
				"taskDefName": "User Task222",
				"processInstanceId": "8ee2e849-c4a0-11ed-bde0-387a0ee276e2",
				"approveId": null,
				"taskCreateTime": 1679042938970,
				"currentTask": null,
				"currentOperator": "peng1",
				"status": null,
				"owner": null,
				"taskName": "User Task222",
				"priority": 50,
				"dueDate": null,
				"currentOperatorName": null,
				"processDefinitionName": "测试流程标题",
				"processDefinitionId": "testProcess:5:a4cbc91e-bbfa-11ed-b3c7-387a0ee276e2",
				"initiator": "pengpeng",
				"procDefKey": "testProcess"
			},
			{
				"taskId": "8ee44800-c4a0-11ed-bde0-387a0ee276e2",
				"taskDefKey": "usertask222",
				"taskDefName": "User Task222",
				"processInstanceId": "8ee028e4-c4a0-11ed-bde0-387a0ee276e2",
				"approveId": null,
				"taskCreateTime": 1679042938949,
				"currentTask": null,
				"currentOperator": "peng1",
				"status": null,
				"owner": null,
				"taskName": "User Task222",
				"priority": 50,
				"dueDate": null,
				"currentOperatorName": null,
				"processDefinitionName": "测试流程标题",
				"processDefinitionId": "testProcess:5:a4cbc91e-bbfa-11ed-b3c7-387a0ee276e2",
				"initiator": "pengpeng",
				"procDefKey": "testProcess"
			},
			{
				"taskId": "8ee447ff-c4a0-11ed-bde0-387a0ee276e2",
				"taskDefKey": "usertask222",
				"taskDefName": "User Task222",
				"processInstanceId": "8ee028e7-c4a0-11ed-bde0-387a0ee276e2",
				"approveId": null,
				"taskCreateTime": 1679042938949,
				"currentTask": null,
				"currentOperator": "peng1",
				"status": null,
				"owner": null,
				"taskName": "User Task222",
				"priority": 50,
				"dueDate": null,
				"currentOperatorName": null,
				"processDefinitionName": "测试流程标题",
				"processDefinitionId": "testProcess:5:a4cbc91e-bbfa-11ed-b3c7-387a0ee276e2",
				"initiator": "pengpeng",
				"procDefKey": "testProcess"
			}
		],
		"first": true,
		"last": false,
		"extraMap": {}
	}
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | - | Object | 内容
data.size | 10 | Integer | 每页记录数
data.numberOfElements | 10 | Integer | 记录总数
data.number | 1 | Integer | 页码
data.totalPages | 53 | Integer | 总页数
data.totalElements | 528 | Integer | 总记录数
data.content | - | Array | 数据
data.content.taskId | 98ce8c03-c7be-11ed-9970-387a0ee276e2 | String | 任务ID
data.content.taskDefKey | usertask222 | String | 节点任务标识
data.content.taskDefName | User Task222 | String | 节点任务定义名称
data.content.processInstanceId | 8ee7076a-c4a0-11ed-bde0-387a0ee276e2 | String | 流程实例ID
data.content.approveId | null | Null | 
data.content.taskCreateTime | 1679385693974 | Integer | 任务登陆时间
data.content.currentTask | null | Null | 
data.content.currentOperator | peng1 | String | 流程当前操作人
data.content.status | null | Null | 
data.content.owner | null | Null | 
data.content.taskName | User Task222 | String | 任务名称
data.content.priority | 50 | Integer | 
data.content.dueDate | null | Null | 
data.content.currentOperatorName | null | Null | 当前操作人姓名
data.content.processDefinitionName | 测试流程标题 | String | 流程定义名称
data.content.processDefinitionId | testProcess:5:a4cbc91e-bbfa-11ed-b3c7-387a0ee276e2 | String | 流程定义ID
data.content.initiator | pengpeng | String | 流程发起人
data.content.procDefKey | testProcess | String | 流程定义标识
data.first | true | Boolean | 是否第一页
data.last | false | Boolean | 是否最后一页
data.extraMap | - | Object | 扩展字段
## /moextflow/ops/listJumpNode
```text
可跳转节点列表查询

说明：
listJumpNode/${procInstId},procInsId为流程ID
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/ops/listJumpNode/7fcfe4d7-c7cc-11ed-ad2d-387a0ee276e2

#### 请求方式
> GET

#### Content-Type
> json

#### 请求Body参数
```javascript

```
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
[
	{
		"taskDefName": "User Task1",
		"taskDefKey": "usertask1",
		"asignee": "pengpeng",
		"startTime": 1679042938967,
		"endTime": 1679042938999,
		"durationInMillis": 32
	},
	{
		"taskDefName": "User Task222",
		"taskDefKey": "usertask222",
		"asignee": "peng1",
		"startTime": 1679042938999,
		"endTime": null,
		"durationInMillis": null
	}
]
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
taskDefName | User Task1 | String | 节点任务定义名称
taskDefKey | usertask1 | String | 节点任务标识
asignee | pengpeng | String | 处理人
startTime | 1679042938967 | Integer | 开始时间
endTime | 1679042938999 | Integer | 结束时间
durationInMillis | 32 | Integer | 间隔时间
## /moextflow/ops/jumpNode
```text
跳转到指定节点
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/ops/jumpNode

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Body参数
```javascript
{
	"flowNo": "123",
	"procInsId": "8ee7076a-c4a0-11ed-bde0-387a0ee276e2",
	"toTaskDefKey": "usertask1"
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | 123 | String | 是 | 流水号
procInsId | 8ee7076a-c4a0-11ed-bde0-387a0ee276e2 | String | 是 | 流程实例ID
toTaskDefKey | usertask1 | String | 是 | 目标任务定义标识
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 操作结果
## /moextflow/ops/changeTaskAssignee
```text
指定任务处理人
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/ops/changeTaskAssignee

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Body参数
```javascript
{
	"flowNo": "123",
	"taskId": "80ef8c7f-c7c9-11ed-8c9b-387a0ee276e2",
    "assignee":"peng1"
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | 123 | String | 是 | 流水号
taskId | 98ce8c03-c7be-11ed-9970-387a0ee276e2 | String | 是 | 任务ID
assignee | peng1 | String | 是 | 指定处理人用户名
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 操作结果
## /moextflow/ops/convertToModel
```text
运行中的流程转换为模型
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/ops/convertToModel

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Body参数
```javascript
{
	"flowNo": "123",
	"procDefId": "testProcess:5:a4cbc91e-bbfa-11ed-b3c7-387a0ee276e2"
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | 123 | String | 是 | 流水号
procDefId | testProcess:5:a4cbc91e-bbfa-11ed-b3c7-387a0ee276e2 | String | 是 | 流程定义ID
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 操作结果
## /moextflow/flow
```text
流程模块
```
#### Header参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### Query参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### Body参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
## /moextflow/flow/startProcess
```text
发起一个新的审批流程
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/flow/startProcess

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Body参数
```javascript
{
  "flowNo":"peng",
  "title":"测试流程标题",
  "formInstanceId":"1234",
  "procDefKey":"testProcess",
  "applyUserId":"pengpeng",
  "departmentKey":"",
  "companyKey":""
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | peng | String | 是 | 流水号
title | 测试流程标题 | String | 是 | 流程标题
formInstanceId | 1234 | String | 是 | 表单实例ID
procDefKey | testProcess | String | 是 | 流程定义标识
applyUserId | pengpeng | String | 是 | 发起人用户名
departmentKey | - | String | 是 | 部门标识
companyKey | - | String | 是 | 公司标识
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{"code":0,"message":"success","data":"a91eb3eb-c49b-11ed-bde0-387a0ee276e2"}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | a91eb3eb-c49b-11ed-bde0-387a0ee276e2 | String | 流程实例ID
## /moextflow/flow/approveProcess
```text
审批人审批流程
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/flow/approveProcess

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Body参数
```javascript
{
  "flowNo":"123456",
  "todoId":"f7977cc8-d9e2-476e-8ad6-57777b323404",
  "operType":"1",
  "comment":""
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | 123456 | String | 是 | 流水号
todoId | f7977cc8-d9e2-476e-8ad6-57777b323404 | String | 是 | 待办ID
operType | 1 | String | 是 | 操作类型
comment | - | String | 是 | 审批意见
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 内容
## /moextflow/flow/listBackNode
```text
审批过程中，列出当前审批人可退回的已审批节点列表

说明：
listBackNode/${todoId} 待办ID
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/flow/listBackNode/c7bac82b-f8c7-456f-ac47-d36ef7b0301b

#### 请求方式
> GET

#### Content-Type
> json

#### 请求Body参数
```javascript

```
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
[
	{
		"taskDefName": "User Task1",
		"taskDefKey": "usertask1",
		"asignee": "pengpeng",
		"startTime": 1678329580169,
		"endTime": 1678329580329,
		"durationInMillis": 160
	}
]
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
taskDefName | User Task1 | String | 节点任务定义名称
taskDefKey | usertask1 | String | 节点任务定义标识
asignee | pengpeng | String | 处理人
startTime | 1678329580169 | Integer | 开始时间
endTime | 1678329580329 | Integer | 结束时间
durationInMillis | 160 | Integer | 间隔时间
## /moextflow/flow/listComments
```text
列出所有已审批的节点审批意见列表
~~~~
说明：
listComments/${todoId}，todoId为待办ID
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/flow/listComments/c7bac82b-f8c7-456f-ac47-d36ef7b0301b

#### 请求方式
> GET

#### Content-Type
> json

#### 请求Body参数
```javascript

```
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
[
	{
		"id": 1083338309184393216,
		"formInstanceId": "1234",
		"processInstanceId": "a3ebb6e9-be23-11ed-b184-387a0ee276e2",
		"stepNodeName": "User Task1",
		"taskCompleteTime": 1678329580000,
		"taskCreateTime": 1678329580000,
		"taskId": "a3ee9d26-be23-11ed-b184-387a0ee276e2",
		"taskName": "测试流程标题",
		"taskReceiveTime": 1678329580000,
		"todoId": "76c7da52-c756-4ba7-893a-a7e96fa33c2c",
		"userCode": "pengpeng",
		"userName": "彭彭",
		"isDel": false,
		"operType": "0",
		"createTime": 1678329580000,
		"updateTime": 1678329580000,
		"comment": ""
	}
]
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
id | 1083338309184393200 | Integer | ID
formInstanceId | 1234 | String | 表单实例ID
processInstanceId | a3ebb6e9-be23-11ed-b184-387a0ee276e2 | String | 流程实例ID
stepNodeName | User Task1 | String | 节点任务名
taskCompleteTime | 1678329580000 | Integer | 任务完成时间
taskCreateTime | 1678329580000 | Integer | 任务创建时间
taskId | a3ee9d26-be23-11ed-b184-387a0ee276e2 | String | 任务ID
taskName | 测试流程标题 | String | 任务名
taskReceiveTime | 1678329580000 | Integer | 任务接收时间
todoId | 76c7da52-c756-4ba7-893a-a7e96fa33c2c | String | 待办ID
userCode | pengpeng | String | 审批人用户名
userName | 彭彭 | String | 审批人姓名
isDel | false | Boolean | 删除标识
operType | 0 | String | 操作类型
createTime | 1678329580000 | Integer | 创建时间
updateTime | 1678329580000 | Integer | 更新时间
comment | - | String | 审批意见
## /moextflow/flow/listAllNode
```text
查询所有审批节点，包括已审批的和未审批的

说明：~~~~
listAllNode/${todoId},todoId为待办ID
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/flow/listAllNode/c7bac82b-f8c7-456f-ac47-d36ef7b0301b

#### 请求方式
> GET

#### Content-Type
> json

#### 请求Body参数
```javascript

```
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
[
	{
		"taskDefName": "User Task1",
		"taskDefKey": "usertask1",
		"asignee": "pengpeng",
		"startTime": 1678329580169,
		"endTime": 1678329580329,
		"durationInMillis": 160
	},
	{
		"taskDefName": "User Task222",
		"taskDefKey": "usertask222",
		"asignee": "peng1",
		"startTime": 1678329580331,
		"endTime": null,
		"durationInMillis": null
	}
]
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
taskDefName | User Task1 | String | 节点任务定义名称
taskDefKey | usertask1 | String | 节点任务标识
asignee | pengpeng | String | 处理人
startTime | 1678329580169 | Integer | 开始时间
endTime | 1678329580329 | Integer | 结束时间
durationInMillis | 160 | Integer | 间隔时间
## /moextflow/flow/getCurrentTask
```text
适用场景：
按待办ID获取流程当前所处的审批节点及状态

说明：
getCurrentTask/{todoId}，todoId为待办ID
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/flow/getCurrentTask/c7bac82b-f8c7-456f-ac47-d36ef7b0301b

#### 请求方式
> GET

#### Content-Type
> json

#### 请求Body参数
```javascript

```
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"id": 1083338309079535616,
	"applyUserCode": "pengpeng",
	"applyUserName": "彭彭",
	"receiveUserCode": "peng1",
	"receiveUserName": "彭彭",
	"status": "TODO",
	"processInstanceId": "a3ebb6e9-be23-11ed-b184-387a0ee276e2",
	"taskName": "测试流程标题",
	"taskId": "a405808d-be23-11ed-b184-387a0ee276e2",
	"taskCreateTime": 1678329580000,
	"taskReceiveTime": 1678329580000,
	"taskCompleteTime": null,
	"todoId": "c7bac82b-f8c7-456f-ac47-d36ef7b0301b",
	"formInstanceId": "1234",
	"stepNodeName": "User Task222",
	"isDel": false,
	"procDefKey": "testProcess",
	"createTime": 1678329580000,
	"updateTime": 1678329580000
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
id | 1083338309079535600 | Integer | ID
applyUserCode | pengpeng | String | 发起人用户名
applyUserName | 彭彭 | String | 发起人姓名
receiveUserCode | peng1 | String | 接收用户用户名
receiveUserName | 彭彭 | String | 接收用户姓名
status | TODO | String | 状态
processInstanceId | a3ebb6e9-be23-11ed-b184-387a0ee276e2 | String | 流程实例ID
taskName | 测试流程标题 | String | 任务名称
taskId | a405808d-be23-11ed-b184-387a0ee276e2 | String | 任务ID
taskCreateTime | 1678329580000 | Integer | 任务创建时间
taskReceiveTime | 1678329580000 | Integer | 任务接收时间
taskCompleteTime | null | Null | 任务完成时间
todoId | c7bac82b-f8c7-456f-ac47-d36ef7b0301b | String | 待办ID
formInstanceId | 1234 | String | 表单实例ID
stepNodeName | User Task222 | String | 节点步骤名
isDel | false | Boolean | 标记删除标识
procDefKey | testProcess | String | 流程定义标识
createTime | 1678329580000 | Integer | 创建时间
updateTime | 1678329580000 | Integer | 最后更新时间
## /moextflow/identity
```text
用户模块
```
#### Header参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### Query参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### Body参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
## /moextflow/identity/saveUser
```text
保存用户
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/identity/saveUser

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Header参数
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
Content-Type | application/json;charset=UTF-8 | Text | 是 | -
#### 请求Body参数
```javascript
{
  "flowNo":"123",
  "userCode":"pengpeng",
  "displayName":"彭彭",
  "email":"pengpeng@moext.com"
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | 123 | String | 是 | 流水号
userCode | pengpeng | String | 是 | 用户名
displayName | 彭彭 | String | 是 | 姓名
email | pengpeng@moext.com | String | 是 | 邮箱
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 操作结果
## /moextflow/identity/deleteUser
```text
删除用户
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/identity/deleteUser

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Header参数
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
Content-Type | application/json;charset=UTF-8 | Text | 是 | -
ACCESS_TOKEN | 13c3ba892b054c9798d63fea743d04b7 | Text | 是 | -
#### 请求Body参数
```javascript
{
  "flowNo": "123456",
  "userCode": "peng"
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | 123456 | String | 是 | 流水号
userCode | peng | String | 是 | 用户名
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 操作结果
## /moextflow/identity/saveGroup
```text
保存用户组
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/identity/saveGroup

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Header参数
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
Content-Type | application/json;charset=UTF-8 | Text | 是 | -
ACCESS_TOKEN | 13c3ba892b054c9798d63fea743d04b7 | Text | 是 | -
#### 请求Body参数
```javascript
{
  "flowNo": "1234",
  "id": "admin4",
  "type": "MGN4",
  "name": "管理员4"
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | 1234 | String | 是 | 流水号
id | admin4 | String | 是 | ID
type | MGN4 | String | 是 | 类型
name | 管理员4 | String | 是 | 姓名
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 操作结果
## /moextflow/identity/deleteGroup
```text
删除用户组
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/identity/deleteGroup

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Header参数
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
Content-Type | application/json;charset=UTF-8 | Text | 是 | -
ACCESS_TOKEN | 13c3ba892b054c9798d63fea743d04b7 | Text | 是 | -
#### 请求Body参数
```javascript
{
  "flowNo":"1234",
  "groupId":"admin4"
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | 1234 | String | 是 | 流水号
groupId | admin4 | String | 是 | 用户组标识
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 操作结果
## /moextflow/identity/createMembership
```text
创建用户-用户组关系
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/identity/createMembership

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Header参数
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
Content-Type | application/json;charset=UTF-8 | Text | 是 | -
ACCESS_TOKEN | 13c3ba892b054c9798d63fea743d04b7 | Text | 是 | -
#### 请求Body参数
```javascript
{
  "flowNo":"1234",
  "userCode":"pengpeng",
  "groupId":"admin2"
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | 1234 | String | 是 | 流水号
userCode | pengpeng | String | 是 | 用户名
groupId | admin2 | String | 是 | 用户组标识
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 操作结果
## /moextflow/identity/deleteMembership
```text
删除用户-用户组关系
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/identity/deleteMembership

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Header参数
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
Content-Type | application/json;charset=UTF-8 | Text | 是 | -
ACCESS_TOKEN | 13c3ba892b054c9798d63fea743d04b7 | Text | 是 | -
#### 请求Body参数
```javascript
{
  "flowNo": "1234",
  "userCode": "pengpeng",
  "groupId": "admin2"
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | 1234 | String | 是 | 流水号
userCode | pengpeng | String | 是 | 用户名
groupId | admin2 | String | 是 | 用户组标识
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 操作结果
## /moextflow/identity/syncMembershipByUser
```text
按用户全量同步用户-用户组关系
该接口会全量设置指定用户的用户组
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/identity/syncMembershipByUser

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Header参数
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
Content-Type | application/json;charset=UTF-8 | Text | 是 | -
ACCESS_TOKEN | 13c3ba892b054c9798d63fea743d04b7 | Text | 是 | -
#### 请求Body参数
```javascript
{
  "flowNo":"1234",
  "userCode":"peng3",
  "newGroupIdList":["admin1","admin2","admin3"]
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | 1234 | String | 是 | 流水号
userCode | peng3 | String | 是 | 用户名
newGroupIdList | admin1 | Array | 是 | 新用户组列表
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 同步结果
## /moextflow/identity/syncMembershipByGruop
```text
按用户组全量同步用户-用户组关系
该接口会全量覆盖指定用户组的用户列表
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/identity/syncMembershipByGruop

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Header参数
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
Content-Type | application/json;charset=UTF-8 | Text | 是 | -
ACCESS_TOKEN | 13c3ba892b054c9798d63fea743d04b7 | Text | 是 | -
#### 请求Body参数
```javascript
{
  "flowNo":"1234",
  "newUserCodeList":["peng1","peng2","pengpeng"],
  "groupId":"admin2"
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | 1234 | String | 是 | 流水号
newUserCodeList | peng1 | Array | 是 | 该组下用户名列表
groupId | admin2 | String | 是 | 用户组标识
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 同步结果
## /moextflow/todo
```text
待办模块
```
#### Header参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### Query参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### Body参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
## /moextflow/todo/listPage
```text
分页查询待办、已办、办结列表
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/todo/listPage

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Body参数
```javascript
{
	"flowNo": "peng",
	"receiveUserCode": "peng1",
	"pageNum": 1,
	"pageSize": 10
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | peng | String | 是 | 流水号
receiveUserCode | peng3 | String | 是 | 审批人用户名
pageNum | 1 | Integer | 是 | 页码
pageSize | 10 | Integer | 是 | 每页大小
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": {
		"size": 10,
		"numberOfElements": 10,
		"number": 1,
		"totalPages": 51,
		"totalElements": 509,
		"content": [
			{
				"id": 1086330352181579779,
				"applyUserCode": "pengpeng",
				"applyUserName": "彭彭",
				"receiveUserCode": "peng1",
				"receiveUserName": "彭彭",
				"status": "TODO",
				"processInstanceId": "8ee7076b-c4a0-11ed-bde0-387a0ee276e2",
				"taskName": "测试流程标题",
				"taskId": "8eebe8c8-c4a0-11ed-bde0-387a0ee276e2",
				"taskCreateTime": 1679042939000,
				"taskReceiveTime": 1679042939000,
				"taskCompleteTime": null,
				"todoId": "f844ed8a-d83e-4122-ba51-de97f485930c",
				"formInstanceId": "1234",
				"stepNodeName": "User Task222",
				"isDel": false,
				"procDefKey": "testProcess",
				"createTime": 1679042939000,
				"updateTime": 1679042939000
			},
			{
				"id": 1086330352181579778,
				"applyUserCode": "pengpeng",
				"applyUserName": "彭彭",
				"receiveUserCode": "peng1",
				"receiveUserName": "彭彭",
				"status": "TODO",
				"processInstanceId": "8ee70768-c4a0-11ed-bde0-387a0ee276e2",
				"taskName": "测试流程标题",
				"taskId": "8eebe8c7-c4a0-11ed-bde0-387a0ee276e2",
				"taskCreateTime": 1679042939000,
				"taskReceiveTime": 1679042939000,
				"taskCompleteTime": null,
				"todoId": "94130f4d-8572-498a-bafd-bb7a057d107e",
				"formInstanceId": "1234",
				"stepNodeName": "User Task222",
				"isDel": false,
				"procDefKey": "testProcess",
				"createTime": 1679042939000,
				"updateTime": 1679042939000
			},
			{
				"id": 1086330352181579777,
				"applyUserCode": "pengpeng",
				"applyUserName": "彭彭",
				"receiveUserCode": "peng1",
				"receiveUserName": "彭彭",
				"status": "TODO",
				"processInstanceId": "8ee7076a-c4a0-11ed-bde0-387a0ee276e2",
				"taskName": "测试流程标题",
				"taskId": "8eebe8ca-c4a0-11ed-bde0-387a0ee276e2",
				"taskCreateTime": 1679042939000,
				"taskReceiveTime": 1679042939000,
				"taskCompleteTime": null,
				"todoId": "4b33e9cf-0dd9-4827-b0e3-ad464091789a",
				"formInstanceId": "1234",
				"stepNodeName": "User Task222",
				"isDel": false,
				"procDefKey": "testProcess",
				"createTime": 1679042939000,
				"updateTime": 1679042939000
			},
			{
				"id": 1086330352181579776,
				"applyUserCode": "pengpeng",
				"applyUserName": "彭彭",
				"receiveUserCode": "peng1",
				"receiveUserName": "彭彭",
				"status": "TODO",
				"processInstanceId": "8ee6e04a-c4a0-11ed-bde0-387a0ee276e2",
				"taskName": "测试流程标题",
				"taskId": "8eebe8c9-c4a0-11ed-bde0-387a0ee276e2",
				"taskCreateTime": 1679042939000,
				"taskReceiveTime": 1679042939000,
				"taskCompleteTime": null,
				"todoId": "25be753e-ae2c-4986-b8ec-714fb597454b",
				"formInstanceId": "1234",
				"stepNodeName": "User Task222",
				"isDel": false,
				"procDefKey": "testProcess",
				"createTime": 1679042939000,
				"updateTime": 1679042939000
			},
			{
				"id": 1086330352122859522,
				"applyUserCode": "pengpeng",
				"applyUserName": "彭彭",
				"receiveUserCode": "peng1",
				"receiveUserName": "彭彭",
				"status": "TODO",
				"processInstanceId": "8ee4bd43-c4a0-11ed-bde0-387a0ee276e2",
				"taskName": "测试流程标题",
				"taskId": "8ee9027a-c4a0-11ed-bde0-387a0ee276e2",
				"taskCreateTime": 1679042939000,
				"taskReceiveTime": 1679042939000,
				"taskCompleteTime": null,
				"todoId": "f6ab85aa-ddb7-44b5-9ba4-38d60c31846e",
				"formInstanceId": "1234",
				"stepNodeName": "User Task222",
				"isDel": false,
				"procDefKey": "testProcess",
				"createTime": 1679042939000,
				"updateTime": 1679042939000
			},
			{
				"id": 1086330352122859521,
				"applyUserCode": "pengpeng",
				"applyUserName": "彭彭",
				"receiveUserCode": "peng1",
				"receiveUserName": "彭彭",
				"status": "TODO",
				"processInstanceId": "8ee4bd44-c4a0-11ed-bde0-387a0ee276e2",
				"taskName": "测试流程标题",
				"taskId": "8ee90279-c4a0-11ed-bde0-387a0ee276e2",
				"taskCreateTime": 1679042939000,
				"taskReceiveTime": 1679042939000,
				"taskCompleteTime": null,
				"todoId": "ddd74584-2a67-4415-aab0-869ae7f17180",
				"formInstanceId": "1234",
				"stepNodeName": "User Task222",
				"isDel": false,
				"procDefKey": "testProcess",
				"createTime": 1679042939000,
				"updateTime": 1679042939000
			},
			{
				"id": 1086330352122859520,
				"applyUserCode": "pengpeng",
				"applyUserName": "彭彭",
				"receiveUserCode": "peng1",
				"receiveUserName": "彭彭",
				"status": "TODO",
				"processInstanceId": "8ee49625-c4a0-11ed-bde0-387a0ee276e2",
				"taskName": "测试流程标题",
				"taskId": "8ee9027e-c4a0-11ed-bde0-387a0ee276e2",
				"taskCreateTime": 1679042939000,
				"taskReceiveTime": 1679042939000,
				"taskCompleteTime": null,
				"todoId": "84dad95d-85b4-4c63-8027-d87a620ffda2",
				"formInstanceId": "1234",
				"stepNodeName": "User Task222",
				"isDel": false,
				"procDefKey": "testProcess",
				"createTime": 1679042939000,
				"updateTime": 1679042939000
			},
			{
				"id": 1086330352059944960,
				"applyUserCode": "pengpeng",
				"applyUserName": "彭彭",
				"receiveUserCode": "peng1",
				"receiveUserName": "彭彭",
				"status": "TODO",
				"processInstanceId": "8ee2e849-c4a0-11ed-bde0-387a0ee276e2",
				"taskName": "测试流程标题",
				"taskId": "8ee77bc4-c4a0-11ed-bde0-387a0ee276e2",
				"taskCreateTime": 1679042939000,
				"taskReceiveTime": 1679042939000,
				"taskCompleteTime": null,
				"todoId": "f0ccfa65-c319-4b81-902e-e8695a7645ea",
				"formInstanceId": "1234",
				"stepNodeName": "User Task222",
				"isDel": false,
				"procDefKey": "testProcess",
				"createTime": 1679042939000,
				"updateTime": 1679042939000
			},
			{
				"id": 1086330351971864579,
				"applyUserCode": "pengpeng",
				"applyUserName": "彭彭",
				"receiveUserCode": "peng1",
				"receiveUserName": "彭彭",
				"status": "TODO",
				"processInstanceId": "8ee028e4-c4a0-11ed-bde0-387a0ee276e2",
				"taskName": "测试流程标题",
				"taskId": "8ee44800-c4a0-11ed-bde0-387a0ee276e2",
				"taskCreateTime": 1679042939000,
				"taskReceiveTime": 1679042939000,
				"taskCompleteTime": null,
				"todoId": "2616aa7e-af70-4fec-b869-18dc425bfaef",
				"formInstanceId": "1234",
				"stepNodeName": "User Task222",
				"isDel": false,
				"procDefKey": "testProcess",
				"createTime": 1679042939000,
				"updateTime": 1679042939000
			},
			{
				"id": 1086330351971864578,
				"applyUserCode": "pengpeng",
				"applyUserName": "彭彭",
				"receiveUserCode": "peng1",
				"receiveUserName": "彭彭",
				"status": "TODO",
				"processInstanceId": "8ee001c2-c4a0-11ed-bde0-387a0ee276e2",
				"taskName": "测试流程标题",
				"taskId": "8ee447fd-c4a0-11ed-bde0-387a0ee276e2",
				"taskCreateTime": 1679042939000,
				"taskReceiveTime": 1679042939000,
				"taskCompleteTime": null,
				"todoId": "fbb428e5-fb09-40a1-8f4d-08ba889127a3",
				"formInstanceId": "1234",
				"stepNodeName": "User Task222",
				"isDel": false,
				"procDefKey": "testProcess",
				"createTime": 1679042939000,
				"updateTime": 1679042939000
			}
		],
		"first": true,
		"last": false,
		"extraMap": {}
	}
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | - | Object | 内容
data.size | 10 | Integer | 每页大小
data.numberOfElements | 10 | Integer | 记录总数
data.number | 1 | Integer | 页码
data.totalPages | 51 | Integer | 总页码
data.totalElements | 509 | Integer | 总数量
data.content | - | Array | 
data.content.id | 1086330352181579800 | Integer | ID
data.content.applyUserCode | pengpeng | String | 发起人用户名
data.content.applyUserName | 彭彭 | String | 发起人姓名
data.content.receiveUserCode | peng1 | String | 审批人用户名
data.content.receiveUserName | 彭彭 | String | 审批人姓名
data.content.status | TODO | String | 流程状态
data.content.processInstanceId | 8ee7076b-c4a0-11ed-bde0-387a0ee276e2 | String | 流程实例ID
data.content.taskName | 测试流程标题 | String | 任务名
data.content.taskId | 8eebe8c8-c4a0-11ed-bde0-387a0ee276e2 | String | 任务ID
data.content.taskCreateTime | 1679042939000 | Integer | 任务创建时间
data.content.taskReceiveTime | 1679042939000 | Integer | 任务接收时间
data.content.taskCompleteTime | null | Null | 任务完成时间
data.content.todoId | f844ed8a-d83e-4122-ba51-de97f485930c | String | 待办ID
data.content.formInstanceId | 1234 | String | 业务表单ID
data.content.stepNodeName | User Task222 | String | 节点名
data.content.isDel | false | Boolean | 是否标记删除
data.content.procDefKey | testProcess | String | 流程定义标识
data.content.createTime | 1679042939000 | Integer | 创建时间
data.content.updateTime | 1679042939000 | Integer | 更新时间
data.first | true | Boolean | 是否第一页
data.last | false | Boolean | 是否最后一页
data.extraMap | - | Object | 扩展Map
## /moextflow/todo/count
```text
分页查询待办、已办、办结列表（统计数量）
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/todo/count

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Body参数
```javascript
{
  
  "flowNo":"peng",
  "receiveUserCode":"peng1"
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | peng | String | 是 | 流水号
receiveUserCode | peng1 | String | 是 | 接收人用户名
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": 509
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | 509 | Integer | 内容
## /moextflow/todo/detail
```text
查询待办详情
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/todo/detail

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Body参数
```javascript
{
  "flowNo":"peng",
  "todoId":"c7bac82b-f8c7-456f-ac47-d36ef7b0301b"
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | peng | String | 是 | 流水号
todoId | d185f7b0-46db-408f-af10-ddf37e2fe2fb | String | 是 | 待办ID
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": {
		"id": 1083338309079535616,
		"applyUserCode": "pengpeng",
		"applyUserName": "彭彭",
		"receiveUserCode": "peng1",
		"receiveUserName": "彭彭",
		"status": "TODO",
		"processInstanceId": "a3ebb6e9-be23-11ed-b184-387a0ee276e2",
		"taskName": "测试流程标题",
		"taskId": "a405808d-be23-11ed-b184-387a0ee276e2",
		"taskCreateTime": 1678329580000,
		"taskReceiveTime": 1678329580000,
		"taskCompleteTime": null,
		"todoId": "c7bac82b-f8c7-456f-ac47-d36ef7b0301b",
		"formInstanceId": "1234",
		"stepNodeName": "User Task222",
		"isDel": false,
		"procDefKey": "testProcess",
		"createTime": 1678329580000,
		"updateTime": 1678329580000
	}
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | - | Object | 内容
data.id | 1083338309079535600 | Integer | ID
data.applyUserCode | pengpeng | String | 发起人用户名
data.applyUserName | 彭彭 | String | 发起人姓名
data.receiveUserCode | peng1 | String | 接收人用户名
data.receiveUserName | 彭彭 | String | 接收人姓名
data.status | TODO | String | 状态
data.processInstanceId | a3ebb6e9-be23-11ed-b184-387a0ee276e2 | String | 流程实例ID
data.taskName | 测试流程标题 | String | 任务名称
data.taskId | a405808d-be23-11ed-b184-387a0ee276e2 | String | 任务ID
data.taskCreateTime | 1678329580000 | Integer | 任务创建时间
data.taskReceiveTime | 1678329580000 | Integer | 任务接收时间
data.taskCompleteTime | null | Number | 任务完成时间
data.todoId | c7bac82b-f8c7-456f-ac47-d36ef7b0301b | String | 待办ID
data.formInstanceId | 1234 | String | 业务表单ID
data.stepNodeName | User Task222 | String | 流程节点
data.isDel | false | Boolean | 是否标记删除
data.procDefKey | testProcess | String | 流程定义标识
data.createTime | 1678329580000 | Integer | 创建时间
data.updateTime | 1678329580000 | Integer | 更新时间
## /moextflow/todo/delete
```text
删除待办任务，标记删除
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/todo/delete

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Body参数
```javascript
{
  "flowNo":"peng",
  "todoId":"c7bac82b-f8c7-456f-ac47-d36ef7b0301b"
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | peng | String | 是 | 流水号
todoId | d185f7b0-46db-408f-af10-ddf37e2fe2fb | String | 是 | 待办ID
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 内容
## /moextflow/admin
```text
管理模块
```
#### Header参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### Query参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### Body参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
## /moextflow/admin/model
```text
模型管理
```
#### Header参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### Query参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### Body参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
## /moextflow/admin/model/listPage
```text
模型管理-分页条件查询
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/flowadmin/model/listPage

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Body参数
```javascript
{
	"flowNo": "peng",
	"pageNum": 1,
	"pageSize": 10,
	"category": "work1"
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | peng | String | 是 | 流水号
pageNum | 1 | Integer | 是 | 页码
pageSize | 10 | Integer | 是 | 每页大小
category | work1 | String | 否 | 模型分类
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": {
		"size": 10,
		"numberOfElements": 10,
		"number": 1,
		"totalPages": 2,
		"totalElements": 13,
		"content": [
			{
				"name": "测试模型1",
				"key": "k14",
				"category": "work1",
				"createTime": 1679652895287,
				"lastUpdateTime": 1679652938946,
				"version": 3,
				"metaInfo": "{\"name\":\"测试模型1\",\"revision\":3,\"description\":\"这是测试的模型\"}",
				"deploymentId": null,
				"editorSourceValueId": "b9340847-ca2c-11ed-9492-387a0ee276e2",
				"editorSourceExtraValueId": null,
				"tenantId": ""
			},
			{
				"name": "测试模型1",
				"key": "k13",
				"category": "work1",
				"createTime": 1679652892223,
				"lastUpdateTime": 1679652892227,
				"version": 1,
				"metaInfo": "{\"name\":\"测试模型1\",\"revision\":1,\"description\":\"这是测试的模型\"}",
				"deploymentId": null,
				"editorSourceValueId": "b76059b5-ca2c-11ed-9492-387a0ee276e2",
				"editorSourceExtraValueId": null,
				"tenantId": ""
			},
			{
				"name": "测试模型1",
				"key": "k12",
				"category": "work1",
				"createTime": 1679652888605,
				"lastUpdateTime": 1679652888610,
				"version": 1,
				"metaInfo": "{\"name\":\"测试模型1\",\"revision\":1,\"description\":\"这是测试的模型\"}",
				"deploymentId": null,
				"editorSourceValueId": "b53870a3-ca2c-11ed-9492-387a0ee276e2",
				"editorSourceExtraValueId": null,
				"tenantId": ""
			},
			{
				"name": "测试模型1",
				"key": "k11",
				"category": "work1",
				"createTime": 1679652885044,
				"lastUpdateTime": 1679652885049,
				"version": 1,
				"metaInfo": "{\"name\":\"测试模型1\",\"revision\":1,\"description\":\"这是测试的模型\"}",
				"deploymentId": null,
				"editorSourceValueId": "b3191311-ca2c-11ed-9492-387a0ee276e2",
				"editorSourceExtraValueId": null,
				"tenantId": ""
			},
			{
				"name": "测试模型1",
				"key": "k10",
				"category": "work1",
				"createTime": 1679652881762,
				"lastUpdateTime": 1679652881765,
				"version": 1,
				"metaInfo": "{\"name\":\"测试模型1\",\"revision\":1,\"description\":\"这是测试的模型\"}",
				"deploymentId": null,
				"editorSourceValueId": "b123f9cf-ca2c-11ed-9492-387a0ee276e2",
				"editorSourceExtraValueId": null,
				"tenantId": ""
			},
			{
				"name": "测试模型1",
				"key": "k9",
				"category": "work1",
				"createTime": 1679652876795,
				"lastUpdateTime": 1679652876799,
				"version": 1,
				"metaInfo": "{\"name\":\"测试模型1\",\"revision\":1,\"description\":\"这是测试的模型\"}",
				"deploymentId": null,
				"editorSourceValueId": "ae2e396d-ca2c-11ed-9492-387a0ee276e2",
				"editorSourceExtraValueId": null,
				"tenantId": ""
			},
			{
				"name": "测试模型1",
				"key": "k8",
				"category": "work1",
				"createTime": 1679652872069,
				"lastUpdateTime": 1679652872074,
				"version": 1,
				"metaInfo": "{\"name\":\"测试模型1\",\"revision\":1,\"description\":\"这是测试的模型\"}",
				"deploymentId": null,
				"editorSourceValueId": "ab5d3f1b-ca2c-11ed-9492-387a0ee276e2",
				"editorSourceExtraValueId": null,
				"tenantId": ""
			},
			{
				"name": "测试模型1",
				"key": "k7",
				"category": "work1",
				"createTime": 1679652867006,
				"lastUpdateTime": 1679652867011,
				"version": 1,
				"metaInfo": "{\"name\":\"测试模型1\",\"revision\":1,\"description\":\"这是测试的模型\"}",
				"deploymentId": null,
				"editorSourceValueId": "a858b1a9-ca2c-11ed-9492-387a0ee276e2",
				"editorSourceExtraValueId": null,
				"tenantId": ""
			},
			{
				"name": "测试模型1",
				"key": "k6",
				"category": "work1",
				"createTime": 1679652863855,
				"lastUpdateTime": 1679652863859,
				"version": 1,
				"metaInfo": "{\"name\":\"测试模型1\",\"revision\":1,\"description\":\"这是测试的模型\"}",
				"deploymentId": null,
				"editorSourceValueId": "a677bca7-ca2c-11ed-9492-387a0ee276e2",
				"editorSourceExtraValueId": null,
				"tenantId": ""
			},
			{
				"name": "测试模型1",
				"key": "k5",
				"category": "work1",
				"createTime": 1679652860166,
				"lastUpdateTime": 1679652860170,
				"version": 1,
				"metaInfo": "{\"name\":\"测试模型1\",\"revision\":1,\"description\":\"这是测试的模型\"}",
				"deploymentId": null,
				"editorSourceValueId": "a444d715-ca2c-11ed-9492-387a0ee276e2",
				"editorSourceExtraValueId": null,
				"tenantId": ""
			}
		],
		"first": true,
		"last": false,
		"extraMap": {}
	}
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | - | Object | 内容
data.size | 10 | Integer | 每页记录数
data.numberOfElements | 10 | Integer | 记录总数
data.number | 1 | Integer | 页码
data.totalPages | 2 | Integer | 总页数
data.totalElements | 13 | Integer | 总记录数
data.content | - | Array | 数据
data.content.name | 测试模型1 | String | 模型名称
data.content.key | k14 | String | 模型标识
data.content.category | work1 | String | 模型分类
data.content.createTime | 1679652895287 | Integer | 创建时间
data.content.lastUpdateTime | 1679652938946 | Integer | 最后更新时间
data.content.version | 3 | Integer | 版本号
data.content.metaInfo | {"name":"测试模型1","revision":3,"description":"这是测试的模型"} | String | 元数据
data.content.deploymentId | null | Null | 
data.content.editorSourceValueId | b9340847-ca2c-11ed-9492-387a0ee276e2 | String | 
data.content.editorSourceExtraValueId | null | Null | 
data.content.tenantId | - | String | 
data.first | true | Boolean | 是否第一页
data.last | false | Boolean | 是否最后一页
data.extraMap | - | Object | 扩展字段
## /moextflow/admin/model/saveOrUpdate
```text
创建或更新模型
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/flowadmin/model/saveOrUpdate

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Body参数
```javascript
{
  "flowNo": "1234",
  "key": "k14",
  "name": "测试模型1",
  "category": "work1",
  "description": "这是测试的模型"
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | 1234 | String | 是 | 流水号
key | k3 | String | 是 | 模型标识
name | 测试模型1 | String | 是 | 模型名称
category | work1 | String | 是 | 模型分类
description | 这是测试的模型 | String | 是 | 描述
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 操作结果
## /moextflow/admin/model/delete
```text
删除模型
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/flowadmin/model/delete

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Body参数
```javascript
{
  "flowNo": "peng",
  "id": "b93344f6-ca2c-11ed-9492-387a0ee276e2"
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | peng | String | 是 | 流水号
id | 3ff9f007-ca12-11ed-a478-387a0ee276e2 | String | 是 | 模型ID
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 内容
## /moextflow/admin/model/deploy
```text
部署模型
说明：部署指定模型
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/flowadmin/model/deploy

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Body参数
```javascript
{
  "flowNo": "peng",
  "id": "5c5242d0-ca2c-11ed-9492-387a0ee276e2"
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
flowNo | peng | String | 是 | 流水号
id | 5c5242d0-ca2c-11ed-9492-387a0ee276e2 | String | 是 | 模型ID
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 操作结果
## /moextflow/admin/model/deployUpdated
```text
部署所有更新模型
说明：部署所有更新过但未部署的模型
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/flowadmin/model/deployUpdated

#### 请求方式
> POST

#### Content-Type
> none

#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 操作结果
## /moextflow/admin/model/export
```text
导出模型
说明：/export/${modelId}, modelId=模型ID，直接响应文件
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/flowadmin/model/export/b75fbd74-ca2c-11ed-9492-387a0ee276e2

#### 请求方式
> GET

#### Content-Type
> json

#### 请求Body参数
```javascript

```
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
## /moextflow/admin/model/exportAll
```text
导出所有模型

说明：导出所有的模型为一个二进制文件，直接响应文件
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/flowadmin/model/exportAll

#### 请求方式
> GET

#### Content-Type
> json

#### 请求Body参数
```javascript

```
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
## /moextflow/admin/model/updateCategory
```text
更新模型分类
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/flowadmin/model/updateCategory

#### 请求方式
> POST

#### Content-Type
> json

#### 请求Body参数
```javascript
{
  "flowNo": "peng",
  "id": "5c5242d0-ca2c-11ed-9492-387a0ee276e2",
  "category": "work2"
}
```
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
category | work3 | String | 是 | 新分类
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 操作结果
## /moextflow/admin/model/import
```text
导入模型文件
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:8085/flowadmin/model/import

#### 请求方式
> POST

#### Content-Type
> form-data

#### 请求Body参数
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
file | ["D:\\work\\MoextFlow\\moextflow-service\\doc\\moextflow_apipost.json"] | String | 是 | 模型文件，使用模型导出功能导出的二进制文件
#### 认证方式
```text
noauth
```
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 0,
	"message": "success",
	"data": true
}
```
参数名 | 示例值 | 参数类型 | 参数描述
--- | --- | --- | ---
code | 0 | Integer | 响应码
message | success | String | 响应消息
data | true | Boolean | 操作结果