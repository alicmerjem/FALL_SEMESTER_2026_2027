# AI AND BUSINESS INTELLIGENCE
## 1. Artificial intelligence
**AI** is the ability of some machines to mimic human intelligence: learn, reason, judge and draw conclusions from incomplete information.

An important part of AI is **machine learning**, the ability of a system not only to follow programmed instructions but to learn from its training data and act on what it has learned. A traditional program does exactly what its told to do, but a machine learning model finds the rules itself. 

### Narrow AI and general AI
AI is divided into two major categories:
1) **Narrow AI** - consists of tech specialized to perform one specific task, such as recognise faces, translate text or recommend a film. 

2) **General AI** - has much broader abilities and can perform any intellectual task a human can do, learning across domains and solving problems it was never trained for. 

Every AI a business can buy today is a narrow AI, however impressive it looks.

Below are the most common types: 

![types of AI](image-6.png)

Two of these types are the foundations for many others. A **neural network** tried to imitate the way the brain works, with naby connected units that oass signals to each other. Learns from large unmbers of examples. 

An **expert system** mimics the reasoning of a human expert by drawing on a base of knowledge about one subject. This one is built by interviewing experienced professionals and asking them various questions. 

### Gen AI
Narrow Ai that creates new content, like paragraphs of texts, images, audio, video or programming code based on patterns it learned from its training data. 

A gen AI focused on text is called an **LLM** (**large language model**). It is trained on a huge volume of texts, which allows it to predict and generate words, sentences and whole paragrraphs that resemble human writing. 

The LLM answers a question through the following steps:

1) **Understand the prompt** - the tool breaks the question into small pieces called **tokens**, such as bread, fresh, longer... 

2) **Match patterns** - drawing on its training data, it predicts what kind of answers fits. 

3) **Generate text** - it produces the answer one token at a time, using the tokens already written to predict the next one. 

4) **Tailor the answer** - it adapts the tone and level of detail to the question. A simple question gets a simple answer. 

5) **Handle ambiguity and follow-ups** - if the question is unclear, it may ask for more detail. 

Behind these steps usually sits a model, like a neural network, that has been trained. During training the model is shown many examples and receives feedback based on its predictions. It adjusts its **weights**, the strength of connection between the units, so that the right answer becomes more likely. 

### Agentic AI and Ai agents
Most AI tools wait for a person to ask something before they start working. **Agentic AI** goes a step further: it can act w a degree of independence amke decisions and actions without constant human supervision. It goes through 4 key components:
1) **Perceive** - see the environemnt through its data inputs or sensors

2) **Reason** - about what to do

3) **Act** - using the tools available to it

4) **Learn** - note which suggestions were changed by the user and why

It can break a high level goal into smaller, more concrete steps. 

An AI agent is built upon agentic AI that perceives, reasons, acrs and learns to reach a goal with minimal human involvement.

### Challenges of AI 
The output of generative AI sounds confident and convincing, but it was built on computation, not actual understanding. 

**Hallucinations** - gen AI sometimes produces content that is false or invented, because of gaps in its training data or the limits of the prediction model. AI tools hallucinated a large share of legal questions, often citing court sources that do not exists, and lawyers which used it got consequences. 

**Bias** - Ai learns from data, and data reflects past decisions, including unfair ones. If a company has hired mostly men as software engineers, a model trained on its hiring data from the past may rate female candidates lower (that is what Amazon did).

Agents may also face decisions that affect safety, privacy or fairness, and they can be hacked or tricked by mailicous inpit or harmful actions, such as sending a delivery drone to the wrong place. 

**Copyright** - authors, artists and news publishers have sued AI companies for trianing on theitr work wihtout permission. 

## 2. Business intelligence and levels of decision making 
Good decisions need more than good judgement. They need the right information, and knowledge where and how to find it. **Business intelligence** (**BI**) is an umbrella term for the information an roganization uses for data driven decision making, drawn from its own data and from external sources. This also covers the software, tech and practices that people apply to this information to gain insights. 

### Operational, tactical and strategic decisions
There are 3 levels of decision making:
1) **Strategic** - made by leadership and shapes the long term direction of the organization. They can commit large amounts of money and people and affect suppliers, customers and even the whole industry. Most people make decision at more than one level, but AI can hit all 3.  

2) **Tactical** -  guide a business unit over weeks or months: marketing plans, product changes, budgets, staffing and production plans. A **management information system** (**MNS**) supports these kinds of decisions by combining the data, software and reports that managers need. 

3) **Operational** - made by employees who deal directly with customers and handle routine transactions. Many followed fixed policies: how to record a cake order, what to do when a customer complains, when to discount bread in the evening.

### Sources of business intelligence 
The problem in most BI projects is not too little information, but too much of it. 

The heart of BI is the organization's transactional system; the datavase records daily operations: sales, orders, customers, employees, suppliers and payments. 

Organizations copy data into warehouses using the ETL process. Many refresh the house once a day, but the need for current information is pushing some to udpate it almost in real time. 

Valuable information also hides in places harder to reach: department systems, emails, documents, personal spreadsheets and filing cabinets. 

**External resources** include databases that are publich or purchased, such as government statistics on population, income, employment and tourism. AI tools that search the web add another external source: they can collect recent articles, competitors, and other big questions. 

**Big data** adds semistructured and unstructured infromation to the structured data in databases: websites, blogs, social networks, photos, videos, reviews and messages. A fast growing part of big data comes from **IoT**, sensors that collect and send data automatically from phones, vehicels, machines and appliances. 

## 3. Analytics: finding patterns and testing ideas
**Analytics** is the use of data and analytical tools to find patterns, trends and relationships that support decisions.

Analytics are grouped into 3 big categories:

1) **Descriptive** - What is happening? patterns, trends and relationships. 

2) **Predictive** - What is likely to happen? Uses patterns to estimate what will happen in the future. 

3) **Prescriptive** - What should we do? Builds on both to recommend an action that will achieve a goal. 

Most analytics tools cover the first two categories well. Many are designied for businesses rather than scientists. 

Good visualization is also part of analytics. Color, shape, size, maps and interactivity can reveal a trend that a table of numbers hides. 

### Online analytical processing
A data warehouse may contain hundreds of tables and thousands of fields. Programmers can explore it with SQL, but non IT people need a more simple way. **Online analytical processing** (**OLAP**) lets users interactively tretrieve information from strucutred data, look at it from many perspectices and **drill down** into specific groups. Users often describe this as "slicing and dicing" the data. 

OLAP is fast because it uses **multidimensional cubes**, data strucutres thta store detailed data together with totals already calculated for the dimensions users need.

### Statistics and data mining
**Data mining** uses statistical techniques to explore data sets and find patterns and trends that routine reports do not show. Statistics also protects against false conclusoions: a pattern thay looks clear on a chart may have appeard by chance. 

A popular data mining technique is called **market base analysis**. It looks for products customers tend to buy together. Online retailers use it to show frequently bought together suggestions.  

### Text analytics
Much valuable info comes from unstructured text: emails, reviews, comments and messages. **Text analytics** (or **text mining**) uses this text, rather than structured data, as the source of business intelligence. Text mining tools rely on AI to identify keywords, phrases, gramatical structures and emotional words, even with spelling errors. Companies use it to listen to what the customers say online, becuase a single angry review can spread fast. It also helps detect fake reviews. 

### Simulating, optimizing and forecasting 
Analytics also help test ideas before forecasting them. **What-if analysis** builds a model of the relationships among variables, lets the users change the inputs and shows how the results change. A spreadsheet is enough for simple models. 

**Goal seeking** works in the opposite direction. Instead of changing the inputs and watching the results, the user sets a target for the result and asks the tool which value of one input would reach it. 

**Optimization** finds the best solution when many constraints compete. 

**Forecasting** estimates a future value, such as tomorrows demand or next months revenue, usually from historical and seasonal patterns combined with current conditions. 

### AI and augumented analytics
AI extends all the tools mentioned above. Organizations can train AI models on their own data, for example to find the causes of a sudden rise in complaints. Because these capabilities go well beyond earlier tools, especially in recommending actions, they are often called **augumented analytics**

Ai is very valuable when data arrives too fast for people, in emergencies, where quick decisions need to be made. The same tech can be misused by scammers who deploy bots that pretend to be people. Websites fight against this using tests like **CAPTCHA**. 

## 4. Digital analytics
**Digital analytics** is collection and analysis of data to understand customers and improve decisions. The volume can be overwhelming, so the first rule is to focus on the metrics that matter for organization's goals. 

### Website metrics 
The website is usually the first data set to analyze. **Clickstream data** records every click of every visitor, together with details such as time spent on each page, where the visitors came from and their IP address. This data comes from the web server;s logs and if the site uses cookies, from the infromation linked to each visitor's ID. 

Some of the popular metrics are:
1) **Visitors** - number of visits; a returning visitor is counted again.

2) **Unique visitors** - number of different visitors. 

3) **Average time on site** - how long visitors stay.

4) **Depth of visit** - pages viewed per visit. 

5) **Traffic sources** - where visitors come from: search engine, ad, link or direct.

6) **Page views** - visits to each page.

7) **Bounce rate** - share of visits that leave from the page they entered. 

8) **Top landing and exit pages** - where visitors enter and where they leave. 

### Social media, e-commerce and mobile metrics
Social media platforms provide their own metrics. A business wants to know how many people follow its page, but also the **reach** of each post, aka how many people actually saw it, since not all follower see every post and some non followers do. Commends and shared and likes divided by the number of followers give a measure of **engagement**.

For ecommerce and online ads, the questions are abt sales. Which ads bring in the most clicks, which pages do customers view before they buy, who abandoned a full shopping kart and so on and so forth. The most imporant metric is **conversion rate**: the number of visitors who complete a desired action, such as placing an order, divided by the number of visitors. Advertisers also track **cost per click** (**CPC**), what they pay each time someone clicks an ad, and the **cost per thousand impressions** (**CPM**) for display ads. 

### Analyzing data and reaching goals
Making sense of these metrics is a skill, and analysts are high in demand. They also use various software to track easier (Google has its own free web version). 

Analytics software produces thousands of charts, and to use them well, a business must start from the goals. The goals allow it to judge **return on investement**: was the app worth the money and are we making enough money with everything we implemented? 

The imporant thing is to put the right metrics in front of the right people at the right time. 

## 5. Dashboards, portals and human element
### Dashboards and ket performance indicators
All the data together can create an overload of information. Like the dashboard of a car, a BI dashboard is a graphical user interface that shows at a glance the information most important to a person's role and decisions. A good dashboard summarizes **key performance indicators** (**KPIs**): the measuable values that matter most for the person's job and the org success. 

Most BI software can build dashboards, but people stop looking at them quickly if they are not reelvant, current and useful. 

![useful stuff](image-7.png)

### Portals and mashup 
A **portal** is a gateway that brings many kinds of relevant information together from different sources together on one screen. An **enterprise portal** gives employees and sometimes customers and suppliers access to the rogs resources after they log in. The log in decides which applications the user can see and what they can do with it. 

A **mashup** is more flexible way to cmibine content from several internal and extneral sources on one customizable web page, such as a map, a news feed and a company's own data. It often uses a web feed. 