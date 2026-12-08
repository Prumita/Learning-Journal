## Activity M12T3-Act-CastStudy-GreenStack.pdf

### Case Study
Designing a Responsible, Sustainable Data Platform  
Company Background  
GreenStack Analytics is a medium-sized UK-based data consultancy specialising in 
building cloud-native data platforms for large enterprises. Their mission is to help 
organisations extract value from data while minimising the environmental and social 
impacts of digital infrastructure.  
The firm has grown rapidly and is now developing its own flagship analytics 
platform for use by clients in sectors like retail, logistics, and healthcare. This new 
platform is positioned as a “sustainable-by-design” solution - combining performance 
with responsibility.  
Project Brief  
GreenStack’s executive team wants the platform to meet three core commitments:  
1. Environmental Impact  
a. Low energy consumption, optimised compute and storage  
b. Carbon-aware deployment decisions  
c. Minimised cloud waste (idle VMs, redundant storage, etc.)  
2. Corporate Social Responsibility (CSR)  
a. Ethical data practices and transparent reporting  
b. Inclusive design and accessibility  
c. Support for clients' ESG targets  
3. Operational Performance  
a. Scalable and user-friendly  
b. Supports real-time and batch analytics  
c. Seamless client onboarding and governance  
The engineering team must now make critical design choices to shape the platform's 
architecture, sustainability features, and operational strategies.  
Current Situation: Version 0.9  
The current prototype includes the following features:  
• Cloud provider: multi-region AWS  
• Data is ingested hourly from client systems (CSV and JSON)  
• Stored in S3 in raw and transformed zones  
• Batch jobs run nightly on EC2 clusters using Spark  
• Minimal data lifecycle policies in place  
• Internal dashboards built in Power BI  
• Compute and storage use not currently tracked for emissions  
Challenges observed so far:  
• Monthly cloud costs are higher than projected  
• Storage is growing rapidly - much of it is stale or rarely accessed  
• Energy use and environmental metrics are not visible to clients  
• There’s no agreed approach for data retention or archival  
• Workloads are not region-aware in terms of carbon intensity  
Organisational Vision and Stakeholders  
GreenStack is positioning itself as a leader in responsible data engineering.

Stakeholders have different priorities:  
|Role  |Concerns  |
|--|----|
|CTO  |Innovation, reputation, cloud cost optimisation  |
|Head of Sustainability  | Emissions tracking, green design, audit-readiness  |
|Data Engineering Lead  | Technical feasibility, pipeline efficiency, developer workflows  |
|Product Manager  |User experience, accessibility, feature rollout timelines  |
|Clients  |Want dashboards that show their own impact; expect ESG compliance  |


Constraints and Considerations  
• Platform must be launched within 6 months  
• Stakeholders want sustainability reporting built in, not bolted on  
• Clients are in different regulatory environments (UK, EU, US)  
• Platform will support structured and semi-structured data  
• Infrastructure must be scalable across industries and use cases  
• GreenStack is considering certification (e.g. ISO 14001 or BCS Green IT) 

### Part A
Identify at least three risks to environmental sustainability.  
Key questions:  
• Where might energy usage be unnecessarily high?  
• Is storage growing in a sustainable way?  
• Are there any redundant or poorly optimised processes?  
• Are any compute jobs or resources likely to be wasteful? 

Three risks:
Time pressure, platform must be launched in 6 months, risk sustainability is pushed to the side
Stale storage that's rarely accessed with no retention policies, means we're already storing way too much and risk storing more
No metrics currently available to clients, so reduced visibility and accountability, not able to see how it is performing.

• Where might energy usage be unnecessarily high?  
High amount of redundant storage, keeping data we don't need.
Cloud costs are higher than expected, could also be to do with efficiency of compute, nothing in the case study to claim one way or the other how efficient this actually is
Workloads are not region-aware, not 100% what that means but if it means we're unnecessarily pinging things across the globe, that will cause usage to be increased too.

• Is storage growing in a sustainable way?  
No, there's no retention or archival agreements in place meaning everything is likely being stored at max cost, rather than moving to any sort of cold storage or being removed. This will just continue to grow and become more and more expensive. This is the most obvious issue to tackle first and given it's already known what data is stale or rarely accessed, potentially a quick win to resolve.

• Are there any redundant or poorly optimised processes? 
Why is data ingested every hour if the data is only actually processed once a day at night? Could a better service be achieved by processing hourly? Or if that's not required, can we save costs/be more sustainable by only ingesting data once a day?
AWS is multi-region with currently no region-aware workloads. So, are all those regions actually required? We know UK, EU, US is required, but that leaves a large part of the world not required, so is there any opportunity to slim down multi-region?
Minimal data lifecycle policies in place, this should be addressed.

• Are any compute jobs or resources likely to be wasteful? 
as mentioned, the hourly ingestion of data to only process it overnight.
Stored on S3 is fine I think but should look to move raw to glacier a short while after it has been successfully transformed.


Think I've just realised I was only meant to do part C!

Part C – Planning Sustainable Data Management  
Instructions:  
Create a basic data management plan for GreenStack’s platform, covering:  
• Data lifecycle rules (e.g. delete after 90 days?)  
• Storage practices (e.g. cold tiering, archival?)  
• Data governance (e.g. who owns and reviews what?)  

Data lifecycle/storage practises:
Raw data
- First 30 days: S3 Standard.
- After 30 days: Glacier Flexible Retrieval.
- After 1 year: Glacier Deep Archive, where appropriate.
- After an agreed retention period: Secure deletion.

Transformed data
-Agree data retention with stakeholders in first instance and set this up at build time.
-Stick to this data retention, with the added factor that if things are not being accessed they should be moved down through cold storage similar to raw.
- First 30 days: S3 Standard.
- After 30 days: Glacier Flexible Retrieval.
- After 6 months: If no use of data after 6 months, would be appropriate to challenge if this data is still required/fit for purpose at all, or if it could now be looked to be removed. Timescale would have to be based on how regularly we expect report to be accessed, so could move left or right.

  
|Area	|Responsibility|
|-|-|
|Overall governance policy|	CTO|
|Client-specific data requirements	|Agreed between GreenStack and client|
|Data quality	|Data Engineering Lead|
|Retention and deletion implementation	|Data Engineering Lead|
|Sustainability reporting	|Head of Sustainability|
|Dashboard accuracy and accessibility	|Product Manager|
|Contract termination and data disposal	|Agreed between GreenStack and client, subject to legal obligations|
|Legal and regulatory compliance	|Appropriate legal/compliance oversight|


### AWS Sustainability Pillar

|Principle|Description|
|-|-|
|Understand your impact|Track carbon and energy usage (e.g., with dashboards or usage estimates)|
|Set sustainability goals|Align workload decisions with ESG or organisational targets|
|Maximise utilisation|Use auto-scaling, serverless, and spot instances to avoid overprovisioning|
|Optimise data storage|Apply compression, partitioning, and lifecycle policies|
|Use energy-efficient regions|Choose cloud regions powered by renewables|
|Optimise over time|Continuously monitor and improve workloads based on usage and emissions|
|Reduce downstream impact|Avoid passing inefficiency to consumers or downstream systems|

### Microsoft Case Study

Microsoft aim to be carbon negative by 2030 and have committed to removing all historical emissions by 2050. The role of technology in this aim includes the following:

• Emissions dashboards
• AI-powered sustainability analytics
• Open environmental data platforms

### Google case study

To achieve this, Google use advanced AI models, real-time energy data, and carbon-aware scheduling to shift workloads to times and locations where the grid is cleanest. The role of technology in this initiative includes the following:

• Real-time carbon-aware workload scheduling
• Grid carbon data integration
• Forecasting clean energy availability

|Case Study| Strategy of Initiative| Why it Worked| Could this work for Greenstack|
|-|-|-|-|
|Microsoft|Emissions dashboards| Internal use at microsoft helped them to track their progress| Yes, there's a desire from Greenstack to have sustainability reporting and the head of sustainability oculd get behind this|
|Microsoft|AI-powered sustainabiity analytics| Customers could automate sustainability reporting and decision making| Sure that's great|
|Microsoft| Open environmental data platforms | Sustainability can be a platform, not just a project | Means customers can better benefit from this so yes GreenStack could look to take this on|
|Google| Real time carbon-aware workload scheduling | can reduce emissions| potentially, got batch data here so could look at carbon-aware factors to decide when to process the batch|
|Google| Grid carbon data integration| Let's them track where geographically at the moment there is more carbon vs clean energy I think, and shift their workloads to reduce carbon use | Yeah totally, Greenstack wants to be multi-region and run in several areas so could do this|
Google| Forecasting clean energy availability | Again supports with the shifting things around and anticipating where the best place is to run workloads | Yep, would be great and google's open sharing means this could potentially be easy to take advantage of|

Key questions:  
• What ideas could be piloted quickly?  
• What would need adaptation?  
• What barriers (skills, resources, buy-in) might exist?  

