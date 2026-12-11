# cmse202-honors-project

CMSE 202 Honors Project
Author: Minh Nguyen

# Abstract

A bicycle manufacturer can pay more for tires from a reliable backup supplier, but those tires only help keep production on schedule if enough brake sets also arrive. In this project, I ask how the reliability of the lower-cost supplier for each part affects the share of each order the manufacturer should buy from a backup. I’ll start with tires alone and calculate the expected weekly cost of different order splits. I’ll use that calculation to check an agent-based simulation built with Python classes, then add brake sets so that each finished bicycle requires two tires and one brake set. Across simulated years, I’ll compare purchasing strategies under the same demand and delivery conditions. I’ll measure annual purchasing, storage, and shortage costs alongside the percentage of planned bicycles completed on time. This will let me test whether the best sourcing decision for tires changes when brake deliveries can also hold up production.