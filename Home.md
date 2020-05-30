Welcome to the springMVC-2 wiki!

Successful deploy should Outputs(something like):
SpringMvc2Stack.MyFargateServiceLoadBalancerDNS704F6391 = Sprin-MyFar-1U2IPFR5RYX6L-976293160.us-west-1.elb.amazonaws.com
SpringMvc2Stack.MyFargateServiceServiceURL4CF8398A = http://Sprin-MyFar-1U2IPFR5RYX6L-976293160.us-west-1.elb.amazonaws.com

Curl http://Sprin-MyFar-1U2IPFR5RYX6L-976293160.us-west-1.elb.amazonaws.com:8080/
should return: "Hooray, you spring boot app is running. Use /actuator for info"


