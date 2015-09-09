如果客户端收到BadRequest，
通常是因为post的json格式不合法，服务器端会严格检查每个字段的名称和类型，字符串一定要有引号，字段名也要有引号。
例如：
`{"phonenum": "13408654680", "user_id": "", "channel_id": ""}`是合法的，而
`{phonenum: "13408654680", "user_id": "", "channel_id": ""}`会得到BadRequest,打开chrome的控制台可以看到response里面包含的错误原因
