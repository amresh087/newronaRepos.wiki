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
