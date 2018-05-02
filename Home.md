Welcome to the gadget-cq-basic wiki!
The goal of this project is to quickly get you started with writing an OpenSocial gadget for [DevOps Dashboards](http://www.cccqcommunity.com/dashboard_beta.html). It contains the bolierplate code that you are most likey going to need to write any gadget for ClearQuest. Below is a description of the bolierplate code available in this project:
In the gadget-cq-basic\app\index.html, you will find the below pieces of html:


***
**Loading container:**
The purpose of this code is to provide an indicator that the gadget is trying to load something. You are free to change the image (images/spinner.gif) whatever you want to use. You may also change the styling but it is expected that alteast id is not changes.
`<div id="loading" class="loading" style="display: none">`
`<img src="images/spinner.gif" class="spinner" alt="loading..."></img>`
`__MSG_loading__`
`</div>`
***

**Login Container:**
This gadget provides a mechanism to do OAuth based authentication with ClearQuest, and this code is part of that logic. So again it is expected that the id of the elements is not changed but you are free to change the styling.
`<div id="loginMessage" style="display: none;">`
			`<div>__MSG_mustLogin__</div>`
			`<a id="link" href="#"><img src="images/login.gif"`
				`class="loginImg" alt=""></img> __MSG_login__</a>`
			`<div id="loginErrorMessage" class="error" style="display: none;">`
				`<br> <br>`
				`<div>__MSG_couldNotLogin__</div>`
			`</div>`
`</div>`
***

**Servers container:**
This is a template used by the gadget to render a list of the available CQ servers that have OAuth friendship with Dashboards.
`<div id="servers-container" style="display: none">`
			`<label for="servers">__MSG_selectServer__</label> <select`
				`name="servers" id="servers"></select>`
		`</div>`

***

**Databases container:**
This is a template used by the gadget to render a list of the available CQ user databases that are available for access through the  dashboards
`<div id="databases-container" style="display: none">`
			`<label for="databases">__MSG_selectDatabase__</label> <select`
				`name="databases" id="databases"></select>`
			`<button onclick="choseDatabase()">__MSG_loadWorkspace__</button>`
		`</div>`