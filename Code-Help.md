### Listed are the Items that can be made custom depending on requirement.
***

*  **Steps to be Skipped** : 
<br> Go to WindowsAppForOctopusDeployment > Form1.cs.
<br> Locate the Code block.
![](https://github.com/AjithGeorge/WinForm-Application-for-Octopus-Deployment/blob/master/RefPics/SkipItemsCodeRef.png?raw=true)
<br> Change the Step-Name and Value to required Ones. The Values can be obtained by monitoring the POST data content of the request by any Network Analyzing tool. [Chrome/Firefox inbuilt Network Monitor will suffice]

***

* **POST Request JSON Templates**:
<br> Templates are Created for the POST request JSON body content.
![](https://github.com/AjithGeorge/WinForm-Application-for-Octopus-Deployment/blob/master/RefPics/POST%20Content%20Template.png?raw=true)
<br>These templates have the structure of the JSON body required the API request but don't have the values. [Only Properties are defined in the template, values are entered through the code]