In Arrow functions if we use this keyword it will consider as a global object and will not return the value of object field value.

So if we need to use this key word inside object functions then better to use function() instead of arrow functions 


exports fieldname= Can be anything like function or variable or object 

while using in the another file , we should use 

const filefield=require (file name)

if we need to use those files functions or fields or objects , it should be accessed via filefield.function name() or filefield.variable or filefield.object.fields 

This is way to exports multiple things in single file. 


Along with that if you want to export the default function without name then use exports= Module.exports = default function name (NOTE : here i didn't mention any field name while export in the file)

so while using in another file  const filefield=require (file name) , here if i call filefield() that will call the defult function which we did the module.exports or exports without file name. In the file we can export default functions , functions , fields , objects. Based on the exports we should use it respectively 


module.exports should be used for without name on function or object 

exports should be used for for with name objects or fields (in other words for constructor function or object to export we should use module.exports it means without name -- NOTE : in a file we can have only one constructor function and one constructor object , for other exports we can user exports it mean with name) 

there is no restrictions on number of functions/fields/objects exported in the file 

Inside the class , while creating a methods we no need to mention function keyword

Whenever there is an asyc methods is getting called , the below code will be executed automatically before async method completed. That's node nature.But when we want the below code should be executed after that async method done or have dependency with that async method then SOLUTION is --> for a Async method we should pass a callback function and pass the result to the callback function and pass the below code as callback function. So once the async code is done the below code will be executed as callback. 

So whenever the code you want to sync up b/w async and next code , use its a callback process 


In Nodejs or JS --> in If condition simply add the variable then it means the expression if (Variable) is used to check if Variable is truthy .

A value is considered  if it is not one of the following values:

1.false
2.0
3."" (empty string)
4.null
5.undefined
6.NaN 

if you want to check not anyone of this values  or not null do like IF(Variable) . 

if you want to check null do like IF(!Variable)

Spread operator is used to copy one object/array all params to another object/array : 
const objDummy= {...existingObject}
const arrDummy = [...existingArray] 


NOTE-------------> In JS or Node.js not all library functions accepts or passes a callback functions are asynchronous. 
Example -> In Array methods like map, filter , find , etc we are passing callbacks , those methods are not asynchronous. Those are all synchronous. we are kind of passing method implementation logic via callback on those methods.

To understand the library methods are async or sync better look the documentation before implementation. Quick understanding is the filesystem methods are async like (https://stackoverflow.com/questions/21884258/are-all-node-js-callback-functions-asynchronous). 

To make your own method as async with callback , you should use process.nextTick while calling the callback in the functions.

there are some alternatives to create a async functions are below : 

Promise.resolve().then
setTimeout
setImmediate
Async



-------------

In Node js Routes to get the body , path param , query param we should use below formats 

Get request body = req.body.fieldName
Get Path param (/getProduct/:productId) = req.params.productId  (NOTE : params.fieldName should match with route param field declaration)
Get Query param (/getProdct) = req.query.name 
// localhost:8761?name=Sunil 


All promise methods are Async , we can access the promise methods with .then and .catch 

IMPORTANT --> Inside .then () function if we return any other promise method we can add the another .then outside 
			  if Inside .then () function if we return any object, Automatically Promise.resolve () will be added to that object . so that we can add anohter .then outside, we no need to manually add the Promise.resolve to return as promise functions. 
			  In simple words, inside .then methods if we return anything that also will be considered as promise resolve 
			  
nodemon -> auto start the app when make any changes saved in the file 
express -> enhanced node server and features
body-parser -> parese the request body to get the fields
mongoose -> to connect with mango db and provide enhanced methods to work with db
path -> to get the directory path of the folder which given from current file 		  
bcryptjs -> To hash the password to store 
csurf -> to generate the token on each request and validate in back end to avoid csrf attacks
flash => used to show popup messages (Its also used to pass the error message or message key value pair from one request to another request )
nodemailer -> send mails 
crypto -> To generate the temp token on user level for reset password 
express-validator/check -> to validate the user inputs and fields also normarize and trim the fields 
multer -> From client when we upload the file and store in the local disk we should use this package 
pdfkit -> create a pdf dynamically 
stripe -> Third party api to handle the payments 
jsonwebtoken -> to generate the token for api authentication
socket.io -> to implement the chat and socket
express-graphql -> install the graphql server in the node application
graphql -> dependency on graphql to build the query and mutations
helmet -> its used to set the response headers to avoid from the attacks 
compression -> its used to compress the data size of the responses 
morgan -> its used to log the console logs in the files and uses a filestream in it 
https -> to make the secure connections and when we create we need to use key file and cert file (NOTE : mostly this work will be done by web servers where we are deploying our application. That will take care of cert and key. we developed a code as http only)


Testing : 
mocha --> this dependency is used to add the test cases and run it 
chai --> this dependency is used to validate the results with expectation and actual 
sinon --> this dependency is used to stubb the object and its methods. Basically to mock the object methods and its returns 

in test cases if we are expecting .to.throw() and from the existing methods we should use .bind when we are calling the actual method in test cases 

----------------

 "type": "module" in package.json will give the latest module features 
 
To setup a SSL and TLS cert on the app : 


If we want to upload the file in the html form and read that correctly we should add enctype="multipart/form-data" in form 


Code pen site is used to validate the api via browser ui


The ?? (nullish coalescing) operator and the || (logical OR) operator are both used to provide a default value, but they behave differently with certain values.

|| (Logical OR): Returns the right-hand operand if the left-hand operand is falsy (i.e., false, 0, '', null, undefined, NaN).
?? (Nullish Coalescing): Returns the right-hand operand only if the left-hand operand is null or undefined.


wherever method is getting returned with promise object and its asyncronous then we can handle with await to convert that async programming to sync . In alternative we can use .then and .catch also


process.env --> to read the environment variables from the package.json or nodemon.json file 