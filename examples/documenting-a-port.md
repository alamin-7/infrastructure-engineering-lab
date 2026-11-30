# Illustrative note: observing a listening port

Status: ILLUSTRATIVE FORMAT EXAMPLE
Execution status: NOT RUN
Topic: Linux and networking

## Concept

A service accepts network connections through a listening socket. A process owns that socket, and the listening address and port affect where clients can reach it.

## Question

How can I check whether an independent local service is listening on the address and port I expect?

## Proposed read-only observation

On a Linux machine with the ss utility:

~~~bash
ss -ltn
~~~

Options to explain in my own words:

- l: show listening sockets.
- t: select TCP sockets.
- n: show numeric addresses/ports.

## Expected result

If a chosen local TCP service is running and listening, its address and port should appear in the output.

This is a prediction, not captured command output.

## Actual observation

NOT RUN. Replace this section with observations from an independent local exercise.

## Practical follow-up

Start an independent local service using its documented procedure. Record its chosen port, run the observation, stop the service, and compare again.

## Limits

A listening socket alone does not prove that an application operation or database dependency works.

## My explanation after practicing

To be written after performing the exercise.

