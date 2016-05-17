TaskIT2 is a processing framework that aims to bring objects to Pharo. 

##Starting by usage! 

TaskIT2 provides three ways of execution, based strictly on message send, to avoid casual references from BlockClosure contexts. 
For making easy the usage of TaskIT we had build a builder object.

### Asynchronous execution

Asynchronous execution is the basic one. Is meant for something that starts and finish, and we give callbacks for being called when the process is finished, by success or failure. 


```
   | builder |
	builder := TKTBuilder new.
	builder
		asyncTask;
		onSuccess: [ :result | result inspect ] onFailure: [ :err | self inform: err messageText ];
		send: #yourself;
		to: 2;
		inALocalProcess;
		execute
```


Let's breakdown the code in pieces


First we need to create a Builder object, that will facilitate the creation and configuration of the execution
```
   | builder |
	builder := TKTBuilder new. 
```

As a second step, we ask the builder to build an asynchronous task by sending the following message 
```
    builder asyncTask.
```

This task should execute the following callbacks, in each of both following cases:
```
  builder onSuccess: [ :result | result inspect ] onFailure: [ :err | self inform: err messageText ].
```
As you can see, the success call receives the result of the execution (the return of the message send) as parameter. By other hand, the failure callback receives the error it self. 


As we say in the beginning, the execution will be based on a message send. So we need this parameters to the builder. 
 In this case we will be sending #yourself to the object 2. 
```
  builder send: #yourself; to: 2
```

   TaskIT supports actually two kind of processing strategies, traditional Green thread, and same process execution. 

   In the case of our example, we do ask for an independent local process. 

```
  builder inALocalProcess
```

   Finally, we do ask the builder to execute our process by sending the execute message

```
  builder execute
```




##TaskIT2 in a nutshell 

   


