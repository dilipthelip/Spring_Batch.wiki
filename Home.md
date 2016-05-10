Welcome to the Spring_Batch wiki!

### Spring Batch interaction with the outside world.

![](https://www.safaribooksonline.com/library/view/spring-batch-in/9781935182955/02fig02_alt.jpg)

# Spring Batch Infrastructure:
These two concepts match two direct interfaces:
* Job launcher 
* Job Repository

## Job Launcher:
The job launcher is the entry point to launch Spring Batch jobs.

`package org.springframework.batch.core.launch;`  

`(...)`  

`public interface JobLauncher {`  

 `public JobExecution run(Job job, JobParameters jobParameters)`   
    `throws JobExecutionAlreadyRunningException,`  
           `JobRestartException, JobInstanceAlreadyCompleteException,`  
           `JobParametersInvalidException;`  

`}`  

**Job**, which is typically a Spring bean configured in Spring Batch XML, and   
**JobParameters**, which is usually created on the fly by the launching mechanism.