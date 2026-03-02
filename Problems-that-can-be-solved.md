1. Monitor memory as soon as it reaches 70%
2. Monitor if application stopped writing logs 
3. elastic storage ran out, consumption of space 
4. application becomes too slow and causes network loads


automated monitoring 


# Prometheus Server components: 
1. Data retriever which retrieves data --> Data Retrieval Worker 
2. Data Storage  --> Time Series Database 
3. Query the data using UI --> HTTP server, accepts PROMQL queries and display into on Prometheus UI or Grafana UI 

What does Prometheus monitor ?
1. Server
2. Database 
3. Services

these are called "Targets" and they Monitor "UNITS" called "Metrics"

Units could be --> CPU , Memory, number of exceptions, requests count and duration 

Metrics entries are in human-readable txt format : {help, type}
help --> description on what metrics is  
type --> 3 metrics types
1) Counter : How many times X happened 
2) Gauge : What is the current value of X now 
3) Histogram : How Long or How big X took 

## How does Prometheus collect the Metrics ?
Data Retrieval worker : Pulls Data over HTTP endpoints from Targets : the host should expose host address/metrics, and it must be in correct format 

some services expose metrics by default 
some services don't expose metrics and therefore Exporter is used for these 
fetches metrics from Targets and converts into right format and exposes data in /metrics endpoint
Exporter are also available as Docker iamges and can be directly deployed inside pods and make it available in /metrics endpoint and Prometheus will collect it 

Monitoring your own application
1. How many requests
2. How many exceptions
3. How many server resources are used 

using client libraries you can expose /metrics  



PULL Mechanism of  

Most of the tools like RELIC and Amazon cloud watch are push metrics to centralized collection platform 
Problem: in case there are multiple microservices, many services will be pushing the metrics causing high load and cause bottlenecks (overloading the network and install daemons on each instance ) and install additional software to monitor systems 

Prometheus --> PULL
multiple Prometheus instances can pull the data
better detection insight if the service is up and running 

Sometimes target run for a short time (short-lived job) , for this there is a push gateway

metrics can be retrieved from push gateways 

## How does Prometheus know what to scrape  and when ?
Prometheus yaml --> configuring file  
1) which targets
2) what interval 

#How often Prometheus will scrape the targets 
global:
      scrape_interval:
      evaluation_interval:
#For aggregating metric values and or creating alerts when conditions are met 

rule_files:
     # - "first.rules"
     # - "second.rules"

#What resources Prometheus monitors

scrape_configs:
   - job_name: Prometheus 
     static_configs:
       - targets: [ 'localhost:9090']

Prometheus has its own /metrics point 

## How does Prometheus trigger the Alert and Who receives the alert

Prometheus  servers --> Alert Manager --> alert rules 
Prometheus data storage --> Stores data in Disk in custom time series format 

Querying Prometheus : using Promql
1. Data stored can be queries directly or 
2. Can be queries using Powerful UI tools called Grafana (Data visualization tools)













