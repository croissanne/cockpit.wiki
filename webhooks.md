## Introducing a distributed queue for tests behind pull_request webhook

### Reshuffling current workflow

The current cockpit-tests would split into cockpit-tasks and a new cockpit-tests.

#### cockpit-tasks:

Single webhook endpoint listening for different events.

In case of pull_request webhook event queues messages into a distributed queue.

Able to queue into different queues according to priority, environment it can
run in,... Messages should of course contain all the necessary data to run
tests-invoke.

Has tests-scan functionality, can refill queue on demand or startup.

tests-scan would need to be altered so it no longer writes tests-invoke commands.

#### cockpit-tests:

Dequeues messages.

Contains tests-invoke, which now would be a consumer of the distributed queue.

In case of NSQ keeps message alive.

### AMQP vs NSQ

AMQP requeues a message if the tcp connection resets. While NSQ doesn't do that
and relies on the timeout to requeue messages, consumers can extend the timeout
up until the maximum allowed time.

