Welcome to the gadget-cq-basic wiki!
The goal of this project is to quickly get you started with writing an OpenSocial gadget for [DevOps Dashboards](http://www.cccqcommunity.com/dashboard_beta.html). It contains the bolierplate code that you are most likey going to need to write any gadget for ClearQuest. Below is a description of the bolierplate code available in this project:
In the gadget-cq-basic\app\index.html, you will find the below pieces of html:
Loading container:
***

`<div id="loading" class="loading" style="display: none">`
`<img src="images/spinner.gif" class="spinner" alt="loading..."></img>`
`__MSG_loading__`
`</div>`

***
The purpose of this code is to provide an indicator that the gadget is trying to load something. You are