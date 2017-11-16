## As an distributed project, how to notify the clients that the command has been finished?[Resolved]
1. Every command have an unique id(It is auto-generated when the command object initialized.)
2. Every domain event have an commandUniqueId which stand for the unique id of command.
3. We need to use the SignalR to push the command result, so every clients need open an SignalR connection.
4. When an command is published in the api side, the api will return unique id of assigned command to the clients.
5. Every domain event which is triggered by the assigned command, will hold the unique id of the assigned command.
5. When the last domain event finished(success or failure), it will send the result with the unqiue id of assigned command to the SignalR server.
6. All the clients will retrieve the message, if the client hold an same unique id, it will show the success or error message and do relative opeation.

## 如何避免一个RabbitMQ消费者实例由于发生错误而中止，其正在处理的消息被其他RabbitMQ消费者实例重复消费。
## 如果判断服务器已经满负荷，评判标准是什么