# Y1 demo description
## Service Level Agreements
| Metrics/sla | Bronze |Silver |Gold |
| ------------- | ------------- |------------- |------------- |
| availability  | > 95%  | > 98%  | > 99.999%  |
## Policy enforcement
| Metrics/policy | Best Effort |average |Premium |
| ------------- | ------------- |------------- |------------- |
| average_squid_cpu_util  | > 70%  | > 60%   | > 50% |
| haproxy_frontend_sessions | > 30  | > 20  | > 10  |
| squid_vnf_instances  | < 3  | < 5 | < 10 |

*squid_vnf_instances is about to be supported

We define an elasticity policy per SLA as follows:
Best effort policy is binded with the Bronze SLA and contains one rule with tree conditions:
if (#haproxy_frontend_sessions > 30 &&  #average_squid_cpu_util > 70% && #squid_vnf_instances >3) then scale_out per one instance the squid vnf.


if ... then ... ling to descriptors



