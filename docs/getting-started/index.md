# Introduction

VLatte is a **fast and lightweight API mocking framework**. It lets you run a mock server that stands in for a service your application depends on. Your client sends its usual network requests, and you define how the server responds. You can start VLatte inside a Go test or run it as a standalone server from YAML or JSON mock files for applications written in any language.

## Make integration tests repeatable

Imagine a scheduling app that asks a partner API for available appointments. You want to know whether the app shows the right times and what it tells the user when the calendar is full. In a shared test environment, someone else can book the last appointment while your test is running. With VLatte, one test can supply two open slots and another can return an empty list. Each test can check both the date the app requested and what appeared on screen. [Test a frontend client](/guides/testing-a-frontend-client).

## Build the frontend and backend in parallel

A frontend team often needs to build a feature before the backend API is ready. The teams can start by agreeing on a contract covering the requests the frontend will send, the shape of a successful response, and the errors it should handle. The frontend team can turn those examples into mock files and use VLatte to build, test, and demo the interface while the backend team implements the API. Once the endpoint is available, the frontend can switch its API URL and run the same flows against the implementation. [Generate mocks from an OpenAPI contract](/openapi/generate).

## Exercise failures that are hard to reproduce

A live API can run smoothly through every test and still time out or drop a connection in production. A mock server lets you choose when those conditions occur. A regression test can replay a response that once broke your client. An end-to-end test can delay a reply and check what users see when the request times out. For a controlled chaos experiment, have VLatte return `503 Service Unavailable` twice and then succeed. You can check whether the application recovers and how many attempts it takes. [Record and replay a response](/guides/record-and-replay) or [run a chaos experiment](/guides/chaos-testing).

## Two ways to use it

| | In Go tests | With the `vlatte` CLI |
|---|---|---|
| Starts | `mockhttp.MustNew()` or `mockgrpc.MustNew()` in the test | `vlatte`, a binary or a [Docker image](/run/docker) |
| Mocks | Built in Go, or loaded from [mock files](/http/mock-files) | [Mock files](/http/mock-files), and the [admin API](/admin-api/) |
| Fits | Unit and integration tests of Go code | Any language, local development, demos, CI environments |

Both modes load the same mock files and share the matching, reply, recording and verification features. Go also supports callbacks and custom reply functions that a declarative file cannot hold.

[Choose an installation method](/getting-started/installation), then follow the [quick start](/getting-started/quick-start) to make your first request.
