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
    message: message,
    data: data,
}
```

`SuccessfulResponse` has a `buildResponse` function that sends the response. Make sure to call it after you instantiate your `SuccessfulResponse`.

### Usage

Import the class into your file.

At the end of your controller function, use:

```js
new SuccessfulResponse(
    res,
    200,
    "Your message with the response",
    data
).buildResponse()
```

## `ErrorResponse`

The `ErrorResponse` class makes use of the custom `errorHandler` middleware to send a response if an error occurred.

### Usage

Import the class into your file.

Inside a controller function:

```js
return next(new ErrorResponse("Your error message", 404))
```