
[Installing serverless framework setup](https://github.com/amresh087/newronaRepos/wiki/setup%E2%80%90serverless%E2%80%90awscli%E2%80%90vscode)

[Deploying-lamda-serverless](https://github.com/amresh087/newronaRepos/wiki/Deploying%E2%80%90lamda%E2%80%90by%E2%80%90using%E2%80%90serverless)

[open-this-project-in-vs-code](https://github.com/amresh087/newronaRepos/wiki/open-this-project-in-vs-code)


## Aws Lamda Deep Dive

By using serverless we can create any type of project like maven java project, node js project, kolin project etc.

    sls create --help

    sls create --template <choose the template name>  --path <project name>


## AWS Lambda and Serverless Framework Core Concepts

1. Function
1. Event
1. Resource
1. Service

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/42642cbd-d262-4d10-a1bb-d15734d2e183">

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/02b8f8fb-591e-4692-8de7-23cf094b3877">

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/2ce3c678-c564-42ed-a047-8792fd70bde8">

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/d6775650-85c0-43c4-bd60-146df0f7a8d3">

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/a0a1347c-6503-45d1-9d52-123da291723d">

## Functions Timeout and Memory

let create python project you can create any project after that we need to add config in serverless.yml file

<img width="662" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/8090e585-2b48-4020-870b-b4735a5a90eb">
 

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/40821b40-f926-4fcf-a83a-75822a598b98">

Now we need add some property in serverless.yml


      service: my-aws-python3-demo
      frameworkVersion: '3'

      provider:
        name: aws
        runtime: python3.9

      functions:
        hello-short-timeout:
          handler: handler.hello
          timeout: 3
          memorySize: 128
        hello-long-timeout:
          handler: handler.hello
          timeout: 6
          memorySize: 256    


Here we have defind there are two function called hello-short-timeout and hello-long-timeout but both are using same handler called handler.hello

      import json
      import time  
      def hello(event, context):
          print("hello world")
          time.sleep(4)
          return "another hello world"

    
Here we have added sleep method for 4ms but I have set timeout in first method 3ms and second method 6ms. Hence first method will throw timeout error and second function will give response


<img width="684" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/4b075ec7-3701-4255-a367-0be26ffed671">

<img width="649" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/bc217e59-41a5-46e2-8942-845feb01ff79">


<img width="649" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/8c28442b-b404-4882-990e-75593d81fb43">

<img width="649" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/98c60f92-9d5e-4c8d-8acb-b2840875466f">

<img width="643" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/9e86dc11-385a-4b04-98fa-9f19a038d9bb">

### Inheriting Settings from the Provider Property

if you want inherit property then defined in Provider level

      service: my-aws-python3-demo
      frameworkVersion: '3'

      provider:
        name: aws
        runtime: python3.9
        timeout: 2
        memorySize: 512

      functions:
        hello-short-timeout:
          handler: handler.hello
          timeout: 3
          memorySize: 128
        hello-long-timeout:
          handler: handler.hello
          timeout: 6
          memorySize: 256
