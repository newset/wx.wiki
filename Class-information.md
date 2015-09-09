### 1. GET           /kindergarten/:kg/class                                            


json response: 
```json
[{"school_id":93740362,"class_id":777888,"name":"苹果班"},
{"school_id":93740362,"class_id":777999,"name":"香蕉班"},
{"school_id":93740362,"class_id":777666,"name":"梨儿班"}]
```

### 2. POST          /kindergarten/:kg/class                                            

not applicable from mobile app 

request payload: 
```json
{"school_id": 93740362, "class_id": 123456, "name": "班级名字1"}
```

json reponse: 
```json
{
   "school_id": 93740362,
   "class_id": 123456,
   "name": "班级名字1"
}
```

### 3. POST          /kindergarten/:kg/class/:classId                                  

not applicable from mobile app 