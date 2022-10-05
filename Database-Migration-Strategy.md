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

**Case one:** If all the target users could switch to use the new CLIENT application, and related applications can read from the new postgres db
  - 



