This wiki will be used to track information for the Lowbar application.

This is an application that uses the following:

CORS: Cross-origin resource sharing (CORS) allows AJAX requests to skip the Same-origin policy and access resources from remote hosts.

Here are some reasons for using CORS with Express
https://www.section.io/engineering-education/how-to-use-cors-in-nodejs-with-express/
https://medium.com/zero-equals-false/using-cors-in-express-cac7e29b005b

>The client and server have a different origin from each other, i.e., accessing resources from a different server. In this case, trying to make a request to a resource on the other server will fail.

>This is a security concern for the browser. CORS comes into play to disable this mechanism and allow access to these resources. CORS will add a response header access-control-allow-origins and specify which origins are permitted. CORS ensures that we are sending the right headers.

>Therefore, a public server handling a public API will add a CORS related header to the response. The browser on the client machine will look at this header and decide whether it is safe to deliver that response to the client or not.