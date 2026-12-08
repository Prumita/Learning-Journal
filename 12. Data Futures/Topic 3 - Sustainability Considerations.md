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
------
|CTO  |Innovation, reputation, cloud cost optimisation  |
|Head of Sustainability  | Emissions tracking, green design, audit-readiness  |
|Data Engineering Lead  | Technical feasibility, pipeline efficiency, developer workflows  |
|Product Manager  |User experience, accessibility, feature rollout timelines  |
|Clients  |Want dashboards that show their own impact; expect ESG compliance  |
-----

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

