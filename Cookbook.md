# 1. GET           /kindergarten/:kg/cookbook                                         

json response: `[{"error_code":0,"school_id":93740362,"cookbook_id":123,"timestamp":0,"extra_tip":"陷好皮薄",`
`"week":{"mon":{"breakfast":"荷包蛋，鹌鹑蛋，牛肉饼","lunch":"兰州拉面，京酱肉丝","dinner":"土豆西红柿，野菜炖蘑菇","extra":"兰州烧饼"},`
`"tue":{"breakfast":"啤酒，鹌鹑蛋，牛肉饼","lunch":"兰州拉面，京酱肉丝","dinner":"啤酒，鹌鹑蛋，牛肉饼","extra":"兰州烧饼"},`
`"wed":{"breakfast":"咖啡，鹌鹑蛋，牛肉饼","lunch":"兰州拉面，京酱肉丝","dinner":"兰州拉面，京酱肉丝","extra":"兰州烧饼"},`
`"thu":{"breakfast":"臭豆腐，鹌鹑蛋，牛肉饼","lunch":"兰州拉面，京酱肉丝","dinner":"土豆西红柿，野菜炖蘑菇","extra":"兰州烧饼"},`
`"fri":{"breakfast":"二锅头，鹌鹑蛋，牛肉饼","lunch":"兰州拉面，京酱肉丝","dinner":"土豆西红柿，野菜炖蘑菇","extra":"兰州烧饼"}}}]`

# 2. GET           /kindergarten/:kg/cookbook/preview                                 

json response: `[{"error_code":0,"school_id":93740362,"cookbook_id":123,"timestamp":0}]`

# 3. GET           /kindergarten/:kg/cookbook/:cookbookId                             

json response: `{"error_code":0,"school_id":93740362,"cookbook_id":123,"timestamp":0,"extra_tip":"陷好皮薄",`
`"week":{"mon":{"breakfast":"荷包蛋，鹌鹑蛋，牛肉饼","lunch":"兰州拉面，京酱肉丝","dinner":"土豆西红柿，野菜炖蘑菇","extra":"兰州烧饼"},`
`"tue":{"breakfast":"啤酒，鹌鹑蛋，牛肉饼","lunch":"兰州拉面，京酱肉丝","dinner":"啤酒，鹌鹑蛋，牛肉饼","extra":"兰州烧饼"},`
`"wed":{"breakfast":"咖啡，鹌鹑蛋，牛肉饼","lunch":"兰州拉面，京酱肉丝","dinner":"兰州拉面，京酱肉丝","extra":"兰州烧饼"},`
`"thu":{"breakfast":"臭豆腐，鹌鹑蛋，牛肉饼","lunch":"兰州拉面，京酱肉丝","dinner":"土豆西红柿，野菜炖蘑菇","extra":"兰州烧饼"},`
`"fri":{"breakfast":"二锅头，鹌鹑蛋，牛肉饼2","lunch":"兰州拉面，京酱肉丝","dinner":"土豆西红柿，野菜炖蘑菇","extra":"兰州烧饼"}}}`

# 4. POST          /kindergarten/:kg/cookbook/:cookbookId                             

request payload: `{"error_code":0,"school_id":93740362,"cookbook_id":123,"timestamp":0,"extra_tip":"陷好皮薄",`
`"week":{"mon":{"breakfast":"荷包蛋，鹌鹑蛋，牛肉饼","lunch":"兰州拉面，京酱肉丝","dinner":"土豆西红柿，野菜炖蘑菇","extra":"兰州烧饼"},`
`"tue":{"breakfast":"啤酒，鹌鹑蛋，牛肉饼","lunch":"兰州拉面，京酱肉丝","dinner":"啤酒，鹌鹑蛋，牛肉饼","extra":"兰州烧饼"},`
`"wed":{"breakfast":"咖啡，鹌鹑蛋，牛肉饼","lunch":"兰州拉面，京酱肉丝","dinner":"兰州拉面，京酱肉丝","extra":"兰州烧饼"},`
`"thu":{"breakfast":"臭豆腐，鹌鹑蛋，牛肉饼","lunch":"兰州拉面，京酱肉丝","dinner":"土豆西红柿，野菜炖蘑菇","extra":"兰州烧饼"},`
`"fri":{"breakfast":"二锅头，鹌鹑蛋，牛肉饼2","lunch":"兰州拉面，京酱肉丝","dinner":"土豆西红柿，野菜炖蘑菇","extra":"兰州烧饼"}}}`

json response: `{"error_code":0,"school_id":93740362,"cookbook_id":123,"timestamp":0,"extra_tip":"陷好皮薄",`
`"week":{"mon":{"breakfast":"荷包蛋，鹌鹑蛋，牛肉饼","lunch":"兰州拉面，京酱肉丝","dinner":"土豆西红柿，野菜炖蘑菇","extra":"兰州烧饼"},`
`"tue":{"breakfast":"啤酒，鹌鹑蛋，牛肉饼","lunch":"兰州拉面，京酱肉丝","dinner":"啤酒，鹌鹑蛋，牛肉饼","extra":"兰州烧饼"},`
`"wed":{"breakfast":"咖啡，鹌鹑蛋，牛肉饼","lunch":"兰州拉面，京酱肉丝","dinner":"兰州拉面，京酱肉丝","extra":"兰州烧饼"},`
`"thu":{"breakfast":"臭豆腐，鹌鹑蛋，牛肉饼","lunch":"兰州拉面，京酱肉丝","dinner":"土豆西红柿，野菜炖蘑菇","extra":"兰州烧饼"},`
`"fri":{"breakfast":"二锅头，鹌鹑蛋，牛肉饼2","lunch":"兰州拉面，京酱肉丝","dinner":"土豆西红柿，野菜炖蘑菇","extra":"兰州烧饼"}}}`

