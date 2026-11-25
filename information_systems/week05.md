# DATABASES AND DATA WAREHOUSES
## 1. Information resources: structure, metadata and quality
### Structured, unstructured and semistructured information
**Structured information** means facts and data. It is ordered and can be broken down into parts that fit rows and columns. A sales recrod has a date, the product and the quantity, price and shop. Since every piece of data is fixed, a computer can order it easily. 

**Unstructured information** has no built in order, and it cannot easily be linked together. Photos, videos, emails, voice recordings and most documents are unstructured. They are very valuable, but a computer cannot simply just add them up.

Between unstructured and structured information lies **semistructured information**. It has some information such as labeled fields, but also contains free content. An email has a header for example (sender, date, subject), but also has an unstructured body. 

**Metadata** is data about data. Describes an information resource so that people and systems can understand and find it. A photo's metadata includes the date it was taken, size, location, with which device it was taken. A database field's metadata includes its name, type and length. 

### Quality of information 
Information is only useful when it is good enough for the decision it supports. There are 7 characteristics that describe the quality of information:

1) **Accuracy** - the information is free of mistakes.  

2) **Precision** - the level of detail fits the purpose. 

3) **Completeness** - no needed part is missing. 

4) **Consistency** - the same thing is defined the same way everywhere. 

5) **Timelines** - the information is up to date for its use. 

6) **Bias** - the information is objective. 

7) **Duplication** - each item is recorded only once. 

A common misconception is to thikn that more data means better decisions. A large collection of inaccurate, duplicated or outdated data can lead to issues. 

## 2. From filing cabinets to the database
### Tables, records and fields
A **table** is a group of records about the same kinds of thing, such as customers, products, or orders. A **record** / **row** describes one instance of that thing, such as one customer. 

Each **field** (a column) holds one attribute of the record, such as the customer's phone number. A field should have definition that states its properties: the type of data it holds (text, number, date), its maximum length and any other rules and constraints it should follow. 

### Problems of a file processing system 
Before databases, each department had separate prorams that worked with its own files. Payroll had files, sales had files, human resources had files. These **file processing systems** often processed files in batches, for example at the end of the day.

**Redundancy and inconsistency**: the same information is stored in several places and copies can drift apart. Example: an employee who has his name spelled one way in payroll and another in human resources. 

**Lack of integration**: answering a question that needs data from two files requires extra work. If pay rates live in one system and job titles in another it takes extra work to match the data. 

**Inconsistent data definitions**: similar looking fields are often used differently or defined in another way. A phone number can be stored with dashes in one file and without dashes in another. 

**Data dependence**: In file processing systems, the programs and their data files are tightly bound together. The format of every field and the business rules are written into the programs. Even a small change can cause issues. 

### The database and the DBMS
A **database** is a collection of logically related information, stored so that duplication is minimized and everything can be retrieved quickly. A **DBMS** is the software used to create and manage databases (Microsoft Access, MySQL, PostgreSQL, Oracle). The DBMS acts as a gateway to the data, handles security, access rights, backups, performance, and the processing of transactions. 

Using a database offers 5 main advantages:
1) **Reduced redundancy and consistency** - each fact is stored once and shared.  

2) **Improved integrity and accuracy** - rules prevent invalid data. 

3) **Ability to adapt to changes** - data is separate from the programs that use it. 

4) **Performance and scalability** - the DBMS is built to handle many users and records. 

5) **Security** - access rights are managed centrally. 

### Relationships and relational database
There are 3 types of relationships:

1) **One-to-one (1:1)** - one record matches exactly one other, such as a shop and its shop lead. 

2) **One-to-many (1:N)** - one record matches many orders, such as one customer who places many orders. 

3) **Many-to-many (M:N)** - records on both sides can match many on the other sides, such as one order contains many products and many products can be in one order. 

The **relational database** organizes information into tables of records that are linked to each other through fields with matching data. 

## 3. Developing and managing a relational database
### Planning the data model 
The first step is to sit down with the people who will use the database and build a **data model**. It describes what the business wants to keep and how the pieces are related. This is more a business conversation rather than a technical one. 

The data model consists of **entities** (the things that businesses want to keep information about), and their **attributes** (the characteristic of each entry). 

### Primary keys 
Each record in the table must have a **primary key**: a field or a group of fields whose value is unique for every record of that table. Names make poor keys, because two customers can share the same name, and it can be changed or misspelled. Many systems use **autonumbering**, in which the DBMS gives each new record the next number in a sequence. 

### Normalization 
Process of organizing tables so that duplicated information is eliminated. Duplication is dangerous, because as we said, it hutrs integrity. 

### Relationships and foreign keys
The relational database model links tables through **foreign keys**. A foreign key is a field in one table that holds the primary key of a record in another table. 

A M:N relationship cannoy be stored directly, so that is why we must use a **bridging table** (also known as a **junction table**) between two entities. An order can contain many products, and a product can appear in many orders. So we need a special OrderLine table. 

### Drawing the data model: the entity relationship diagram 
Before we create any table, we need to draw an **ERD**. An **entity** is a thing the business wants to keep information about, like customers, products, orders and so on. Each entity becomes a table. An entity has its name at the top and attributes. List of characteristics are stored in the fields. Primary key is marked as PK, foreign key as FK. A line between the boxes shows a relationship. 

The symbols at the end of each line describe **cardinality** of the relationship: how many records on one side can be linked to records on the other side. It is the most widely used notation. 

A **short bar** accross the line, means one. 

![crows foot](image-2.png)

A **three pronged fork**, aka the crows foot, means many. 

![fork](image-3.png)

A **small circle** means the link is optional, so zero is allowed. A second bar means at least one is required. So each end of a line states the minimum or the maximum. 

![zero or one](image-4.png)

![zero or many](image-5.png)

### Accessing or retrieving information 
Once the database exists, people need to retrieve information out of it, which **SQL** (**Structured Query Language**) is used for. It is the standard for working with relational databases. It can create tables, add and change records and retrieve the records that answer a question. 

The language describes the result that is wanted, not the steps to find it. 

**SELECT** - names the columns in the result. 

**FROM and JOIN** - names the tables and connects them through foreign keys. 

**SUM** - adds up the quantities.

**GROUP BY** - produces one row per product. 

**ORDER BY** - sorts the result (ascending, descending).

**WHERE** - keeps only the rows that meet a certain condition. 

Not everyone writes SQL. There are tools such as **Access** which let staff enter and view data without seeing the tables. **Interactive voice response** (**IVR**) let callers use their keypad or voice to get information, such as account balance. 

**Natural language interfaces** let users ask questions in the ordinary language, and AI tools translate those into queries. 

### Managing and maintaining the database
A database needs constant maintenance, done by a **database administrator** (**DBA**). Three areas matter the most here. 

1) **Performance tuning and scalability** - the database must respond quickly as it grows. **Scalability** is a system's ability to handle rapid increase in demand. 

2) **Integrity, security and recovery** - The DBMS enforces rules that keep the data valid. **Referential integrity** ensures that evrey foreign key value actually exists as a primary key in another table. There are also access rights, which limit who can see and change which data. Regular backups make recovery possible. 

3) **Documentation** - The design must be written so everyone else can understand it and change it. **A database schema** is the diagram of the tables, fields, keys and relationships. A **data dictionary** lists each field with its data definition and a plain language description of its business meaning (for example: OrderStatus: one of Received, in production, delivered, cancelled). 

Database design also raises ethical questions, like fields for race and ethnicity have been designed. 

Database design is NOT just an IT job. Proper design is also imporant. 

## 4. Data warehouses and big data
### Integrating information into a data warehouse
Every business w a good database actually usually has several of them (one for accounting, one for the website, one for sales). Each serves its own purpose. When data analysis is needed, we have to keep data in one place. **A data warehouse** is a central repoisotyr of information drawn from multiple sources, organized for analysis, reporting and decision making, rather than for daily transactions. Also can include external data. 

### Building the data warehouse
A common strategy is called **ETL** (**extract, transform and load**). Data is extracted from the source system, then transformed and cleaned so it follows common naming conventions and everything else, then loaded into the warehouse, mostly every night. Building a warehouse often shows how much **dirty data** there is (inconsistent spellings, fields defined differently everywhere).

A large warehouse can be broken down into smaller parts known as **data marts**, which are useful to specific business areas, such as marketing or finance. 

### The challenge of big data
**Big data** refers to collections so large, so varied and fast growing that traditional approaches cannot analyze them easily. Three features define big data, often called the three Vs:
1) **Volume** - collections can reach petabytes and even then keep growing. 

2) **Velocity** - many sources produce data continuously, so a nightly ETL cannot keep up. 

3) **Variety** - besides structured data, businesses want to analyze semistructured and unstructured data such as social media posts, senior readings, images and logs. 

A **data lake** is a central repo that stores large amounts of raw data of all kinds in its original format, without defining a structure in advance. This is useful for discovering new patterns and building predictive models. 

Many data lakes run on **Hadoop**, an open source software that spreads storage and processing across many computers.

**NoSQL** (not only SQL) databases, such as MongoDB or Cassandra, do not require fixed table structures, and are designed to scale across many servers. That means there are fewer integrity rules than in relational databases. 

## 5. Distributed databases and blockchain
### Distributed database architectures
A single server can be powerful, but it has its limits. In a **distributed database**, all parts of the database are stored on se[arate servers to reduce load and serve users users on many places. 

One strategy is **replication**: the database is copied to several servers, which may be on different continents, and everything is kept in sync. If one server fails, traffic moves to another. 

Another strategy is **fragmentation**: the datavase is divided so that different parts are stored on different servers, and each servers answers only the queries about its part. 

### Blockchain 
Open, distributed ledger in which records, called blocks, contain a time stamp and links to previous transactions. The ledger is kepy on many computers in a P2P network with no central control. After a block is verified, it is recorded on many serrvers and is never reased, so anyone with access right can view the history and add new transactions. Since each block is linked to the previous one, changing an old record would break everything, which makes tampering easy to detect. 

Blockchain became famous through **crypto** such as bitcoin, which is a digital currency not issued with the government and value depends on the market. Blockchain allows people to make transactions anonymously, which is a great thing for criminals. 

**Stablecoins** are cryptocurrencies designed to keep a stable value by being tied to an asset such as a US dollar or gold.  Because they move over blockchain, international payments can be settled fater and cheaper than through traditional bank payments. 

Blockchain is NOT only for crypto, and it is not the best choice for any database. It is used when several roganizations tat do not fully trust each other need one shared, tamper proof record, as in a food supply chain. 

## 6. Human element in information management
### Ownership issues and shadow systems
When the central database is slow to change, people build their own solutions. A **shadow system** is a smaller database or spreadsheet than an individual or department develops for its own needs, outside the control of IT staff (they probably dont even know about it). They are easy to create in Excel or Access, but their data often disagrees with the main datavase, and when the person who built one leaves it, nobody else knows how to use it. 

### Master data management 
Even in one database, people might use the same field differently. **MDM** is an organization wide effort to agree on uniform definitions for the most important entities and their attributes. 

Teams from across the business resolve their differences, and **data stewards** are appointed to watch over the definitions and remind everyone how data should be used. 

### Databases without boundaries and competing needs 
Some databases are filled by people outside the organization. In these **databases without boundaries**, such as Instagram, eBay, YouTube and Reddit, users create most of the records and they feel strong ownership over them. When instagram once changed its terms that they could sell user's photos, the protest was so strong they had to reverse it. 

Also, every database must balance the needs of different stakeholders. Top managers want enterprise wide reports and insights.... 

Buying a good database does not mean that all information problems will solve by themselves. 