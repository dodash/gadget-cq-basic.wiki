# Welcome to the gadget-cq-basic wiki!
## The goal of this gadget is to quickly get you started with writing an OpenSocial gadget for [DevOps Dashboards](http://www.cccqcommunity.com/dashboard_beta.html) that can let you work with ClearQuest (CQ) using OSLC API. It contains the bolierplate code that you are most likely going to need to write any gadget for ClearQuest. 
Whenever a user accesses any CQ gadget for the first time, he will need to login to CQ and then select the CQ user db that he wants to work with. Also since it involves sending requests to CQ over network and then waiting for the response, we also need to show a loading message to indicate that the gadget is waiting for loading something. This gadget provides these basic functionalities out of the box so that you can directly start writing the core functionality. Below is the description about these out of the box functionalities provided by this gadget:
1. **OAuth based authentication with CQ**: This gadget contains the necessary code that is required to let you login to CQ using OAuth. However, before you can login to CQ, you need to establish OAuth friendship of the DevOps Dashboards with CQ and to do that you need to add an OAuth friend entry for your CQ deployment in the Administration section of the DevOps Dashboards. Refer to section 7. OAuth Friends in [DevOps Dashboards](http://www.cccqcommunity.com/uploads/1/0/2/7/102707030/2.hcl_dashboard_administration.pdf) regarding the details on how to add an OAuth friend.
The code that handles the login part is present in
* gadget-cq-basic\app\scripts\cqutil.js: _**makeRequest**_ method
* gadget-cq-basic\app\index.html: **_loginMessage_** div

2. UI for selecting CQ user db:  Renders a list of the available CQ servers (schema repositories) that have OAuth friendship with Dashboards as well as the list of user dbs for the selected schema repository.
The code that handles it is located in:
* gadget-cq-basic\app\index.html: **servers-container and databases-container** div elements
* gadget-cq-basic\app\scripts\cqutil.js: _**fetchOAuthFriends, loadDatabases, handleLoadDatabases, handleOAuthFromServer**_ methods