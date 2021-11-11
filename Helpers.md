## `asyncHandler`

Located in `middleware/async.js`, `asyncHandler` can be used by express middleware to catch errors in your promises.

Usage:

```js
const functionName = asyncHandler(async () => {
    // Do something...
})
```

## `SuccessfulResponse`

Located in `middleware/SuccessfulResponse.js`, `SuccessfulResponse` can be used in your `Controller` to send a response.

`SuccessfulResponse` takes a few parameters:

- `res`: The response object.
- `statusCode`: The status code you want to send with your response.
- `message`: The message you want to send with your response.
- `data`: Any data you want to send with your response.

`SuccessfulResponse` sends a response with a status code of `statusCode` and a body of:

```js
{
    success: true,
    message: <message>,
    data: <data>,
}
```