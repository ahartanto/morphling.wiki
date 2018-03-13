### **Is Morphling an ORM package ?**
No, It's not an ORM. Morphling is package that wrap golang database/sql package that used to differentiate the used of connection, master database connection used to **insert**, **update** , **delete** , and the slave database connection used to **select**. It's a lightweight package that only wrap the database/sql package, why u rewriting over and over again for the same purpose , while u have a simple reusable package


### **Why Morphling do not handle multiple physical replica database ?**
Morphling is build only to prevent the wrong used of replica database. Do you know what happen when u do insert/update/delete to slave db ? ...

Rather than handle it on Morphling, sometimes its better to use load balancer (such as HAProxy, ...) above your replica sets. You can manage how you would like to distribute your replica use on your own needs/way, either round robin or based on available DB nodes, it also make you to able to add or remove database nodes without any changes to the applications.

### **Why not using ProxySQL instead of Morphling ?**
When you use ProxySQL than u provide another hub to your architecture design right, it will cost u another unnecessary latency. If you can handle it in your application that wont cost u another latency, and little ms are precious for u, i think you should handle it within your application