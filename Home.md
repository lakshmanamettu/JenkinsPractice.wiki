Welcome to the JenkinsPractice wiki!\

### This Repository is used as SCM Poll to integrate jobs using Incremetal build by Jenkins.
###   This wiki gives description along with hands-on experience on the following things.
* Jenkins Automation tool
* Continuous Integration through jenkins
* Creating Jenkins Master
* Creating Jobs in Jenkins Master
* Creating Slaves/Nodes
* Triggering Jobs in Jenkins using various Templates
* Keywords: SCM POLL, CronServer Replacement, Executors, QuietPeriod, Job Configuration, Downstream Dependency etc.

1. Installed jenkins on Local Machine checked on port no:8080 and Created workspace to execute jobs.

![](https://github.com/lakshmanamettu/JenkinsPractice/blob/master/Documentation/ss1.JPG)

2. Installed Required plugins to configure Jenkins Master Using Manage Jenkins.

![](https://github.com/lakshmanamettu/JenkinsPractice/blob/master/Documentation/ss8.JPG)

3. Created First Job and build on jenkins Master using various conditions like 
      * Periodic Scheduling
      * No.Of.Executors
      * Excutive Windows Batch Command 
      * project is parameterized using string and choice Parameters.

![](https://github.com/lakshmanamettu/JenkinsPractice/blob/master/Documentation/ss0.JPG)


![](https://github.com/lakshmanamettu/JenkinsPractice/blob/master/Documentation/ss1.JPG)

4. Continuous Integration: Continuously monitoring the SCM(Source Code Management) known as Polling for new or updated files and Integrated using Incremental Build. 

![](https://github.com/lakshmanamettu/JenkinsPractice/blob/master/Documentation/ss1.JPG)

5. Now Created two slaves or Nodes.
    * Test Centos
    * Test Centos-2
    * To Achieve CronServer Replacement using Jenkins Created Label _TEST_  and Two Nodes are kept inside this _TEST Label_ .

![](https://github.com/lakshmanamettu/JenkinsPractice/blob/master/Documentation/ss4.JPG)


6. For Creating Jobs Different Templates have used.
     * Free Style Project
     * Pipe Line 

![](https://github.com/lakshmanamettu/JenkinsPractice/blob/master/Documentation/ss7.JPG) 


7. Created Job Using Pipeline and Triggered in Both ways Manually and Automatically.

![](https://github.com/lakshmanamettu/JenkinsPractice/blob/master/Documentation/ss2.JPG)


![](https://github.com/lakshmanamettu/JenkinsPractice/blob/master/Documentation/ss3.JPG)


8. Console Output, Obtained through Ruby Script

![](https://github.com/lakshmanamettu/JenkinsPractice/blob/master/Documentation/ss9.JPG)


9. Jenkins configurations and xml file regarding Nodes, Jobs, Logs and Workspace obtained through Local machine Manually.

![](https://github.com/lakshmanamettu/JenkinsPractice/blob/master/Documentation/ss10.JPG)


### Conclusion:
              
1. Performed Downstream Dependency on Some Jobs also divided jobs using view also got to know about pipe line triggering automaticallu           using continuous poll using this Repository.   
2. Got to know About Jenkins Automation tool for Continuous Integration Process


