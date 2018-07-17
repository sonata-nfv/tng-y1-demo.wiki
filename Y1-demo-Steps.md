# Y1 demo description



## Service Level Agreements

|     **SLA**   | **Business Guarantee** | **Metric**   |    
| ------------- | -------------          |------------- |
| GOLD          | Availability > 99.999% | Downtime 1 sec/24h (~1 sec)  |
| SILVER        | Availability > 98 %    | Downtime 1700 sec/24h (~28 mins) | 
| BRONZE        | Availability > 95%     | Downtime 4320 sec/24h  (~ 1h and 12mins) | 


## Policy enforcement
| Metrics/policy | Best Effort |average |Premium |
| ------------- | ------------- |------------- |------------- |
| average_squid_cpu_util  | > 70%  | > 60%   | > 50% |
| haproxy_frontend_sessions | > 30  | > 20  | > 10  |
| squid_vnf_instances  | < 3  | < 5 | < 10 |

*squid_vnf_instances is about to be supported

We define an elasticity policy per SLA as follows: 

--------------------------------------------------------
The **Best Effort policy** is binded with the **Bronze SLA** and contains one rule with tree conditions. When the conditions are fulfilled, a scaling action is generated.

`if (#haproxy_frontend_sessions > 30 &&  #average_squid_cpu_util > 70% && #squid_vnf_instances < 3) then scale_out one instance of the squid vnf.`

Policy descriptor for best effort policy can be found here: [[BestEffort policy|https://github.com/sonata-nfv/tng-schema/blob/master/policy-descriptor/examples/NS-squid-haproxy-Elasticity-Policy-BestEffort.yml]]

--------------------------------------------------------
The **Average policy** is binded with the **Silver SLA** and contains one rule with tree conditions. When the conditions are fulfilled, a scaling action is generated.

`if (#haproxy_frontend_sessions > 20 &&  #average_squid_cpu_util > 60% && #squid_vnf_instances < 5) then scale_out one instance of the squid vnf.`

Policy descriptor for average policy can be found here: [[Average policy|https://github.com/sonata-nfv/tng-schema/blob/master/policy-descriptor/examples/NS-squid-haproxy-Elasticity-Policy-Average.yml]]

--------------------------------------------------------

The **Premium policy** is binded with the **Gold SLA** and contains one rule with tree conditions. When the conditions are fulfilled, a scaling action is generated.

`if (#haproxy_frontend_sessions > 10 &&  #average_squid_cpu_util > 50% && #squid_vnf_instances < 10) then scale_out one instance of the squid vnf.`

Policy descriptor for premium policy can be found here: [[Premium policy|https://github.com/sonata-nfv/tng-schema/blob/master/policy-descriptor/examples/NS-squid-haproxy-Elasticity-Policy-Premium.yml]]

--------------------------------------------------------




