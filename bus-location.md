### 校车登陆
- POST          /employee_login.do

### 校车位置汇报
- POST          /api/v2/kindergarten/:kg/bus_driver/:driverId/location                 

### 校车刷卡
- POST          /api/v2/kindergarten/:kg/bus_driver/:driverId/check_in 
- POST          /api/v2/kindergarten/:kg/bus_driver/:driverId/check_out
Payload like normal check in
{"school_id":93740362,"card_no":"0001234567", "card_type":0, "notice_type": 0, "record_url": "", "timestamp":0}
- POST          /api/v2/kindergarten/:kg/bus_driver/:driverId/batch_check_out         
Payload is the list of check info with different child ids:
[{"school_id":93740362,"child_id":"1_1391836223533","check_type":11,"timestamp":1430835503028},{"school_id":93740362,"child_id":"1_93740362_456","check_type":11,"timestamp":1430835503028}]
- POST          /api/v2/kindergarten/:kg/bus_driver/:driverId/batch_check_in         
Payload is the list of check info with different child ids:
[{"school_id":93740362,"child_id":"1_1391836223533","check_type":12,"timestamp":1430835503028},{"school_id":93740362,"child_id":"1_93740362_456","check_type":12,"timestamp":1430835503028}]

### 校车点到
- POST         /api/v2/kindergarten/:kg/bus_driver/:driverId/child_off_bus
{"school_id":93740362,"child_id":"1_1391836223533", "check_type": 11, "timestamp":0}

- POST          /api/v2/kindergarten/:kg/bus_driver/:driverId/child_on_bus
{"school_id":93740362,"child_id":"1_1391836223533", "check_type": 10, "timestamp":0}


### 校车位置查询
- GET           /api/v2/kindergarten/:kg/last_bus_location/:childId      

         

### 学生校车计划
- GET           /api/v2/kindergarten/:kg/bus_driver/:driverId/plans   
- GET           /api/v2/kindergarten/:kg/child/:childId/plan          
- POST          /api/v2/kindergarten/:kg/child/:childId/plan   
{"driver_id":"3_93740362_9977","child_id":"2_93740362_789","school_id":93740362}       
- DELETE        /api/v2/kindergarten/:kg/child/:childId/plan        
- POST          /api/v2/kindergarten/:kg/children_plans
[{"driver_id":"3_93740362_9977","child_id":"2_93740362_123","school_id":93740362},{"driver_id":"3_93740362_9977","child_id":"2_93740362_456","school_id":93740362}]  