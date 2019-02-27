### **Is Morphling an ORM package ?**
No, It's not an ORM. Morphling is package that wrap golang database/sql package that used to differentiate the used of connection, master database connection used to **insert**, **update** , **delete** , and the slave database connection used to **select**. It's a lightweight package that only wrap the database/sql package, why you need to rewrite over and over again for the same purpose while you have a simple reusable package. This let you align with DRY principle (Dont Repeat Yourself).


### **Why Morphling do not handle multiple physical replica database ?**
Morphling is build only to prevent the mis-used of replica database. Do you know what happen when u do insert/update/delete to slave db ? ...

Rather than handle the load balancing of the replica on Morphling, sometimes its better to use load balancer (such as HAProxy, ...) above your replica sets. You can manage how you would like to distribute your replica use on your own needs/way, either round robin or based on available DB nodes, it also make you to able to add or remove database nodes without any changes to the applications.

### **Why not using ProxySQL instead of Morphling ?**
When you use ProxySQL,it means you provide another hub to your architectural design. It will cost you another unnecessary latency. Morphling allow you to handle the master slave topology within your application.

### **How to read from master database?**
Although the question seems like an antipatern to the master slave topology, sometimes there are some cases when you need to read from the master data to conserve the consistency of the transaction.

As you implement the master slave topology, it means the database is becoming distributed systems(is a group of computers working together as to appear as a single computer to the end-user). Here comes the CAP theorem, where you can only choose 2 out of 3(Consistency, Availability, Partition Tolerance). So the Partition Tolerance is in because its a distributed, now you have 2 more that available, either consistency vs availability.
Consistency: means you have to read on master
Availability: means you read to available slave which might have unsure consistency

Luckily MYSQL support the transaction as it has the ACID(atomicity, consistency, isolation, durability).

The database transaction allowed you to do the operation using the master database. So the DML that you execute will be done on master database.

### **I am using database transaction to read from master, But it makes my operation lock the row?**
Here is the charm of database transaction, its preserve you to have consistency. There are 4 or even more isolation level available on mysql, let we discussed only 4 of them:
* READ UNCOMMITTED - No Lock. 
* READ COMMITTED -  any uncommitted changes are not visible to any other transaction until the change is committed.
* REPEATABLE READ - MySQL Default Isolation level. returns the same result set throughout the transaction execution for the same SELECT run any number of times during the progression of a transaction.
* SERIALIZABLE - It is similar to REPEATABLE READ with the additional restriction that row selected by one transaction cannot be changed by another until the first transaction finishes.

Note: some rdms might has different isolation level & default

So you can use the beginTx with TxOptions:
sql.TxOptions{
	Isolation:sql.LevelReadUncommitted,
}