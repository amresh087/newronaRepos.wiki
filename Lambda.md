AWS Lambda is a serverless, event-driven compute service that lets you run code for virtually any type of application or backend service without provisioning or managing servers. You can trigger Lambda from over 200 AWS services and software as a service (SaaS) applications, and only pay for what you use.


Suppose we want create a Lambda function for s3. If any one upload file in s3 then it will process data in DynamoDB.


# Now login aws console and search lambda on services

![image](https://user-images.githubusercontent.com/14867564/217209011-72f0e907-364f-45ef-8650-6129b2961459.png)

# Now create new lammda

![image](https://user-images.githubusercontent.com/14867564/217210805-c04e744e-a396-4bbe-b723-230f4e76d561.png)

![image](https://user-images.githubusercontent.com/14867564/217212845-aa076e15-b3cc-4153-bf5d-2c4bd22684ef.png)

# Then you will get succeed message

![image](https://user-images.githubusercontent.com/14867564/217213261-129f2e94-abc4-4b78-a0fc-d92704014275.png)

# After creation of lamda we need to open lamda function then click on configuration tab

Now we need to check permission by click on permission section

![image](https://user-images.githubusercontent.com/14867564/217512999-96c16cc5-88ac-47d9-9dc7-edd5ec8800ee.png)


# Now you need to check role in IAM

search IAM on service

![image](https://user-images.githubusercontent.com/14867564/217513666-32299a95-a83b-4ba7-9619-6ce676960256.png)

Now open it

Now you need to search your role like below

![image](https://user-images.githubusercontent.com/14867564/217514161-4fda9752-364d-4129-bb0b-89762961e570.png)

Now open you roles

![image](https://user-images.githubusercontent.com/14867564/217514702-f4c24149-d935-404a-b2a6-39c28ab93481.png)

After click on the attach policy then search the policy in search bar

![image](https://user-images.githubusercontent.com/14867564/217515410-a775071b-c7ff-4a95-afba-bc265106a344.png)

![image](https://user-images.githubusercontent.com/14867564/217515870-fd27fc21-7590-4b30-b129-1bcaed34b827.png)


Now, same like we need to give permission for cloud watch

![image](https://user-images.githubusercontent.com/14867564/217516654-f0d4957c-4a36-4bfe-a277-11ae4ec05d8b.png)


# Now we need to create table in dyanmodb. Then we need to search it on service


![image](https://user-images.githubusercontent.com/14867564/217517047-9b4d9b02-69cc-4307-b775-5207c99d44fe.png)

Now click on the table section. Then create table

![image](https://user-images.githubusercontent.com/14867564/217517667-d90ceee7-aba5-46e4-aa65-763317b8c6a3.png)


# Now we need to create s3 bucket THen we need to search s3 it on service

![image](https://user-images.githubusercontent.com/14867564/217518498-28f683da-b215-4f27-9054-2f44c5c372c8.png)


Now click on the create button

![image](https://user-images.githubusercontent.com/14867564/217518917-b3d1edd9-9c58-41e1-979d-8007cf9f06ee.png)

![image](https://user-images.githubusercontent.com/14867564/217519070-41ed72e6-2a74-4bc8-9fba-71e656868b13.png)


# Now we need to add trigger in lamda fuction with event then you need to open lamda function after that click on the configuratiion

![image](https://user-images.githubusercontent.com/14867564/217519950-7127579f-f8b1-475d-b4b4-c2f5b92502f3.png)

![image](https://user-images.githubusercontent.com/14867564/217520312-de6b1a4f-d53c-40d6-9d68-f4c35a73067a.png)


Now we need to go your lammdda fuction under code tab

![image](https://user-images.githubusercontent.com/14867564/217521101-c8a17c6d-9877-4aa6-9af1-5a93fecdd1ca.png)

Upload your jar files by import below code

https://github.com/amresh087/aws-lambda-s3-dynamodb-demo

Now we need to edit runtime setting

![image](https://user-images.githubusercontent.com/14867564/217522407-8a87e97a-6695-4d23-8b3a-5328803fc665.png)

![image](https://user-images.githubusercontent.com/14867564/217522699-a4a38a60-a21e-4f68-9758-7fcbec2f462e.png)


Now we need to upload data file in your s3 bucket

save below data in json file like employee.json

`{`
`"empId": "1009",`
`"name": "anish",`
`"email": "anishverma@gmail.com"`
`}`


 













 






