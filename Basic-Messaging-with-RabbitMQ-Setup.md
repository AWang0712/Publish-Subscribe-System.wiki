# Basic Messaging with RabbitMQ Setup

## Overview
This guide covers the setup of a basic publish-subscribe system using RabbitMQ with Spring Boot. It walks through running a RabbitMQ server with Docker, sending messages via a REST controller, and receiving messages with a RabbitMQ listener.

## Prerequisites
Before starting, ensure you have the following installed:
- Docker Desktop (for running RabbitMQ)
- IntelliJ IDEA
- Java JDK 17
- Maven (for building the project)

## Starting RabbitMQ with Docker
1. If you haven't already pulled the RabbitMQ Docker image with the management plugin, or if you're setting this up for the first time, run the following command:

    ```bash
    docker pull rabbitmq:3-management
    ```
    This step is optional if you've previously pulled the image.

2. Start the RabbitMQ container, mapping the necessary ports:

    ```bash
    docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management
    ```

3. Access the RabbitMQ management UI by visiting `http://localhost:15672`. Default login credentials are `guest` for both username and password.

## Stopping RabbitMQ and Cleaning Up

When you're done working with RabbitMQ, you may want to stop the container to free up system resources:

1. To stop the RabbitMQ Docker container, execute:

    ```bash
    docker stop rabbitmq
    ```

2. (Optional) If you wish to remove the container completely from your system, run:

    ```bash
    docker rm rabbitmq
    ```
    Removing the container is optional and recommended only if you need to clean up or intend to start a fresh container next time.

Remember, stopping or removing the container will not delete the RabbitMQ Docker image, so you won't need to pull the image again unless you manually remove it or want to update to a newer version.
    ```

3. Access the RabbitMQ management UI by visiting `http://localhost:15672`. Default login credentials are `guest` for both username and password.

## Running the Spring Boot Application

1. Open the project in IntelliJ IDEA.

2. Ensure the `application.yml` in the `web-module` has the RabbitMQ configurations set correctly.

3. Run the `WebModuleApplication` to start the application.

## Sending Test Messages with Postman

1. Open Postman and set up a new `POST` request to `http://localhost:8080/send`.

2. In the Headers section, set `Content-Type` to `text/plain`.

3. Enter the message to send in the request body.

4. Send the request and check the IntelliJ IDEA console for a confirmation that the message was sent and received.

## Verifying Message Consumption

Check the IntelliJ IDEA console logs. The results indicated that messages were sent and received, which confirms that the messaging functionality is operational.

## Troubleshooting

- Ensure Docker is running and the RabbitMQ container is up.
- Verify RabbitMQ configurations in `application.yml` are correct.
- Check IntelliJ IDEA console for any error messages.
