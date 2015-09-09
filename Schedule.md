### 1. GET           /kindergarten/:kg/class/:classId/schedule                          

***example: https://www.cocobabys.com/kindergarten/93740362/class/777666/schedule***

json response:
```json
[
{
"error_code":0,"school_id":93740362,"class_id":777666,"schedule_id":124,"timestamp":1394642036374,
"week":{
  "mon":{"am":"手工李耳erwfwer","pm":"语文"},
  "tue":{"am":"木工丽儿","pm":"数学"},
  "wed":{"am":"电工","pm":"化学"},
  "thu":{"am":"钳工","pm":"政治"},
  "fri":{"am":"车工","pm":"历史"}}}
]
```

### 2. GET           /kindergarten/:kg/class/:classId/schedule/preview                  

***example: https://www.cocobabys.com/kindergarten/93740362/class/777666/schedule/preview***

json response: 
```json
[{"error_code":0,"school_id":93740362,"class_id":777666,"schedule_id":124,"timestamp":1394642036374}]
```

### 3. GET           /kindergarten/:kg/class/:classId/schedule/:scheduleId              

***example: https://www.cocobabys.com/kindergarten/93740362/class/777666/schedule/124***

json response: 
```json
{
"error_code":0,"school_id":93740362,"class_id":777666,"schedule_id":124,"timestamp":1394642036374,
"week":{
  "mon":{"am":"手工李耳erwfwer","pm":"语文"},
  "tue":{"am":"木工丽儿","pm":"数学"},
  "wed":{"am":"电工","pm":"化学"},
  "thu":{"am":"钳工","pm":"政治"},
  "fri":{"am":"车工","pm":"历史"}}
}
```

### 4. POST          /kindergarten/:kg/class/:classId/schedule/:scheduleId              


> not applicable from mobile app 

### 5. POST          /kindergarten/:kg/class/:classId/schedule                          

> not applicable from mobile app 