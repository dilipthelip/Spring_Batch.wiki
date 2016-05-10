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

### Who calls the job launcher ?

Your own Java program can use the job launcher to launch a job, but so can command-line programs or schedulers (like cron or the Java-based Quartz scheduler).

 Spring Batch provides one implementation of the JobLauncher interface: **SimpleJobLauncher**. 