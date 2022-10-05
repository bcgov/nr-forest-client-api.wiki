**Data Quality Issue**

**Database options**
- Stay with oracle
  - Pros: 
    - No need to migrate data
    - Only need to manage one database
  - Cons: 
    - Take time to get full read/write access to the oracle db
    - If we want to improve the ER Model, hard to change the existing structure, might affect other tables and existing users
- Create a new postgres db
  - Pros:
    - Have full control of the db
    - Could 