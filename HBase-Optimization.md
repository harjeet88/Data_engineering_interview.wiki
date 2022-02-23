# HBase Optimization
As per my experience, I am highlighting following things that i tried for optimising HBase.

## Use case :
### Write Performance : 
we wanted to write 150 GB of data in a HBase table. The table had 7 days of data. we wanted to update 1 day's data on given day. 

### Read Performance : 
HBase table will be directly accessed by API to show data to end-users. Total size of data in 8 HBase tables is 1 TB. We want to have <500ms of response time for querying any data from HBase.

## Optimising HBase writes
### 1. Tuning GC Parameters
### 2. Bulk Load Utility

## Optimising HBase Reads
### 1. Block Cache
### 2. Removing Hotspotting
### 3. GC Parameter tuning
### 4. Data locality
### 5. Implementing CQRS