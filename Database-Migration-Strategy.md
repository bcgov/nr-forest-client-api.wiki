**Data Quality Issue**

**Database options**
- Stay with oracle
  - Pros: 
    - No need to migrate data
    - Only need to manage one database
  - Cons: 
    - Take time to get full read/write access to the oracle db
    - If we want to improve the ER Model, hard to change the existing structure, might affect other tables and existing users
    - Expensive
- Create and use a new postgres db
  - Pros:
    - Have full control of the db
    - Could improve the ER Model as we like
  - Cons:
    - Need to transfer data from oracle to postgres
    - Need think about data synchronize


**Database Migration Options**
- **Case one**: If all the target users could switch to use the new CLIENT application once we publish, and related applications can switch to read from the new postgres db, or use forest client api
  - Create new ER Models in postgres
  - Develop the new application, could bring some test data if need
  - Once application is ready to be published, transfer oracle data over to postgres
  - Will only use postgres in the future, no need further synchronize   
- **Case two**: If all the target users could switch to use the new CLIENT application once we publish, some related applications still read from oracle db
  - Create new ER Models in postgres
  - Develop the new application, could bring some test data if need
  - Once application is ready to be published, transfer oracle data over to postgres
  - Will use postgres to add or update client in the future
  - Sync the data from postgres back to oracle, so other applications can get the new data  
- **Case three**: If we publish the new application, but not ready to retire the old application, or some related applications still write into oracle db
  - Create new ER Models in postgres
  - Develop the new application, could bring some test data if need
  - Once our application is ready to be published, transfer oracle data over to postgres
  - While the old application is still in use, setup cron job to to check data difference daily, need to consider carefully which one has the "good" data
  
**Database Migration Steps**
- Copy data over initially 
- Do data synchronize if need 

**Database Migration Tools**
- FME Desktop: desktop tools that is very powerful for data transferring, support renaming, restructuring, speed is fast
- ora2pg: command line tools to copy oracle data to postgres, support simple data transfer 


Question:
For applications which use forest client data, do they just have read access? or they have write access as well? which tables are they using?
  



