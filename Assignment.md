# 1. GET           /kindergarten/:kg/assignment                                       

parameters: from/to/most/class_id

class_id is optional, return assignments from specific class if it is given.

format: class_id=777888,777999,77780

json response: `[{"id":3,"timestamp":12314313123,"title":"老师再见。","content":"今天请带一只小兔子回家。","publisher":"杨老师","icon_url":"http://suoqin-test.u.qiniudn.com/FgPmIcRG6BGocpV1B9QMCaaBQ9LK","class_id":777666},`
`{"id":2,"timestamp":12313313123,"title":"家长你好。","content":"今天的作业是吃饭。","publisher":"朱老师","icon_url":"http://suoqin-test.u.qiniudn.com/Fget0Tx492DJofAy-ZeUg1SANJ4X","class_id":777888},`
`{"id":1,"timestamp":12312313123,"title":"老师你好。","content":"今天的作业是写生。","publisher":"马老师","icon_url":"http://suoqin-test.u.qiniudn.com/FgPmIcRG6BGocpV1B9QMCaaBQ9LK","class_id":777888}]`


# 2. POST          /kindergarten/:kg/assignment                                       

create a new assignment

request payload: `{"title": "String", "content": "String", "publisher": "String", "icon_url": "Option[String]", "class_id": 777666}`
icon_url is optional.

json response: `{"id":1,"timestamp":12312313123,"title":"老师你好。","content":"今天的作业是写生。","publisher":"马老师","icon_url":"http://suoqin-test.u.qiniudn.com/FgPmIcRG6BGocpV1B9QMCaaBQ9LK","class_id":777888}`

# 3. POST          /kindergarten/:kg/assignment/:assignmentId                         

update an existing assignment

request payload: `{"title": "String", "content": "String", "publisher": "String", "icon_url": "Option[String]", "class_id": 777666}`
icon_url is optional.

json response: `{"id":1,"timestamp":12312313123,"title":"老师你好。","content":"今天的作业是写生。","publisher":"马老师","icon_url":"http://suoqin-test.u.qiniudn.com/FgPmIcRG6BGocpV1B9QMCaaBQ9LK","class_id":777888}`
