## Introduction

AF.DataCaching is caching framework which can cache data to boost performance. Expensive query result could be store in cache to improve performance.

The framework work with Sql server. Required tables & store procedure could be install in same application database or could be installed in different database.

To install required tables & store procedures, download script from [here](https://github.com/skc-chy/AF.DataCaching/tree/master/AF.DataCaching.Sample/DBScript).

## Step by Step implementation guide of AF.DataCaching

Open Visual studio and create a Console Application. 

Go to nuget package manager console and install AF.DataCaching. This component has dependency on nuget package AF.DataAccessor & AF.UtilityServices. 

`install-package AF.DataCaching`


The package add below JSON file in the project:

* `AFDataCaching.json`
* `AFDataAccessor.json`

Right click on these two files and set below property:

* `Build Action: Content`
* `Copy to Output Directory : Copy always`

![](https://github.com/skc-chy/AF.Images/blob/master/AF.DataCaching/Step1.PNG)

This package uses AF.DataAccessor nuget package to connect to sql database.Hence configure `AFDataAccessor.json` file with sql connection string. For more information on AF.DataAccessor & it's configuration check [here](https://github.com/skc-chy/AF.DataAccessor/wiki)

Open the file `AFDataCaching.json` and set section `AFConnectionStringName` and `AFSchemaName`

The `AFConnectionStringName` is the connection string key defined in file `AFDataAccessor.json`. The `AFSchemaName` is the schema name where Datacaching tables & store procedures are created. By default it's `dbo`.                                                      

Download Database Script from [here](https://github.com/skc-chy/AF.DataCaching/blob/master/AF.DataCaching.Sample/DBScript/SecondRun-CreateCachingTablesAndStoreProc.sql) and run the script on target database to install required tables & store procedure for AF.DataCaching.

Add nuget package `System.Data.SqlClient 4.8.5` to the project.

![](https://github.com/skc-chy/AF.Images/blob/master/AF.DataCaching/Step2.PNG)

Now the application is ready to use the Component.

I am using the same sample project which i was created for [AF.DataAccessor](https://github.com/skc-chy/AF.DataAccessor). The project has one table name *Employee* which storing employee data collected through UI.

Go to **GetEmployeeList** method in DAL class. This method calling store procedure to get all employee records and return. We will introduce the Caching framework here.

### Get Data from Cache

First check if data is exist in cache or not. If data exist in cache then we will retrieve data from cache and return. 


`var parameterList= AFCache.Caching.CreateSortedList<String>();`                                     
`empList = AFCache.Caching.GetCache<List<DataCachingEntity>>(parameterList);`                                       


To get cache data, we need to send Sorted list as parameter. This parameter list identify the result set in cache, where search criteria has been applied. Pass empty parameter list, in case no search criteria has applied.

Lets take an example,  one search criteria is getting those employees whose name started with **A** and another search criteria is getting those employees whose name has middle name. So both result set needs to cached. The parameter list can be in any format. For first search criteria, parameter could be : **Name : A?**. For second second search criteria, parameter could be : **Name : middleName**.

### Save Data into Cache

If data not exist in cache then only we will call database to get data and before sending back the data to UI, we will store it into Cache. So that next time we can provide data from cache instead of hitting main tables.


`AFCache.Caching.SaveCache<List<DataCachingEntity>>(empList, parameterList, 10);`


To save data into Cache, we need to pass **List<DTO>** and **Parameter List**. The third parameter is optional. The third parameter specify, how long data would be in cache. default time is 15 minute.

### Complete code of *GetEmployeeList* method

`public List<DataCachingEntity> GetEmployeeList()`    
`{`   
`List<DataCachingEntity> empList;`      
`//Get cache object`         
`//it return default of object type`          
`var parameterList = AFCache.Caching.CreateSortedList<String>();`             
`empList = AFCache.Caching.GetCache<List<DataCachingEntity>>(parameterList);`                
 
`//If cache is null then call database`                  
`if (empList == default(List<DataCachingEntity>) || empList.Count == 0)`                
`{`                                   
`SqlDataReader reader = null;`                 
`empList = new List<DataCachingEntity>();`                 

`try`                         
`{`                               
`StoreProcedureCommand procedure = CreateProcedureCommand("dbo.GetEmployee");` 
`reader = ExecuteCommandAndReturnDataReader(procedure);` 

`while (reader.Read())`                                           
`empList.Add(new DataCachingEntity { EmpID = new Guid(reader["EmpID"].ToString()), Name = reader["Name"].ToString(), Address = reader["Address"].ToString(), EMail = reader["EMail"].ToString(), Phone = reader["Phone"].ToString() });`

`reader.Close();`                                      

`AFCache.Caching.SaveCache<List<DataCachingEntity>>(empList, parameterList, 10);`                                  
`}`                                                                 
`catch (Exception ex)`                                                               
`{`                                                                            
`reader.Close();`                                                 
`throw ex;`                                     
`}`                                      
`}`                                 
`return empList;`                                            
`}`                                                        


### Clear all Cached data


`AFCache.Caching.ClearCacheAll();`


### Clear all result set of specific Type


`AFCache.Caching.ClearCacheByType<DataCachingEntity>();`


### Create Parameter list

`var parameterList = AFCache.Caching.CreateSortedList<String>();`


### Delete expired cached data

To delete all expired cached data, Create a Job in Sql server and execute procedure **DeleteExpiredCache**.

**If you have any comments or suggestions, Please write to : skc.chy@gmail.com with subject line : AF.DataCaching**

