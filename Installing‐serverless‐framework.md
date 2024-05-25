<img width="515" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/e9e3cf89-bda1-488a-a7a0-7f7b2f4ed249">

<img width="515" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/1e2e6750-4837-4739-8549-69a89ce181ff">

Before installation of serverless framework first we need to install node js  

<img width="448" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/31bd4934-6fdd-4f9d-8955-ab58f4fffdf4">

## Now install aws CLI so for in google type aws cli then .msi installer download then click click then It will installed successfully

<img width="448" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/32698b52-c9b2-4716-bfc1-8949bf2cbc62">


## Now we need to install serverless

      npm install -g serverless

After installation successfully we need to check below command

    serverless 

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/42ec89c7-6d9e-4e55-a79f-538f3096c393">

Now, we need to create IAM Role 

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/cc5f5207-8419-486b-b9f6-a95f5749fa18">

After creation of User we can create access key

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/c60c0dd9-0876-4a2f-92c8-c13149d74f53">

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/6a677f78-f53e-4730-a179-002675c7626b">

Now download secret key then open cmd

        serverless config credentials --provider aws --key AKIA2F3SKIOELEEJAPYT --secret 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 --profile serverless-admin


<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/c79d22fd-9e8b-4a4d-93d1-331fe0eb6425">

## Deploying first function with serverless

       create serverless create --help

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/2de02283-b72e-42f6-b2bb-ea9bc6d09dc5">

**Note :- serverless having shortcut sls**

        sls create --template google-python --path hello-world-python

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/6571d4d7-c1ab-41e6-b116-10fded9f984b">

Now we need to install vs code then we can open it in the vs code like below

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/ae176881-13e8-43a7-9a0a-419ccde90ea1">

But above project is python so we need install some more setup. Hence we are not going to use it. Let us we create node.js project

## So let create node js


open cmd -> sls  ----> enter

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/ed1683a4-777c-40f6-82d1-a2e6fd773a66">

Now select first option AWS --> Node js --> Starter --->Enter

Enter project name then enter

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/35a5f5ee-5d9f-4fa4-a0d5-f334a56b6efc">

First time it will open one url in browser now you need to register in serverless web site because it is open in Brower URL or you can direct login by using github user and password

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/c783479b-6d29-4cb7-98ba-987daa730bde">

Now project is created and asking for deployment then y

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/1f94b01c-8b19-46fa-8ea4-48abe0b87eda">

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/9fd18891-2181-4e5a-8e49-fd5947a005ee">


Now aws lamda function is deployed successfully 


<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/f2f9bb5d-40a5-4d21-9110-ccfdbafc910d">

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/c90cf49b-6895-496b-8f28-ead1316aef6a">

## Test lamda function on aws

Click on the test button --->>

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/cfb13956-0db4-45f3-b18e-da251ad23cfd">

Now you need to click on deploy button  -->>

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/9f8dcc0e-5a9b-4062-8e93-8d85b64cef37">

Now click on the test button then it will run

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/6c571a66-0da5-4157-ba6a-ea260854793e">


## Now we can open this project in vs code and we can open PowerShell if you want to perform Linux command like ls, pwd etc.

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/0ad74c8f-5e9c-4d6b-8556-c02268c5e94d">

if you want to open this project in vs code then type . code command in powershell then it will open in vs code

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/d39cee8e-dedb-4464-8b4b-35684d78b147">

In this project there are some below important files 

1. .gitignore  : mean if you want to ignore some file or package then we need to in this file like below

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/b33142e4-5de8-491d-92b1-2252b11c3103">

2. most important file is serverless.yml -> in this file function name is configure  

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/06f355fb-7032-4af0-bf0b-d01fb4a349a0">

Here function name and handle is configure mean function is index

2. The most important file is index.js

what function name is configure in serverless yml same name can use as file name called index.js 

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/4d74c0a1-7265-42a1-a016-25d99285240e">


## Now let update some thing in code and deploy again 

      module.exports.handler = async (event) => {
        return {
        statusCode: 200,
         body: JSON.stringify(
           {
             message: 'Hello again Your function executed successfully!',
            input: event,
           },
          null,
          2
        ),
      };
    };
         

## Re-deploy then run sls deploy in cmd

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/1d9b8227-45c9-4734-afad-db57ecd7fb2e">

Now refresh aws lamda then it will show update code

<img width="622" alt="image" src="https://github.com/amresh087/newronaRepos/assets/14867564/8918ee0b-8c46-432a-8d77-194bb9047df0">

If you want to deploy every thing then we need to use below command

      sls depoly

But if you want to deploy only function then we can use

     sls deploy function -f <function name>

     sls deploy function -f myfunction

 
 ## Fetching the Function Logs from the CLI or invoke

   sls invoke -f <function name>

   sls invoke -f myfunction

    sls invoke -f myfunction  --log
  
 Now you can see Cloudwatch log when click on monitor section

## Removing the Function Completely

     sls remove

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
 

    # Welcome to Serverless!
    #
    # This file is the main config file for your service.
    # It's very minimal at this point and uses default values.
    # You can always add more config options for more control.
    # We've included some commented out config examples here.
    # Just uncomment any of them to get that config option.
    #
    # For full config options, check the docs:
    #    docs.serverless.com
    #
    # Happy Coding!

   service: my-aws-python3-demo
   # app and org for use with dashboard.serverless.com
   #app: your-app-name
   #org: your-org-name

   # You can pin your service to only deploy with a specific Serverless version
   # Check out our docs for more details
   frameworkVersion: '3'

   provider:
     name: aws
     runtime: python3.9

   # you can overwrite defaults here
   #  stage: dev
   #  region: us-east-1

   # you can add statements to the Lambda function's IAM Role here
   #  iam:
   #    role:
   #      statements:
   #        - Effect: "Allow"
   #          Action:
   #            - "s3:ListBucket"
   #          Resource: { "Fn::Join" : ["", ["arn:aws:s3:::", { "Ref" : "ServerlessDeploymentBucket" } ] ]  }
   #        - Effect: "Allow"
   #          Action:
   #            - "s3:PutObject"
   #          Resource:
   #            Fn::Join:
   #              - ""
   #              - - "arn:aws:s3:::"
   #                - "Ref" : "ServerlessDeploymentBucket"
   #                - "/*"

   # you can define service wide environment variables here
   #  environment:
   #    variable1: value1

   # you can add packaging information here
   #package:
   #  patterns:
   #    - '!exclude-me.py'
   #    - '!exclude-me-dir/**'
   #    - include-me.py
   #    - include-me-dir/**

   functions:
     hello:
       handler: handler.hello
   #    The following are a few example events you can configure
   #    NOTE: Please make sure to change your handler code to work with those events
   #    Check the event documentation for details
   #    events:
   #      - httpApi:
   #          path: /users/create
   #          method: get
   #      - websocket: $connect
   #      - s3: ${env:BUCKET}
   #      - schedule: rate(10 minutes)
   #      - sns: greeter-topic
   #      - stream: arn:aws:dynamodb:region:XXXXXX:table/foo/stream/1970-01-01T00:00:00.000
   #      - alexaSkill: amzn1.ask.skill.xx-xx-xx-xx
   #      - alexaSmartHome: amzn1.ask.skill.xx-xx-xx-xx
   #      - iot:
   #          sql: "SELECT * FROM 'some_topic'"
   #      - cloudwatchEvent:
   #          event:
   #            source:
   #              - "aws.ec2"
   #            detail-type:
   #              - "EC2 Instance State-change Notification"
   #            detail:
   #              state:
   #                - pending
   #      - cloudwatchLog: '/aws/lambda/hello'
   #      - cognitoUserPool:
   #          pool: MyUserPool
   #          trigger: PreSignUp
   #      - alb:
   #          listenerArn: arn:aws:elasticloadbalancing:us-east-1:XXXXXX:listener/app/my-load-balancer/50dc6c495c0c9188/
   #          priority: 1
   #          conditions:
   #            host: example.com
   #            path: /hello

   #    Define function environment variables here
   #    environment:
   #      variable2: value2

   # you can add CloudFormation resource templates here
   #resources:
   #  Resources:
   #    NewResource:
   #      Type: AWS::S3::Bucket
   #      Properties:
   #        BucketName: my-new-bucket
   #  Outputs:
   #     NewOutput:
   #       Description: "Description for the output"
   #       Value: "Some output value"







