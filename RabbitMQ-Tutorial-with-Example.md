## Overview

RabbitMQ is a message-queueing software called a message broker or queue manager. It is a software where queues can be defined, applications may connect to the queues and transfer a message onto them. The basic architecture of a message queue is simple: there are client applications called producers that create messages and deliver them to the broker (the message queue). Other applications, called consumers, connect to the queue and subscribes to the messages to be processed.

RabbitMQ implements Advanced Message Queuing Protocol (AMQP). It provides client libraries for major programming languages.
In this tutorial we will use RabbitMQ Java client to demonstrates usage of RabbitMQ using Java programming language.

## Exchanges
Messages are not published directly to a queue, instead, the producer sends messages to an exchange. An exchange is responsible for the routing of the messages to the different queues. An exchange accepts messages from the producer application and routes them to message queues with the help of bindings and routing keys. A binding is a link between a queue and an exchange.

Diagram here

### Message flow in RabbitMQ
* The producer publishes a message to an exchange. When you create the exchange, you have to specify the type of it. The different types of exchanges are explained in detail later on.
* The exchange receives the message and is now responsible for the routing of the message. The exchange takes different message attributes into account, such as routing key, depending on the exchange type.
* Bindings have to be created from the exchange to queues. In this case, we see two bindings to two different queues from the exchange. The Exchange routes the message into the queues depending on message attributes.
* The messages stay in the queue until they are handled by a consumer
* The consumer handles the message.
### Types of Exchanges

diagram here

1. Direct: A direct exchange delivers messages to queues based on a message routing key. In a direct exchange, the message is routed to the queues whose binding key exactly matches the routing key of the message. If the queue is bound to the exchange with the binding key pdfprocess, a message published to the exchange with a routing key pdfprocess is routed to that queue.
1. Fanout: A fanout exchange routes messages to all of the queues that are bound to it.
1. Topic: The topic exchange does a wildcard match between the routing key and the routing pattern specified in the binding.
1. Headers: Headers exchanges use the message header attributes for routing.

## RABBITMQ AND SERVER CONCEPTS
Here are some important concepts that need to be described before we dig deeper into RabbitMQ. The default virtual host, the default user, and the default permissions are used in the examples that follow, but it is still good to have a feeling of what it is.

* Producer: Application that sends the messages.
* Consumer: Application that receives the messages.
* Queue: Buffer that stores messages.
* Message: Information that is sent from the producer to a consumer through RabbitMQ.
* Connection: A connection is a TCP connection between your application and the RabbitMQ broker.
* Channel: A channel is a virtual connection inside a connection. When you are publishing or consuming messages from a queue - it's all done over a channel.
* Exchange: Receives messages from producers and pushes them to queues depending on rules defined by the exchange type. To receive messages, a queue needs to be bound to at least one exchange.
* Binding: A binding is a link between a queue and an exchange.
* Routing key: The routing key is a key that the exchange looks at to decide how to route the message to queues. The routing key is like an address for the message.
* AMQP: AMQP (Advanced Message Queuing Protocol) is the protocol used by RabbitMQ for messaging.
* Users: It is possible to connect to RabbitMQ with a given username and password. Every user can be assigned permissions such as rights to read, write and configure privileges within the instance. Users can also be assigned permissions to specific virtual hosts.
* Vhost, virtual host: A Virtual host provides a way to segregate applications using the same RabbitMQ instance. Different users can have different access privileges to different vhost and queues and exchanges can be created, so they only exist in one vhost.

## Publish/Subscribe Example
In this tutorial, we will use a Publish/Subscribe concept means we'll deliver a message to multiple consumers. This pattern is known as "publish/subscribe".

To illustrate the pattern, we're going to build a simple logging system. It will consist of two programs -- the first will emit log messages and the second will receive and print them.

## RabbitMQ Setup
For the beginning let’s run RabbitMQ using official setup guide here.

## Tools and technologies used
* RabbitMQ Java client- 5.5.1
* IDE - Eclipse Noen
* Maven 3.5.3
* JavaSE - 1.8

## Development Steps
1. Create a Simple Maven Project
1. Project Directory Structure
1. Add jar Dependencies to pom.xml
1. Create EmitLog(Publisher)
1. Create ReceiveLogs(Subscriber)
1. Run an Application

## 1. Create a Simple Maven Project
Use this article to create simple Maven project in Eclipse IDE.


## 2. Project Directory Structure
The project directory structure for your reference - Diagram here

## 3. Add jar Dependencies to pom.xml
```xml
<project
    xmlns="http://maven.apache.org/POM/4.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>net.javaguides.rabbitmq</groupId>
    <artifactId>rabbitmq-publisher-subscriber-example</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <dependencies>
        <!-- https://mvnrepository.com/artifact/com.rabbitmq/amqp-client -->
        <dependency>
            <groupId>com.rabbitmq</groupId>
            <artifactId>amqp-client</artifactId>
            <version>5.5.1</version>
        </dependency>
    </dependencies>
</project>
```
## 4. Create EmitLog
In this example, the Publisher program, which emits log messages.Note that we are using "pub-sub-queue" queue name. Here goes the code for EmitLog.java program:
```java
package net.javaguides.rabbitmq.pubsub;

import com.rabbitmq.client.BuiltinExchangeType;
import com.rabbitmq.client.Channel;
import com.rabbitmq.client.Connection;
import com.rabbitmq.client.ConnectionFactory;

public class EmitLog {
    private static final String EXCHANGE_NAME = "pub-sub-queue";

    public static void main(String[] argv) throws Exception {
        ConnectionFactory factory = new ConnectionFactory();
        factory.setHost("localhost");
        try (Connection connection = factory.newConnection(); Channel channel = connection.createChannel()) {
            channel.exchangeDeclare(EXCHANGE_NAME, BuiltinExchangeType.FANOUT);

            for (int i = 0; i < 10; i++) {
                String message = "Helloworld message - " + i;
                channel.basicPublish(EXCHANGE_NAME, "", null, message.getBytes("UTF-8"));
                System.out.println(" [x] Sent '" + message + "'");
            }
        }
    }
}
```
As you see, after establishing the connection we declared the exchange. This step is necessary as publishing to a non-existing exchange is forbidden.


## 5. Create ReceiveLogs
This program receives logs consumes logs from the queue. Here is the complete code:
```java
package net.javaguides.rabbitmq.pubsub;

import com.rabbitmq.client.BuiltinExchangeType;
import com.rabbitmq.client.Channel;
import com.rabbitmq.client.Connection;
import com.rabbitmq.client.ConnectionFactory;
import com.rabbitmq.client.DeliverCallback;

/**
 * Recieve logs program 
 * @author Ramesh Fadatare
 *
 */
public class ReceiveLogs {
    private static final String EXCHANGE_NAME = "pub-sub-queue";

    public static void main(String[] argv) throws Exception {
        ConnectionFactory factory = new ConnectionFactory();
        factory.setHost("localhost");
        Connection connection = factory.newConnection();
        Channel channel = connection.createChannel();

        channel.exchangeDeclare(EXCHANGE_NAME, BuiltinExchangeType.FANOUT);
        String queueName = channel.queueDeclare().getQueue();
        channel.queueBind(queueName, EXCHANGE_NAME, "");

        System.out.println(" [*] Waiting for messages. To exit press CTRL+C");

        DeliverCallback deliverCallback = (consumerTag, delivery) - > {
            String message = new String(delivery.getBody(), "UTF-8");
            System.out.println(" [x] Received '" + message + "'");
        };
        channel.basicConsume(queueName, true, deliverCallback, consumerTag - > {});
    }
}
```
## 6. Running Programs
First run ReceiveLogs class and which waits for messages from queue. 
diagram here

Next, run the EmitLog class which sends 10 hello world log messages over the queue.

diagram here

Now, you can see the logs on the console of ReceiveLogs class which receives messages from a queue and print them to the console. Here is the diagram:

diagram here

## Reference
https://www.rabbitmq.com/tutorials/tutorial-three-java.html