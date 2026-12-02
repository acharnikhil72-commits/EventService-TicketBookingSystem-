Cassandra DB 
dependency 
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-cassandra</artifactId>
</dependency> 



cassandra is used to maintain the billions of data 
it won't add the data directly into the DISK 1st it will go 
                    1.commit log
                         |
                         |
                    2.memtable (acts as a temprary ram)
                         |
                         |
                     3. if its overflow then it send it to DISk


it bassically stores the data in nodes it will create a multiple node and stores the the data in distrubuted way by using hashing method  THIS IS CALLED PARTISSION

the group of nodes is handled by clusters 
