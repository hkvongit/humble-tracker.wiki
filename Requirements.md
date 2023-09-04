Normally for error logging and monitoring we use some built in solutions like Sentry or LogRocket. For simple application these may be overkill. For a small application, we need a small solution for error logging.

# Requirements
1. We need to send the logs via an API.
2. Currently we need only support for a single project. Will see in future if anyone request for the project based segregation.
3. Authentication by secret key is enough for now.
4. A minimal UI is required to see and filter the logs.

# How client could send the data
When we listen to errors happening in browser window, we can get something like this:
```js
window.onerror = (a, b, c, d, e) => {
  console.log(`message: ${a}`);
  console.log(`source: ${b}`);
  console.log(`lineno: ${c}`);
  console.log(`colno: ${d}`);
  console.log(`error: ${e}`);

  return true;
};
```
So we can send some data in this format via API.

## API schema

### API to post the logs
```js
secretKey: string;
projectCode: string;
error: {
  string: string;
  type: string;
  meta: string;
}
```
### DB Table scheme
errorString
errorType
errorMeta
userIp
projectCode:



# References
- [Window Error Event - MDN](https://developer.mozilla.org/en-US/docs/Web/API/Window/error_event)
- [Getting client's IP address](https://stackoverflow.com/a/8107922/16939495)

