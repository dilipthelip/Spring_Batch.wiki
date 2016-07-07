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


## The Job Repository:

The job repository maintains all metadata related to job executions. 

The job launcher delegates job creation to the job repository, and a job calls the job repository during execution to store its current state. This is useful to monitor how your job executions proceed and to restart a job exactly where it failed. Note that the Spring Batch runtime handles all calls to the job repository, meaning that persistence of the job execution metadata is transparent to the application code.

Spring Batch provides **two implementations** of the **JobRepository** interface:  
* one stores metadata in memory, which is useful for testing or when you don’t want monitoring or restart capabilities; 
* the other stores metadata in a relational database.


Spring Batch delivers the following to support persistent job repositories:

* SQL scripts to create the necessary database tables for the most popular database engines

* A database implementation of JobRepository (SimpleJobRepository) that executes all necessary SQL statements to insert, update, and query the job repository tables

The SQL scripts to create the database tables are located in the **core Spring Batch JAR file** (for example, spring-batch-core-2.1.x.jar, depending on the minor version of the framework you’re using) in the org.springframework.batch.core package. The SQL scripts use the following naming convention:
* **schema-[database].sql** for creating tables and  
* **schema-drop-[database].sql** for dropping tables, where [database] is the name of a database engine. 

The Job Repository requires **Datasource** and **TransactionManager** .

![](https://www.safaribooksonline.com/library/view/spring-batch-in/9781935182955/038fig01_alt.jpg)

### Who populates the batch tables ?

**LaunchDatabaseAndConsole** class and then the **GeneratesJobMetaData** class . The latter class launches a job several times to populate the batch metadata tables. 

## Advantages of Persistent DB over In Memory Database :

**Can I use the in-memory job repository in production?** You should avoid doing that; the in-memory job repository is meant for **development and testing**. Some people run the in-memory job repository successfully in production because it works correctly under specific conditions (**it isn’t designed for concurrent access**, when multiple jobs can run at the same time). If you get errors with the in-memory job repository and if you really don’t want to create batch tables in your database, use the persistent job repository with an in-memory database (like H2 or Derby).

**What are the benefits of the persistent job repository?** The benefits are **monitoring, restart, and clustering**. You can browse the batch execution metadata to monitor your batch executions. When a job fails, the execution metadata is still available, and you can use it to restart the job where it left off. The persistent job repository, thanks to the isolation the database provides, **prevents launching the exact same job from multiple nodes at the same time**. Consider the **persistent job repository as a safeguard against concurrency issues** when creating batch entities in the database.

**Does the persistent job repository add overhead?** Compared to the in-memory job repository, yes. Communicating with a potentially remote database is always more costly than speaking to local in-memory objects. **But the overhead is usually small compared to the actual business processing.** The benefits the persistent job repository brings to batch applications are worth the limited overhead!

**Can I use a different database for the persistent job repository and my business data?** Yes, but be careful with transaction management. You can use the Java Transaction API (JTA) to make transactions span both databases: the batch tables and the business tables will always be synchronized, but **you’ll add overhead because managing multiple transactional resources is more expensive than managing just one.** If transactions don’t span the two databases, **batch execution metadata and business data can get unsynchronized on failure.** Data such as skipped items could then become inaccurate, or you could see problems on restart. To make your life easier (and your jobs faster and reliable), store the batch metadata in the same database as the business data.

# ANATOMY OF A JOB

A job is the heart of the Spring Batch Application.A Spring Batch job is a **sequence of steps configured in Spring Batch XML**.

A job has two aspects : a static aspect used for **job modeling** and a dynamic aspect used for **runtime job 
management.**

### Static Aspect:
It provides a well defined model - Spring batch XML configuration to model the job.

### Dynamic Aspect:
It provides the string run time foundation to execute and dynamically manage jobs.

![](https://www.safaribooksonline.com/library/view/spring-batch-in/9781935182955/02fig04.jpg)

Decomposing a job into steps is cleaner from **both a modeling and a pragmatic** perspective because steps are easier to test and maintain than is one monolithic job. **Jobs can also reuse steps**; for example, you can reuse the decompress step from the import products job in any job that needs to decompress an archive—you only need to change the configuration.

### Tasklet:  
Tasklet Java interface contains only one method, execute, to process some unit of work.  
Tasklet tag will be present inside the step tag.

You implement your own Tasklet when you need to perform processing, such as decompressing files, calling a stored procedure, or deleting temporary files at the end of a job.

### Chunk:
If the job is a regular read-process-write process then we can make use of chunk element mapped to a tasklet.

`<batch:step id="readWriteProducts">`  
	`<batch:tasklet>`  
		`<batch:chunk reader="productReader" writer="productWriter" commit-interval="1" skip-limit="1">`  
			`<batch:skippable-exception-classes>`  
				`<batch:include	class="org.springframework.batch.item.file.FlatFileParseException">`  
				`</batch:include>`  
			`</batch:skippable-exception-classes>`  
		`</batch:chunk>`  
	`</batch:tasklet>`  
`</batch:step>`  

### The Job, Job Instance, and Job Execution:

Job	        A batch process, or sequence of steps	                  The import products job

Job instance	A specific run of a job	                                  The import products job run on June 27, 2010

Job execution	The execution of a job instance (with success or failure) The first run of the import products job on June 27, 2010

**JobInstance = Job + JobParameters**

## THE SPRING BATCH XML VOCABULARY:

Spring Batch provides a dedicated XML vocabulary and namespace to configure its entities.

By hiding internal Spring Batch implementation details, this vocabulary provides a simple way to configure core components like jobs and steps as well as the job repository used for job metadata.

The Spring Batch XML vocabulary is implemented in Spring Batch jars, automatically discovered, and handled by Spring.


By declaring the **Spring Batch namespace as the default namespace in the root XML element**. By doing this you don't have to prefix the batch elements with **"batch"** tag.

`<?xml version="1.0" encoding="UTF-8"?>`
`<beans:beans`
  **`xmlns="http://www.springframework.org/schema/batch"`**
  `xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`
 **`xmlns:beans="http://www.springframework.org/schema/beans"`**
  `xsi:schemaLocation="http://www.springframework.org/schema/batch`
    `http://www.springframework.org/schema/batch/spring-batch.xsd`
    `http://www.springframework.org/schema/beans`
    `http://www.springframework.org/schema/beans/spring-beans.xsd">`

  `<job id="importProductsJob">`

    `(...)`
  `</job>`

`</beans:beans>`


## **Main tags in Spring Batch XML**

Tag name    Description  

**job**	- Configures a batch job  
**step** - 	Configures a batch step  
**tasklet** - 	Configures a tasklet in a step   
**chunk** - 	Configures a chunk in a step  
**job-repository** - 	Configures a job repository for metadata  

![](https://www.safaribooksonline.com/library/view/spring-batch-in/9781935182955/03fig02.jpg)


`<batch:job id="importProductsJob">`  
  `(...)`  
  `<batch:step id="readWriteStep">`  
    `<batch:tasklet transaction-manager="transactionManager">`  
      `<batch:chunk`  
               `reader="productItemReader"`  
               `processor="productItemProcessor"`  
               `writer="productItemWriter"`  
               `commit-interval="100"/>`  
    `</batch:tasklet>`  
  `</batch:step>`  
`</batch:job>`  

### Configuring jobs:

## Job attributes:

**id** - > Identifies the job.  
**restartable**	- > Specifies whether Spring Batch can restart the job. The default is true.  
**incrementer**	 -> Refers to an entity used to set job parameter values. This entity is required when trying to launch a batch job through the startNextInstance method of the JobOperator interface.  
**abstract**  ->	Specifies whether the job definition is abstract. If true, this job is a parent job configuration for other jobs. It doesn’t correspond to a concrete job configuration.  
**parent** -> 	Defines the parent of this job.  
**job-repository** - >	Specifies the job repository bean used for the job. Defaults to a jobRepository bean if none specified.  

#### restartable:  

The restartable attribute specifies whether Spring Batch can restart a job. If false, Spring Batch can’t start the job more than once; if you try, Spring Batch throws the exception JobRestartException.  

#### incrementer:  

The incrementer attribute provides a convenient way to create new job parameter values. Note that the JobLauncher doesn’t need this feature because you must provide all parameter values explicitly. When the startNextInstance method of the JobOperator class launches a job, though, the method needs to determine new parameter values and use an instance of the JobParametersIncrementer interface:  

## How to Validate a Job ?  

You can configure Spring Batch to validate job parameters and check that all required parameters are present before starting a job. To validate job parameters, you implement the JobParametersValidator interface:  

`<batch:job id="importProductsJob">`  
  `(...)`  
  `<batch:validator ref="validator"/>`  
`</batch:job>`  

`<bean id="validator" class="org.springframework.batch`  
                            `.core.job.DefaultJobParametersValidator">`  
  `<property name="requiredKeys">`  
    `<set>`  
      `<value>date</value>`  
    `</set>`  
  `</property>`  
  `<property name="optionalKeys">`  
    `<set>`  
      `<value>productId</value>`  
    `</set>`  
  `</property>`  
`</bean>`  

## Step Attributes:  

**next** -> 	The next step to execute in a sequence of steps.  
**parent** -> 	The parent of the step configuration.  
**abstract** - > 	Specifies whether the step definition is abstract. If true, this step is a parent step configuration for other steps. It doesn’t correspond to a concrete step configuration.  


## Configuring tasklets and chunks:  

A tasklet corresponds to a transactional, potentially repeatable process occurring in a step. You can write your own tasklet class by implementing the Tasklet interface or use the tasklet implementations provided by Spring Batch. Implementing your own tasklets is useful for specific tasks, such as decompressing an archive or cleaning a directory. Spring Batch provides more generic tasklet implementations, such as to call system commands or to do chunk-oriented processing.  

**ref** -> 	A Spring bean identifier whose class implements the Tasklet interface. You must use this attribute when implementing a custom tasklet.  
**transaction-manager** -> The Spring transaction manager to use for tasklet transactions. By default, a tasklet is transactional, and the default value of the attribute is transactionManager.  
**start-limit** ->	The number of times Spring Batch can restart a tasklet for a retry.  
**allow-start-if-complete** ->	Specifies whether Spring Batch can restart a tasklet even if it completed for a retry.  

## Chunk:  
Spring Batch provides a tasklet class to process data in chunks: the ChunkOrientedTasklet. You typically use chunk-oriented tasklets for read-write processing. In chunk processing, Spring Batch reads data chunks from a source and transforms, validates, and then writes data chunks to a destination. In the online store case study, this corresponds to importing products into the database.  

## Chunk attributes :  

**reader** ->	Bean identifier used to read data from a chunk. The bean must implement the Spring Batch ItemReader interface.  
**processor** ->	Bean identifier used to process data from a chunk. The bean must implement the Spring Batch ItemProcessor interface.  
**writer**->	Bean identifier used to write data from a chunk. The bean must implement the Spring Batch ItemWriter interface.
**commit-interval** -> 	Number of items to process before issuing a commit. When the number of items read reaches the commit interval number, the entire corresponding chunk is written out through the item writer and the transaction is committed.
**skip-limit** -> 	Maximum number of skips during processing of the step. If processing reaches the skip limit, the next exception thrown on item processing (read, process, or write) causes the step to fail.  
**skip-policy** -> 	Skip policy bean that implements the SkipPolicy interface.  
**retry-policy** -> 	Retry policy bean that implements the RetryPolicy interface.  
**retry-limit** -> 	Maximum number of retries.  
**cache-capacity** ->	Cache capacity of the retry policy.  
**reader-transactional-queue** ->	When reading an item from a JMS queue, whether reading is transactional.  
**processor-transactional** -> 	Whether the processor used includes transactional processing.  
**chunk-completion-policy** -> 	Completion policy bean for the chunk that implements the CompletionPolicy interface.  

Most of the attributes defined above have their equivalent child elements.

![](https://www.safaribooksonline.com/library/view/spring-batch-in/9781935182955/066fig01.jpg)


## Configuring transactions :  

Transactions in Spring Batch are an important topic: transactions contribute to the robustness of batch processes and work in combination with chunk processing.  

 For JDBC, you use the DataSourceTransactionManager class as configured in the following snippet:  

`<bean id="transactionManager">`  
  `class="org.springframework.jdbc.datasource.DataSourceTransactionManager">`  
  `<property name="dataSource" ref="batchDataSource"/>`  
`</bean>`  

Transactions have several attributes defining transactional behaviour, isolation, and timeout. These attributes specify how transactions behave and can affect performance. 

![](https://www.safaribooksonline.com/library/view/spring-batch-in/9781935182955/070fig02_alt.jpg)

The isolation attribute specifies the isolation level used for the database and what is visible from outside transactions  

The propagation attribute specifies the transactional behavior to use. Choosing REQUIRED implies that processing will use the current transaction if it exists and create a new one if it doesn’t.   

 If the timeout attribute is absent, the default timeout of the underlying system is used.  

### Rollback and commit conventions in Spring and Java Enterprise Edition:  

`<batch:tasklet>`  
  `(...)`  
  `<batch:no-rollback-exception-classes>`  
    `<batch:include`  
     `class="org.springframework.batch.item.validator.ValidationException"/>`  
  `</batch:no-rollback-exception-classes>`  
`</batch:tasklet>`  

This is part of the tasklet element.

In this snippet, Spring issues a commit even if the unchecked Spring Batch exception ValidationException is thrown during batch processing.  







